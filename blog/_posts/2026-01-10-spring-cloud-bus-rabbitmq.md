---
title: "설정 변경을 모든 서비스에 한 번에 반영하려면 — Spring Cloud Bus와 RabbitMQ, 그리고 반영 안 되는 경우"
date: 2026-01-10
categories: [개발 고민/설계]
---
{% raw %}

> 이 글이 답하는 질문: Config Server 설정을 바꿀 때 서비스마다 `/actuator/refresh`를 부르지 않고 한 번에 반영하려면 어떻게 하고, 그래도 반영되지 않는 경우는 언제인가?
>
> **한 줄 답:** Spring Cloud Bus가 변경 이벤트를 브로커로 **브로드캐스트**해 `busrefresh` 한 번으로 끝난다. 단, `@Value` 싱글턴은 안 바뀌고 이벤트 도달도 보장되지 않는다.

## 핵심 개념

```
POST /actuator/busrefresh (한 번) → Config Server → RabbitMQ Exchange
                                                      ├─ order-service 큐 → refresh
                                                      ├─ member-service 큐 → refresh
                                                      └─ payment-service 큐 → refresh
```

인스턴스가 뜰 때 자기 큐를 바인딩하니 서비스 수와 운영 복잡도가 분리된다. 이미 Kafka가 있으면 `bus-kafka`로 토픽 하나만 추가하면 된다.

## 왜 그런가

- **refresh는 모든 빈의 값을 다시 넣지 않는다.** 반영되는 건 `@ConfigurationProperties` 빈(다시 바인딩)과 `@RefreshScope` 빈(다음 사용 때 새로 생성)뿐이다. 일반 싱글턴의 `@Value`는 기동 때 값 그대로다.
- **"refresh는 성공했는데 동작이 안 바뀐다"의 대부분이 이것이다.** 바뀔 수 있는 설정은 `@ConfigurationProperties`로 모은다.
- **브로드캐스트는 도달을 보장하지 않는다.** 재시작 중이던 인스턴스는 이벤트를 놓칠 수 있다. 기동 시 `spring.config.import`로 최신 설정을 받게 하고, 인스턴스별 실제 설정 값을 `/actuator/env`로 확인하는 절차를 둔다.

## 직접 해 본 것

- **상황:** 실습 MSA에서 설정을 바꿀 때마다 서비스별로 refresh를 불렀다.
- **판단:** Bus + RabbitMQ로 바꿔 `busrefresh` 한 번으로 반영되게 했다.
- **배운 것:** `@Value`로 넣은 값은 안 바뀌는 걸 보고 `@ConfigurationProperties`로 옮겼다. "이벤트를 보냈다"와 "반영됐다"는 다르다.

## 요약

- Bus는 설정 변경을 브로드캐스트해 한 번에 갱신한다.
- 반영되는 건 `@ConfigurationProperties`와 `@RefreshScope` 빈뿐이다.
- 도달은 보장되지 않으니 기동 시 최신 설정과 확인 절차를 둔다.

관련 글: [Spring Cloud Gateway와 Eureka](/posts/spring-cloud-gateway-eureka/) · [Kafka는 무엇을 보장하고 무엇을 정해야 하나](/posts/kafka-basics/)
{% endraw %}
