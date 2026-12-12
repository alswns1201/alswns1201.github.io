---
title: "Redis 명령 여러 개를 원자적으로 묶으려면 — Lua 스크립트와 Redis Cluster의 해시 슬롯 규칙"
date: 2026-10-17 10:00:00 +0900
categories: [Redis]
redirect_from:
  - /posts/redis-lua-script-daily-limit/
  - /posts/redis-cluster-lua-sms-ip-limit/
  - /posts/redis-cluster-hash-slot-lua/
---
{% raw %}

> 이 글이 답하는 질문: "읽고 비교하고 쓰기"를 Redis에서 끼어들기 없이 하려면 어떻게 하고, Redis Cluster에서는 그 키들을 어떻게 지어야 하나?
>
> **한 줄 답:** Lua 스크립트 하나는 **명령 하나로 취급**돼 끼어들 틈이 없다. 단 롤백은 없고, Cluster에서는 한 스크립트의 키가 **같은 슬롯**이어야 해서 해시 태그로 묶는다.

## 핵심 개념

```
한도 100만, 이미 98만 사용, 2만 결제 두 건이 동시에:
요청 A: GET → 98만, OK           INCRBY → 100만
요청 B:      GET → 98만, OK            INCRBY → 102만 ❌
```

```lua
local used = tonumber(redis.call('GET', KEYS[1]) or '0')
if used + tonumber(ARGV[1]) > tonumber(ARGV[2]) then return -1 end
local total = redis.call('INCRBY', KEYS[1], ARGV[1])
redis.call('EXPIRE', KEYS[1], tonumber(ARGV[3]))
return total
```

## 왜 그런가

- **원자성은 "끼어들 수 없음"이지 롤백이 아니다.** 중간에 에러가 나면 앞에서 쓴 값은 남는다. 그래서 검사 먼저, 쓰기 마지막.
- **Cluster는 키를 16384개 슬롯에 나눈다.** 여러 노드에 걸친 명령은 원자적일 수 없어서 멀티 키·Lua는 모든 키가 같은 슬롯이어야 하고, 아니면 `CROSSSLOT`이다. `rate:{1.2.3.4}:min`처럼 `{}` 안으로만 슬롯을 계산하게 묶는다. 모든 키에 `{global}`을 붙이면 한 노드로 쏠린다.
- **키는 반드시 `KEYS`로 넘긴다.** 클라이언트가 `KEYS`를 보고 노드를 고른다. 스크립트 안에서 키 이름을 만들면 엉뚱한 노드에서 실행된다. 스크립트가 도는 동안 그 노드가 멈추니 짧게 쓴다.
- **복제는 비동기다.** 페일오버 순간 최근 쓰기가 사라질 수 있으니 잃으면 안 되는 상태를 Redis에만 두지 않는다.

## 직접 해 본 것

- **상황:** 실무에서 봇이 번호를 바꿔 가며 문자 인증을 반복 호출했다(SMS 펌핑). 서버는 여러 대였다.
- **판단:** 번호 단위 제한에 IP 단위 제한을 더하고, Redis Cluster 카운터의 `INCR`과 `EXPIRE`를 Lua로 묶었다. 따로 보내면 그 사이에 서버가 죽었을 때 만료 없는 키가 남아 그 IP가 영구 차단된다. 키에는 `rate:{IP}` 해시 태그를 붙였다.
- **배운 것:** IP를 기준으로 삼기 전에 [프록시 뒤 실제 IP](/posts/x-forwarded-for-vs-remote-addr/)부터 맞춰야 한다. 실습 코드: [redis-cluster-rate-limit](https://github.com/alswns1201/redis-cluster-rate-limit)

## 요약

- Lua로 묶으면 원자적이지만 롤백은 없다. 검사 먼저, 쓰기 마지막.
- Cluster에선 해시 태그로 같은 슬롯에 묶고, 키는 `KEYS`로.
- 잃으면 안 되는 상태는 Redis에만 두지 않는다.

관련 글: [Redisson으로 분산 락 다루기](/posts/redisson-distributed-lock/) · [Bucket4j 요청 제한](/posts/spring-rate-limiting-bucket4j/)
{% endraw %}
