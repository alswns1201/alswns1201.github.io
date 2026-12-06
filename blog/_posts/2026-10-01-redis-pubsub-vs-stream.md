---
title: "Redis Pub/Sub과 Stream은 무엇이 다른가 — 놓쳐도 되는 신호와 놓치면 안 되는 이벤트"
date: 2026-10-01
categories: [Redis]
---
{% raw %}

> 이 글이 답하는 질문: Redis로 여러 서버에 이벤트를 전달할 때 Pub/Sub과 Stream 중 무엇을 골라야 하고, 각각 무엇을 직접 챙겨야 하나?

## 핵심 개념: 방송 vs 로그

| | Pub/Sub | Stream | (참고) Kafka |
|---|---|---|---|
| 비유 | 라디오 — 지금 듣는 사람에게만 | 로그 — 쌓아 두고 어디까지 읽었는지 추적 | 디스크 기반 로그 |
| 저장 | 안 함 | 메모리(길이 제한 직접) | 디스크(보관 기간) |
| 전달 보장 | 최대 한 번 — 그 순간 연결이 없으면 사라짐 | 최소 한 번 — ACK 전까지 PEL에 남음 | 최소 한 번 |
| 부하 분산 | 없음(모든 구독자가 받음) | Consumer Group | Consumer Group + 파티션 |
| 늦게 붙은 소비자 | 과거 못 받음 | ID로 과거부터 읽기 가능 | 오프셋으로 재처리 |

`PUBLISH`의 반환값은 "받은 구독자 수"다. 0이면 그 메시지는 이미 버려졌다.

## 왜 이렇게 고르나

**Pub/Sub은 놓쳐도 스스로 복구되는 신호에 쓴다.**
- 서버마다 둔 로컬 캐시 무효화: 놓쳐도 짧은 TTL이 결국 맞춰 준다. **커밋 이후에** 발행해야 다른 서버가 지우고 다시 읽을 때 새 값을 읽는다.
- 여러 서버에 붙은 WebSocket·SSE 연결로 실시간 전달: 원본은 DB에 두고 Pub/Sub은 전달만 한다.
- 느린 구독자는 출력 버퍼 한도를 넘으면 Redis가 끊고, 그동안의 메시지는 사라진다. 키 만료 이벤트(keyspace notification)도 Pub/Sub이라 결제 만료 같은 중요한 트리거로 쓰면 안 된다.

**Stream은 유실되면 안 되지만 Kafka까지는 과한 이벤트에 쓴다.**

```
XADD stream:order MAXLEN ~ 100000 * orderId 1001 status PAID
XREADGROUP GROUP notify c1 COUNT 10 BLOCK 2000 STREAMS stream:order >
XACK stream:order notify <id>
XAUTOCLAIM stream:order notify c2 60000 0-0      # 오래 처리 안 된 메시지 회수
```

- 같은 그룹 안에서는 한 소비자에게만, 다른 그룹은 각자 전부 받는다(알림 그룹, 통계 그룹).
- 받았지만 ACK 안 한 메시지는 PEL(Pending Entries List)에 남는다. 소비자가 죽으면 다른 소비자가 `XAUTOCLAIM`으로 가져가 재처리한다. 그래서 **같은 메시지가 두 번 처리될 수 있다** — 소비 로직은 멱등해야 한다.
- 직접 챙길 것: Stream은 ACK와 상관없이 안 지운다 → `MAXLEN ~`으로 길이를 제한한다(아직 처리 안 된 메시지도 잘릴 수 있다). 계속 실패하는 메시지는 전달 횟수를 보고 DLQ 스트림으로 옮기는 로직을 직접 만든다. Redis가 해 주지 않는다.
- Spring `StreamMessageListenerContainer`의 기본값은 에러가 나면 구독을 취소한다. `cancelOnError(e -> false)`로 바꾸지 않으면 **리스너가 조용히 멈춘다.**

**대용량·장기 보관·여러 팀 공유라면 Kafka다.** Stream도 결국 메모리에 있는 키라서 재시작·페일오버 때 최근 데이터가 사라질 수 있다.

둘을 섞기도 한다. 채팅이라면 메시지는 Stream(또는 DB)에 저장하고, 다른 서버의 사용자에게 "새 메시지" 신호만 Pub/Sub으로 보낸다. 신호를 놓친 클라이언트는 마지막으로 받은 ID 이후를 Stream에서 다시 읽는다.

## 요약

- Pub/Sub은 저장·ACK 없는 방송이다. 캐시 무효화·실시간 전달처럼 놓쳐도 복구되는 곳에만 쓴다.
- Stream은 Consumer Group·PEL·ACK로 최소 한 번 전달을 준다. 멱등 처리, 길이 제한, DLQ, `cancelOnError`를 직접 챙긴다.
- 규모·보관·공유 요구가 커지면 Kafka로 간다.

관련 글: [Kafka는 무엇을 보장하고 무엇을 정해야 하나](/posts/kafka-basics/) · [서버가 브라우저에 먼저 알리려면 — SSE](/posts/sse-server-sent-events/)
{% endraw %}
