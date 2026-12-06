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

## 핵심 개념 1: 따로 보낸 명령 사이에는 끼어들 수 있다

하루 결제 한도 100만 원, 이미 98만 원을 쓴 지갑에 2만 원 결제 두 건이 동시에 온다고 하자.

```
요청 A: GET → 98만, 98+2 ≤ 100 OK            INCRBY → 100만
요청 B:       GET → 98만, 98+2 ≤ 100 OK            INCRBY → 102만 ❌
```

`GET`과 `INCRBY`가 따로 가니 그 사이에 다른 요청이 끼어든다. Redis는 명령을 하나씩 처리하고 **Lua 스크립트 하나도 명령 하나로 취급**하므로, 세 단계를 스크립트로 묶어 보내면 끼어들 틈이 없다.

```lua
-- KEYS[1]=한도 키  ARGV[1]=금액 ARGV[2]=한도 ARGV[3]=TTL
local used = tonumber(redis.call('GET', KEYS[1]) or '0')
if used + tonumber(ARGV[1]) > tonumber(ARGV[2]) then return -1 end
local total = redis.call('INCRBY', KEYS[1], ARGV[1])
redis.call('EXPIRE', KEYS[1], tonumber(ARGV[3]))
return total
```

여기서 원자성은 "끼어들 수 없다"는 뜻이지 **롤백**이 아니다. 스크립트 중간에 에러가 나면 앞에서 쓴 값은 남는다. 그래서 검사를 먼저, 쓰기는 마지막에 둔다. 금액을 먼저 올려 두는 "예약"이라면, 뒤에서 결제가 실패했을 때 `DECRBY`로 되돌리는 보상 처리도 필요하다.

## 핵심 개념 2: Cluster에서는 한 스크립트의 키가 같은 슬롯이어야 한다

Redis Cluster는 키를 `CRC16(key) mod 16384`로 **해시 슬롯**에 나누고, 마스터마다 슬롯 범위를 맡는다. 클라이언트는 슬롯 → 노드 표를 들고 맞는 노드로 바로 보낸다(`MOVED`로 갱신).

명령 하나가 여러 노드에 걸쳐 원자적으로 실행될 수는 없어서, **멀티 키 명령·트랜잭션·Lua는 모든 키가 같은 슬롯**이어야 한다. 아니면 `CROSSSLOT` 에러다.

| 규칙 | 이유 |
|---|---|
| 같이 다룰 키는 해시 태그로 묶는다: `rate:{1.2.3.4}:min`, `rate:{1.2.3.4}:day` | `{}` 안의 문자열로만 슬롯을 계산 |
| 태그는 원자적으로 다뤄야 하는 범위만큼만 | 모든 키에 `{global}`을 붙이면 한 노드로 쏠림 |
| 키는 반드시 `KEYS`로 넘긴다 | 클라이언트가 `KEYS`를 보고 노드를 고른다. 스크립트 안에서 키 이름을 만들면 엉뚱한 노드에서 실행 |
| 스크립트는 짧게 | 도는 동안 그 노드가 맡은 슬롯 전체가 멈춘다 |
| `NOSCRIPT` 재시도 | 스크립트 캐시는 노드별. Spring `RedisScript`는 자동으로 `EVAL`로 다시 보낸다 |

복제는 비동기라 페일오버 순간 최근 쓰기가 사라질 수 있다. 카운터 몇 개는 괜찮지만 절대 잃으면 안 되는 상태를 Redis에만 두지 않는다. `KEYS *`·`SCAN`은 접속한 노드 하나만 훑으니, "이 사용자의 키 전부" 같은 조회는 별도 목록 키로 설계한다.

## 예시: IP별 문자 인증 발송 제한

문자 인증 API를 봇이 번호를 바꿔 가며 반복 호출하는 문제(SMS 펌핑)에 대응하면서, 번호 단위 제한은 두고 **IP 단위 제한**을 추가했다. 서버가 여러 대라 Redis Cluster에 카운터를 두고, `INCR`과 `EXPIRE`를 Lua로 묶었다. 따로 보내면 그 사이에 서버가 죽었을 때 만료 없는 키가 남아 그 IP가 영구 차단되기 때문이다. 키는 `KEYS`로 넘기고 `rate:{IP}`처럼 해시 태그를 붙여, 나중에 분·일 단위 키를 늘려도 한 스크립트에서 처리할 수 있게 했다. IP는 [ALB 뒤에서 바르게 읽는 설정](/posts/x-forwarded-for-vs-remote-addr/)을 먼저 맞췄다.

실습 코드: [redis-cluster-rate-limit](https://github.com/alswns1201/redis-cluster-rate-limit)

## 요약

- 따로 보낸 Redis 명령 사이엔 다른 요청이 끼어든다. Lua로 묶으면 원자적이지만 롤백은 없으니 검사 먼저, 쓰기 마지막.
- Cluster에서 한 스크립트·멀티 키 명령의 키는 같은 슬롯이어야 한다. 해시 태그로 필요한 범위만 묶는다.
- 키는 `KEYS`로 넘기고 스크립트는 짧게. 잃으면 안 되는 상태는 Redis에만 두지 않는다.

관련 글: [Redisson으로 분산 락 다루기](/posts/redisson-distributed-lock/) · [세션과 JWT는 무엇이 다른가](/posts/session-vs-jwt/)
{% endraw %}
