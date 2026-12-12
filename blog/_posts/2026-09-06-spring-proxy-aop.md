---
title: "Spring AOP는 언제 동작하지 않나 — 프록시 원리로 보는 @Transactional, 로깅 Aspect, self-invocation"
date: 2026-09-06 10:00:00 +0900
categories: [Java/Spring]
redirect_from:
  - /posts/spring-aop-common-logging/
  - /posts/transactional-private-method/
---
{% raw %}

> 이 글이 답하는 질문: `@Transactional`이나 로깅 Aspect가 어떤 메서드에서는 조용히 무시되는데, 그 이유는 무엇이고 어떻게 피하나?
>
> **한 줄 답:** 스프링 AOP는 **다른 빈이 프록시를 거쳐 부를 때만** 동작한다. 같은 클래스 안 호출, private·final 메서드, `new`로 만든 객체에서는 **예외 없이** 무시되니 다른 빈으로 분리한다.

## 핵심 개념

```
다른 빈 ──▶ [프록시: 트랜잭션 시작 → 원본 메서드 → 커밋/롤백] ──▶ 원본 객체
원본 객체 안에서 this.otherMethod() ──▶ 원본 객체 (프록시를 안 거침 → AOP 없음)
```

| 상황 | 결과 | 이유 |
|---|---|---|
| 같은 클래스 안 호출 | **무시** | 프록시가 아니라 `this` |
| `private` / `final` 메서드 | **무시** | CGLIB 상속으로 오버라이드 불가 |
| `final` 클래스 | 기동 오류 | 상속 불가 |
| `protected`·package-private | Spring 6부터 적용 | 그 전엔 public만 |
| `new`로 만든 객체 | **무시** | 스프링 빈이 아님 |

## 왜 그런가

- **가장 위험한 건 조용히 무시된다는 점이다.** private 헬퍼에 `@Transactional`을 붙이고 저장 여러 개를 묶었다고 믿으면, 중간 예외에도 앞의 저장이 롤백되지 않는다. 정상 케이스 테스트로는 안 드러난다.
- **public으로 바꾸는 건 해결이 아니다.** 같은 클래스 안에서 부르는 한 여전히 `this` 호출이다. 별도 빈의 public 메서드로 빼야 한다. "private에 트랜잭션을 걸고 싶다"는 대개 별도 책임이라는 신호다.
- **범위를 코드로 정하고 싶으면 `TransactionTemplate`.** `AopContext.currentProxy()`나 AspectJ 위빙은 코드가 프록시를 알게 되거나 빌드가 복잡해진다.
- **Aspect는 예외를 삼키지 않는다.** `jp.proceed()` 결과를 그대로 반환하고 예외는 다시 던져야 트랜잭션 롤백·전역 예외 처리가 받는다. 인자·반환값을 통째로 찍으면 토큰이 로그에 남는다.

## 요약

- AOP는 프록시를 거친 호출에만 걸린다.
- self-invocation, private·final, `new` 객체에서는 예외 없이 무시된다.
- 다른 빈으로 분리하고, Aspect는 예외를 삼키지 않는다.

관련 글: [Spring 요청은 어떤 순서로 처리되나](/posts/spring-request-flow/) · [@Component와 @Bean](/posts/component-vs-configuration/)
{% endraw %}
