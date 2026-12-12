---
title: "서버가 브라우저에 먼저 알리려면 — SSE의 동작, WebSocket과의 차이, Spring 구현과 운영에서 막히는 곳"
date: 2026-11-14 10:00:00 +0900
categories: [네트워크]
redirect_from:
  - /posts/sse-popup-status-push/
  - /posts/streaming-response-body-vs-webflux/
---
{% raw %}

> 이 글이 답하는 질문: 서버에서 바뀐 일을 브라우저에 바로 알리려면 SSE가 어떻게 동작하고, Spring에서 어떻게 구현하며, 운영에서 어디가 막히나?
>
> **한 줄 답:** SSE는 **열어 둔 HTTP 응답에 정해진 텍스트 형식으로 이벤트를 흘리는** 단방향 푸시다. 이름 있는 이벤트는 이름이 틀리면 조용히 버려지고, 운영에선 프록시 버퍼링·유휴 타임아웃·다중 서버를 챙긴다.

## 핵심 개념

```
Content-Type: text/event-stream

event: order-updated
id: 1024
data: {"orderId":7,"status":"SHIPPED"}
                         ← 빈 줄 = 이벤트 하나의 끝
: ping                   ← 주석(연결 유지용)
```

| | 폴링 | SSE | WebSocket |
|---|---|---|---|
| 방향 | 클라이언트가 계속 물음 | 서버 → 클라이언트 | 양방향 |
| 재연결 | — | 브라우저 내장(`Last-Event-ID`) | 직접 구현 |
| 맞는 곳 | 드문 변경 | 알림, 진행률, 상태 변경 | 채팅, 게임 |

## 왜 그런가

- **`onmessage`는 이름 없는 이벤트만 받는다.** `event: order-updated`는 `addEventListener('order-updated')`로만 받고, 이름이 다르면 에러 없이 버려진다. `EventSource`는 커스텀 헤더를 못 붙여 인증은 보통 쿠키다.
- **MVC는 `SseEmitter`, 대규모 동시 연결은 WebFlux.** MVC는 스레드 풀이 연결 수 상한인데, Java 21 가상 스레드면 이 상한이 크게 는다.
- **운영에서 막히는 곳.** Nginx 버퍼링은 `X-Accel-Buffering: no`, 로드밸런서 유휴 타임아웃보다 짧게 `: ping`, 서버가 여러 대면 연결은 각 서버 메모리에 있으니 Redis Pub/Sub으로 모든 서버에 뿌린다.
- **커밋 뒤에 보내고, 이벤트엔 "다시 조회하라"만.** 커밋 전에 보내면 클라이언트가 옛 상태를 읽는다. 재연결 사이 놓친 이벤트도 연결 직후 한 번 조회하면 맞춰진다.

## 직접 해 본 것

- **상황:** 실무에서 PC 화면의 QR로 휴대폰 결제를 하는 흐름이 있었다. 내부 서버 → 내부 웹훅 → 외부용 서버 → SSE로 PC 화면에 "다시 조회하라"를 보내는 구조인데, 앱 결제가 끝나도 PC 화면이 멈춰 있었다.
- **판단:** 흐름을 따라가 보니 내부 서버가 보내는 이벤트 이름과 화면이 듣는 이름이 달라 조용히 버려지고 있었고, 중간 단계 실패 경로에는 이벤트가 아예 없었다. 이름을 맞추고, 실패 경로에도 커밋 이후 이벤트를 보내도록 내부 서버만 고쳐 다른 흐름에 영향이 없게 했다.
- **배운 것:** SSE 문제는 에러 로그가 안 남는다. 이벤트 이름은 한 곳에서 정의하고 계약으로 관리해야 한다.

## 요약

- SSE는 열어 둔 HTTP 응답의 단방향 푸시, 재연결은 브라우저가.
- 이름 있는 이벤트는 `addEventListener`로만, 틀리면 조용히 버려진다.
- 프록시 버퍼링·유휴 타임아웃·다중 서버·커밋 순서를 챙긴다.

관련 글: [Redis Pub/Sub과 Stream](/posts/redis-pubsub-vs-stream/) · [iframe으로 우리 화면 띄우기](/posts/iframe-embedding-frame-ancestors-cookies/)
{% endraw %}
