---
title: "JPA 조회는 무엇으로 짤까 — 기본 메서드, 쿼리 메서드, JPQL, QueryDSL을 고르는 기준"
date: 2025-05-13
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 한 프로젝트 안에 같이 쓰이게 되는 네 가지 조회 방식 중, 지금 짜는 쿼리는 무엇이어야 하나?

## 핵심 개념: "조건이 앞으로 바뀔 가능성이 있는가"

| 상황 | 선택 | 한계 |
|---|---|---|
| 조건 없음(전체·페이징) | `JpaRepository` 기본 메서드 | 조건이 붙으면 끝 |
| **고정** 조건 1~2개 | 쿼리 메서드 `findByTitleContaining` | 조건이 늘면 이름이 감당 안 됨 |
| 고정된 복잡한 쿼리(조인·집계) | JPQL `@Query` | 동적 조건은 문자열 조립 |
| DB 전용 기능(윈도우 함수, 힌트) | Native Query | DB 종속 |
| **동적으로 조합되는** 조건 | QueryDSL | 설정·페이징을 직접 |

## 왜 이렇게 고르나

**쿼리 메서드는 조건이 고정일 때만.** `findByAuthorAndPriorityGreaterThanEqualAndStatusNot(...)`을 마주치면 한계가 체감된다. 조건이 추가될 낌새가 있으면 처음부터 QueryDSL로 간다. 나중에 옮기는 비용이 생각보다 크다.

**JPQL은 엔티티 필드 기준이고, `JOIN FETCH`가 핵심이다.** 없으면 목록을 돌며 연관 엔티티에 접근할 때마다 쿼리가 나가는 N+1이 생긴다([JPA N+1](/posts/jpa-n-plus-one/)). 동적 조건이 붙을 가능성이 있으면 `@Query` 문자열에 if로 WHERE를 이어 붙이게 되고, 컴파일 타임에 아무것도 못 잡는다.

**QueryDSL은 null 조건을 자동으로 빼는 게 진짜 이유다.**

```java
queryFactory.select(new QMemberTeamDto(member.id, member.username, team.name))
    .from(member).leftJoin(member.team, team)
    .where(usernameEq(cond.getUsername()), teamNameEq(cond.getTeamName()), ageGoe(cond.getAgeGoe()))
    .offset(pageable.getOffset()).limit(pageable.getPageSize())
    .fetch();
// usernameEq(null) → null을 반환해 where에서 자동 제외
```

"검색 조건이 있을 때만 필터링"에 딱 맞고, 쿼리를 자바 코드로 써서 컴파일 타임에 오류를 잡는다.

**QueryDSL의 두 가지 주의점**
- 페이징은 직접 한다. count 쿼리는 `PageableExecutionUtils.getPage()`로 분리하고, **count 쿼리에는 fetch join을 빼서** 불필요하게 느려지지 않게 한다.
- `QuerydslRepositorySupport` 상속보다 `JPAQueryFactory`를 빈으로 등록해 커스텀 레포지토리에 주입하는 쪽이 예측 가능하다.

## 요약

- 조건 없음은 기본 메서드, 고정 1~2개는 쿼리 메서드, 고정된 복잡한 쿼리는 JPQL, DB 전용 기능은 Native.
- 조건이 동적이거나 바뀔 가능성이 있으면 처음부터 QueryDSL. null 조건 자동 제외가 핵심이다.
- JPQL은 fetch join으로 N+1을 막고, QueryDSL count 쿼리엔 fetch join을 뺀다.

관련 글: [JPA 영속성 컨텍스트](/posts/jpa-persistence-context/) · [MySQL 인덱스와 페이지네이션](/posts/mysql-index/)
{% endraw %}
