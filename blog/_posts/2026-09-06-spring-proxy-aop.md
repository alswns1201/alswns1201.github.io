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

## 핵심 개념: AOP는 "프록시를 거친 호출"에만 걸린다

`@Transactional`, `@Async`, `@Cacheable`, 직접 만든 `@Aspect`는 전부 같은 방식으로 동작한다. 스프링이 빈을 **프록시로 감싸 등록**하고, 다른 빈이 그 프록시를 호출할 때 프록시가 앞뒤로 부가 기능을 끼운다.

```
다른 빈 ──▶ [프록시: 트랜잭션 시작 → 원본 메서드 → 커밋/롤백] ──▶ 원본 객체
원본 객체 안에서 this.otherMethod() ──▶ 원본 객체 (프록시를 안 거침 → AOP 없음)
```

Spring Boot는 기본으로 **CGLIB(클래스 상속) 프록시**를 만든다. 상속으로 메서드를 오버라이드해 끼어드는 방식이라, 끼어들 수 없는 지점이 정해진다.

| 상황 | 결과 | 이유 |
|---|---|---|
| 같은 클래스 안에서 호출(self-invocation) | **무시** | 프록시가 아니라 `this`를 호출 |
| `private` 메서드 | **무시** | 오버라이드 불가, 밖에서 프록시로 부를 경로 자체가 없음 |
| `final` 메서드 | **무시** | 오버라이드 불가 |
| `final` 클래스 | 기동 오류 | 상속 불가 |
| `protected`·package-private | Spring 6부터 적용 | 그 전에는 public만 |
| `new`로 직접 만든 객체 | **무시** | 스프링 빈이 아님 |

가장 위험한 건 **예외도 경고도 없이 무시된다**는 점이다. private 헬퍼에 `@Transactional`을 붙이고 여러 저장을 묶었다고 생각하면, 중간에 예외가 나도 앞의 저장은 롤백되지 않는다. 정상 케이스 테스트로는 드러나지 않는다.

## 왜 이렇게 피하나

- **기본은 다른 빈으로 분리**한다. 트랜잭션이 필요한 로직을 별도 빈의 public 메서드로 빼고, 호출하는 쪽이 그 빈을 주입받아 부른다. "private에 트랜잭션을 걸고 싶다"는 건 대개 별도 책임이라는 신호다.
- 접근 제어자만 public으로 바꾸는 건 해결이 아니다. **같은 클래스 안에서 부르는 한** 여전히 self-invocation이다.
- 한 메서드 안에서 범위를 직접 정하고 싶으면 `TransactionTemplate`을 쓴다.
- `AopContext.currentProxy()`나 AspectJ 위빙도 가능하지만, 프록시 존재를 코드가 알게 되거나 빌드가 복잡해져서 잘 쓰지 않는다.

### 로깅 Aspect를 만들 때

```java
@Around("@annotation(com.example.aop.MethodLogging)")
public Object log(ProceedingJoinPoint jp) throws Throwable {
    String traceId = MDC.get("traceId");
    try {
        Object result = jp.proceed();          // 반드시 호출하고 결과를 그대로 반환
        log.info("[{}] {} ok", traceId, jp.getSignature().toShortString());
        return result;
    } catch (Throwable e) {
        log.error("[{}] {} fail: {}", traceId, jp.getSignature().toShortString(), e.getMessage());
        throw e;                               // 삼키지 않는다 — 트랜잭션 롤백·전역 예외 처리가 받아야 한다
    }
}
```

- 인자·반환값을 통째로 찍으면 비밀번호·토큰이 로그에 남는다. 민감한 메서드는 제외하거나 마스킹한다.
- `RequestContextHolder`는 웹 요청 스레드에서만 값이 있다. `@Async`·배치 스레드에서는 `null`이다.
- 예외를 잡아서 삼키면 `@Transactional`이 롤백하지 않는다.

## 요약

- 스프링 AOP는 다른 빈이 프록시를 통해 부를 때만 동작한다.
- self-invocation, private·final 메서드, `new`로 만든 객체에서는 예외 없이 무시된다.
- 트랜잭션·Aspect가 필요한 로직은 다른 빈으로 분리하고, Aspect는 예외를 삼키지 않는다.

관련 글: [Spring 요청은 어떤 순서로 처리되나](/posts/spring-request-flow/) · [외부 API 호출을 DB 트랜잭션 밖으로 빼는 이유](/posts/external-api-call-outside-transaction/)
{% endraw %}
