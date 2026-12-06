---
title: "MSA에서 traceId는 왜 서비스마다 끊기나 — Micrometer Tracing, Zipkin, 전파 계약"
date: 2026-02-22
categories: [개발 고민/설계]
---
{% raw %}

> 이 글이 답하는 질문: 여러 서비스를 거치는 요청 하나를 traceId로 이어 보려면 무엇을 설정해야 하고, 설정했는데도 서비스 경계에서 끊기는 건 왜인가?

## 핵심 개념: 생성·전송과 전파는 별개다

요청 하나에 traceId를 붙이고 거쳐 가는 모든 서비스가 같은 값을 남기면 흐름이 이어진다. Zipkin은 그 트레이스를 저장·시각화한다.

| 역할 | Spring Boot 3 기준 |
|---|---|
| 트레이스 생성 | Micrometer Tracing (Boot 2의 Sleuth는 Spring Cloud 2022.0에서 제거) |
| 구현체 브리지 | `micrometer-tracing-bridge-brave` |
| Zipkin 전송 | `zipkin-reporter-brave`, `management.zipkin.tracing.endpoint: http://…:9411/api/v2/spans` |
| 샘플링 | `management.tracing.sampling.probability` (1.0 = 전부, 운영에선 낮춤) |
| **나가는 요청에 traceId 싣기** | **클라이언트마다 따로** 지원해야 한다 |

설정 프리픽스도 `sleuth.*`에서 `management.tracing.*`로 바뀌었다.

## 왜 끊기나

**익스포터 설정은 "생성하고 보낸다"까지다.** "나가는 HTTP 요청에 현재 traceId를 헤더로 싣는다"는 별도의 계약이고, 클라이언트 라이브러리가 지원해야 한다. 지원하지 않으면 받는 쪽은 헤더가 없으니 **새 traceId**를 발급한다. Zipkin에 데이터는 들어오니 트레이싱이 되는 것처럼 보이지만 서비스마다 다른 트레이스다.

| 끊기는 곳 | 해결 |
|---|---|
| OpenFeign | `feign-micrometer` 추가 → `MicrometerObservationCapability`가 등록돼 헤더를 싣는다 |
| `new RestTemplate()`, `WebClient.create()` | Spring이 주입한 `RestTemplateBuilder`, `WebClient.Builder`로 만든다 |
| `@Async`·직접 만든 스레드 풀 | 컨텍스트를 넘기는 `ContextPropagatingTaskDecorator` 등록 |
| Kafka·SQS | 메시지 헤더로 trace 정보 전달 |

**확인은 대시보드가 아니라 로그로.** 호출을 주고받는 두 서비스의 로그에서 traceId를 직접 비교하는 게 가장 확실하다.

## 예시

실습 MSA에서 Zipkin을 붙인 뒤 사용자 서비스에서 주문 서비스를 Feign으로 호출했더니, 두 서비스의 traceId가 달라 Zipkin에 별개 트레이스로 잡혔다. Feign이 전파 계약을 몰랐던 것이 원인이었고, `feign-micrometer`를 추가하자 하나의 트레이스로 이어졌다.

## 요약

- Boot 3는 Micrometer Tracing + Brave + Zipkin 구조이고 설정은 `management.tracing.*`다.
- 트레이스 생성·전송과 서비스 간 전파는 별개라, 클라이언트(Feign·RestTemplate·스레드 풀·큐)마다 전파를 챙긴다.
- 제대로 붙었는지는 두 서비스 로그의 traceId를 직접 비교해 확인한다.

관련 글: [외부 API 장애를 로그로 구분하려면](/posts/webclient-external-api-logging/) · [Spring HTTP 클라이언트는 무엇을 골라야 하나](/posts/spring-http-clients/)
{% endraw %}
