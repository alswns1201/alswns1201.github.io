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

## 핵심 개념 1: 외래 키를 가진 쪽이 주인이다

```java
@Entity class Member {
    @ManyToOne(fetch = FetchType.LAZY)   // 기본은 EAGER라 LAZY로 바꾸는 게 관례
    @JoinColumn(name = "crew_id")        // member 테이블에 FK가 생긴다 → 주인
    private Crew crew;
}
@Entity class Crew {
    @OneToMany(mappedBy = "crew")        // 주인이 아님을 선언 → crew 테이블엔 FK 없음
    private List<Member> members = new ArrayList<>();
    public void addMember(Member m) { members.add(m); m.setCrew(this); }   // 양쪽을 함께 맞춘다
}
```

JPA는 **주인 쪽(`Member.crew`)의 변경만 DB에 반영**한다. `crew.getMembers().add(member)`만 하고 `member.setCrew()`를 빼먹으면 아무 일도 안 일어난다. 그래서 양방향이면 편의 메서드로 양쪽을 같이 바꾼다. `cascade`·`orphanRemoval`은 "멤버의 생명주기가 크루에 완전히 종속"될 때만 건다.

## 핵심 개념 2: N+1은 지연 로딩을 반복문에서 건드릴 때 생긴다

```java
List<Crew> crews = crewRepository.findAll();          // 쿼리 1번
for (Crew c : crews) c.getMembers().size();            // 크루마다 1번씩 → N번
```

LAZY는 "접근할 때 가져온다"는 뜻이라, 목록을 돌며 연관 데이터를 건드리면 개수만큼 쿼리가 나간다. EAGER로 바꿔도 해결되지 않는다(조회 시점에 똑같이 N번 나가거나, 필요 없는 곳에서도 가져온다).

## 무엇으로 푸나

| 방법 | 쿼리 | 페이징 | 어울리는 곳 |
|---|---|---|---|
| fetch join (`join fetch`) | 1번 | **컬렉션에 걸면 DB 페이징 불가**(메모리에서 자름) | 상세 화면, 페이징 없는 조회 |
| `@EntityGraph(attributePaths = "members")` | 1번 | fetch join과 같은 제약 | JPQL 없이 메서드 이름 쿼리에 붙일 때 |
| `@BatchSize` / `default_batch_fetch_size` | 1 + N/배치크기 | **정상 페이징** | 목록 화면 대부분 |

- 컬렉션 fetch join은 SQL 결과가 "크루 × 멤버 수"만큼 행이 되기 때문에 `LIMIT`을 DB에 걸 수 없다. Hibernate가 경고를 남기고 메모리에서 자른다. (Hibernate 6부터는 엔티티 조회의 중복 행은 자동으로 합쳐져 `distinct`가 필수는 아니다.)
- 목록은 부모만 페이징으로 가져오고, 컬렉션은 `IN` 절로 묶어 가져오는 배치 크기 설정이 현실적이다. 엔티티마다 붙이기보다 `spring.jpa.properties.hibernate.default_batch_fetch_size: 100`으로 전역에 건다.
- 값 객체 컬렉션(`@ElementCollection`)도 기본이 LAZY라 같은 N+1이 생기고, 같은 방법으로 푼다.
- 화면에 필요한 필드만 DTO로 바로 조회하면 연관 엔티티를 아예 안 불러올 수도 있다([JPA 조회 전략](/posts/jpa-query-strategies/)).

## 요약

- FK를 가진 쪽이 주인이고, 주인 쪽 변경만 반영된다. 양방향이면 편의 메서드로 양쪽을 맞춘다.
- N+1은 LAZY 연관을 반복문에서 건드릴 때 생기고, EAGER는 해결책이 아니다.
- 페이징 없는 상세는 fetch join, 페이징 목록은 배치 크기 설정.

관련 글: [엔티티로 둘까, 값 객체로 둘까](/posts/jpa-entity-vs-value-object/) · [JPA 영속성 컨텍스트](/posts/jpa-persistence-context/)
{% endraw %}
