---
title: "JPA 영속성 컨텍스트는 무엇이고, 왜 Entity를 트랜잭션 밖으로 내보내면 안 되나"
date: 2025-05-17
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 호출하지도 않은 UPDATE가 나가거나 `LazyInitializationException`이 나는 건 왜이고, 영속성 컨텍스트의 어떤 규칙 때문인가?

## 핵심 개념: 엔티티의 생존 범위 = 트랜잭션

영속성 컨텍스트는 엔티티를 추적하는 공간이고 **트랜잭션과 함께 생기고 사라진다.**

| 상태 | 뜻 |
|---|---|
| 비영속 | `new`만 한 상태 |
| 영속 | `persist()`·`find()`로 컨텍스트가 추적 중 |
| 준영속 | `detach()`나 트랜잭션 종료로 추적이 끊김 |
| 삭제 | `remove()`, 커밋 시 DELETE |

| 기능 | 하는 일 |
|---|---|
| 지연 쓰기 | `persist()` 시점이 아니라 flush·커밋 때 쿼리가 나간다 |
| 1차 캐시 | 같은 트랜잭션에서 같은 PK를 다시 찾으면 쿼리 없이 **같은 객체**(동일성 보장) |
| 더티 체킹 | 조회 시 스냅샷을 떠 두고 커밋 때 비교해 바뀌었으면 UPDATE |

## 왜 사고가 나나

**의도하지 않은 UPDATE.** 영속 상태 엔티티의 필드를 어느 계층에서든 건드리면 `save()`를 안 불러도 커밋 때 반영된다. "왜 update가 나가지?"의 답은 대부분 더티 체킹이다.

**`LazyInitializationException`.** LAZY 연관관계를 트랜잭션이 끝난 뒤(컨트롤러·뷰)에서 접근하면 컨텍스트가 이미 닫혀 있다. 버그라기보다 **생존 범위 원칙을 어긴 것**이다.

두 사고의 공통 원인은 **Entity를 트랜잭션 경계 밖으로 들고 나가는 것**이다. 그래서 DTO 변환은 "필요한 필드만 담기"가 아니라 Entity를 컨텍스트 안에 가두고 밖으로는 데이터만 내보내는 **경계**다. DTO 프로젝션으로 처음부터 관리 대상이 아닌 형태로 조회하는 것도 같은 이유다.

```java
@Query("SELECT new com.example.TodoDTO(t.mno, t.title) FROM TodoEntity t WHERE t.mno = :mno")
Optional<TodoDTO> getDTO(@Param("mno") Long mno);
```

참고로 Spring Boot의 `open-in-view`(기본 true)는 요청 끝까지 컨텍스트를 열어 두어 Lazy 예외를 감추지만, 그동안 DB 연결을 붙잡는다([외부 API 호출을 트랜잭션 밖으로](/posts/external-api-call-outside-transaction/)).

## 요약

- 영속성 컨텍스트는 트랜잭션 범위에서 엔티티를 추적하며 지연 쓰기·1차 캐시·더티 체킹을 한다.
- 영속 엔티티를 건드리면 저장 호출 없이 UPDATE가 나가고, 범위 밖에서 LAZY에 접근하면 예외가 난다.
- 그래서 Entity는 트랜잭션 안에 두고 밖으로는 DTO로 내보낸다.

관련 글: [JPA 조회 전략](/posts/jpa-query-strategies/) · [JPA N+1은 왜 생기고 어떻게 막나](/posts/jpa-n-plus-one/)
{% endraw %}
