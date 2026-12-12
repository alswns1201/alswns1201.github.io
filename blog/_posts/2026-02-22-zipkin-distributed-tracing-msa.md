---
title: "MSA에서 traceId는 왜 서비스마다 끊기나 — Micrometer Tracing, Zipkin, 전파 계약"
date: 2026-02-22
categories: [개발 고민/설계]
---
{% raw %}

> 이 글이 답하는 질문: 여러 서비스를 거치는 요청 하나를 traceId로 이어 보려면 무엇을 설정해야 하고, 설정했는데도 서비스 경계에서 끊기는 건 왜인가?
>
> **한 줄 답:** 트레이스 **생성·전송**과 서비스 간 **전파**는 별개다. 익스포터를 붙여도 나가는 요청에 traceId를 싣는 건 클라이언트마다 따로 챙겨야 한다.

## 핵심 개념

| 역할 | Spring Boot 3 기준 |
|---|---|
| 트레이스 생성 | Micrometer Tracing (Sleuth는 제거됨) |
| 구현체 브리지 | `micrometer-tracing-bridge-brave` |
| Zipkin 전송 | `zipkin-reporter-brave`, `management.zipkin.tracing.endpoint` |
| 샘플링 | `management.tracing.sampling.probability` (운영에선 낮춤) |
| **나가는 요청에 traceId 싣기** | **클라이언트마다 따로** |

## 왜 그런가

- **전파가 안 되면 받는 쪽이 새 traceId를 만든다.** Zipkin에 데이터는 들어오니 되는 것처럼 보이지만 서비스마다 다른 트레이스다.
- **끊기는 곳은 정해져 있다.** OpenFeign은 `feign-micrometer`, `new RestTemplate()`·`WebClient.create()`는 Spring이 주입한 Builder로, `@Async`·직접 만든 풀은 `ContextPropagatingTaskDecorator`, Kafka·SQS는 메시지 헤더로 넘긴다.
- **확인은 대시보드가 아니라 로그로.** 호출을 주고받는 두 서비스 로그의 traceId를 직접 비교하는 게 가장 확실하다.

## 직접 해 본 것

- **상황:** 실습 MSA에 Zipkin을 붙이고 사용자 서비스에서 주문 서비스를 Feign으로 호출했더니 별개 트레이스로 잡혔다.
- **판단:** 두 서비스 로그의 traceId가 다른 걸 확인했고, Feign이 전파 계약을 몰랐던 게 원인이라 `feign-micrometer`를 추가했다.
- **배운 것:** "데이터가 들어온다"와 "이어진다"는 다르다. 경계마다 전파 담당이 누구인지 확인한다.

## 요약

- Boot 3는 Micrometer Tracing + Brave + Zipkin, 설정은 `management.tracing.*`.
- 생성·전송과 전파는 별개라 클라이언트마다 전파를 챙긴다.
- 두 서비스 로그의 traceId를 직접 비교한다.

관련 글: [외부 API 장애를 로그로 구분하려면](/posts/webclient-external-api-logging/) · [Spring HTTP 클라이언트는 무엇을 골라야 하나](/posts/spring-http-clients/)
{% endraw %}
