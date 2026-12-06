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

## 핵심 개념: 필터 하나 안에 체인 여러 개

```
[톰캣 필터들] → DelegatingFilterProxy → FilterChainProxy(스프링 빈)
                                          ├ publicChain  (/public/**)
                                          ├ apiChain     (/api/**)
                                          └ fallbackChain(나머지) ← 위에서부터 비교, 처음 맞는 하나만 실행
   선택된 체인: … → JwtAuthenticationFilter → … → ExceptionTranslationFilter → AuthorizationFilter
```

- 톰캣에는 `DelegatingFilterProxy` 하나만 등록되고, 실제 일은 스프링 빈 `FilterChainProxy`가 한다.
- `FilterChainProxy`는 `@Order` 순서로 체인의 `securityMatcher`를 비교해 **처음 맞는 체인 하나만** 실행한다. 맞는 체인이 없으면 **보안 필터 없이 통과**한다. 그래서 마지막에 나머지를 받아 막는 체인(`denyAll()`)을 둔다.
- `securityMatcher`는 "이 체인이 맡을 요청", `authorizeHttpRequests`의 `requestMatchers`는 "맡은 뒤 필요한 권한"이다. `securityMatcher` 없는 체인은 모든 요청을 맡으므로 반드시 맨 뒤에 둔다.

## 401과 403은 누가 만드나

| | 401 Unauthorized | 403 Forbidden |
|---|---|---|
| 뜻 | 누군지 모름(토큰 없음·만료·위조) | 누군지는 알지만 권한 없음 |
| 예외 | `AuthenticationException` | `AccessDeniedException` |
| 처리기 | `AuthenticationEntryPoint` | `AccessDeniedHandler` |

두 처리기를 부르는 건 **`ExceptionTranslationFilter`** 다. 이 필터는 자기보다 **뒤의 필터**에서 올라온 예외만 잡는다. 그런데 JWT 필터는 보통 그보다 **앞**에 넣는다(`addFilterBefore(…, UsernamePasswordAuthenticationFilter.class)`). 그래서 JWT 필터에서 예외를 던지면 EntryPoint가 아니라 서블릿 컨테이너까지 올라가 **500**이 된다.

올바른 방식은 **던지지 않고 인증을 비워 둔 채 진행**하는 것이다.

```java
try {
    SecurityContextHolder.getContext().setAuthentication(jwtProvider.authenticate(token));
} catch (JwtException e) {
    SecurityContextHolder.clearContext();
    request.setAttribute("authError", e instanceof ExpiredJwtException ? "TOKEN_EXPIRED" : "INVALID_TOKEN");
}
chain.doFilter(request, response);
```

뒤의 `AuthorizationFilter`가 인증 없는 요청을 거부하면 `ExceptionTranslationFilter`가 EntryPoint를 불러 401을 만들고, EntryPoint는 `authError` 속성으로 "만료/잘못된 토큰" 메시지만 구분한다. 응답 형식이 EntryPoint 한 곳에 모이고, `permitAll()` 경로는 깨진 토큰이 와도 그냥 통과한다.

### 같이 챙길 것

- 로그인 실패 응답에서 "아이디 없음"과 "비밀번호 틀림"을 구분하지 않는다. 응답 차이로 가입된 계정을 알아낼 수 있다.
- `@Component`로 만든 커스텀 필터를 체인에도 넣으면 서블릿 필터로도 자동 등록된다. 체인 전용이면 `FilterRegistrationBean.setEnabled(false)`로 끈다.
- 어떤 체인을 탔는지는 `logging.level.org.springframework.security=TRACE`로 확인한다.

## 요약

- Security는 여러 체인을 `FilterChainProxy` 하나에 담고, 요청마다 처음 맞는 체인 하나만 실행한다. 마지막에 막는 체인을 둔다.
- 401은 EntryPoint, 403은 AccessDeniedHandler가 만들고, 둘을 부르는 건 `ExceptionTranslationFilter`다.
- JWT 필터는 그보다 앞이라 예외를 던지면 500이 된다. 인증을 비워 두고 진행해 EntryPoint가 401을 만들게 한다.

관련 글: [요청은 어떤 순서로 처리되나 — Filter, DispatcherServlet, AOP](/posts/spring-request-flow/) · [세션과 JWT는 무엇이 다른가](/posts/session-vs-jwt/)
{% endraw %}
