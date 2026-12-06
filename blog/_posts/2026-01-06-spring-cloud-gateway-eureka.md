---
title: "MSA에서 요청은 어떻게 서비스를 찾아가나 — Spring Cloud Gateway와 Eureka"
date: 2026-01-06 10:00:00 +0900
categories: [개발 고민/설계]
redirect_from:
  - /posts/eureka-service-discovery/
  - /posts/spring-cloud-gateway-basics/
---
{% raw %}

> 이 글이 답하는 질문: 서비스가 여러 개·여러 대일 때 클라이언트 요청이 어떻게 맞는 인스턴스에 도착하고, Gateway와 Eureka는 그중 무엇을 맡나?

## 핵심 개념: 진입점과 주소록

```
클라이언트 → [Gateway: 경로로 서비스 결정, 공통 필터]
                 │  uri: lb://ORDER-SERVICE
                 ▼
             [Eureka: 서비스 이름 → 살아 있는 인스턴스 목록]  ◀─ 각 서비스가 등록, 30초마다 heartbeat
                 │
                 ▼  LoadBalancer가 하나 고름
             order-service 인스턴스 1 / 2 / 3
```

| | 맡는 일 | 핵심 설정 |
|---|---|---|
| Gateway | 하나의 진입점, 경로 → 서비스 매핑, 인증·헤더·로깅 같은 공통 필터 | `routes`, `predicates`, `filters` |
| Eureka | 서비스 이름으로 인스턴스 주소 찾기, 죽은 인스턴스 제거 | `spring.application.name`, `defaultZone` |

라우트의 `uri`를 `http://localhost:8081`처럼 고정 주소로 적으면 Eureka가 있어도 그 한 대로만 간다. **`lb://서비스이름`** 이어야 디스커버리에서 목록을 받아 나눠 보낸다.

## 왜 이렇게 설계하나

**Gateway는 WebFlux 모드가 기본 선택이었다.** 요청을 받아 넘기고 기다리는 중계가 대부분이라 논블로킹 이점이 크다. 다만 필터 안에서 블로킹 호출을 하면 이벤트 루프 전체가 지연된다. Java 21 가상 스레드를 켜면 MVC 모드도 대기 요청이 OS 스레드를 붙잡지 않아 현실적인 선택지가 됐다. 어느 쪽이든 필터에는 **횡단 관심사만** 둔다. 업무 판단이 섞이면 Gateway가 숨은 비즈니스 계층이 된다.

**Eureka는 가용성을 정확성보다 앞세운다(AP).** 평소에는 heartbeat가 90초 끊긴 인스턴스를 지우지만, 최근 1분간 받은 heartbeat가 기대치의 85% 아래로 떨어지면 "네트워크 문제일 가능성이 크다"고 보고 **제거를 멈춘다(자기보호모드).** 그래서 죽은 인스턴스로 요청이 잠깐 갈 수 있다. 자기보호모드가 아니어도 서버 제거까지 최대 90초, 클라이언트 캐시 갱신 30초가 걸린다. 호출하는 쪽에 짧은 타임아웃과 다른 인스턴스로의 재시도를 둔다.

**쿠버네티스 위라면 Eureka가 필요 없다.** Service와 DNS가 이미 디스커버리를 한다. 그 위에 Eureka를 얹으면 같은 일을 두 겹으로 하게 된다.

### 자주 막히는 곳

- `spring.application.name`을 안 쓰면 `UNKNOWN`으로 등록돼 이름으로 못 찾는다. (`@EnableDiscoveryClient`는 지금은 필요 없다.)
- 클라이언트 `defaultZone`은 대시보드 주소가 아니라 `http://…:8761/eureka/`다.
- Gateway 뒤 서비스의 Actuator 경로는 라우팅 규칙에 맞춘 경로가 된다(모니터링 설정 때 주의).

## 요약

- Gateway는 진입점과 공통 필터, Eureka는 이름 → 인스턴스 주소록. 라우트는 `lb://`로 적는다.
- Eureka는 가용성 우선이라 죽은 인스턴스가 잠깐 남는다. 호출 쪽에 타임아웃과 재시도를 둔다.
- 쿠버네티스에서는 Service/DNS가 디스커버리를 하므로 Eureka를 새로 두지 않는다.

관련 글: [Spring에서 외부 API를 부를 때 무엇을 고르나](/posts/spring-http-clients/) · [MSA에서 traceId가 끊기는 이유](/posts/zipkin-distributed-tracing-msa/)
{% endraw %}
