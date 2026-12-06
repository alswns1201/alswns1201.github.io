---
title: "Spring에서 외부 API를 부를 때 무엇을 고르나 — RestTemplate, RestClient, WebClient, HTTP Interface, OpenFeign"
date: 2026-01-11 10:00:00 +0900
categories: [Java/Spring]
redirect_from:
  - /posts/http-client-evolution-spring/
  - /posts/spring-http-interface/
  - /posts/spring-cloud-openfeign/
---
{% raw %}

> 이 글이 답하는 질문: Spring에서 외부 API를 호출하는 도구가 여러 개인데, 각각 어떤 문제를 풀려고 나왔고 지금은 무엇을 골라야 하나?

## 핵심 개념: "어떻게 보내나"와 "어떻게 선언하나"는 다른 층이다

```
선언 층   : HTTP Interface(@HttpExchange) · OpenFeign(@FeignClient)   ← 인터페이스만 적으면 구현을 만들어 줌
실행 층   : RestClient(동기) · WebClient(리액티브) · RestTemplate(동기, 유지보수 모드)
전송 층   : JDK HttpClient · Apache HttpClient · Reactor Netty                 ← 커넥션 풀·타임아웃
```

| 도구 | 방식 | 지금 위치 |
|---|---|---|
| RestTemplate | 동기, 템플릿 메서드 | 기능 추가 없는 유지보수 상태. 기존 코드는 두되 새 코드엔 안 씀 |
| **RestClient** (Spring 6.1+) | 동기, 체이닝 API | **MVC 프로젝트의 기본** |
| WebClient | 논블로킹(Reactor) | 리액티브 스택, 여러 호출을 논블로킹으로 조합할 때 |
| HTTP Interface | 선언형, RestClient/WebClient 위에서 동작 | Spring 기본 제공. 새 프로젝트의 선언형 선택지 |
| OpenFeign | 선언형, Spring Cloud | 디스커버리·로드밸런싱과 통합. 기능 동결(feature complete) 상태 |

## 왜 이렇게 고르나

**동기 MVC 프로젝트라면 RestClient.** WebFlux 의존성을 넣고 `WebClient…block()`을 하던 어색함이 없어졌다. 블로킹이 걱정이면 Java 21 가상 스레드를 켜는 쪽이 리액티브로 바꾸는 것보다 싸다.

**선언형으로 쓰고 싶다면 HTTP Interface.**

```java
@HttpExchange("/users")
public interface UserClient {
    @GetExchange("/{id}") UserResponse get(@PathVariable Long id);
}

@Bean
UserClient userClient(RestClient.Builder builder) {
    RestClient rc = builder.baseUrl("https://api.example.com").build();
    return HttpServiceProxyFactory.builderFor(RestClientAdapter.create(rc)).build().createClient(UserClient.class);
}
```

인터페이스는 **스펙만** 담고, 타임아웃·헤더·로깅 같은 통신 정책은 그 아래 `RestClient` 설정에 모인다. 재시도·서킷 브레이커는 대신해 주지 않으니 Resilience4j를 따로 붙인다.

**이미 Spring Cloud(Eureka) 위라면 OpenFeign도 자연스럽다.** `url` 없이 `name`만 주면 디스커버리로 인스턴스를 찾아 로드밸런싱한다. 다만 신규라면 HTTP Interface + LoadBalancer 조합을 먼저 본다.

### 어느 도구든 챙길 것

- **타임아웃을 명시한다.** 기본값에 맡기면 외부가 느려질 때 스레드·커넥션이 그만큼 묶인다.
- **실패를 도메인 예외로 바꾼다.** 404·401/403·5xx를 서로 다른 예외로 번역해 두면(Feign `ErrorDecoder`, RestClient `onStatus`) 호출부가 "재시도할 만한가"를 타입으로 판단한다.
- **공통 헤더는 한 곳에서.** Feign `RequestInterceptor`나 RestClient 기본 헤더·인터셉터로 인증 헤더를 넣는다. Feign에서 `configuration`으로 넘기는 클래스에 `@Configuration`을 붙이면 **모든 클라이언트에 적용**돼 A사 토큰이 B사로 나간다.
- **로그는 요청 단위로.** 메서드·경로·상태·소요 시간을 한 줄에 남기고, 쿼리 스트링과 본문은 남기지 않는다([외부 API 로그 분리](/posts/webclient-external-api-logging/)).

## 요약

- 실행 층은 MVC면 RestClient, 리액티브면 WebClient. RestTemplate은 새로 쓰지 않는다.
- 선언형은 HTTP Interface가 기본, Spring Cloud 위라면 Feign. 둘 다 통신 정책은 아래 클라이언트 설정에 둔다.
- 타임아웃 명시, 상태 코드별 예외 번역, 공통 헤더의 적용 범위를 확인한다.

관련 글: [외부 호출이 실패할 때 무엇을 어떤 순서로 감쌀까](/posts/retry-circuit-breaker/) · [Spring Cloud Gateway와 Eureka](/posts/spring-cloud-gateway-eureka/)
{% endraw %}
