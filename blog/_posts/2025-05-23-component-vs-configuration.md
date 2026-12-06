---
title: "@Component와 @Configuration + @Bean은 언제 쓰나 — 그리고 proxyBeanMethods 함정"
date: 2025-05-23
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 빈을 등록하는 두 방식은 무엇으로 고르고, `@Bean` 메서드끼리 직접 호출하면 왜 싱글톤이 깨질 수 있나?

## 핵심 개념: 선언으로 등록 vs 직접 만들어 등록

| | `@Component` (`@Service` 등) | `@Configuration` + `@Bean` |
|---|---|---|
| 방식 | 클래스패스 스캔(선언적) | 메서드가 반환한 객체를 등록(명령형) |
| 대상 | **내가 소스를 가진** 클래스 | 외부 라이브러리 포함 모든 객체 |
| 생성 과정 개입 | 불가 | 조건 분기, 설정값으로 초기화, 팩토리 |

외부 SDK 클라이언트처럼 소스를 고칠 수 없는 클래스는 `@Component`를 붙일 수 없으니 `@Bean`으로 만든다. 더 실무적인 기준은 **"생성 과정에 내가 개입해야 하는가"**다. 조건에 따라 다른 구현을 반환하거나 `@Value`로 받은 값으로 초기화해야 하면 `@Bean`이다.

## 왜 빈끼리 메서드로 부르면 위험한가

```java
@Configuration
public class AppConfig {
    @Bean ServiceA serviceA() { return new ServiceA(serviceB()); }   // 메서드 직접 호출
    @Bean ServiceB serviceB() { return new ServiceB(); }
}
```

기본 `@Configuration`은 **CGLIB 프록시**로 감싸져, `serviceB()` 호출을 가로채 이미 등록된 싱글톤을 돌려준다. 그런데 `@Configuration(proxyBeanMethods = false)`나 `@Component` 클래스 안의 `@Bean`(lite mode)에서는 프록시가 없어 **호출할 때마다 새 인스턴스**가 생긴다. Spring Boot는 기동 성능 때문에 `proxyBeanMethods = false`를 많이 쓰는데, 이 상태에서 위 패턴을 쓰면 컴파일도 되고 에러도 없이 다른 빈과 상태가 어긋난다.

**안전한 패턴은 파라미터로 받는 것이다.** 프록시 설정과 무관하게 항상 컨테이너가 관리하는 빈이 주입된다.

```java
@Bean ServiceA serviceA(ServiceB serviceB) { return new ServiceA(serviceB); }
```

## 요약

- 내 클래스는 `@Component`, 외부 객체나 생성 로직 개입이 필요하면 `@Bean`.
- `@Bean` 메서드 직접 호출은 프록시가 있을 때만 싱글톤이다. `proxyBeanMethods = false`면 깨진다.
- 빈 간 의존성은 `@Bean` 메서드의 파라미터로 받는다.

관련 글: [Spring 프록시와 AOP가 동작하지 않는 경우](/posts/spring-proxy-aop/)
{% endraw %}
