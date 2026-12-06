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

## 핵심 개념: 끝나지 않는 HTTP 응답

SSE는 새 프로토콜이 아니라 **HTTP 응답 하나를 열어 둔 채 정해진 텍스트 형식으로 조금씩 쓰는 것**이다.

```
Content-Type: text/event-stream

event: order-updated
id: 1024
data: {"orderId":7,"status":"SHIPPED"}
                                     ← 빈 줄 = 이벤트 하나의 끝
: ping                               ← 주석(연결 유지용)
```

| | 폴링 | SSE | WebSocket |
|---|---|---|---|
| 방향 | 클라이언트가 계속 물음 | 서버 → 클라이언트 | 양방향 |
| 프로토콜 | HTTP | 일반 HTTP | 별도(Upgrade) |
| 재연결 | — | 브라우저 내장(`Last-Event-ID`) | 직접 구현 |
| 맞는 곳 | 드문 변경 | 알림, 진행률, 상태 변경, LLM 스트리밍 | 채팅, 게임처럼 양쪽이 자주 말함 |

브라우저 `EventSource`의 함정이 하나 있다. `onmessage`는 이름 없는 이벤트만 받고, `event: order-updated`는 `addEventListener('order-updated')`로만 받는다. **이름이 틀리면 에러 없이 버려진다.** 그리고 `EventSource`는 `Authorization` 같은 커스텀 헤더를 못 붙여서 인증은 보통 쿠키로 한다.

## Spring에서 어떻게 보내나

| 방식 | 스레드 | 맞는 곳 |
|---|---|---|
| `SseEmitter` (MVC) | 요청 스레드는 반환, 보낼 때만 씀 | MVC 프로젝트의 SSE. 형식을 대신 맞춰 줌 |
| `StreamingResponseBody` (MVC) | 실행기 스레드 하나가 스트림 끝까지 붙잡음 | 파일·로그처럼 직접 써 내려가는 스트림. SSE면 `data:`·빈 줄을 직접 맞춰야 함 |
| `Flux<ServerSentEvent>` (WebFlux) | 이벤트 루프, 백프레셔 | 동시 연결이 아주 많을 때 |

MVC 방식은 느린 클라이언트가 스레드를 붙잡으므로 동시 연결 수의 상한이 스레드 풀이다. Java 21 가상 스레드를 켜면 이 상한이 크게 늘어 MVC로도 충분한 경우가 많다.

## 운영에서 막히는 곳

1. **프록시 버퍼링**: Nginx가 응답을 모아서 보내면 이벤트가 늦게 온다. `X-Accel-Buffering: no`.
2. **유휴 타임아웃**: 로드밸런서가 조용한 연결을 끊는다. 그보다 짧게 `: ping`을 보낸다.
3. **서버가 여러 대**: 연결 목록은 그 서버 메모리에 있다. 이벤트가 다른 서버에서 생기면 아무에게도 안 간다. Redis Pub/Sub 같은 브로커로 모든 서버에 뿌리고, 각자 자기 연결에만 보낸다.
4. **커밋 전에 보내지 않는다**: 클라이언트가 이벤트를 받고 조회했는데 아직 커밋 전이면 옛 상태를 본다. `AFTER_COMMIT`에서 보낸다.
5. **놓친 이벤트**: 재연결 사이에 지나간 이벤트는 `id`로 다시 보내거나, 연결 직후 한 번 조회한다. 상태가 중요하면 이벤트엔 "다시 조회하라" 신호만 싣는다.

## 예시: 다른 기기에서 끝난 결제를 PC 화면에 알리기

PC 결제 팝업에 QR을 띄우고 사용자가 휴대폰 앱으로 결제하는 흐름에서, 내부 서버가 내부 웹훅으로 외부용 서버에 알리고 외부용 서버가 팝업과의 SSE로 "다시 조회하라" 신호를 보내는 구조였다. 앱으로 결제를 끝냈는데 팝업이 QR에 멈추는 문제를 추적해 보니, **내부 서버가 보내는 이벤트 이름과 팝업이 듣는 이름이 달라** 팝업이 이벤트를 조용히 버리고 있었다. 이 흐름은 팝업의 조회 시점에 다음 처리(승인)가 이어지는 구조라 처리 자체가 멈췄다. 이름을 맞추고, 중간 단계 실패 경로에도 이벤트를 추가하고, 커밋 이후에 보내도록 내부 서버만 고쳐 다른 결제 흐름에 영향 없이 해결했다.

## 요약

- SSE는 열어 둔 HTTP 응답에 `text/event-stream` 형식으로 이벤트를 흘리는 단방향 푸시다. 재연결은 브라우저가 해 준다.
- 이름 있는 이벤트는 `addEventListener`로만 받고, 틀리면 조용히 버려진다. 이름은 한 곳에서 정의한다.
- MVC는 SseEmitter, 대규모 동시 연결은 WebFlux. 프록시 버퍼링·유휴 타임아웃·다중 서버·커밋 순서를 챙긴다.

관련 글: [Redis Pub/Sub과 Stream](/posts/redis-pubsub-vs-stream/) · [다른 사이트 안에 우리 화면을 iframe으로 띄울 때](/posts/iframe-embedding-frame-ancestors-cookies/)
{% endraw %}
