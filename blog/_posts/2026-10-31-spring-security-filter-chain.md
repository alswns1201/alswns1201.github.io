---
title: "Spring Security 필터 체인은 요청을 어떻게 처리하나 — FilterChainProxy, JWT 필터, 401과 403"
date: 2026-10-31 11:00:00 +0900
categories: [Java/Spring]
redirect_from:
  - /posts/spring-security-filterchainproxy/
  - /posts/spring-security-filter-auth/
  - /posts/jwt-401-vs-403-entrypoint-accessdenied/
---
{% raw %}

> 이 글이 답하는 질문: SecurityFilterChain을 여러 개 만들면 어떻게 하나로 동작하고, JWT 필터의 인증 실패는 어디서 401·403으로 바뀌나?
>
> **한 줄 답:** 여러 체인은 `FilterChainProxy` 하나에 담겨 **처음 맞는 체인 하나만** 실행된다. 401·403은 `ExceptionTranslationFilter`가 만들고, 그보다 앞에 있는 JWT 필터는 **예외를 던지지 말고 인증을 비워 둔 채** 넘겨야 한다.

## 핵심 개념

```
[톰캣 필터들] → DelegatingFilterProxy → FilterChainProxy(스프링 빈)
                                          ├ publicChain  (/public/**)
                                          ├ apiChain     (/api/**)
                                          └ fallbackChain(나머지)  ← 위에서부터 비교, 처음 맞는 하나만
   선택된 체인: … → JwtAuthenticationFilter → … → ExceptionTranslationFilter → AuthorizationFilter
```

| | 401 Unauthorized | 403 Forbidden |
|---|---|---|
| 뜻 | 누군지 모름(토큰 없음·만료·위조) | 누군지 알지만 권한 없음 |
| 예외 → 처리기 | `AuthenticationException` → `AuthenticationEntryPoint` | `AccessDeniedException` → `AccessDeniedHandler` |

## 왜 그런가

- **맞는 체인이 없으면 보안 필터 없이 통과한다.** 그래서 마지막에 나머지를 받아 막는 체인(`denyAll()`)을 둔다. `securityMatcher`는 "이 체인이 맡을 요청", `requestMatchers`는 "맡은 뒤 필요한 권한"이다.
- **`ExceptionTranslationFilter`는 자기보다 뒤에서 올라온 예외만 잡는다.** JWT 필터는 보통 그보다 앞이라, 거기서 던지면 EntryPoint를 거치지 않고 컨테이너까지 올라가 500 같은 엉뚱한 응답이 된다.
- **던지지 말고 비워 두고 진행한다.** 검증 실패 시 `SecurityContextHolder.clearContext()`하고 사유만 요청 속성에 남긴 채 `chain.doFilter()`. 뒤의 `AuthorizationFilter`가 거부하면 EntryPoint가 401을 만들고 사유로 메시지만 구분한다. `permitAll()` 경로는 깨진 토큰이 와도 통과한다.
- **로그인 실패 응답은 구분하지 않는다.** "아이디 없음"과 "비밀번호 틀림"이 다르면 가입된 계정을 알아낼 수 있다. 어떤 체인을 탔는지는 `org.springframework.security=TRACE`로 본다.

## 요약

- 여러 체인 중 처음 맞는 하나만 실행된다. 마지막에 막는 체인을 둔다.
- 401은 EntryPoint, 403은 AccessDeniedHandler, 부르는 건 `ExceptionTranslationFilter`.
- JWT 필터는 예외를 던지지 말고 인증을 비워 두고 진행한다.

관련 글: [Spring 요청은 어떤 순서로 처리되나](/posts/spring-request-flow/) · [세션과 JWT는 무엇이 다른가](/posts/session-vs-jwt/)
{% endraw %}
