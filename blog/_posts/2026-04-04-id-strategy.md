---
title: "PK는 무엇으로 만들까 — AUTO_INCREMENT, UUID(v4·v7), Snowflake ID"
date: 2026-04-04 10:00:00 +0900
categories: [DB]
redirect_from:
  - /posts/uuid-vs-sequential-id/
  - /posts/snowflake-id-sharding-strategy/
---
{% raw %}

> 이 글이 답하는 질문: 테이블 PK를 순차 정수, UUID, Snowflake ID 중 무엇으로 만들어야 하고, 각각 성능·분산·노출에서 무엇을 치르나?

## 핵심 개념: "흩어짐"과 "정렬됨" 사이의 선택

| | AUTO_INCREMENT | UUID v4 | UUID v7 / ULID | Snowflake |
|---|---|---|---|---|
| 크기 | 8바이트 | 16바이트 | 16바이트 | 8바이트 (`BIGINT`) |
| 삽입 위치 | 항상 끝 | **무작위** | 대체로 끝(시간순) | 대체로 끝(시간순) |
| 여러 DB·서버에서 발급 | 충돌 → 중앙 발급 필요 | 충돌 없음 | 충돌 없음 | 노드 ID로 충돌 없음 |
| 추측 가능성 | 쉽게 추측(`/orders/1042` → 1041) | 불가 | 생성 시각이 드러남 | 생성 시각이 드러남 |

```
Snowflake 64비트 = | 1 부호 | 41 timestamp(ms) | 10 노드 ID | 12 순번 |
```

## 왜 이 차이가 중요한가

**InnoDB는 PK 순서로 데이터를 저장한다.** 무작위 UUID v4를 PK로 쓰면 새 행이 테이블 중간 아무 데나 끼어들어 페이지 분할이 잦아지고, 보조 인덱스마다 PK 값이 함께 저장되므로 16바이트(문자열이면 36바이트) PK가 **모든 인덱스를 키운다.** 시간순 ID(v7, Snowflake)는 뒤쪽에 쌓여 이 비용이 거의 없다.

**순차 ID는 분산에서 막힌다.** DB가 여러 대면 각자 1부터 세서 충돌하고, 막으려고 중앙 발급 서버를 두면 그게 병목이자 단일 장애점이다. UUID·Snowflake는 각 서버가 독립적으로 발급한다.

**Snowflake는 직접 챙길 게 있다.**
- 노드 ID가 겹치면 같은 ID가 나온다. Pod 번호 등으로 안전하게 할당한다.
- 서버 시계가 뒤로 가면(NTP 보정) 같은 ms·같은 순번이 재사용될 수 있다. 마지막 timestamp보다 과거면 대기하거나 예외를 낸다.
- 1ms에 4,096개를 넘으면 다음 ms까지 기다린다.

**외부 노출용 ID는 따로 생각한다.** v7·Snowflake는 앞부분이 생성 시각이라 "언제 만들어졌는지"가 드러나고, 순차 ID는 전체 물량까지 짐작된다. 내부 PK는 순차·시간순 ID로 두고, 외부에 보여 줄 식별자는 별도 UUID v4 칼럼으로 분리하는 절충이 흔하다. 대신 어느 ID로 어떤 쿼리를 짜는지 팀 규칙을 정해 둔다.

**저장 형식.** MySQL에서 UUID를 `CHAR(36)`로 두면 크고 느리다. `BINARY(16)`(`UUID_TO_BIN()`)으로 저장한다. PostgreSQL은 `uuid` 타입이 16바이트다.

## 요약

- 단일 DB·성능 우선이면 순차 ID, 여러 곳에서 발급해야 하면 시간순 ID(UUID v7·Snowflake). 무작위 v4 PK는 InnoDB에서 피한다.
- Snowflake는 노드 ID 할당, 시계 역행, ms당 순번 한계를 직접 다룬다.
- 외부에 노출할 ID는 추측·시각 노출을 따져 내부 PK와 분리할 수 있다.

관련 글: [데이터베이스 분산과 샤딩](/posts/db-sharding-basics/) · [MySQL 인덱스와 페이지네이션](/posts/mysql-index/)
{% endraw %}
