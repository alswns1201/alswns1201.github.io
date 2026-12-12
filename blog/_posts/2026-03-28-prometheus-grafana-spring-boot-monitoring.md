---
title: "Spring Boot 지표를 Prometheus와 Grafana로 보려면 — 수집 구조와 연결이 막히는 곳"
date: 2026-03-28
categories: [인프라]
---
{% raw %}

> 이 글이 답하는 질문: 로그로는 알 수 없는 "지금 정상 범위인가"를 보려면 Spring Boot·Prometheus·Grafana가 각각 무엇을 맡고, 연결은 어디서 주로 막히나?
>
> **한 줄 답:** 앱이 `/actuator/prometheus`로 **노출**하고, Prometheus가 주기적으로 **당겨 가고**, Grafana가 **그린다.** 막히는 곳은 엔드포인트 노출, 컨테이너 기준 주소, 게이트웨이 경로 셋이다.

## 핵심 개념

```
Spring Boot ─(/actuator/prometheus)─▶ Prometheus (15초마다 scrape) ─▶ Grafana
```

| 구성 요소 | 역할 |
|---|---|
| actuator | 내부 상태를 HTTP로 노출 |
| `micrometer-registry-prometheus` | Prometheus 형식으로 변환(없으면 엔드포인트도 없음) |
| Prometheus | 대상을 **당겨 와서**(pull) 시계열로 저장 |
| Grafana | 시각화 |

로그는 "무슨 일이 있었나"를, 지표는 "지금 상태가 어떤가"를 말한다.

## 왜 그런가

- **엔드포인트를 열어야 한다.** 기본은 `health` 정도다. `exposure.include: health,prometheus`가 없으면 404이고, 운영에서는 이 경로를 외부에 열지 않는다.
- **컨테이너에서 `localhost`는 자기 자신이다.** 앱이 호스트면 `host.docker.internal:8080`, compose로 묶으면 서비스 이름이 호스트명이다.
- **게이트웨이 뒤면 `metrics_path`가 라우팅 규칙을 따른다.** 틀리면 "타겟은 정상인데 데이터가 없다"가 되니 `curl`로 그 경로부터 쳐 본다.
- **JVM 전체 지표와 내 풀 지표는 다르다.** `jvm_threads_live_threads`는 톰캣까지 포함한다. 내 풀은 `ExecutorServiceMetrics.monitor(...)`로 등록해야 `executor_active_threads`로 보인다.

## 직접 해 본 것

- **상황:** 고정 크기 스레드 풀이 정말 그 개수만 쓰는지 눈으로 보고 싶었다.
- **판단:** 풀을 Micrometer에 등록하고 요청을 몰아 보냈더니 활성 스레드는 4에서 멈추고 대기 작업만 쌓였다. 이후 실습 MSA 여러 서비스를 게이트웨이 경로로 한 대시보드에 모았다.
- **배운 것:** 문서로 읽은 동작을 지표로 확인하는 게 가장 빠른 학습이다. 표준 지표는 커뮤니티 대시보드를 쓰고, 직접 만드는 건 비즈니스 지표로 한정한다.

## 요약

- 노출 → 당김 → 그림.
- 막히면 노출 설정, 컨테이너 주소, 게이트웨이 경로를 `curl`로 확인한다.
- 내 풀처럼 직접 만든 자원은 직접 등록해야 보인다.

관련 글: [Spring에서 Slack 알림을 보낼 때](/posts/slack-incoming-webhook-alert/) · [Zipkin으로 MSA 요청 추적하기](/posts/zipkin-distributed-tracing-msa/)
{% endraw %}
