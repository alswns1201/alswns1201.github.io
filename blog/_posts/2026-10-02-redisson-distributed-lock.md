---
title: "분산 락은 어떻게 잡고 풀어야 하나 — Redisson tryLock, 워치독, 그리고 Supplier 락 템플릿"
date: 2026-10-02 10:00:00 +0900
categories: [락]
redirect_from:
  - /posts/java-supplier-lock-template/
---
{% raw %}

> 이 글이 답하는 질문: 서버가 여러 대일 때 같은 작업이 동시에 실행되지 않게 Redis로 락을 잡으려면, 대기·유지 시간과 해제를 어떻게 다뤄야 하나?

## 핵심 개념: 락을 JVM 밖에 둔다

`synchronized`나 `ReentrantLock`은 한 JVM 안에서만 유효하다. 서버가 두 대면 각자 자기 락만 보니 같은 지갑 충전이 두 서버에서 동시에 돈다. 그래서 모든 서버가 보는 Redis에 락 키를 둔다.

```java
if (lock.tryLock(waitTime, leaseTime, TimeUnit.SECONDS)) { ... }
```

| 값 | 뜻 | 고르는 기준 |
|---|---|---|
| waitTime | 락을 못 잡으면 얼마나 기다리나 | 0이면 "이미 처리 중이면 건너뛰기", 길면 "순서대로 처리" |
| leaseTime | 잡은 락을 얼마나 들고 있나 | 지정하면 그 시간 뒤 강제 해제. **생략하면 워치독**이 관리 |

## 왜 leaseTime과 해제를 조심하나

- **leaseTime을 짧게 고정하면** 작업이 그보다 오래 걸릴 때 락이 먼저 풀리고, 다른 서버가 같은 작업을 시작한다. 분산 락을 걸었는데도 중복 실행이다.
- **leaseTime을 생략하면** Redisson 워치독이 락을 30초로 잡고, 락을 가진 프로세스가 살아 있는 동안 10초마다 다시 30초로 연장한다. 작업 시간이 불확실하면 이쪽이 안전하다. 프로세스가 죽으면 연장이 멈추고 최대 30초 뒤 풀린다.
- **해제는 소유자만.** Redisson은 "어느 프로세스의 어느 스레드가 잡았는지"를 기록하고, 소유자가 아닌 `unlock()`은 `IllegalMonitorStateException`을 던진다. `finally`에서 `isHeldByCurrentThread()`로 확인하고 푼다. 직접 `SET NX`로 락을 만든다면 해제를 `DEL`로 하면 남이 새로 잡은 락을 지운다. 고유 토큰을 값으로 넣고 "내 토큰일 때만 삭제"를 Lua로 해야 한다.
- **Redis 자체가 단일 장애점**이다. 복제가 비동기라 마스터가 락을 잡은 직후 죽으면 승격된 복제본엔 락이 없어 두 서버가 동시에 잡을 수 있다. 돈이 걸린 정합성은 DB 행 잠금이나 UNIQUE 제약으로 최종 방어한다.

## 락 코드를 한 곳에: Supplier 템플릿

충전·결제·취소마다 `tryLock → try → finally unlock`을 복붙하면 하나만 실수해도 락이 안 풀린다. 앞뒤 락 처리는 템플릿에, 가운데 할 일은 람다로 넘긴다.

```java
public <T> T executeWithLock(Long walletId, Supplier<T> task) {
    RLock lock = redissonClient.getLock("wallet:lock:" + walletId);
    boolean acquired = false;
    try {
        acquired = lock.tryLock(waitMillis, TimeUnit.MILLISECONDS);   // leaseTime 생략 → 워치독
        if (!acquired) throw new WalletException(ErrorCode.LOCK_TIMEOUT);
        return task.get();                                            // 여기서 비로소 실행
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new WalletException(ErrorCode.LOCK_TIMEOUT);
    } finally {
        if (acquired && lock.isHeldByCurrentThread()) lock.unlock();
    }
}

// 호출: 람다를 넘기면 "호출하는 방법"만 전달되고, 락 안에서 실행된다
lockManager.executeWithLock(walletId, () -> walletService.charge(walletId, amount));
```

- `walletService.charge()`가 `@Transactional`이면 커밋까지 끝낸 뒤 리턴하므로, 락이 **트랜잭션 전체를 감싼다.** 반대로 락을 트랜잭션 안에서 풀면 커밋 전에 다른 요청이 옛 값을 읽는다.
- `Runnable`은 결과를 못 돌려주고, `Callable`은 체크 예외 처리가 강제된다. 런타임 예외만 던지는 서비스에는 `Supplier<T>`가 맞는다. Spring `TransactionTemplate.execute()`도 같은 템플릿 + 콜백 구조다.

## 요약

- 여러 서버의 동시 실행은 JVM 락으로 못 막는다. Redis에 락을 두되, leaseTime을 짧게 고정하기보다 워치독에 맡긴다.
- 해제는 소유자 확인 후. 직접 만든 락은 토큰 비교 삭제를 Lua로 한다. 최종 정합성은 DB 제약이 맡는다.
- 락 처리는 Supplier 템플릿 한 곳에 두고, 락이 트랜잭션 커밋까지 감싸게 한다.

관련 글: [비관적 락 vs 낙관적 락](/posts/pessimistic-vs-optimistic-lock/) · [배치 서버가 여러 대일 때 같은 알림을 두 번 보내지 않기](/posts/batch-multi-instance-idempotency/)
{% endraw %}
