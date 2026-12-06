---
title: "Kafka Connect로 DB 파이프라인을 만들 때 무엇을 판단해야 하나 — JDBC 폴링, Sink 옵션, CDC"
date: 2026-02-16
categories: [Kafka]
---
{% raw %}

> 이 글이 답하는 질문: DB ↔ Kafka 동기화를 코드 대신 Kafka Connect 설정으로 만들 때, 어떤 변경은 잡히고 어떤 건 놓치며, 어떤 옵션이 운영 위험을 지고 있나?

## 핵심 개념: Source는 DB → Kafka, Sink는 Kafka → DB

```
Source DB ─[Source Connector]─▶ Kafka Topic ─[Sink Connector]─▶ Target DB
```

Kafka Connect는 별도 프로세스(컨테이너)로 뜨고, 어떤 커넥터가 어디까지 읽었는지를 Kafka 안의 관리용 토픽(configs·offsets·status)에 저장한다. 커넥터는 REST(`POST /connectors`)로 등록하며, JDBC 커넥터는 프로토콜 어댑터일 뿐이라 DB별 드라이버 jar를 따로 넣어야 한다.

| Source 방식 | 감지하는 것 | 놓치는 것 |
|---|---|---|
| JDBC `incrementing` | PK가 이전 최댓값보다 큰 행 = **INSERT** | UPDATE, DELETE |
| JDBC `timestamp+incrementing` | `updated_at`이 바뀐 행 = INSERT + UPDATE | DELETE, `updated_at`을 안 바꾼 수정(배치·수동 SQL) |
| **CDC (Debezium)** | DB 로그(binlog)를 읽어 INSERT·UPDATE·DELETE 전부, 수정 전/후 값까지 | — (대신 로그 접근 권한과 운영 부담) |

폴링은 SELECT를 반복하니 DB 부하가 있고, 지워진 행은 SELECT에 안 나오니 **DELETE는 원리상 못 잡는다.** CDC는 DB가 복제를 위해 이미 쓰는 로그를 하나 더 구독하는 것이라 추가 부하가 거의 없다.

## 왜 옵션 하나하나가 운영 정책인가

| Sink 옵션 | 지고 있는 위험 |
|---|---|
| `auto.create` / `auto.evolve` | 파이프라인이 **운영 DB에 DDL을 실행할 권한**을 갖는다. 프로듀서 쪽 스키마 실수가 그대로 테이블 변경으로 전파된다. 운영에서는 끄고 마이그레이션 절차로 관리 |
| `insert.mode: upsert` + `pk.mode`·`pk.fields` | Connect는 최소 한 번 전달이라 중복이 온다. `insert`면 PK 충돌로 파이프라인이 멈추고, `upsert`면 멱등하게 흡수한다. 단 `pk.fields`가 실제로 유일하지 않으면 **다른 데이터를 조용히 덮어쓴다** |
| `delete.enabled: false` | Source에서 지운 행이 Target에 남는다. 삭제 전파는 tombstone(값이 null인 메시지)과 Source 쪽 설정이 함께 필요. 팀 전체가 "삭제는 동기화 안 됨"을 알아야 한다 |

Sink가 메시지를 컬럼에 매핑하려면 JSON에 `schema`와 `payload`가 함께 있어야 한다(JsonConverter 기준).

**애플리케이션이 직접 저장하지 않고 Connect에 맡기면** 서비스는 이벤트 발행만 책임지고, 저장 대상 DB를 바꾸거나 늘릴 때 설정만 바꾸면 된다. 대신 저장이 비동기라 **실패를 응답에서 알 수 없다.** 태스크가 `FAILED`로 멈추면 그 뒤 메시지가 전혀 반영되지 않으니 `GET /connectors/{name}/status`를 모니터링해야 동기화가 조용히 멈춘 채 방치되지 않는다.

**고르는 기준**은 "CDC가 더 좋다"가 아니라 두 가지다. DELETE를 감지해야 하는가, DB 로그에 접근할 수 있는 환경인가. 새로 쌓이는 데이터만 필요하거나 로그 권한을 못 받으면 JDBC, 실시간 동기화·삭제 전파·순서가 중요하면 CDC.

## 예시

실습 MSA에서 서비스마다 각자 물고 있던 H2를 걷어 내고, 주문 서비스는 Kafka에 발행만 하고 JDBC Sink Connector가 하나의 MariaDB에 upsert하도록 바꿔 봤다. `incrementing` Source로 다른 테이블을 토픽에 흘리면서, 수정·삭제가 토픽에 전혀 반영되지 않는 것을 확인하고 위 비교를 정리했다.

## 요약

- JDBC 폴링은 incrementing이면 INSERT만, timestamp를 더해도 DELETE는 못 잡는다. 삭제까지 필요하면 CDC.
- `auto.evolve`는 DDL 권한, `upsert`+`pk`는 중복 흡수(단 유일성 전제), `delete.enabled`는 삭제 전파 여부다. 켜기 전에 책임자를 정한다.
- 저장을 Connect에 맡기면 실패가 비동기가 되니 커넥터·태스크 상태를 모니터링한다.

관련 글: [Kafka는 무엇을 보장하고 무엇을 정해야 하나](/posts/kafka-basics/)
{% endraw %}
