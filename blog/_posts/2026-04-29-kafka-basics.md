---
title: "Kafka는 무엇을 보장하고 무엇을 정해야 하나 — 파티션, 오프셋, 복제, 그리고 Spring Kafka 설정"
date: 2026-04-29 10:00:00 +0900
categories: [Kafka]
redirect_from:
  - /posts/kafka-core-concepts/
  - /posts/kafka-topic-basics/
  - /posts/kafka-internal-availability/
  - /posts/kafka-zookeeper-vs-kraft/
  - /posts/kafka-concepts-and-internals/
  - /posts/kafka-setup-ec2/
  - /posts/kafka-producer-consumer-spring-boot/
  - /posts/kafka-setup-and-spring-boot/
---
{% raw %}

> 이 글이 답하는 질문: Kafka의 파티션·오프셋·복제가 각각 무엇을 보장하고, Spring에서 프로듀서·컨슈머를 붙일 때 어떤 값을 직접 정해야 하나?

## 핵심 개념: 지우지 않는 로그

일반 메시지 큐는 읽으면 지운다. Kafka는 **읽어도 지우지 않고** 보관 기간(retention)이 지나면 세그먼트 단위로 지운다. 나머지 개념은 전부 여기서 나온다.

```
토픽 order-events
 ├ 파티션 0: [0][1][2][3][4] ...   ← 순서는 파티션 안에서만 보장
 ├ 파티션 1: [0][1][2] ...
 └ 파티션 2: [0][1][2][3] ...
컨슈머 그룹 A(알림) ─ 각자 오프셋 관리 ─ 같은 메시지를 독립적으로 읽음
컨슈머 그룹 B(통계) ─┘
```

| 개념 | 보장/역할 | 직접 정할 것 |
|---|---|---|
| 파티션 | 병렬 처리 단위, 순서 보장 단위 | 개수(늘릴 수는 있어도 **줄일 수 없다**), 메시지 키 |
| 오프셋 | 그룹별로 "어디까지 읽었나" | 커밋 시점 |
| 컨슈머 그룹 | 그룹 안에서는 파티션을 나눠 처리, 그룹끼리는 독립 | 그룹 ID |
| 복제(리더/팔로워, ISR) | 브로커 장애 시 데이터 유지 | 복제 계수, `acks`, `min.insync.replicas` |

- 같은 키는 항상 같은 파티션으로 간다. **순서가 필요한 단위(주문 ID, 사용자 ID)를 키로** 준다. 키가 없으면 흩어져 순서가 깨진다.
- 한 그룹에서 동시에 일하는 컨슈머 수의 상한은 파티션 수다. 파티션 3개에 컨슈머 4대면 하나는 논다.
- 파티션을 늘리면 키 → 파티션 배정이 바뀌어 그 시점부터 같은 키의 순서가 깨질 수 있다. 처음에 넉넉히 정한다.

## 왜 이 값들을 직접 정해야 하나

**복제는 조건부 안전이다.** `acks=1`은 리더만 받으면 성공이라, 팔로워에 복제되기 전 리더가 죽으면 유실된다. `acks=all`도 `min.insync.replicas=1`이면 리더 혼자 남은 상태에서도 성공해 사실상 같다. **`acks=all` + `min.insync.replicas=2`(복제 계수 3)** 여야 "최소 두 곳에 기록된 뒤 성공"이 된다.

**프로듀서 전송 실패는 기본으로 조용하다.** `kafkaTemplate.send()`는 비동기라 반환값을 버리면 실패를 모른다. 결과 콜백에서 실패를 로그·알림으로 남긴다. 직렬화는 매번 `new ObjectMapper()` 대신 `JsonSerializer`를 설정에 둔다.

**컨슈머 커밋과 실패 처리를 알고 쓴다.** Spring Kafka는 Kafka 자동 커밋을 끄고, 리스너가 정상 종료한 뒤 컨테이너가 커밋한다. 대신 리스너가 예외를 던지면 기본 `DefaultErrorHandler`가 몇 번(기본 9회) 재시도한 뒤 **로그만 남기고 건너뛴다.** 형식 오류는 재시도하지 않게, 끝내 실패한 메시지는 DLT 토픽으로 보내게 바꾼다.

```java
@Bean
DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> t) {
    DefaultErrorHandler h = new DefaultErrorHandler(new DeadLetterPublishingRecoverer(t), new ExponentialBackOff(1_000L, 2.0));
    h.addNotRetryableExceptions(JsonProcessingException.class);
    return h;
}
```

전달 보장은 **최소 한 번**이다. 처리 후 커밋 전에 죽으면 같은 메시지가 다시 온다. 이메일 발송처럼 부수 효과가 있으면 메시지 키로 멱등 처리한다. `auto-offset-reset=earliest`로 새 그룹을 운영에 붙이면 과거 메시지를 전부 다시 처리하니 주의한다.

**ZooKeeper는 이제 없다.** Kafka 4.0부터 KRaft(내장 Raft 합의)만 남았다. 로컬 실습에서는 `PROCESS_ROLES=controller,broker` 단일 노드로 띄우고, 클라우드에서는 `advertised.listeners`를 외부에서 닿는 주소로 바꿔야 한다. 클라이언트는 받은 메타데이터의 주소로 다시 접속하므로, `localhost`로 남겨 두면 첫 연결만 되고 송수신이 실패한다. 브로커 1대·복제 계수 1은 학습용이다.

## 요약

- Kafka는 지우지 않는 로그다. 순서는 파티션 안에서만, 병렬도는 파티션 수까지. 키와 파티션 수는 처음에 정한다.
- 유실을 막으려면 `acks=all` + `min.insync.replicas=2`, 전송 실패는 콜백으로 확인한다.
- Spring Kafka 기본 에러 처리는 재시도 후 건너뛰기다. DLT와 멱등 처리를 직접 붙인다.

관련 글: [Kafka Connect로 DB 파이프라인 구성하기](/posts/kafka-connect-pipeline/) · [큐 컨슈머는 재시도를 언제까지 해야 할까](/posts/queue-consumer-retry-limits/)
{% endraw %}
