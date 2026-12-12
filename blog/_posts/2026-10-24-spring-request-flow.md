---
title: "Spring 요청은 어떤 순서로 처리되나 — Filter, DispatcherServlet, Interceptor, AOP와 공통 로직의 위치"
date: 2026-10-24 12:00:00 +0900
categories: [Java/Spring]
redirect_from:
  - /posts/spring-servlet-architecture/
  - /posts/once-per-request-filter/
  - /posts/spring-logging-filter-vs-aop/
---
{% raw %}

> 이 글이 답하는 질문: 요청 하나가 컨트롤러까지 어떤 계층을 지나고, 로그·인증 같은 공통 로직은 그중 어디에 둬야 하나?
>
> **한 줄 답:** 필터 → DispatcherServlet → Interceptor → 컨트롤러(→ AOP) 순서다. **컨트롤러에 못 닿은 요청까지** 다뤄야 하면 필터, 핸들러 정보가 필요하면 Interceptor, 메서드 단위면 AOP.

## 핵심 개념

```
요청 → [서블릿 필터들 (Security 포함)] → DispatcherServlet
        → HandlerMapping → Interceptor.preHandle → Controller (→ Service: AOP 프록시)
        → Interceptor.postHandle / afterCompletion
응답 ← 필터들의 후처리(역순)
```

| 위치 | 아는 것 | 모르는 것 | 어울리는 일 |
|---|---|---|---|
| Filter | 모든 요청(404 포함) | 어떤 컨트롤러가 불릴지 | 인증, CORS, 요청 로그·추적 ID |
| Interceptor | 호출될 `HandlerMethod` | 매핑 안 된 요청 | 특정 어노테이션 API만 검사 |
| AOP | 메서드 인자·반환·예외 | HTTP 맥락 | 서비스 메서드 로그, 성능 측정 |

## 왜 그런가

- **404·인증 실패는 컨트롤러까지 안 온다.** AOP로는 로그조차 안 남는다. 요청 로그와 인증이 필터에 있는 이유다.
- **필터는 디스패치마다 돈다.** 예외가 나면 같은 요청이 `/error`로 다시 디스패치되고 비동기는 ASYNC로 다시 들어온다. `OncePerRequestFilter`가 요청당 한 번만 돌게 해 로그·카운터가 두 번 찍히지 않는다.
- **`@Component` 필터는 순서를 안 주면 Security 필터(-100)보다 뒤다.** 보안 필터가 401로 끊으면 로깅 필터까지 안 온다. 인증 실패까지 남기려면 `@Order(HIGHEST_PRECEDENCE)`.
- **MDC는 `finally`에서 지운다.** 스레드를 재사용해 다음 요청 로그에 섞인다. IP는 프록시 뒤라면 [X-Forwarded-For 설정](/posts/x-forwarded-for-vs-remote-addr/)부터 맞춘다.

## 직접 해 본 것

- **상황:** 실무에서 IP별 요청 제한을 만들며 모든 로그에 클라이언트 IP와 추적 ID를 남기고 싶었다.
- **판단:** `OncePerRequestFilter`를 가장 앞 순서로 두고 MDC에 `traceId`·`clientIp`를 넣은 뒤 `finally`에서 지웠다. 헬스체크 경로는 `shouldNotFilter()`로 뺐다.
- **배운 것:** 인증 실패 요청이 로그에 안 남는 걸 보고 필터 순서가 곧 관측 범위라는 걸 알았다.

## 요약

- 필터 → DispatcherServlet → Interceptor → 컨트롤러 → AOP.
- 못 닿은 요청까지면 필터, 핸들러 정보면 Interceptor, 메서드면 AOP.
- 필터는 OncePerRequestFilter로, 보안 필터 순서와 MDC 정리를 챙긴다.

관련 글: [Spring Security 필터 체인과 401/403](/posts/spring-security-filter-chain/) · [Spring 프록시와 AOP](/posts/spring-proxy-aop/)
{% endraw %}
