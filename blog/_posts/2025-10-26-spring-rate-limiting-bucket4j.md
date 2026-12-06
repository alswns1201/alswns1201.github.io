---
title: "Bucket4j로 요청 제한을 걸 때 무엇을 정해야 하나 — 토큰 버킷, 버스트, 버킷의 주인, 분산"
date: 2025-10-26
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 과도한 요청을 토큰 버킷으로 막을 때 용량·리필은 어떻게 정하고, 버킷을 누구 단위로 어디에 둬야 의도대로 동작하나?

## 핵심 개념: 토큰을 꺼내야 통과, 비면 429

버킷에 토큰이 있고 요청마다 하나씩 꺼낸다. 비면 거부(429), 시간에 따라 다시 채워진다.

| 설정 | 뜻 |
|---|---|
| `capacity` | 순간 허용 **버스트** 크기 |
| `refill`(토큰 수 / 주기) | 정상 상태의 **평균 처리율** |
| greedy 리필 | "1초에 10개"를 0.1초마다 1개씩 → 경계 버스트가 줄어든다 |
| intervally 리필 | 1초마다 10개를 한꺼번에 → 고정 창 카운터처럼 경계 버스트 |

단순 카운터("1분에 60개")는 59초에 60개, 다음 창 시작에 60개를 보내면 2초에 120개가 통과한다. greedy 리필 토큰 버킷은 이를 줄인다. `capacity=50`, 초당 10개면 평소엔 초당 10개지만 쉬었다 몰아 보내면 50개까지 받는다. 버스트를 허용하면 안 되면 `capacity`를 리필량과 같게 둔다.

```java
Bandwidth limit = Bandwidth.builder().capacity(10)
        .refillGreedy(10, Duration.ofSeconds(1)).build();          // Bucket4j 8.10+
ConsumptionProbe probe = bucket.tryConsumeAndReturnRemaining(1);
if (!probe.isConsumed()) {
    long wait = TimeUnit.NANOSECONDS.toSeconds(probe.getNanosToWaitForRefill()) + 1;
    return ResponseEntity.status(429).header(HttpHeaders.RETRY_AFTER, String.valueOf(wait)).build();
}
```

429에는 `Retry-After`를 줘서 클라이언트가 바로 다시 두드리지 않게 한다.

## 왜 버킷의 주인과 위치가 중요한가

**싱글턴 빈 버킷은 전역 제한이다.** 모든 클라이언트가 하나를 공유해, 한 클라이언트가 한도를 쓰면 다른 모두가 막힌다. 보통 필요한 건 클라이언트·API 키·IP별 제한이라 식별자별 버킷을 둔다. 이때 `Map<String, Bucket>`에 그냥 담으면 한 번 온 IP마다 영원히 남아 메모리가 계속 는다. Caffeine `expireAfterAccess`처럼 **안 쓰면 지워지는 캐시**에 담는다. IP 기준이면 [ALB 뒤의 실제 IP](/posts/x-forwarded-for-vs-remote-addr/)를 써야 한다.

**로컬 버킷은 인스턴스 수만큼 한도가 늘어난다.** 3대에 각각 초당 10개면 전체로 30개다. 정확한 전역 제한이 필요하면 Bucket4j의 Redis 백엔드처럼 공유 저장소에 상태를 둔다. Redis에 직접 카운터를 두고 Lua로 원자적으로 세는 방법은 [Redis Lua와 Cluster](/posts/redis-lua-cluster/)에 있다.

## 요약

- `capacity`는 버스트, 리필은 평균 처리율이다. greedy 리필이 경계 버스트를 줄인다.
- 싱글턴 버킷은 전역 제한이다. 식별자별 버킷은 만료되는 캐시에 담는다.
- 여러 인스턴스에서 정확한 제한이 필요하면 Redis 같은 공유 저장소를 쓴다.

관련 글: [재시도와 서킷 브레이커](/posts/retry-circuit-breaker/)
{% endraw %}
