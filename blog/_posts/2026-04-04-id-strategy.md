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
>
> **한 줄 답:** 단일 DB면 순차 ID, 여러 곳에서 발급해야 하면 **시간순 ID(UUID v7·Snowflake)**. 무작위 UUID v4를 InnoDB PK로 쓰면 인덱스가 커지고 삽입이 느려진다.

## 핵심 개념

| | AUTO_INCREMENT | UUID v4 | UUID v7 / ULID | Snowflake |
|---|---|---|---|---|
| 크기 | 8바이트 | 16바이트 | 16바이트 | 8바이트 |
| 삽입 위치 | 항상 끝 | **무작위** | 대체로 끝 | 대체로 끝 |
| 여러 곳에서 발급 | 충돌 → 중앙 발급 | 충돌 없음 | 충돌 없음 | 노드 ID로 충돌 없음 |
| 추측 가능성 | 쉬움 | 불가 | 생성 시각 드러남 | 생성 시각 드러남 |

```
Snowflake 64비트 = | 1 부호 | 41 timestamp(ms) | 10 노드 ID | 12 순번 |
```

## 왜 그런가

- **InnoDB는 PK 순서로 저장한다.** 무작위 v4는 새 행이 중간 아무 데나 끼어 페이지 분할이 잦고, 보조 인덱스마다 PK가 함께 저장돼 모든 인덱스를 키운다. 시간순 ID는 뒤에 쌓여 이 비용이 거의 없다.
- **순차 ID는 분산에서 막힌다.** DB마다 1부터 세서 충돌하고, 중앙 발급 서버는 병목이자 단일 장애점이다.
- **Snowflake는 직접 챙길 게 셋이다.** 노드 ID가 겹치면 같은 ID, 시계가 뒤로 가면(NTP 보정) 순번 재사용, 1ms에 4,096개를 넘으면 대기.
- **외부 노출 ID는 따로 생각한다.** 순차 ID는 물량이, 시간순 ID는 생성 시각이 드러난다. 내부 PK와 외부 공개용 UUID v4 칼럼을 분리하는 절충이 흔하다. MySQL에서 UUID는 `CHAR(36)`이 아니라 `BINARY(16)`으로 저장한다.

## 요약

- 단일 DB는 순차 ID, 분산 발급은 시간순 ID. 무작위 v4 PK는 피한다.
- Snowflake는 노드 ID, 시계 역행, ms당 한계를 다룬다.
- 외부 노출 ID는 내부 PK와 분리할 수 있다.

관련 글: [데이터베이스 분산과 샤딩](/posts/db-sharding-basics/) · [MySQL 인덱스와 페이지네이션](/posts/mysql-index/)
{% endraw %}
