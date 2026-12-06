---
title: "Spring에서 오래 걸리는 작업을 별도 스레드로 넘길 때 — 스레드 풀 설정, CompletableFuture, @Async 예외"
date: 2025-12-09
categories: [Java/Spring]
redirect_from:
  - /posts/thread-pool-sync-async/
  - /posts/async-exception-handling-spring/
---
{% raw %}

> 이 글이 답하는 질문: 이메일 발송처럼 오래 걸리는 작업을 `@Async`로 넘길 때 스레드 풀은 어떻게 설정하고, 결과와 예외는 어디서 받아야 하나?

## 핵심 개념: 두 개의 축

"동기/비동기"는 **결과를 언제 아는가**(즉시 vs 나중에 콜백·Future로), "블로킹/논블로킹"은 **기다리는 동안 스레드가 멈추는가**다. 둘을 구분해야 "`@Async`를 썼는데 왜 요청 스레드가 묶이지?"가 풀린다.

톰캣 요청 스레드의 목표는 빨리 응답하고 풀로 돌아가는 것이다. 이메일 발송을 요청 스레드에서 하면 그동안 다른 요청을 못 받고, 몰리면 톰캣 풀이 고갈돼 무관한 API까지 느려진다. 그래서 오래 걸리는 작업은 **전용 스레드 풀**로 넘긴다.

## 왜 이렇게 설정하나

**큐가 차야 max까지 늘어난다.** `ThreadPoolTaskExecutor`는 ① core 스레드가 비면 바로 실행 ② core가 다 차면 **큐에 대기** ③ 큐까지 차야 max까지 스레드를 늘린다. 큐가 크면 스레드는 core 이상으로 거의 안 는다.

**큐도 max도 차면 기본은 거절이다.** 기본 정책 `AbortPolicy`는 `TaskRejectedException`을 던지고 작업을 받지 않는다. 유실되면 안 되는 작업이면 `CallerRunsPolicy`(호출 스레드가 직접 실행해 자연스럽게 속도를 늦춤)를 쓰거나, 애초에 메시지 큐로 보낸다.

```java
@Bean("mailExecutor")
Executor mailExecutor() {
    ThreadPoolTaskExecutor e = new ThreadPoolTaskExecutor();
    e.setCorePoolSize(5); e.setMaxPoolSize(10); e.setQueueCapacity(25);
    e.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
    e.setThreadNamePrefix("mail-");
    e.initialize();
    return e;
}
```

**`join()`하는 순간 다시 블로킹이다.** `@Async` 메서드 여러 개를 호출하고 컨트롤러에서 `future.join()`으로 모으면, 발송은 비동기여도 **요청 스레드가 결과를 기다리며 멈춘다.** 컨트롤러가 `CompletableFuture`를 그대로 반환하면 Spring MVC가 서블릿 비동기 처리로 전환해 요청 스레드를 풀어 준다.

```java
@GetMapping("/send")
CompletableFuture<List<String>> send(@RequestParam List<String> emails) {
    List<CompletableFuture<String>> fs = emails.stream().map(mailService::send).toList();
    return CompletableFuture.allOf(fs.toArray(CompletableFuture[]::new))
            .thenApply(v -> fs.stream().map(CompletableFuture::join).toList());   // allOf 뒤라 즉시 반환
}
```

## 예외는 어디로 가나

`@Async` 메서드는 다른 스레드에서 돌아서 호출부의 try-catch도, `@RestControllerAdvice`도 예외를 못 받는다.

| 반환 타입 | 예외가 가는 곳 |
|---|---|
| `void` | `AsyncUncaughtExceptionHandler`. 등록 안 하면 기본 핸들러가 ERROR 로그 한 줄만 남긴다 |
| `CompletableFuture` | Future 안에 담긴다. `exceptionally`·`handle`을 걸거나 결과를 꺼내야 보인다. 안 걸면 **아무도 모르게 사라진다** |

- `AsyncConfigurer`로 핸들러를 등록해 로그·알림을 한 곳에 모은다. 핸들러 안에서는 업무 로직을 하지 않는다.
- `getAsyncExecutor()`를 직접 구현하면 Boot가 만드는 실행기(`spring.task.execution.*`) 대신 그게 쓰인다. 설정 파일 값이 반영 안 되면 이걸 확인한다.
- 복구 가능한 예외는 메서드 안에서 잡아 처리하고, 예상 못 한 예외는 던져서 핸들러로 모은다.
- `@Async`도 프록시라 같은 클래스 안에서 부르면 비동기가 아니다([Spring 프록시와 AOP](/posts/spring-proxy-aop/)).

## 요약

- 오래 걸리는 작업은 전용 풀로 넘기되, 큐가 차야 max가 늘고 넘치면 기본으로 거절된다는 걸 알고 거부 정책을 정한다.
- 결과를 `join()`으로 기다리면 다시 블로킹이다. 컨트롤러가 `CompletableFuture`를 반환한다.
- `void`는 `AsyncUncaughtExceptionHandler`, `CompletableFuture`는 체인에서 예외를 받는다.

관련 글: [Spring 프록시와 AOP가 동작하지 않는 경우](/posts/spring-proxy-aop/) · [Redisson으로 분산 락 다루기](/posts/redisson-distributed-lock/)
{% endraw %}
