---
title: "DDL만 보고 1:1, 1:N, N:M을 어떻게 구분하나 — FK 위의 UNIQUE를 본다"
date: 2025-08-02
categories: [DB]
---
{% raw %}

> 이 글이 답하는 질문: 테이블 A의 PK가 테이블 B의 FK로 쓰일 때, DDL의 어느 부분을 보면 관계의 카디널리티를 알 수 있나?
>
> **한 줄 답:** FK는 "상대 테이블에 있다"는 것만 보장하고, **몇 번 참조될 수 있는지는 FK 위의 UNIQUE/PK가 정한다.** 그래서 FK가 아니라 FK 칼럼의 제약을 본다.

## 핵심 개념

| 관계 | DDL에서 보이는 것 | 예 |
|---|---|---|
| 1:N | FK만 있고 UNIQUE 없음 | `jwt_tokens.user_id` |
| 1:1 | FK **단일 칼럼**에 UNIQUE 또는 PK | `user_details.user_id`가 PK 겸 FK, 또는 `UNIQUE(user_id)` |
| N:M | 중간 테이블의 **복합 PK**, 각 칼럼이 서로 다른 테이블의 FK | `user_roles(user_id, role_id)` |

판단 순서: FK에 UNIQUE/PK가 없으면 1:N → 단일 칼럼에 있으면 1:1 → 서로 다른 FK의 조합이면 N:M.

## 왜 그런가

- **"PK = FK"는 1:1의 한 방법일 뿐이다.** 별도 PK에 FK UNIQUE만 걸어도 1:1이다. 기준은 항상 UNIQUE 여부다.
- **NULL 허용까지 본다.** 1:1의 FK가 NULL을 허용하면 선택적 1:1이다. JPA `@OneToOne(optional = ...)`가 여기서 갈려서, DDL을 안 보고 매핑하면 실제 제약과 엔티티가 어긋난다.
- **복합 PK가 다 N:M은 아니다.** 이력 테이블 `(user_id, version)`처럼 `version`이 다른 테이블을 참조하지 않으면 1:N을 시계열로 쪼갠 것이다.

## 요약

- FK는 참조 무결성만, 카디널리티는 그 위의 UNIQUE/PK가 정한다.
- 단일 칼럼 UNIQUE면 1:1, 없으면 1:N, 서로 다른 FK의 복합 PK면 N:M.
- 복합 PK라도 칼럼이 모두 FK가 아니면 N:M이 아니다.

관련 글: [요구사항 한 줄을 JPA 엔티티로 옮기는 순서](/posts/jpa-domain-design-thought-process/) · [JPA 엔티티 vs 값 객체](/posts/jpa-entity-vs-value-object/)
{% endraw %}
