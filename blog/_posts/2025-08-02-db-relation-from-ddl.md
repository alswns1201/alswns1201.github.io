---
title: "DDL만 보고 1:1, 1:N, N:M을 어떻게 구분하나 — FK 위의 UNIQUE를 본다"
date: 2025-08-02
categories: [DB]
---
{% raw %}

> 이 글이 답하는 질문: 테이블 A의 PK가 테이블 B의 FK로 쓰일 때, DDL의 어느 부분을 보면 관계의 카디널리티를 알 수 있나?

## 핵심 개념: FK는 "존재"를, UNIQUE는 "횟수"를 정한다

FK는 "이 값은 상대 테이블에 반드시 있다"는 참조 무결성만 보장하고, **몇 번 참조될 수 있는지**는 말하지 않는다. 횟수를 제한하는 건 UNIQUE(또는 PK)다. 그래서 관계는 FK 자체가 아니라 **FK 위에 얹힌 제약**이 정한다.

| 관계 | DDL에서 보이는 것 | 예 |
|---|---|---|
| 1:N | FK만 있고 UNIQUE 없음 (기본값) | `jwt_tokens.user_id` → 한 사용자가 토큰 여러 개 |
| 1:1 | FK **단일 칼럼**에 UNIQUE 또는 PK | `user_details.user_id`가 PK 겸 FK, 또는 별도 PK + `UNIQUE(user_id)` |
| N:M | 중간 테이블의 **복합 PK**, 각 칼럼이 서로 다른 테이블의 FK | `user_roles(user_id, role_id)` |

## 왜 이 기준으로 봐야 하나

**"PK = FK"는 1:1의 한 방법일 뿐이다.** 별도 PK를 두고 FK에 UNIQUE만 걸어도 1:1이다. 판별 기준은 항상 UNIQUE 여부지 "PK와 FK가 같은 칼럼인가"가 아니다.

**NULL 허용 여부까지 본다.** 1:1의 FK가 NULL을 허용하면 선택적 1:1, NOT NULL이면 필수 1:1이다. JPA로 옮기면 `@OneToOne(optional = true/false)`가 여기서 갈린다. DDL을 안 보고 매핑하면 실제 제약과 엔티티가 어긋난다.

**복합 PK가 다 N:M은 아니다.** 이력 테이블의 `(user_id, version)`처럼 `version`이 다른 테이블을 참조하지 않으면, N:M이 아니라 **1:N을 시계열로 쪼갠 것**이다. 복합 PK를 이루는 칼럼이 각각 서로 다른 테이블의 FK인지까지 확인한다.

**판단 순서**
1. FK 칼럼에 UNIQUE/PK가 있나? 없으면 1:N.
2. 있으면 단일 칼럼인가? 그렇다면 1:1.
3. 여러 칼럼 조합이고 각각 다른 테이블의 FK라면 N:M 중간 테이블.

## 요약

- FK는 참조 무결성만, 카디널리티는 그 위의 UNIQUE/PK가 정한다.
- 단일 칼럼 UNIQUE면 1:1(NULL 허용이면 선택적), 없으면 1:N, 서로 다른 FK의 복합 PK면 N:M.
- 복합 PK라도 칼럼이 모두 FK가 아니면 N:M이 아니다.

관련 글: [요구사항 한 줄을 JPA 엔티티로 옮기는 순서](/posts/jpa-domain-design-thought-process/) · [JPA N+1은 왜 생기고 어떻게 막나](/posts/jpa-n-plus-one/)
{% endraw %}
