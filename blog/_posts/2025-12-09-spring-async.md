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
>
> **한 줄 답:** 전용 풀로 넘기되 **큐가 차야 max가 늘고, 넘치면 기본은 거절**이라는 걸 알고 거부 정책을 정한다. 결과를 `join()`으로 기다리면 다시 블로킹이고, 예외는 호출부가 아니라 핸들러나 Future 체인에서 받는다.

## 핵심 개념

| `ThreadPoolTaskExecutor` 단계 | 동작 |
|---|---|
| ① core 스레드가 비어 있음 | 바로 실행 |
| ② core가 다 참 | **큐에 대기** |
| ③ 큐까지 참 | max까지 스레드를 늘림 |
| ④ max도 참 | 기본 `AbortPolicy`로 **거절**(`TaskRejectedException`) |

큐가 크면 스레드는 core 이상으로 거의 안 는다.

## 왜 그런가

- **요청 스레드에서 오래 걸리는 일을 하면 톰캣 풀이 고갈된다.** 무관한 API까지 느려진다. 그래서 전용 풀(`mail-` 접두사)로 넘긴다.
- **유실되면 안 되면 `CallerRunsPolicy`나 메시지 큐.** 호출 스레드가 직접 실행해 자연스럽게 속도를 늦추거나, 애초에 큐로 보낸다.
- **`join()`하는 순간 요청 스레드가 멈춘다.** 컨트롤러가 `CompletableFuture`를 그대로 반환하면 Spring MVC가 서블릿 비동기로 전환해 요청 스레드를 풀어 준다.
- **예외는 다른 스레드에서 난다.** `void`면 `AsyncUncaughtExceptionHandler`(등록 안 하면 로그 한 줄), `CompletableFuture`면 `exceptionally`를 안 걸면 아무도 모르게 사라진다. `@Async`도 프록시라 같은 클래스 안에서 부르면 비동기가 아니다([Spring 프록시와 AOP](/posts/spring-proxy-aop/)).

## 요약

- 큐가 차야 max가 늘고, 넘치면 기본으로 거절된다. 거부 정책을 정한다.
- `join()`은 다시 블로킹이다. 컨트롤러가 `CompletableFuture`를 반환한다.
- `void`는 `AsyncUncaughtExceptionHandler`, Future는 체인에서 예외를 받는다.

관련 글: [Spring 프록시와 AOP가 동작하지 않는 경우](/posts/spring-proxy-aop/) · [재시도와 서킷 브레이커](/posts/retry-circuit-breaker/)
{% endraw %}
