---
title: "분산 락은 어떻게 잡고 풀어야 하나 — Redisson tryLock, 워치독, 그리고 Supplier 락 템플릿"
date: 2026-10-02 10:00:00 +0900
categories: [락]
redirect_from:
  - /posts/java-supplier-lock-template/
---
{% raw %}

> 이 글이 답하는 질문: 서버가 여러 대일 때 같은 작업이 동시에 실행되지 않게 Redis로 락을 잡으려면, 대기·유지 시간과 해제를 어떻게 다뤄야 하나?
>
> **한 줄 답:** 락을 JVM 밖 Redis에 두되, **leaseTime은 고정하지 말고 워치독에** 맡기고, 해제는 소유자만 한다. 락은 트랜잭션 커밋까지 감싸야 하고, 최종 정합성은 DB 제약이 맡는다.

## 핵심 개념

```java
if (lock.tryLock(waitTime, leaseTime, TimeUnit.SECONDS)) { ... }
```

| 값 | 뜻 | 고르는 기준 |
|---|---|---|
| waitTime | 못 잡으면 얼마나 기다리나 | 0이면 "처리 중이면 건너뛰기", 길면 "순서대로" |
| leaseTime | 잡은 락을 얼마나 들고 있나 | 지정하면 그 뒤 강제 해제, **생략하면 워치독** |

## 왜 그런가

- **leaseTime을 짧게 고정하면 락이 먼저 풀린다.** 작업이 더 오래 걸리면 다른 서버가 같은 작업을 시작한다. 생략하면 워치독이 30초로 잡고 살아 있는 동안 10초마다 연장하며, 프로세스가 죽으면 최대 30초 뒤 풀린다.
- **해제는 소유자만.** `finally`에서 `isHeldByCurrentThread()`로 확인하고 푼다. 직접 `SET NX`로 만든 락을 `DEL`로 풀면 남이 새로 잡은 락을 지우니, 고유 토큰을 넣고 "내 토큰일 때만 삭제"를 Lua로 한다.
- **락은 커밋까지 감싼다.** `executeWithLock(id, () -> walletService.charge(...))`처럼 락 처리는 `Supplier<T>` 템플릿 한 곳에 두고, 트랜잭션이 끝난 뒤 락을 푼다. 트랜잭션 안에서 풀면 커밋 전에 다른 요청이 옛 값을 읽는다.
- **Redis도 단일 장애점이다.** 복제가 비동기라 마스터가 락을 잡은 직후 죽으면 두 서버가 동시에 잡을 수 있다. 돈이 걸린 정합성은 DB 행 잠금이나 UNIQUE 제약으로 최종 방어한다.

## 요약

- JVM 락은 여러 서버를 못 막는다. Redis 락은 워치독에 맡긴다.
- 해제는 소유자 확인 후, 직접 만든 락은 토큰 비교 삭제.
- 락 처리는 템플릿 한 곳에서 커밋까지 감싸고, 최종 방어는 DB.

관련 글: [비관적 락 vs 낙관적 락](/posts/pessimistic-vs-optimistic-lock/) · [배치 중복 방지](/posts/batch-multi-instance-idempotency/)
{% endraw %}
