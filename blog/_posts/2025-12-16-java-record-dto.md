---
title: "record는 왜 DTO에 맞고 Entity에는 안 맞나 — 불변이 장점이 되는 곳과 막히는 곳"
date: 2025-12-16
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: Java `record`를 DTO로 쓰면 무엇이 좋아지고, 같은 성질 때문에 JPA Entity로는 왜 쓸 수 없나?
>
> **한 줄 답:** record는 **불변 값**을 언어가 강제한다. 그래서 DTO에는 딱 맞고, 같은 불변성 때문에 프록시·무인자 생성자·더티 체킹이 필요한 Entity에는 못 쓴다.

## 핵심 개념

```java
public record User(Long id, String name) {}   // final 필드, 생성자, id()/name(), equals/hashCode/toString
```

| record의 성질 | DTO에서 | Entity에서 |
|---|---|---|
| 암묵적 `final` 클래스 | 상속으로 침식 안 됨 | **지연 로딩 프록시**(서브클래스)를 못 만든다 |
| 캐노니컬 생성자만 | 생성 경로가 하나 | JPA가 요구하는 **무인자 생성자**가 없다 |
| 모든 필드 `final` | 값 바꿔치기 불가 | **더티 체킹**이 전제하는 변경이 불가능 |

## 왜 그런가

- **컨벤션이 컴파일 제약으로 바뀐다.** setter가 있으면 누군가 DTO 값을 바꾸고 상태 있는 객체처럼 쓰기 시작한다. 리뷰에서 매번 지적하던 걸 언어가 대신한다.
- **검증은 compact constructor나 Bean Validation으로.** `public CreateOrderRequest { if (quantity > 1000) throw ... }`는 모든 생성 경로에서 돌고, setter가 없으니 우회할 길도 없다. 요청 바디면 `@Valid @RequestBody`로 받아도 된다.
- **값 객체와 조회 결과엔 쓸 수 있다.** Hibernate 6.2부터 record를 `@Embeddable`로 쓸 수 있고, JPQL·Spring Data 프로젝션 결과를 record로 바로 받을 수 있다.
- **Lombok `@Value`보다 기본값으로.** record는 언어 문법이라 IDE·디버거가 플러그인 없이 이해한다. Java 17 이상이면 DTO는 record부터 검토한다.

## 요약

- record는 불변 DTO를 언어 차원에서 강제한다.
- 검증은 compact constructor 또는 Bean Validation.
- Entity에는 못 쓰고, 값 객체·조회 결과에는 쓴다.

관련 글: [JPA 영속성 컨텍스트](/posts/jpa-persistence-context/) · [JPA 엔티티 vs 값 객체](/posts/jpa-entity-vs-value-object/)
{% endraw %}
