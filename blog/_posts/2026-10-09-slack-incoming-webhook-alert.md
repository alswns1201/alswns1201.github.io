---
title: "Spring에서 Slack 알림을 보낼 때 무엇을 정해야 하나 — Incoming Webhook, 보낼 시점, 알림 폭주"
date: 2026-10-09
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 결제 실패나 DB 장애를 Slack 채널로 알리려면 어떤 연동 방식을 쓰고, 언제·어디서 보내야 본 로직을 해치지 않고 알림이 묻히지 않나?

## 핵심 개념: 정해진 채널에 알림만이면 Incoming Webhook

| 방식 | 필요한 것 | 언제 |
|---|---|---|
| **Incoming Webhook** | 웹훅 URL 하나 | 정해진 채널에 알림만 |
| Bot 토큰 + `chat.postMessage` | `xoxb-` 토큰, `chat:write` | 채널을 코드에서 고르거나 메시지 수정·삭제 |
| Bolt | 토큰 + 이벤트 수신 서버 | 슬래시 커맨드·버튼처럼 Slack → 우리 서버 |

Slack 앱에서 Incoming Webhooks를 켜고 채널을 골라 URL을 받으면, 하는 일은 `{"text":"..."}`를 그 URL에 POST하는 것뿐이다. 채널은 URL을 만들 때 정해지니 채널이 여럿이면 URL도 여럿 만든다. **URL만 있으면 누구나 그 채널에 보낼 수 있어** 비밀값처럼 환경변수로 둔다(Git에 올라가면 Slack이 무효화할 수 있다).

## 왜 이렇게 보내나

**알림 실패가 본 로직을 깨면 안 된다.** 별도 라이브러리 없이 `RestClient`로 보내고, 예외는 잡아서 로그만 남긴다. Slack이 응답하지 않을 때 오래 붙잡히지 않도록 연결·읽기 타임아웃을 몇 초로 짧게 건다.

**실패했을 때만, 트랜잭션 밖에서.** 성공까지 보내면 채널이 묻혀 정작 실패를 놓친다.

```java
public void pay(Long orderId, long amount) {          // Facade — 트랜잭션 밖
    try {
        paymentService.pay(orderId, amount);          // @Transactional
    } catch (Exception e) {
        slackNotifier.send("결제 실패: 주문 %d, 사유 %s".formatted(orderId, e.getMessage()));
        throw e;                                      // 원래 실패 처리는 그대로
    }
}
```

- `@Transactional` 메서드 안에서 잡으면 커밋 단계 실패(제약 조건 위반 등)는 못 잡는다. 밖에서 잡아야 **롤백까지 끝난 최종 실패**만 알린다.
- 알림을 보낸 뒤 예외를 다시 던진다. 알림은 알려 주기만 할 뿐 실패 응답·롤백을 바꾸지 않는다.
- 실패할 때만 호출되니 동기로 보내도 지연은 실패 요청에만 붙는다.

**오류 1건 = 알림 1건은 폭주한다.** 장애 중엔 수백 건이 쏟아져 아무도 안 읽고, 웹훅 전송 제한(429)에도 걸린다. 상태가 **바뀔 때만** 보낸다(정상 → 장애 1회, 장애 → 복구 1회). 알림 본문에 접속 정보·개인정보를 넣지 않는다.

**보기 좋게는 Block Kit.** `blocks`로 헤더·필드를 나눌 수 있고, 이때도 `text`는 모바일 푸시 문구로 쓰이니 같이 넣는다. 메시지 수정·삭제나 채널 선택이 필요해지면 Bot 토큰으로 넘어간다.

## 예시: DB 연결 장애 알림

DB 연결 장애를 다른 팀 알림으로 늦게 알아차린 일이 있은 뒤, 서비스 전용 알림 채널을 만들고 Incoming Webhook으로 DB 장애·복구 알림을 붙였다. 인스턴스마다 주기적으로 커넥션 풀에서 연결을 받아 점검하고, **일정 시간 이상 실패가 이어질 때만 장애 알림 1회, 회복되면 복구 알림 1회**를 보낸다. 본문에는 접속 정보를 넣지 않고, 점검 주기와 판정 시간은 설정으로 조정하게 했다.

## 요약

- 정해진 채널에 알림만이면 Incoming Webhook URL에 JSON을 POST하면 된다. URL은 비밀값이다.
- 알림은 트랜잭션 밖에서 최종 실패만 잡아 보내고, 알림 실패는 본 로직에 영향 없이 로그만 남긴다.
- 폭주를 막으려면 상태가 바뀔 때만 보낸다.

관련 글: [Prometheus와 Grafana로 Spring Boot 모니터링](/posts/prometheus-grafana-spring-boot-monitoring/) · [외부 API 호출을 DB 트랜잭션 밖으로 빼는 이유](/posts/external-api-call-outside-transaction/)
{% endraw %}
