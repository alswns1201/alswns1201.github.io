---
title: "JPA 영속성 컨텍스트는 무엇이고, 왜 Entity를 트랜잭션 밖으로 내보내면 안 되나"
date: 2025-05-17
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 호출하지도 않은 UPDATE가 나가거나 `LazyInitializationException`이 나는 건 영속성 컨텍스트의 어떤 규칙 때문인가?
>
> **한 줄 답:** 영속성 컨텍스트는 트랜잭션 동안만 엔티티를 추적한다. 안에서는 바뀐 필드가 저절로 UPDATE되고, 밖에서는 LAZY 로딩이 안 된다. 그래서 Entity는 트랜잭션 안에 두고 밖으로는 DTO만 내보낸다.

## 핵심 개념

| 기능 | 하는 일 |
|---|---|
| 1차 캐시 | 같은 트랜잭션에서 같은 PK를 다시 찾으면 쿼리 없이 **같은 객체** |
| 지연 쓰기 | `persist()` 때가 아니라 flush·커밋 때 쿼리가 나간다 |
| 더티 체킹 | 조회 시 스냅샷을 떠 두고 커밋 때 비교해 바뀌었으면 UPDATE |

엔티티 상태는 비영속(`new`) → 영속(`persist`·`find`) → 준영속(`detach`·트랜잭션 종료) → 삭제(`remove`)로 바뀐다.

## 왜 그런가

- **의도하지 않은 UPDATE.** 영속 엔티티의 필드를 어느 계층에서든 바꾸면 `save()` 없이도 커밋 때 반영된다. "왜 update가 나가지?"의 답은 대부분 더티 체킹이다.
- **`LazyInitializationException`.** 트랜잭션이 끝난 뒤(컨트롤러·뷰) LAZY 연관에 접근하면 컨텍스트가 이미 닫혀 있다. 버그가 아니라 생존 범위를 어긴 것이다.
- **DTO는 경계다.** 두 사고 모두 Entity를 트랜잭션 밖으로 들고 나가서 생긴다. 서비스 안에서 DTO로 바꾸거나, `SELECT new ...DTO(...)` 프로젝션으로 처음부터 추적하지 않는 형태로 조회한다.
- `open-in-view`(기본 true)는 요청 끝까지 컨텍스트를 열어 Lazy 예외를 감추지만, 그동안 DB 연결을 붙잡는다.

## 요약

- 영속성 컨텍스트는 트랜잭션 범위에서 1차 캐시·지연 쓰기·더티 체킹을 한다.
- 영속 엔티티를 바꾸면 저장 호출 없이 UPDATE가 나가고, 범위 밖 LAZY 접근은 예외가 난다.
- Entity는 트랜잭션 안에, 밖으로는 DTO만.

관련 글: [JPA 조회 전략](/posts/jpa-query-strategies/) · [JPA N+1은 왜 생기고 어떻게 막나](/posts/jpa-n-plus-one/) · [외부 API 호출을 트랜잭션 밖으로](/posts/external-api-call-outside-transaction/)
{% endraw %}
