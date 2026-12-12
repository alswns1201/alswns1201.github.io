---
title: "JPA에서 엔티티로 둘까, 값 객체로 둘까 — 생명주기로 고르는 @Entity와 @Embeddable"
date: 2025-06-04
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 도메인의 어떤 개념은 `@Entity`로, 어떤 개념은 `@Embeddable` 값 객체로 둬야 하나?
>
> **한 줄 답:** **따로 조회·수정·삭제될 일이 있으면 엔티티**, 소유자에 붙어 다니는 값이면 값 객체. 값 객체는 불변으로 만들고 바꿀 땐 통째로 교체한다.

## 핵심 개념

| | 엔티티 | 값 객체 |
|---|---|---|
| 같은지 비교 | 식별자(Id) | 모든 필드 값 (`equals`/`hashCode` 필수) |
| 생명주기 | 독립적 | 소유 엔티티에 종속 |
| 변경 | 상태를 바꾼다 | **불변**, 새 객체로 교체 |
| JPA | `@Entity` | `@Embedded`(컬럼으로 펼침), `@ElementCollection`(별도 테이블) |

주문상품은 취소·단독 조회가 있고 `cancel()` 같은 자기 로직이 있으니 엔티티, 주소는 회원에 붙어 있을 뿐이니 값 객체다. 변경은 `member.changeAddress(new Address(...))`처럼 교체한다.

## 왜 그런가

- **값 객체에 setter를 넣고 싶어지면 사실 엔티티라는 신호다.** 공유된 값 객체를 한쪽에서 바꾸면 다른 쪽도 같이 바뀐다.
- **`equals`/`hashCode`를 빼먹으면** `Set`·`Map`에서 같은 값이 다른 것으로 취급된다.
- **`@ElementCollection`은 자주 바뀌는 큰 컬렉션에 안 맞는다.** 식별자가 없어 Hibernate가 어느 행이 바뀌었는지 모르고, 부모의 행을 전부 지웠다가 다시 넣는다. 요소가 많으면 엔티티로 뺀다.
- **N:M은 중간 엔티티로 분해한다.** "주문 수량", "그때 가격" 같은 컬럼이 결국 필요해진다. 연관관계는 FK 쪽 `@ManyToOne` 단방향으로 시작한다.

## 요약

- 따로 조회·수정될 일이 있으면 엔티티, 소유자에 붙은 값이면 값 객체.
- 값 객체는 불변 + 값 기반 `equals`/`hashCode`, 바꿀 땐 교체.
- 자주 바뀌는 큰 값 컬렉션과 N:M은 엔티티로 분해한다. Hibernate 6.2부터는 `record`도 `@Embeddable`로 쓸 수 있다.

관련 글: [JPA 엔티티 빌더](/posts/jpa-entity-builder-pattern/) · [record를 DTO로 쓰기](/posts/java-record-dto/)
{% endraw %}
