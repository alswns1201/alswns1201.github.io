---
title: "설정 변경을 모든 서비스에 한 번에 반영하려면 — Spring Cloud Bus와 RabbitMQ, 그리고 반영 안 되는 경우"
date: 2026-01-10
categories: [개발 고민/설계]
---
{% raw %}

> 이 글이 답하는 질문: Config Server 설정을 바꿀 때 서비스마다 `/actuator/refresh`를 부르지 않고 한 번에 반영하려면 어떻게 하고, 그래도 반영되지 않는 경우는 언제인가?

## 핵심 개념: N번 호출을 한 번의 브로드캐스트로

설정을 바꾸면 Config Server는 새 값을 주지만, 각 서비스는 `/actuator/refresh`를 직접 불러야 반영한다. 서비스가 30개면 30번이고, 배포 스크립트에 서비스 목록을 하드코딩해야 한다.

```
POST /actuator/busrefresh (한 번) → Config Server → RabbitMQ Exchange
                                                      ├─ order-service 큐 → refresh
                                                      ├─ member-service 큐 → refresh
                                                      └─ payment-service 큐 → refresh
```

| 구성 | 역할 |
|---|---|
| Spring Cloud Config | 설정 중앙화 |
| Spring Cloud Bus (`spring-cloud-starter-bus-amqp`) | 변경 이벤트 브로드캐스트. Config Server와 모든 서비스에 필요 |
| RabbitMQ(AMQP) | Producer → Exchange → 서비스별 Queue → Consumer. 인스턴스가 뜰 때 자기 큐를 바인딩해 자동 확장 |

서비스 수와 운영 복잡도가 분리되는 것이 핵심 이득이다. 이미 Kafka를 운영 중이면 `spring-cloud-starter-bus-kafka`로 토픽 하나만 추가하는 편이 부담이 적고, 이 목적만이면 가벼운 RabbitMQ가 초기 구성이 쉽다.

## 왜 반영이 안 되는 경우가 생기나

**refresh는 모든 빈의 값을 다시 넣지 않는다.** 반영되는 건 `@ConfigurationProperties`로 바인딩한 빈(다시 바인딩)과 `@RefreshScope` 빈(다음 사용 때 새로 생성)뿐이다. 일반 싱글턴의 `@Value("${feature.enabled}")`는 **기동 때 값 그대로**다. "busrefresh는 성공했는데 동작이 안 바뀐다"의 대부분이 이 경우라, 바뀔 수 있는 설정은 `@ConfigurationProperties`로 모은다.

**브로드캐스트는 도달을 보장하지 않는다.** 이벤트 발행 시점에 재시작 중이던 인스턴스는 큐 바인딩이 새로 생기면서 그 이벤트를 놓칠 수 있다. 그래서 두 가지로 보완한다.
1. 서비스는 기동 시 `spring.config.import`로 Config Server에서 최신 설정을 받는다. 재시작된 인스턴스는 이벤트를 놓쳐도 최신으로 뜨고, 위험은 "이미 떠 있던" 인스턴스뿐이다.
2. 각 인스턴스가 실제로 쓰는 설정 버전을 `/actuator/env`나 별도 엔드포인트로 확인하는 절차를 둔다.

## 예시

실습 MSA에서 Config Server 설정을 바꿀 때마다 서비스별 refresh를 부르던 것을 Bus + RabbitMQ로 바꿔 `busrefresh` 한 번으로 반영되게 했다. 그 과정에서 `@Value`로 넣은 값은 바뀌지 않는 것을 보고 `@ConfigurationProperties`로 옮겼다.

## 요약

- Bus는 설정 변경 이벤트를 브로커로 브로드캐스트해 `busrefresh` 한 번으로 모든 서비스를 갱신한다.
- 반영되는 건 `@ConfigurationProperties`와 `@RefreshScope` 빈뿐이다.
- 도달은 보장되지 않으니 기동 시 최신 설정을 받는 경로와 버전 확인 절차를 둔다.

관련 글: [Spring Cloud Gateway와 Eureka](/posts/spring-cloud-gateway-eureka/) · [Kafka는 무엇을 보장하고 무엇을 정해야 하나](/posts/kafka-basics/)
{% endraw %}
