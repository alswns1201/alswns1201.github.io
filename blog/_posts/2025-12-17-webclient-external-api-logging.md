---
title: "외부 API 장애를 로그로 구분하려면 — WebClient ExchangeFilterFunction과 traceId 전파"
date: 2025-12-17
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 우리 API 로그만으로는 왜 외부 API의 지연·실패·재시도를 알 수 없고, WebClient에서는 어디에 무엇을 남겨야 하나?

## 핵심 개념: 외부 호출은 호출 계층 안에서만 보인다

컨트롤러 필터 로그는 "우리 API가 호출됐고 몇 ms 걸렸다"만 안다. 외부 API를 불렀는지, 실제 URL, 응답 코드, 타임아웃, 재시도 횟수는 **WebClient 안에서만** 관측된다. `ExchangeFilterFunction`은 WebClient의 요청·응답·에러에 끼어드는 인터셉터로, RestTemplate의 `ClientHttpRequestInterceptor`와 같은 역할이다.

```java
private ExchangeFilterFunction logExchange() {
    return (request, next) -> {
        long start = System.nanoTime();
        return next.exchange(request)
                .doOnNext(res -> log.info("[External] {} {} status={} elapsedMs={}",
                        request.method(), request.url().getPath(), res.statusCode().value(), ms(start)))
                .doOnError(e -> log.error("[External-Error] {} {} elapsedMs={} error={}",
                        request.method(), request.url().getPath(), ms(start), e.getClass().getSimpleName()));
    };
}
// WebClient.builder().filter(logExchange()).build() — 이 클라이언트의 모든 호출에 적용
```

| 상황 | 레벨 | 함께 남길 것 |
|---|---|---|
| 정상 응답 | INFO | 메서드·경로·상태·걸린 시간 |
| 재시도 | WARN | 몇 번째인지, 원인 |
| 타임아웃·실패 | ERROR | 경로·걸린 시간·예외 종류 |

## 왜 이렇게 남기나

**응답 로그엔 어느 요청인지와 시간이 같이 있어야 한다.** 상태 코드만 찍으면 동시에 여러 호출이 나갈 때 무엇이 느렸는지 모른다. 경로는 `getPath()`만 남겨 쿼리 스트링의 토큰·개인정보가 로그에 남지 않게 한다. 요청·응답 바디, `Authorization` 헤더, 카드번호·토큰은 찍지 않는다. 외부 API 로그는 **상태 확인용**이지 데이터 확인용이 아니다.

**재시도는 따로 남긴다.** 없으면 외부가 느린 건지 우리가 재시도를 반복하는 건지 구분할 수 없다.

```java
.retryWhen(Retry.fixedDelay(3, Duration.ofSeconds(1))
        .doBeforeRetry(s -> log.warn("[External-Retry] count={} reason={}",
                s.totalRetries() + 1, s.failure().getClass().getSimpleName())))
```

**traceId는 MDC만으로는 빠진다.** MDC는 `ThreadLocal`인데, 리액티브 파이프라인은 한 요청 처리 중에도 스레드가 바뀐다. 요청을 받은 스레드와 필터가 도는 스레드가 달라지면 `MDC.get("traceId")`가 `null`이 되고, 로그에서 traceId가 **간헐적으로** 빠지는 버그로 나타난다. 서블릿 스택에서는 요청이 스레드 하나에 고정돼 안 보이던 문제다. traceId를 Reactor `Context`에 담고 Micrometer Context Propagation으로 MDC와 동기화한다. Spring Boot 3.2+면 설정으로 켠다.

```yaml
spring.reactor.context-propagation: auto   # micrometer-tracing이 있으면 traceId가 MDC로 전파
```

## 예시

실무에서 외부 연동이 늘면서 컨트롤러 로그만으로는 장애 원인을 "감"으로 찾아야 해서, 외부 호출 전용 WebClient에 필터를 두고 메서드·경로·상태·시간과 재시도 로그를 분리했다. 이후 외부 API가 느려졌을 때 우리 쪽 재시도 반복과 외부 지연을 로그만으로 구분할 수 있었다.

## 요약

- 외부 API의 지연·실패·재시도는 WebClient 안에서만 보인다. `ExchangeFilterFunction`으로 한 곳에서 남긴다.
- 응답 로그엔 경로·시간을 함께, 재시도는 별도 WARN으로, 바디·토큰은 남기지 않는다.
- 리액티브 스택에서 MDC는 스레드가 바뀌면 빠진다. Reactor Context 전파를 켠다.

관련 글: [Spring HTTP 클라이언트는 무엇을 골라야 하나](/posts/spring-http-clients/) · [재시도와 서킷 브레이커](/posts/retry-circuit-breaker/)
{% endraw %}
