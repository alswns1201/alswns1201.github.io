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
>
> **한 줄 답:** Kafka는 **읽어도 지우지 않는 로그**다. 순서는 파티션 안에서만, 유실 방지는 `acks=all` + `min.insync.replicas=2`일 때만이고, Spring Kafka 기본 에러 처리는 "재시도 후 건너뛰기"라 DLT를 직접 붙여야 한다.

## 핵심 개념

```
토픽 order-events
 ├ 파티션 0: [0][1][2][3] ...   ← 순서는 파티션 안에서만
 ├ 파티션 1: [0][1][2] ...
 └ 파티션 2: [0][1] ...
컨슈머 그룹 A(알림), B(통계) ─ 각자 오프셋 ─ 같은 메시지를 독립적으로 읽음
```

| 개념 | 보장 | 직접 정할 것 |
|---|---|---|
| 파티션 | 병렬·순서 단위 | 개수(줄일 수 없다), 메시지 키 |
| 오프셋 | 그룹별 읽은 위치 | 커밋 시점 |
| 복제(ISR) | 브로커 장애 시 유지 | 복제 계수, `acks`, `min.insync.replicas` |

## 왜 그런가

- **순서가 필요한 단위를 키로 준다.** 같은 키는 같은 파티션으로 간다. 파티션을 나중에 늘리면 키 배정이 바뀌어 순서가 깨질 수 있으니 처음에 넉넉히 정한다. 한 그룹의 동시 컨슈머 수 상한은 파티션 수다.
- **복제는 조건부 안전이다.** `acks=1`은 리더만 받으면 성공이라 복제 전 리더가 죽으면 유실된다. `acks=all`도 `min.insync.replicas=1`이면 같다. 복제 계수 3 + `min.insync.replicas=2`여야 "두 곳에 기록된 뒤 성공"이다.
- **`send()` 실패는 조용하다.** 비동기라 결과를 버리면 실패를 모른다. 콜백에서 로그·알림을 남긴다.
- **기본 `DefaultErrorHandler`는 9번 재시도 후 로그만 남기고 건너뛴다.** `DeadLetterPublishingRecoverer`로 DLT에 보내고, 형식 오류는 `addNotRetryableExceptions`로 재시도하지 않게 한다. 전달은 최소 한 번이라 부수 효과는 키로 멱등 처리한다.

Kafka 4.0부터 ZooKeeper 없이 KRaft만 남았다. 클라우드에서는 `advertised.listeners`를 외부 주소로 바꿔야 첫 연결 뒤 송수신이 된다.

## 요약

- 순서는 파티션 안에서만, 키와 파티션 수는 처음에 정한다.
- 유실 방지는 `acks=all` + `min.insync.replicas=2`, 전송 실패는 콜백으로.
- 기본 에러 처리는 건너뛰기다. DLT와 멱등 처리를 붙인다.

관련 글: [Kafka Connect로 DB 파이프라인 구성하기](/posts/kafka-connect-pipeline/) · [큐 컨슈머는 재시도를 언제까지 해야 할까](/posts/queue-consumer-retry-limits/)
{% endraw %}
