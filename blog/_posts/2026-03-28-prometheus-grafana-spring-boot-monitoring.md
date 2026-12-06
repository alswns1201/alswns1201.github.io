---
title: "Spring Boot 지표를 Prometheus와 Grafana로 보려면 — 수집 구조와 연결이 막히는 곳"
date: 2026-03-28
categories: [인프라]
---
{% raw %}

> 이 글이 답하는 질문: 로그로는 알 수 없는 "지금 정상 범위인가"를 보려면 Spring Boot·Prometheus·Grafana가 각각 무엇을 맡고, 연결은 어디서 주로 막히나?

## 핵심 개념: 앱은 노출하고, Prometheus는 긁어 가고, Grafana는 그린다

```
Spring Boot ─(/actuator/prometheus)─▶ Prometheus (15초마다 scrape, 시계열 저장) ─▶ Grafana (그래프)
```

| 구성 요소 | 역할 |
|---|---|
| `spring-boot-starter-actuator` | 내부 상태를 HTTP 엔드포인트로 노출 |
| `micrometer-registry-prometheus` | 지표를 Prometheus 형식으로 변환 (없으면 `/actuator/prometheus` 자체가 없다) |
| Prometheus | 대상 목록을 주기적으로 **당겨 와서**(pull) 저장 |
| Grafana | Prometheus를 데이터 소스로 시계열 시각화 |

로그는 "무슨 일이 있었는지"를 말해 주지만 활성 스레드 수, CPU가 튀는 시점 같은 **상태**는 grep으로 알 수 없다.

## 왜 여기서 막히나

**엔드포인트를 열어야 한다.** Actuator는 기본으로 `health` 정도만 노출한다. `management.endpoints.web.exposure.include: health,prometheus`가 없으면 404다. 운영에서는 이 경로를 외부에 공개하지 않는다.

**컨테이너에서 본 `localhost`는 자기 자신이다.** 앱이 호스트에서 돌고 Prometheus가 도커 안에 있으면 target은 `host.docker.internal:8080`이어야 한다. docker-compose로 묶으면 같은 네트워크라 **서비스 이름**(`http://prometheus:9090`)이 호스트명이다. 띄운 방식에 따라 주소 체계가 다르다.

**게이트웨이 뒤라면 경로가 바뀐다.** MSA에서 서비스마다 job을 두는데, 게이트웨이를 거치면 `metrics_path`가 `/user-service/actuator/prometheus`처럼 라우팅 규칙을 따라야 한다. 틀리면 "타겟은 정상인데 데이터가 없다"는 애매한 상태가 되니 `curl`로 그 경로부터 쳐 본다.

**JVM 전체 지표와 내 풀 지표는 다르다.** `jvm_threads_live_threads`는 톰캣 스레드까지 포함한 전체다. 내가 만든 풀을 보려면 Micrometer에 등록한다.

```java
ExecutorService pool = ExecutorServiceMetrics.monitor(meterRegistry, Executors.newFixedThreadPool(4), "work-pool");
// executor_active_threads, executor_queued_tasks {name="work-pool"}
```

요청을 몰아 보내면 활성 스레드는 4에서 멈추고 대기 작업만 쌓이는 게 보인다. 문서로 읽은 동작을 눈으로 확인하는 가장 직접적인 방법이다.

**대시보드는 템플릿부터.** JVM·Spring Boot 표준 지표는 커뮤니티 대시보드(예: ID 4701)를 임포트하고, 직접 만드는 패널은 주문 처리량·실패율 같은 **비즈니스 지표**로 한정해야 유지보수가 된다.

## 예시

고정 크기 스레드 풀이 정말 그 개수만큼만 쓰이는지 보려고 단일 서비스에 붙여 본 것이 시작이었고, 이후 실습 MSA의 여러 서비스를 게이트웨이 경로로 한 대시보드에서 보도록 넓혔다. 그 과정에서 `localhost` 주소와 게이트웨이 `metrics_path` 문제를 차례로 만났다.

## 요약

- Actuator가 노출하고 Micrometer가 형식을 바꾸고, Prometheus가 당겨 가고 Grafana가 그린다.
- 막히는 곳은 엔드포인트 노출, 컨테이너 기준 주소, 게이트웨이 경로다. `curl`로 먼저 확인한다.
- 표준 지표는 템플릿으로, 직접 만드는 건 비즈니스 지표와 내 풀처럼 등록한 지표로.

관련 글: [Spring에서 Slack 알림을 보낼 때](/posts/slack-incoming-webhook-alert/) · [Zipkin으로 MSA 요청 추적하기](/posts/zipkin-distributed-tracing-msa/)
{% endraw %}
