---
title: "외부 API 장애를 로그로 구분하려면 — WebClient ExchangeFilterFunction과 traceId 전파"
date: 2025-12-17
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 우리 API 로그만으로는 왜 외부 API의 지연·실패·재시도를 알 수 없고, WebClient에서는 어디에 무엇을 남겨야 하나?
>
> **한 줄 답:** 외부 호출은 **호출 계층 안에서만** 보인다. `ExchangeFilterFunction` 한 곳에서 경로·상태·시간을 남기고, 재시도는 따로 남기고, 리액티브에서는 traceId 전파를 켠다.

## 핵심 개념

| 상황 | 레벨 | 함께 남길 것 |
|---|---|---|
| 정상 응답 | INFO | 메서드·경로·상태·걸린 시간 |
| 재시도 | WARN | 몇 번째인지, 원인 |
| 타임아웃·실패 | ERROR | 경로·걸린 시간·예외 종류 |

```java
(request, next) -> { long start = System.nanoTime();
    return next.exchange(request)
        .doOnNext(res -> log.info("[External] {} {} status={} elapsedMs={}", request.method(), request.url().getPath(), res.statusCode().value(), ms(start)))
        .doOnError(e -> log.error("[External-Error] {} {} elapsedMs={} error={}", request.method(), request.url().getPath(), ms(start), e.getClass().getSimpleName())); }
```

## 왜 그런가

- **컨트롤러 로그는 "우리 API가 몇 ms"만 안다.** 외부를 불렀는지, 응답 코드, 타임아웃은 WebClient 안에서만 관측된다.
- **응답 로그엔 어느 요청인지와 시간이 같이 있어야 한다.** 경로는 `getPath()`만 남겨 쿼리 스트링의 토큰이 로그에 안 남게 하고, 바디·`Authorization`·카드번호는 찍지 않는다. 외부 API 로그는 상태 확인용이다.
- **재시도를 따로 남겨야 외부 지연과 우리 재시도 반복을 구분한다.** `Retry.fixedDelay(...).doBeforeRetry(s -> log.warn(...))`.
- **리액티브에서는 MDC가 간헐적으로 빠진다.** MDC는 `ThreadLocal`인데 파이프라인 중에 스레드가 바뀐다. Boot 3.2+는 `spring.reactor.context-propagation: auto`로 Reactor Context와 MDC를 동기화한다.

## 직접 해 본 것

- **상황:** 실무에서 외부 연동이 늘면서 컨트롤러 로그만으로는 장애 원인을 감으로 찾아야 했다.
- **판단:** 외부 호출 전용 WebClient에 필터를 두고 메서드·경로·상태·시간 로그와 재시도 로그를 분리했다.
- **배운 것:** 이후 외부 API가 느려졌을 때 "외부가 느린가, 우리가 재시도를 반복하는가"를 로그만으로 구분할 수 있었다.

## 요약

- 외부 호출은 WebClient 필터 한 곳에서 남긴다.
- 경로·시간을 함께, 재시도는 WARN으로, 바디·토큰은 남기지 않는다.
- 리액티브에서는 Context 전파를 켠다.

관련 글: [Spring HTTP 클라이언트는 무엇을 골라야 하나](/posts/spring-http-clients/) · [재시도와 서킷 브레이커](/posts/retry-circuit-breaker/)
{% endraw %}
