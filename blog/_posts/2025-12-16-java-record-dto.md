---
title: "record는 왜 DTO에 맞고 Entity에는 안 맞나 — 불변이 장점이 되는 곳과 막히는 곳"
date: 2025-12-16
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: Java `record`를 DTO로 쓰면 무엇이 좋아지고, 같은 성질 때문에 JPA Entity로는 왜 쓸 수 없나?

## 핵심 개념: "좋은 DTO = 불변 값"을 언어가 강제한다

`final` 필드, 생성자로만 초기화, setter 없음, `equals`/`hashCode`/`toString` 재정의를 손으로 하던 클래스가 한 줄이 된다.

```java
public record User(Long id, String name) {}   // final 필드, 생성자, id()/name(), equals/hashCode/toString
```

| | DTO에서 | Entity에서 |
|---|---|---|
| 암묵적 `final` 클래스 | 상속으로 침식되지 않음 | **지연 로딩 프록시**(서브클래스 생성)를 못 만든다 |
| 캐노니컬 생성자만 | 생성 경로가 하나 | JPA가 요구하는 **무인자 생성자**가 없다 |
| 모든 필드 `final` | 값 바꿔치기 불가 | **더티 체킹**이 전제하는 변경이 불가능 |

DTO에서의 장점과 Entity에서의 불가능은 **같은 성질(불변)**에서 나온다.

## 왜 이렇게 쓰나

**컨벤션이 컴파일 제약으로 바뀐다.** setter가 있으면 누군가 DTO를 받아 값을 바꾸고, DTO가 상태 있는 객체처럼 쓰이기 시작한다. record는 setter도 상속도 없어 이런 침식이 구조적으로 불가능하다. 리뷰에서 매번 지적하던 걸 언어가 대신한다.

**검증은 compact constructor나 Bean Validation으로.**

```java
public record CreateOrderRequest(@NotBlank String productId, @Positive int quantity) {
    public CreateOrderRequest {
        if (quantity > 1000) throw new IllegalArgumentException("quantity too large");
    }
}
```

compact constructor는 모든 생성 경로에서 실행되고, setter가 없으니 검증을 우회해 값을 바꿀 길이 없다. 요청 바디라면 컴포넌트에 Bean Validation 어노테이션을 붙이고 `@Valid @RequestBody`로 받아도 된다(Jackson이 record를 역직렬화한 뒤 검증).

**값 객체와 조회 결과엔 쓸 수 있다.** 식별자 없이 값으로 비교하는 `Money`, `Address`는 Hibernate 6.2부터 record를 `@Embeddable`로 둘 수 있다. JPQL·Spring Data 프로젝션 결과를 record로 바로 받는 것도 된다.

**Lombok `@Value` 대신 기본값으로.** `@Value`는 어노테이션 프로세서가 코드를 생성하지만, record는 언어 문법이라 IDE·디버거가 플러그인 없이 이해하고 Lombok 버전·설정 문제에서 자유롭다. Java 17 이상이면 DTO는 record를 먼저 검토한다.

## 요약

- record는 불변 DTO를 언어 차원에서 강제해 상태 변경 침식을 막는다.
- 검증은 compact constructor 또는 Bean Validation으로 한다.
- 같은 불변성 때문에 Entity(프록시·무인자 생성자·더티 체킹)에는 못 쓰고, 값 객체·조회 결과에는 쓴다.

관련 글: [JPA 영속성 컨텍스트](/posts/jpa-persistence-context/) · [JPA 엔티티 vs 값 객체](/posts/jpa-entity-vs-value-object/)
{% endraw %}
