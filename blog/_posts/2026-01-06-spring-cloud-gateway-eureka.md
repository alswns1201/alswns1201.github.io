---
title: "MSA에서 요청은 어떻게 서비스를 찾아가나 — Spring Cloud Gateway와 Eureka"
date: 2026-01-06 10:00:00 +0900
categories: [개발 고민/설계]
redirect_from:
  - /posts/eureka-service-discovery/
  - /posts/spring-cloud-gateway-basics/
---
{% raw %}

> 이 글이 답하는 질문: 서비스가 여러 개·여러 대일 때 요청이 어떻게 맞는 인스턴스에 도착하고, Gateway와 Eureka는 그중 무엇을 맡나?
>
> **한 줄 답:** Gateway는 **진입점과 공통 필터**, Eureka는 **서비스 이름 → 살아 있는 인스턴스 주소록**이다. 라우트를 `lb://서비스이름`으로 적어야 둘이 연결된다.

## 핵심 개념

```
클라이언트 → [Gateway: 경로로 서비스 결정, 공통 필터]
                 │  uri: lb://ORDER-SERVICE
                 ▼
             [Eureka: 이름 → 인스턴스 목록]  ◀─ 각 서비스가 등록, 30초마다 heartbeat
                 ▼  LoadBalancer가 하나 고름
             order-service 인스턴스 1 / 2 / 3
```

`uri: http://localhost:8081`처럼 고정 주소를 적으면 Eureka가 있어도 그 한 대로만 간다.

## 왜 그런가

- **Gateway 필터에는 횡단 관심사만 둔다.** 인증·헤더·로깅까지다. 업무 판단이 섞이면 Gateway가 숨은 비즈니스 계층이 된다. WebFlux 모드라면 필터 안 블로킹 호출이 이벤트 루프 전체를 늦춘다.
- **Eureka는 정확성보다 가용성이다.** 90초 heartbeat가 끊기면 지우지만, 최근 1분 heartbeat가 기대치의 85% 아래면 네트워크 문제로 보고 **제거를 멈춘다(자기보호모드).** 그래서 죽은 인스턴스로 요청이 잠깐 간다.
- **그래서 호출 쪽에 짧은 타임아웃과 다른 인스턴스 재시도를 둔다.** 제거까지 최대 90초, 클라이언트 캐시 갱신 30초가 걸린다.
- **쿠버네티스 위라면 Eureka가 필요 없다.** Service와 DNS가 이미 디스커버리를 한다. `spring.application.name`을 안 쓰면 `UNKNOWN`으로 등록된다는 것도 흔한 실수다.

## 요약

- Gateway는 진입점과 공통 필터, Eureka는 주소록. 라우트는 `lb://`.
- Eureka는 가용성 우선이라 죽은 인스턴스가 잠깐 남는다. 타임아웃과 재시도로 보완한다.
- 쿠버네티스에서는 Eureka를 새로 두지 않는다.

관련 글: [Spring Cloud Bus로 설정 한 번에 반영하기](/posts/spring-cloud-bus-rabbitmq/) · [MSA에서 traceId가 끊기는 이유](/posts/zipkin-distributed-tracing-msa/)
{% endraw %}
