---
title: "JPA N+1은 왜 생기고 무엇으로 푸나 — 연관관계의 주인, fetch join, @BatchSize"
date: 2025-10-11
categories: [Java/Spring]
redirect_from:
  - /posts/jpa-manytoone-onetomany-bidirectional/
  - /posts/jpa-value-object-n-plus-one/
---
{% raw %}

> 이 글이 답하는 질문: `@ManyToOne`/`@OneToMany`를 매핑하면 왜 N+1 쿼리가 생기고, fetch join·`@EntityGraph`·`@BatchSize` 중 무엇을 언제 쓰나?
>
> **한 줄 답:** LAZY 연관을 **반복문 안에서 건드리면** 개수만큼 쿼리가 나간다. 페이징 없는 상세는 fetch join, 페이징 목록은 배치 크기 설정으로 푼다. EAGER는 해결책이 아니다.

## 핵심 개념

```java
List<Crew> crews = crewRepository.findAll();   // 쿼리 1번
for (Crew c : crews) c.getMembers().size();     // 크루마다 1번씩 → N번
```

| 방법 | 쿼리 | 페이징 | 어울리는 곳 |
|---|---|---|---|
| fetch join | 1번 | **컬렉션에 걸면 DB 페이징 불가** | 상세 화면 |
| `@EntityGraph` | 1번 | fetch join과 같은 제약 | 메서드 이름 쿼리에 붙일 때 |
| `default_batch_fetch_size` | 1 + N/배치크기 | **정상 페이징** | 목록 화면 대부분 |

## 왜 그런가

- **EAGER로 바꿔도 안 풀린다.** 조회 시점에 똑같이 N번 나가거나 필요 없는 곳에서도 가져온다. `@ManyToOne`은 기본이 EAGER라 LAZY로 바꾸는 게 관례다.
- **컬렉션 fetch join은 행이 "크루 × 멤버 수"가 된다.** 그래서 `LIMIT`을 DB에 못 걸고 Hibernate가 경고 후 메모리에서 자른다.
- **목록은 부모만 페이징하고 컬렉션은 `IN`으로 묶는다.** `hibernate.default_batch_fetch_size: 100`을 전역에 걸면 된다. 필요한 필드만 DTO로 조회하면 연관을 아예 안 불러올 수도 있다([JPA 조회 전략](/posts/jpa-query-strategies/)).
- **주인 쪽만 반영된다.** FK를 가진 `Member.crew`가 주인이라, `crew.getMembers().add(m)`만 하면 DB에 아무 일도 없다. 양방향이면 편의 메서드로 양쪽을 같이 맞춘다.

## 요약

- N+1은 LAZY 연관을 반복문에서 건드릴 때 생긴다.
- 상세는 fetch join, 페이징 목록은 배치 크기 설정.
- FK를 가진 쪽이 주인이고, 주인 쪽 변경만 반영된다.

관련 글: [엔티티로 둘까, 값 객체로 둘까](/posts/jpa-entity-vs-value-object/) · [JPA 영속성 컨텍스트](/posts/jpa-persistence-context/)
{% endraw %}
