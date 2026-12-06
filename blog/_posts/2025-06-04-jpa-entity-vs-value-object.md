---
title: "JPA에서 엔티티로 둘까, 값 객체로 둘까 — 생명주기로 고르는 @Entity와 @Embeddable"
date: 2025-06-04
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 도메인의 어떤 개념은 `@Entity`로, 어떤 개념은 `@Embeddable` 값 객체로 둬야 하나?

## 핵심 개념: 따로 조회·수정될 일이 있는가

| | 엔티티 | 값 객체 |
|---|---|---|
| 동일성 | 식별자(Id)로 비교 | 모든 필드 값으로 비교 (`equals`/`hashCode` 필수) |
| 생명주기 | 독립적 (따로 조회·수정·삭제) | 소유한 엔티티에 종속 |
| 변경 | 상태를 바꾼다 | **불변**. 바꿀 땐 새 객체로 통째로 교체 |
| JPA | `@Entity` + 연관관계 | `@Embedded`(컬럼으로 펼침), `@ElementCollection`(별도 테이블) |

**주문상품(OrderItem)** 은 취소·수정·단독 조회가 있고 상품(Item)을 참조하며 `cancel()` 같은 자기 로직이 있다 → 엔티티.
**주소(Address)** 는 회원에 붙어 있을 뿐 따로 조회하거나 지울 일이 없다 → 값 객체.

```java
@Embeddable
public class Address {
    private String city; private String street; private String zipcode;
    protected Address() {}
    public Address(String city, String street, String zipcode) {
        if (city == null || city.isBlank()) throw new IllegalArgumentException("city는 필수");
        this.city = city; this.street = street; this.zipcode = zipcode;
    }
    // getter만, setter 없음. equals/hashCode는 세 필드로
}
member.changeAddress(new Address("서울", "테헤란로", "06234"));   // 고치지 않고 교체
```

## 왜 이렇게 고르나

- **값 객체에 setter를 넣고 싶어지면** 그건 사실 엔티티라는 신호다. 공유된 값 객체를 한쪽에서 바꾸면 다른 쪽도 같이 바뀐다.
- **`equals`/`hashCode`를 빼먹으면** 값 객체를 `Set`·`Map` 키로 쓸 때 같은 값이 다른 것으로 취급된다.
- **`@ElementCollection`은 자주 바뀌는 큰 컬렉션에 맞지 않는다.** 식별자가 없어 Hibernate가 어느 행이 바뀌었는지 모르고, 부모의 행을 전부 지운 뒤 다시 넣는다(`@OrderColumn` 없는 List). 요소가 많으면 별도 엔티티로 둔다.
- **N:M은 `@ManyToMany` 대신 중간 엔티티로** 분해한다. "주문 수량", "주문 시점 가격" 같은 부가 컬럼이 결국 필요해진다.
- **연관관계는 FK를 가진 쪽 `@ManyToOne` 단방향으로 시작**하고, 반대쪽 컬렉션이 정말 필요할 때 양방향을 추가한다.
- Hibernate 6.2부터는 `record`를 `@Embeddable`로 쓸 수 있어 값 객체를 더 짧게 만들 수 있다([record를 DTO로 쓰기](/posts/java-record-dto/)).

## 요약

- 따로 조회·수정·삭제될 일이 있으면 엔티티, 소유자에 붙은 값이면 값 객체.
- 값 객체는 불변 + 값 기반 `equals`/`hashCode`, 바꿀 땐 교체.
- 자주 바뀌는 큰 값 컬렉션과 N:M은 엔티티로 분해한다.

관련 글: [JPA N+1은 왜 생기고 무엇으로 푸나](/posts/jpa-n-plus-one/) · [JPA 영속성 컨텍스트](/posts/jpa-persistence-context/)
{% endraw %}
