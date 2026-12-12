---
title: "JPA 조회는 무엇으로 짤까 — 기본 메서드, 쿼리 메서드, JPQL, QueryDSL을 고르는 기준"
date: 2025-05-13
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 한 프로젝트에 같이 쓰이는 조회 방식 네 가지 중, 지금 짜는 쿼리는 무엇이어야 하나?
>
> **한 줄 답:** "조건이 앞으로 바뀔 수 있는가"로 고른다. 고정이면 쿼리 메서드·JPQL, 조합되는 조건이면 처음부터 QueryDSL.

## 핵심 개념

| 상황 | 선택 | 한계 |
|---|---|---|
| 조건 없음(전체·페이징) | `JpaRepository` 기본 메서드 | 조건이 붙으면 끝 |
| **고정** 조건 1~2개 | 쿼리 메서드 `findByTitleContaining` | 조건이 늘면 메서드 이름이 감당 안 됨 |
| 고정된 복잡한 쿼리(조인·집계) | JPQL `@Query` | 동적 조건은 문자열 조립 |
| DB 전용 기능(윈도우 함수, 힌트) | Native Query | DB 종속 |
| **동적으로 조합되는** 조건 | QueryDSL | 설정·페이징을 직접 |

## 왜 그런가

- **쿼리 메서드는 조건이 고정일 때만.** `findByAuthorAndPriorityGreaterThanEqualAndStatusNot(...)`이 보이기 시작하면 늦었다. 나중에 옮기는 비용이 크니 조건이 늘 낌새가 있으면 처음부터 QueryDSL로 간다.
- **JPQL의 핵심은 `JOIN FETCH`다.** 없으면 연관 엔티티에 접근할 때마다 쿼리가 나간다([JPA N+1](/posts/jpa-n-plus-one/)). 대신 동적 WHERE를 문자열로 이어 붙이면 컴파일 타임에 아무것도 못 잡는다.
- **QueryDSL을 쓰는 진짜 이유는 null 조건 자동 제외다.** `where(usernameEq(cond.getUsername()), ageGoe(cond.getAgeGoe()))`에서 조건 메서드가 null을 반환하면 그 조건은 빠진다. "값이 있을 때만 필터링"이 if 없이 된다.
- **QueryDSL 페이징은 직접 한다.** count 쿼리는 `PageableExecutionUtils.getPage()`로 분리하고, count에는 fetch join을 뺀다. `JPAQueryFactory`를 빈으로 두고 커스텀 레포지토리에 주입하는 쪽이 예측 가능하다.

## 요약

- 조건 없음은 기본 메서드, 고정 1~2개는 쿼리 메서드, 고정된 복잡한 쿼리는 JPQL, DB 전용 기능은 Native.
- 조건이 동적이면 처음부터 QueryDSL. null 조건 자동 제외가 핵심이다.
- JPQL은 fetch join으로 N+1을 막고, QueryDSL count 쿼리엔 fetch join을 뺀다.

관련 글: [JPA 영속성 컨텍스트](/posts/jpa-persistence-context/) · [MySQL 인덱스와 페이지네이션](/posts/mysql-index/)
{% endraw %}
