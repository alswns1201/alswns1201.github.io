---
title: "엔티티 변경 이력을 Spring Data Envers로 남길 때 — 동작 방식, '누가'의 기록, 치르는 비용"
date: 2025-10-08
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: "누가 언제 이 값을 바꿨나"를 Envers로 추적하면 내부에서 무엇이 일어나고, 어떤 경우엔 다른 방법을 써야 하나?
>
> **한 줄 답:** 변경마다 `{table}_aud` 그림자 테이블에 스냅샷을 쌓는다. 코드는 그대로지만 **쓰기 비용·저장 공간·완전 삭제 충돌**을 치르고, "누가"는 직접 채워야 한다.

## 핵심 개념

| id | rev | revtype | name | pages |
|---|---|---|---|---|
| 1 | 1 | 0 (ADD) | Spring in Action | 350 |
| 1 | 2 | 1 (MOD) | Spring in Action | 400 |
| 1 | 4 | 2 (DEL) | NULL | NULL |

`@Audited`를 붙이면 Hibernate 이벤트 리스너가 이 행을 자동으로 쌓고, 리비전 번호·시각은 `REVINFO`에 남는다. `RevisionRepository`를 상속하면 `findRevisions`, `findRevision(id, rev)`로 특정 시점 상태를 조회한다.

## 왜 그런가

- **"누가"는 기본으로 안 남는다.** `@RevisionEntity`로 리비전 엔티티를 만들고 `RevisionListener.newRevision()`에서 `SecurityContextHolder`의 사용자를 채운다. 배치처럼 사용자가 없는 경로엔 `system` 같은 기본값을 둔다.
- **쓰기가 두 배다.** 초당 수백 번 바뀌는 상태값에 붙이면 느려진다. 이력이 정말 필요한 엔티티에만 붙인다.
- **`_aud`는 쌓이기만 한다.** 보관·아카이빙 정책이 필요하고, 원본을 지워도 과거가 남으니 개인정보 파기 요구와 충돌한다.
- **다른 방법이 맞는 경우:** 쓰기량이 많으면 도메인 이벤트를 발행해 별도 컨슈머가 기록하고, 이력 자체가 도메인이면 [이벤트 소싱](/posts/event-sourcing-reward-points/)이 맞다. Envers는 기존 CRUD 위에 감사를 얹는 도구다.

## 요약

- Envers는 변경마다 `_aud`에 스냅샷을 남기고 리비전 단위로 조회하게 해 준다.
- "누가"는 리비전 엔티티와 리스너로 직접 채운다.
- 쓰기 비용·저장 공간·완전 삭제 충돌을 계산하고, 맞지 않으면 이벤트 기반으로 간다.

관련 글: [ERP 회계 개념을 백엔드 패턴으로 읽기](/posts/erp-accounting-basics/)
{% endraw %}
