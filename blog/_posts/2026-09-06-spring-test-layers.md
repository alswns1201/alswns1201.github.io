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

## 핵심 개념: 무엇을 진짜로 두고 무엇을 가짜로 바꾸나

| 검증 대상 | 도구 | 진짜 | 가짜 | 증명하는 것 |
|---|---|---|---|---|
| 서비스 로직 | Mockito 단위 테스트 | 서비스 하나 | 리포지토리·다른 서비스 | 분기·호출 흐름이 의도대로인가 |
| 요청/응답 매핑 | `@WebMvcTest` | 컨트롤러·JSON 변환·`@ControllerAdvice` | 서비스(`@MockitoBean`) | 바인딩·상태 코드·응답 필드 |
| 쿼리 | `@DataJpaTest` | JPA·리포지토리·DB | 나머지 빈은 아예 안 뜸 | 쿼리 메서드·매핑이 DB에서 맞나 |
| 외부 API 호출 | `MockWebServer` | 실제 HTTP 직렬화 | 외부 서버 | 요청 경로·헤더·응답 파싱 |
| 여러 계층 협력 | `@SpringBootTest` | 거의 전부 | 외부 연동만 | 빈 조립·트랜잭션 경계 |

**"mock으로 답을 정해 두면 당연히 통과하는 거 아닌가?"** 맞다. 단위 테스트가 증명하는 건 "의존성이 이렇게 답할 때 **내 로직이** 의도대로 흐르는가"다. 의존성이 **실제로** 그렇게 동작하는지는 증명하지 못한다. 그래서 위 표처럼 층을 나눠 각자 다른 것을 증명하게 한다.

## 왜 이렇게 나누나

- **단위 테스트를 기본으로.** 빠르고, mock으로 고립시키기 어려운 클래스는 책임이 많다는 신호를 준다. 다만 `verify`로 호출 순서·횟수를 세세하게 고정하면 리팩터링 때마다 깨진다. 결과와 꼭 일어나야 할 부수 효과(저장, 발송)만 검증한다.
- **컨트롤러는 `@WebMvcTest`로 따로.** 실패하면 원인이 "요청/응답 매핑"으로 바로 좁혀진다. `jsonPath`로 필드 단위 검증을 하면 필드 순서 같은 노이즈에 덜 깨진다.
- **`@DataJpaTest` 안에서 서비스를 `new`로 만들지 않는다.** 스프링 빈이 아니라 프록시가 없으니 `@Transactional`이 조용히 무시된 채 테스트만 통과한다. 서비스까지 보려면 `@Import(OrderService.class)`로 진짜 빈을 끌어온다.
- **외부 API는 `MockWebServer`로.** 클라이언트 자체를 mock하면 "요청을 올바르게 조립했나"가 검증 범위 밖으로 빠진다.
- **통합 테스트는 연결점만.** 회원가입·주문처럼 여러 계층이 맞물리는 핵심 흐름, 트랜잭션 경계를 확인할 때.

### 테스트 롤백(`@Transactional`)이 숨기는 것

테스트에 `@Transactional`을 붙이면 끝날 때 롤백돼 테스트 간 격리가 쉽다. 대신:

- 롤백으로 끝나면 flush가 안 일어나 **UNIQUE·NOT NULL 위반을 못 잡을** 수 있다. 필요하면 `flush()`를 직접 호출한다.
- 테스트 전체가 한 트랜잭션이라 **지연 로딩이 테스트에서만 성공**한다. 운영에선 `LazyInitializationException`이다.
- 서비스의 `REQUIRES_NEW`는 롤백과 무관하게 커밋된다.

인메모리 H2는 운영 DB와 문법·락 동작이 달라서, 중요한 통합 테스트는 Testcontainers로 운영과 같은 DB를 띄운다.

## 요약

- 층마다 진짜와 가짜를 다르게 둬서 각자 다른 것을 증명하게 한다. mock 단위 테스트는 "내 로직의 흐름"만 증명한다.
- `@DataJpaTest`에서 `new`로 서비스를 만들면 트랜잭션이 무시된다. `@Import`로 진짜 빈을 쓴다.
- 테스트 롤백은 flush 누락·지연 로딩 성공을 숨긴다. 운영과 같은 DB로 핵심 흐름을 확인한다.

관련 글: [Spring 프록시와 AOP가 동작하지 않는 경우](/posts/spring-proxy-aop/) · [Spring HTTP 클라이언트 고르기](/posts/spring-http-clients/)
{% endraw %}
