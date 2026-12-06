---
title: "Spring Boot에서 Redis를 쓸 때 먼저 정할 것 — 직렬화, TTL, 자료구조, 사라져도 되는 데이터인가"
date: 2025-10-06
categories: [Redis]
---
{% raw %}

> 이 글이 답하는 질문: `RedisTemplate`으로 Redis를 붙일 때 기본값 그대로 쓰면 무엇이 문제가 되고, 어떤 데이터를 Redis에 올려야 하나?

## 핵심 개념: 빠르지만 휘발되는 Key-Value 저장소

Key는 문자열, Value는 자료구조다. 메모리 기반이라 빠르고 TTL로 자동 삭제된다.

| 자료구조 | 맞는 요구사항 |
|---|---|
| String | 단일 값 캐시, 카운터 |
| List | 최근 N개, 큐, 순서 있는 목록 |
| Set | 중복 없는 집합, 존재 여부 |
| Hash | 객체의 필드별 값 |
| Sorted Set | 점수 기반 랭킹, 시간순 정렬 |
| Stream | 소비자 그룹이 있는 메시지 로그([Pub/Sub과 Stream](/posts/redis-pubsub-vs-stream/)) |

자료구조 선택은 성능이 아니라 **설계 결정**이다. "최근 N개"를 List로 짰다가 "점수 상위 N개"로 바뀌면 구조부터 다시 골라야 한다.

## 왜 기본값 그대로 쓰면 안 되나

**직렬화를 지정하지 않으면 JDK 직렬화다.** `redis-cli`로 보면 사람이 못 읽는 바이트 덩어리라 디버깅이 안 되고, 클래스가 바뀌면 역직렬화도 깨진다. key는 `StringRedisSerializer`, value는 `GenericJackson2JsonRedisSerializer`(JSON + 타입 정보)를 명시한다. 연결 팩토리는 Boot가 `spring.data.redis.*`로 만들어 주니 직접 만들 필요 없고, 문자열만 다루면 `StringRedisTemplate`을 쓴다.

```java
template.setKeySerializer(new StringRedisSerializer());
template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
```

**TTL 없는 캐시는 무기한 저장소다.** `set(key, data)`만 하면 영구히 남는다. 메모리가 `maxmemory`에 닿으면 `maxmemory-policy`에 따라 쓰기가 거부되거나(`noeviction`) Redis가 키를 골라 지운다(`allkeys-lru`). 캐시와 세션을 한 Redis에 섞으면 **캐시 때문에 세션이 지워질 수 있다.**

**여러 개를 넣을 땐 한 번에.** `leftPush`를 반복하면 순서가 뒤집히고(앞에 계속 붙으므로) 요소 수만큼 네트워크 왕복이 생긴다. `rightPushAll`로 한 번에 넣고 `expire`를 건다.

**올리기 전에 "사라져도 되는가"를 묻는다.** 영속성(RDB 스냅샷, AOF)을 켜지 않으면 재시작으로 사라지고, 켜도 RDBMS 수준의 트랜잭션은 아니다. 복제는 비동기라 페일오버 순간 최근 쓰기를 잃을 수도 있다. 빠른 읽기·쓰기와 휘발이 허용되는 데이터(캐시, 세션, 횟수 제한, 랭킹)만 올리고 영구 보존할 핵심 데이터는 RDB에 둔다. Redis를 주 저장소처럼 쓰기 시작하면 단순함과 속도 대신 정합성 문제를 떠안는다.

## 예시

실무에서 IP별 요청 횟수 제한과 분산 락에 Redis를 썼다. 둘 다 사라져도 TTL이 지나면 스스로 회복되는 데이터라 Redis가 맞았고, 반대로 "평생 1회 발송" 같은 영구 기록은 Redis TTL로 표현할 수 없어 DB UNIQUE 키로 옮겼다([배치 중복 방지](/posts/batch-multi-instance-idempotency/)).

## 요약

- 직렬화는 String/JSON으로 명시하고, 캐시에는 반드시 TTL을 건다.
- 자료구조는 요구사항(순서·정렬·존재 여부)으로 고르는 설계 결정이다.
- Redis에 올릴지는 "빠른가"가 아니라 "사라져도 되는가"로 판단한다.

관련 글: [Redis Lua와 Cluster](/posts/redis-lua-cluster/) · [Redisson으로 분산 락 다루기](/posts/redisson-distributed-lock/)
{% endraw %}
