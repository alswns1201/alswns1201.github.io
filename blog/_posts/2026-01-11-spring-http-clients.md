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
>
> **한 줄 답:** "어떻게 보내나"(실행)와 "어떻게 선언하나"(선언)는 다른 층이다. MVC면 **RestClient**, 리액티브면 WebClient, 선언형은 **HTTP Interface**가 기본이다.

## 핵심 개념

```
선언 층 : HTTP Interface(@HttpExchange) · OpenFeign(@FeignClient)   ← 인터페이스만 적으면 구현 생성
실행 층 : RestClient(동기) · WebClient(리액티브) · RestTemplate(유지보수 모드)
전송 층 : JDK HttpClient · Apache HttpClient · Reactor Netty         ← 커넥션 풀·타임아웃
```

| 도구 | 지금 위치 |
|---|---|
| RestTemplate | 기능 추가 없음. 기존 코드는 두되 새 코드엔 안 씀 |
| **RestClient** (6.1+) | MVC 프로젝트의 기본 |
| WebClient | 리액티브 스택, 여러 호출을 논블로킹으로 조합할 때 |
| HTTP Interface | Spring 기본 제공 선언형. RestClient/WebClient 위에서 동작 |
| OpenFeign | Spring Cloud 선언형. 기능 동결 상태 |

## 왜 그런가

- **동기 MVC에서 `WebClient…block()`은 어색했다.** RestClient가 그 자리를 채운다. 블로킹이 걱정이면 리액티브로 바꾸기보다 Java 21 가상 스레드가 싸다.
- **HTTP Interface는 스펙만 담는다.** 타임아웃·헤더·로깅은 그 아래 `RestClient` 설정에 모인다. 재시도·서킷 브레이커는 Resilience4j로 따로 붙인다.
- **어느 도구든 타임아웃을 명시하고 실패를 도메인 예외로 번역한다.** 404·401·5xx를 다른 예외로 바꿔 두면(RestClient `onStatus`, Feign `ErrorDecoder`) 호출부가 "재시도할 만한가"를 타입으로 판단한다.
- **공통 헤더의 적용 범위를 확인한다.** Feign `configuration`에 넘기는 클래스에 `@Configuration`을 붙이면 모든 클라이언트에 적용돼 A사 토큰이 B사로 나간다.

## 요약

- 실행 층은 MVC면 RestClient, 리액티브면 WebClient. RestTemplate은 새로 안 쓴다.
- 선언형은 HTTP Interface가 기본, Spring Cloud 위라면 Feign.
- 타임아웃 명시, 상태 코드별 예외 번역, 공통 헤더 범위 확인.

관련 글: [외부 호출이 실패할 때 무엇을 어떤 순서로 감쌀까](/posts/retry-circuit-breaker/) · [외부 API 로그 분리](/posts/webclient-external-api-logging/)
{% endraw %}
