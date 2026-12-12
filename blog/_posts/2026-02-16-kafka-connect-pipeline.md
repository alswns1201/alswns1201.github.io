---
title: "Kafka Connect로 DB 파이프라인을 만들 때 무엇을 판단해야 하나 — JDBC 폴링, Sink 옵션, CDC"
date: 2026-02-16
categories: [Kafka]
---
{% raw %}

> 이 글이 답하는 질문: DB ↔ Kafka 동기화를 코드 대신 Kafka Connect 설정으로 만들 때, 어떤 변경은 잡히고 어떤 건 놓치며, 어떤 옵션이 운영 위험을 지고 있나?
>
> **한 줄 답:** JDBC 폴링은 원리상 **DELETE를 못 잡고**, 삭제까지 필요하면 DB 로그를 읽는 CDC(Debezium)다. Sink 옵션은 각각 DDL 권한·덮어쓰기·삭제 전파라는 운영 정책이다.

## 핵심 개념

```
Source DB ─[Source Connector]─▶ Kafka Topic ─[Sink Connector]─▶ Target DB
```

| Source 방식 | 감지하는 것 | 놓치는 것 |
|---|---|---|
| JDBC `incrementing` | PK가 커진 행 = INSERT | UPDATE, DELETE |
| JDBC `timestamp+incrementing` | `updated_at`이 바뀐 행 | DELETE, `updated_at`을 안 바꾼 수정 |
| **CDC (Debezium)** | binlog로 INSERT·UPDATE·DELETE 전부 | — (대신 로그 권한·운영 부담) |

## 왜 그런가

- **지워진 행은 SELECT에 안 나온다.** 그래서 폴링은 DELETE를 못 잡는다. CDC는 DB가 복제용으로 이미 쓰는 로그를 구독하는 거라 추가 부하도 적다.
- **`auto.create`/`auto.evolve`는 파이프라인에 DDL 권한을 준다.** 프로듀서의 스키마 실수가 운영 테이블 변경으로 번진다. 운영에서는 끄고 마이그레이션으로 관리한다.
- **`upsert` + `pk.fields`는 중복을 흡수하지만 유일성이 전제다.** Connect는 최소 한 번 전달이라 중복이 온다. `pk.fields`가 실제로 유일하지 않으면 다른 데이터를 조용히 덮어쓴다. `delete.enabled: false`면 지운 행이 Target에 남는다.
- **저장을 Connect에 맡기면 실패가 응답에 안 보인다.** 태스크가 `FAILED`로 멈추면 그 뒤가 전부 안 들어가니 `/connectors/{name}/status`를 모니터링한다.

## 직접 해 본 것

- **상황:** 실습 MSA에서 서비스마다 물고 있던 H2를 걷어 내고 하나의 MariaDB로 모으려 했다.
- **판단:** 주문 서비스는 Kafka에 발행만 하고 JDBC Sink가 upsert하게 했다. `incrementing` Source로 다른 테이블도 흘려 봤다.
- **배운 것:** 수정·삭제가 토픽에 전혀 안 나오는 걸 직접 보고, "CDC가 좋다"가 아니라 "DELETE가 필요한가, 로그 권한이 있는가"로 고른다는 기준을 세웠다.

## 요약

- JDBC 폴링은 DELETE를 못 잡는다. 삭제까지 필요하면 CDC.
- `auto.evolve`는 DDL 권한, `upsert`는 유일성 전제, `delete.enabled`는 삭제 전파 여부다.
- 커넥터·태스크 상태를 모니터링한다.

관련 글: [Kafka는 무엇을 보장하고 무엇을 정해야 하나](/posts/kafka-basics/) · [MariaDB와 Elasticsearch 이관](/posts/mariadb-elasticsearch-server-migration/)
{% endraw %}
