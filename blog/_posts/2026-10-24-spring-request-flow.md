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

## 핵심 개념: 바깥에서 안으로

```
요청 → [서블릿 필터들 (Security 포함)] → DispatcherServlet
                                          → HandlerMapping으로 핸들러 결정
                                          → Interceptor.preHandle
                                          → Controller (→ Service: AOP 프록시)
                                          → Interceptor.postHandle / afterCompletion
응답 ← 필터들의 후처리(역순)
```

| 위치 | 아는 것 | 모르는 것 | 어울리는 일 |
|---|---|---|---|
| Filter | 모든 요청(404·정적 자원 포함), 원본 요청/응답 | 어떤 컨트롤러가 호출될지 | 인증, 인코딩, CORS, 요청 단위 로그·추적 ID |
| Interceptor | 호출될 `HandlerMethod`(어노테이션 등) | 매핑 안 된 요청 | 특정 어노테이션 붙은 API만 검사 |
| AOP | 메서드 인자·반환값·예외 | HTTP 전체 맥락 | 서비스 메서드 단위 로그, 성능 측정 |

선택 기준은 하나다. **"컨트롤러에 도달하지 못한 요청도 처리해야 하는가."** 404, 인증 실패, 형식 오류 요청은 컨트롤러까지 오지 않으므로 AOP로는 로그조차 안 남는다. 요청 단위 로그와 인증이 필터에 있는 이유다.

## 왜 OncePerRequestFilter를 쓰나

서블릿 필터는 **디스패치 단위**로 돈다. 예외가 나면 같은 요청이 `/error`로 다시 디스패치(ERROR)되고, 비동기 응답은 ASYNC로 다시 들어온다. 그때마다 필터가 또 실행되면 로그가 두 번 찍히고 요청 수 카운터는 두 번 센다.

`OncePerRequestFilter`는 요청 속성에 "이미 실행함"을 표시해 **요청당 한 번만** 돌고, ERROR·ASYNC 디스패치에서는 기본으로 건너뛴다(`shouldNotFilterErrorDispatch()` 등으로 조정). 로직은 `doFilterInternal()`에, 제외 경로는 `shouldNotFilter()`에 둔다.

### 순서와 등록에서 막히는 곳

- `@Component` 필터는 순서를 안 주면 **Spring Security 필터(-100)보다 뒤**다. 보안 필터가 401로 끊은 요청은 로깅 필터까지 오지 않는다. 인증 실패까지 남기려면 `@Order(Ordered.HIGHEST_PRECEDENCE)`로 앞에 둔다.
- 필터에서 MDC에 값을 넣었다면 `finally`에서 반드시 지운다. 스레드 풀이 스레드를 재사용해 다음 요청 로그에 섞인다.
- 클라이언트 IP는 프록시 뒤라면 `getRemoteAddr()`가 프록시 IP다. [X-Forwarded-For 설정](/posts/x-forwarded-for-vs-remote-addr/)을 먼저 맞춘다.

## 예시: 추적 ID와 클라이언트 IP를 로그에 남기는 필터

IP별 요청 제한을 만들면서 모든 로그에 클라이언트 IP와 추적 ID가 찍히게 했다.

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class RequestLoggingFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        MDC.put("traceId", UUID.randomUUID().toString().substring(0, 8));
        MDC.put("clientIp", req.getRemoteAddr());   // native 설정으로 이미 실제 IP
        try { chain.doFilter(req, res); } finally { MDC.clear(); }
    }
    @Override
    protected boolean shouldNotFilter(HttpServletRequest req) {
        return req.getRequestURI().startsWith("/actuator");   // 헬스체크 제외
    }
}
```

## 요약

- 요청은 필터 → DispatcherServlet → Interceptor → 컨트롤러(→ AOP 프록시) 순서로 흐른다.
- 컨트롤러에 못 닿은 요청까지 다뤄야 하면 필터, 핸들러 정보가 필요하면 Interceptor, 메서드 단위면 AOP.
- 필터는 OncePerRequestFilter로 만들고, 보안 필터와의 순서·MDC 정리를 챙긴다.

관련 글: [Spring Security 필터 체인과 401/403](/posts/spring-security-filter-chain/) · [Spring 프록시와 AOP가 동작하지 않는 경우](/posts/spring-proxy-aop/)
{% endraw %}
