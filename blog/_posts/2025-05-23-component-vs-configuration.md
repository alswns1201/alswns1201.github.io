---
title: "@Component와 @Configuration + @Bean은 언제 쓰나 — 그리고 proxyBeanMethods 함정"
date: 2025-05-23
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 빈을 등록하는 두 방식은 무엇으로 고르고, `@Bean` 메서드끼리 직접 호출하면 왜 싱글톤이 깨질 수 있나?
>
> **한 줄 답:** 내 클래스는 `@Component`, 외부 객체이거나 생성 과정에 개입해야 하면 `@Bean`. 빈끼리는 메서드 호출이 아니라 **파라미터로** 받아야 프록시 설정과 무관하게 싱글톤이 지켜진다.

## 핵심 개념

| | `@Component` (`@Service` 등) | `@Configuration` + `@Bean` |
|---|---|---|
| 방식 | 클래스패스 스캔(선언) | 메서드가 반환한 객체를 등록(직접 생성) |
| 대상 | **내가 소스를 가진** 클래스 | 외부 라이브러리 포함 모든 객체 |
| 생성 과정 개입 | 불가 | 조건 분기, 설정값으로 초기화, 팩토리 |

## 왜 그런가

- **외부 SDK 클라이언트에는 `@Component`를 붙일 수 없다.** 그래서 `@Bean`으로 만든다. 더 실무적인 기준은 "조건에 따라 다른 구현을 고르거나 설정값으로 초기화해야 하는가"다.
- **`@Bean` 메서드 직접 호출은 프록시가 있을 때만 안전하다.** `new ServiceA(serviceB())`에서 기본 `@Configuration`은 CGLIB 프록시가 `serviceB()` 호출을 가로채 기존 싱글톤을 돌려준다.
- **`proxyBeanMethods = false`이거나 `@Component` 안의 `@Bean`(lite mode)이면 호출마다 새 객체다.** 컴파일도 되고 에러도 없이 다른 빈과 상태가 어긋난다. Spring Boot 자동 설정은 기동 성능 때문에 이 옵션을 많이 쓴다.
- **안전한 패턴:** `@Bean ServiceA serviceA(ServiceB serviceB)`처럼 파라미터로 받으면 항상 컨테이너의 빈이 주입된다.

## 요약

- 내 클래스는 `@Component`, 외부 객체나 생성 로직 개입이 필요하면 `@Bean`.
- `@Bean` 메서드 직접 호출은 프록시가 있을 때만 싱글톤이다.
- 빈 간 의존성은 `@Bean` 메서드 파라미터로 받는다.

관련 글: [Spring 프록시와 AOP가 동작하지 않는 경우](/posts/spring-proxy-aop/)
{% endraw %}
