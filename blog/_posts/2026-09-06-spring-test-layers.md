---
title: "Spring에서 무엇을 어떤 테스트로 검증하나 — 단위, 슬라이스, 통합 테스트가 각각 증명하는 것"
date: 2026-09-06 11:00:00 +0900
categories: [테스트]
redirect_from:
  - /posts/unit-testing-fundamentals/
  - /posts/unit-vs-integration-test-assertj/
  - /posts/tdd-practical-testing-layers/
  - /posts/datajpatest-scope-and-new-antipattern/
---
{% raw %}

> 이 글이 답하는 질문: 서비스·컨트롤러·리포지토리·외부 API를 각각 어떤 테스트로 감싸야 하고, 각 테스트는 무엇을 증명하고 무엇을 증명하지 못하나?
>
> **한 줄 답:** 층마다 **무엇을 진짜로 두고 무엇을 가짜로 바꾸나**가 다르고, 그래서 증명하는 것도 다르다. mock 단위 테스트는 "내 로직의 흐름"만 증명한다.

## 핵심 개념

| 검증 대상 | 도구 | 진짜 | 가짜 | 증명하는 것 |
|---|---|---|---|---|
| 서비스 로직 | Mockito 단위 | 서비스 하나 | 의존 객체 | 분기·호출 흐름 |
| 요청/응답 | `@WebMvcTest` | 컨트롤러·JSON·`@ControllerAdvice` | 서비스(`@MockitoBean`) | 바인딩·상태 코드 |
| 쿼리 | `@DataJpaTest` | JPA·리포지토리·DB | 나머지는 안 뜸 | 쿼리·매핑 |
| 외부 API | `MockWebServer` | 실제 HTTP 직렬화 | 외부 서버 | 요청 경로·헤더·파싱 |
| 협력 | `@SpringBootTest` | 거의 전부 | 외부 연동만 | 빈 조립·트랜잭션 경계 |

## 왜 그런가

- **mock으로 답을 정하면 당연히 통과한다.** 그래서 단위 테스트는 "의존성이 이렇게 답할 때 내 로직이 맞나"까지만이고, 의존성이 실제로 그렇게 동작하는지는 다른 층이 증명한다. `verify`로 호출 순서까지 고정하면 리팩터링마다 깨지니 결과와 꼭 필요한 부수 효과만 본다.
- **`@DataJpaTest`에서 서비스를 `new`로 만들면 트랜잭션이 무시된다.** 프록시가 없어서다. `@Import(OrderService.class)`로 진짜 빈을 쓴다([Spring 프록시](/posts/spring-proxy-aop/)).
- **외부 클라이언트 자체를 mock하면 "요청을 제대로 만들었나"가 빠진다.** `MockWebServer`로 실제 HTTP를 주고받는다.
- **테스트 롤백은 문제를 숨긴다.** flush가 안 일어나 UNIQUE 위반을 못 잡고, 테스트 전체가 한 트랜잭션이라 지연 로딩이 테스트에서만 성공한다. H2는 운영 DB와 락 동작이 달라 중요한 흐름은 Testcontainers로 확인한다.

## 요약

- 층마다 진짜와 가짜를 다르게 둬서 각자 다른 것을 증명하게 한다.
- `@DataJpaTest`에선 `@Import`로 진짜 빈을 쓴다.
- 테스트 롤백은 flush 누락·지연 로딩 성공을 숨긴다.

관련 글: [Spring 프록시와 AOP가 동작하지 않는 경우](/posts/spring-proxy-aop/) · [SonarQube 정적 분석](/posts/sonarqube-static-analysis/)
{% endraw %}
