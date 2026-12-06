---
title: "엔티티 변경 이력을 Spring Data Envers로 남길 때 — 동작 방식, '누가'의 기록, 치르는 비용"
date: 2025-10-08
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: "누가 언제 이 값을 바꿨나"를 Envers로 추적하면 내부에서 무엇이 일어나고, 어떤 경우엔 다른 방법을 써야 하나?

## 핵심 개념: 변경마다 그림자 테이블에 스냅샷

`@Audited` 엔티티는 변경될 때마다 원본과 별도로 `{table}_aud`에 그 시점 스냅샷이 쌓이고, 리비전 번호·시각은 `REVINFO`에 남는다. Hibernate 이벤트 리스너가 자동으로 하니 애플리케이션 코드는 그대로다.

| id | rev | revtype | name | pages |
|---|---|---|---|---|
| 1 | 1 | 0 (ADD) | Spring in Action | 350 |
| 1 | 2 | 1 (MOD) | Spring in Action | 400 |
| 1 | 4 | 2 (DEL) | NULL | NULL |

삭제도 이력이라 값이 NULL인 행으로 남는다. Repository가 `RevisionRepository<Book, Integer, Integer>`(엔티티 ID 타입, 리비전 번호 타입)를 상속하면 `findLastChangeRevision`, `findRevisions`, `findRevision(id, rev)`로 이력과 특정 시점 상태를 조회할 수 있다.

## 왜 이것들을 따로 챙겨야 하나

**"누가"는 기본으로 안 남는다.** `REVINFO`에는 번호와 시각뿐이다. `@RevisionEntity(UserRevisionListener.class)`로 리비전 엔티티를 직접 만들고, `RevisionListener.newRevision()`에서 `SecurityContextHolder`의 사용자를 채운다. 배치·비동기처럼 SecurityContext가 없는 경로를 위해 `system` 같은 기본값을 둔다.

**편리함의 비용이 세 가지다.**
- **쓰기 비용**: 변경마다 `_aud` 쓰기가 하나 더 붙는다. 초당 수백 번 갱신되는 상태값에 붙이면 눈에 띄게 느려진다. 이력이 정말 필요한 엔티티에만 붙인다.
- **저장 공간**: `_aud`는 지우지 않고 쌓이기만 해 원본보다 훨씬 커진다. 보관·아카이빙 정책이 필요하다.
- **완전 삭제 요구와 충돌**: 원본을 지워도 `_aud`엔 과거가 남는다. "지워진 것도 남긴다"가 Envers의 목적이라, 개인정보 파기 요구가 있는 도메인이면 보관 기간과 파기 정책부터 설계한다.

**다른 방법이 맞는 경우**
- 쓰기 처리량이 높은 테이블: 동기 이중 쓰기 대신 도메인 이벤트를 발행하고 별도 컨슈머가 이력을 기록한다.
- 이력이 곧 도메인인 경우(주문 상태 전이 등): 스냅샷이 아니라 상태 변화를 1급 데이터로 다루는 [이벤트 소싱](/posts/event-sourcing-reward-points/)이 맞다. Envers는 기존 CRUD 위에 감사 기능을 얹는 도구다.

## 요약

- Envers는 변경마다 `_aud` 테이블에 스냅샷을 남기고, 리비전 단위로 이력과 특정 시점을 조회하게 해 준다.
- "누가"는 리비전 엔티티와 리스너로 직접 채운다.
- 쓰기 비용·저장 공간·완전 삭제 충돌을 계산하고, 고처리량이나 이력이 핵심인 도메인엔 다른 방식을 쓴다.

관련 글: [ERP 회계 개념을 백엔드 패턴으로 읽기](/posts/erp-accounting-basics/)
{% endraw %}
