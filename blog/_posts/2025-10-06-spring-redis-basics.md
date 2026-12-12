---
title: "Spring Boot에서 Redis를 쓸 때 먼저 정할 것 — 직렬화, TTL, 자료구조, 사라져도 되는 데이터인가"
date: 2025-10-06
categories: [Redis]
---
{% raw %}

> 이 글이 답하는 질문: `RedisTemplate`으로 Redis를 붙일 때 기본값 그대로 쓰면 무엇이 문제가 되고, 어떤 데이터를 Redis에 올려야 하나?
>
> **한 줄 답:** 직렬화를 String/JSON으로 지정하고 캐시에는 반드시 TTL을 건다. 올릴지는 "빠른가"가 아니라 **"사라져도 되는가"**로 정한다.

## 핵심 개념

| 자료구조 | 맞는 요구사항 |
|---|---|
| String | 단일 값 캐시, 카운터 |
| List | 최근 N개, 큐 |
| Set | 중복 없는 집합, 존재 여부 |
| Hash | 객체의 필드별 값 |
| Sorted Set | 점수 랭킹, 시간순 정렬 |
| Stream | 소비자 그룹이 있는 메시지 로그([Pub/Sub과 Stream](/posts/redis-pubsub-vs-stream/)) |

자료구조는 요구사항(순서·정렬·존재 여부)으로 고르는 설계 결정이다.

## 왜 그런가

- **기본 직렬화는 JDK 직렬화다.** `redis-cli`로 보면 바이트 덩어리라 디버깅이 안 되고, 클래스가 바뀌면 역직렬화가 깨진다. key는 `StringRedisSerializer`, value는 `GenericJackson2JsonRedisSerializer`를 명시한다.
- **TTL 없는 캐시는 무기한 저장소다.** 메모리가 차면 `maxmemory-policy`에 따라 쓰기가 거부되거나 키가 지워진다. 캐시와 세션을 한 Redis에 섞으면 캐시 때문에 세션이 지워질 수 있다.
- **여러 개는 한 번에 넣는다.** `leftPush`를 반복하면 순서가 뒤집히고 왕복이 요소 수만큼 생긴다. `rightPushAll` 후 `expire`.
- **Redis는 잃을 수 있다.** 영속성을 켜도 RDBMS 트랜잭션이 아니고 복제는 비동기다. 캐시·세션·횟수 제한·랭킹만 올리고 영구 데이터는 RDB에 둔다.

## 직접 해 본 것

- **상황:** 실무에서 IP별 요청 횟수 제한과 분산 락에 Redis를 썼고, "한 번만 발송" 기록도 Redis에 두고 있었다.
- **판단:** 횟수 제한·락은 사라져도 TTL 뒤 스스로 회복되니 Redis가 맞았다. 반대로 영구히 지켜야 하는 발송 기록은 TTL로 표현할 수 없어 DB UNIQUE 키로 옮겼다([배치 중복 방지](/posts/batch-multi-instance-idempotency/)).
- **배운 것:** 같은 "중복 방지"라도 기록이 언제까지 유효해야 하는지에 따라 저장소가 달라진다.

## 요약

- 직렬화는 String/JSON으로, 캐시엔 TTL.
- 자료구조는 요구사항으로 고른다.
- 사라져도 되는 데이터만 Redis에.

관련 글: [Redis Lua와 Cluster](/posts/redis-lua-cluster/) · [Redisson으로 분산 락 다루기](/posts/redisson-distributed-lock/)
{% endraw %}
