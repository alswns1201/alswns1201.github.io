---
title: "Redis Pub/Sub과 Stream은 무엇이 다른가 — 놓쳐도 되는 신호와 놓치면 안 되는 이벤트"
date: 2026-10-01
categories: [Redis]
---
{% raw %}

> 이 글이 답하는 질문: Redis로 여러 서버에 이벤트를 전달할 때 Pub/Sub과 Stream 중 무엇을 골라야 하고, 각각 무엇을 직접 챙겨야 하나?
>
> **한 줄 답:** Pub/Sub은 **저장 없는 방송**이라 놓쳐도 복구되는 신호에만, Stream은 **ACK 있는 로그**라 유실되면 안 되지만 Kafka까지는 과한 이벤트에 쓴다.

## 핵심 개념

| | Pub/Sub | Stream | (참고) Kafka |
|---|---|---|---|
| 비유 | 라디오 | 로그 | 디스크 로그 |
| 저장 | 안 함 | 메모리(길이 제한 직접) | 디스크 |
| 전달 보장 | 최대 한 번 | 최소 한 번(ACK 전까지 PEL에) | 최소 한 번 |
| 부하 분산 | 없음 | Consumer Group | Group + 파티션 |
| 늦게 붙은 소비자 | 과거 못 받음 | ID로 과거부터 | 오프셋으로 |

`PUBLISH`의 반환값은 "받은 구독자 수"다. 0이면 이미 버려졌다.

## 왜 그런가

- **Pub/Sub은 캐시 무효화·실시간 전달용이다.** 놓쳐도 TTL이 맞춰 주거나 원본이 DB에 있는 경우다. 느린 구독자는 버퍼 한도를 넘으면 끊기고, 키 만료 알림도 Pub/Sub이라 중요한 트리거로 쓰면 안 된다.
- **Stream은 같은 메시지가 두 번 올 수 있다.** 죽은 소비자의 PEL 메시지를 `XAUTOCLAIM`으로 다른 소비자가 가져가 재처리하니 소비 로직은 멱등해야 한다.
- **Stream은 직접 챙길 게 많다.** ACK와 상관없이 안 지우니 `MAXLEN ~`으로 제한하고, 계속 실패하는 메시지의 DLQ도 직접 만든다. Spring `StreamMessageListenerContainer`는 기본이 에러 시 구독 취소라 `cancelOnError(e -> false)`로 안 바꾸면 리스너가 조용히 멈춘다.
- **섞어 쓰기도 한다.** 채팅이면 메시지는 Stream(또는 DB)에, "새 메시지" 신호만 Pub/Sub으로. 신호를 놓치면 마지막 ID 이후를 Stream에서 다시 읽는다. 대용량·장기 보관·여러 팀 공유면 Kafka다.

## 요약

- Pub/Sub은 놓쳐도 복구되는 신호에만.
- Stream은 멱등 처리, 길이 제한, DLQ, `cancelOnError`를 직접 챙긴다.
- 규모·보관·공유 요구가 커지면 Kafka.

관련 글: [Kafka는 무엇을 보장하고 무엇을 정해야 하나](/posts/kafka-basics/) · [SSE](/posts/sse-server-sent-events/)
{% endraw %}
