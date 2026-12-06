---
title: "gRPC는 언제 REST 대신 고르나 — Protocol Buffers 계약, 필드 번호, deadline"
date: 2025-05-19
categories: [gRPC]
---
{% raw %}

> 이 글이 답하는 질문: REST가 표준인데 gRPC를 고를 이유는 무엇이고, 고른다면 `.proto` 설계와 호출에서 무엇을 지켜야 하나?

## 핵심 개념: 계약이 코드가 되는 바이너리 RPC

| | REST + JSON | gRPC |
|---|---|---|
| 직렬화 | 텍스트, 필드명을 매번 전송 | Protocol Buffers 바이너리, 작고 빠름 |
| 계약 | OpenAPI 문서를 따로 관리, 구현과 어긋나도 모름 | `.proto`가 계약. 클라이언트·서버 코드가 여기서 **생성** |
| 전송 | 주로 HTTP/1.1 | HTTP/2(멀티플렉싱, 스트리밍) |
| 브라우저 직접 호출 | 됨 | 안 됨(grpc-web 프록시 필요) |
| 디버깅 | curl로 바로 | grpcurl 같은 전용 도구 |

그래서 gRPC는 **내부 서비스 간 통신**(MSA 내부, 고성능 백엔드-백엔드)에 강하고, 외부 공개 API나 브라우저가 붙는 구간, 범용성이 필요한 파트너 연동에는 REST가 여전히 단순하다.

## 왜 이것들을 지켜야 하나

**필드 번호는 재사용하지 않는다.** 직렬화는 필드명이 아니라 `= 1`, `= 2` 같은 번호로 식별한다. 배포된 번호를 다른 의미로 재사용하면 구버전 클라이언트가 엉뚱하게 해석한다. 필드를 지울 땐 번호를 `reserved`로 막는다. 이것이 gRPC의 하위 호환 관리 방식이다.

```protobuf
message HelloRequest {
  reserved 2;              // 지운 필드 번호
  string name = 1;
  optional int32 age = 3;  // hasAge()로 "0을 보냄"과 "안 보냄"을 구분
}
```

**proto3의 기본값을 안다.** 안 보낸 필드는 타입 기본값(`""`, `0`)으로 읽혀 "0을 보냈다"와 "안 보냈다"를 구분할 수 없다. 구분이 필요하면 `optional`로 존재를 추적한다.

**deadline은 반드시 건다.** gRPC 호출에는 **기본 타임아웃이 없어** 상대가 멈추면 무한정 기다린다. `withDeadlineAfter(2, SECONDS)`를 걸고, deadline은 다음 호출로 전파되어 호출 체인 전체의 시간 예산이 된다.

**blocking vs future는 병행할 일이 있는가로.** 응답을 받아 바로 쓰면 `blockingStub`이 단순하다. 여러 서비스를 동시에 부르고 나중에 합칠 땐 `futureStub`의 `ListenableFuture`가 스레드를 아낀다. 받자마자 `.get()`을 부르면 동기와 같아진다.

Spring Boot에서는 `net.devh:grpc-spring-boot-starter`와 `protobuf-gradle-plugin`(`.proto` → 스텁·메시지 클래스 생성)으로 붙인다. 2025년부터는 Spring 팀의 [Spring gRPC](https://spring.io/projects/spring-grpc)도 함께 검토한다.

## 요약

- gRPC는 계약 강제·내부 통신·비브라우저 클라이언트일 때 고른다. 아니면 REST가 단순하다.
- 필드 번호는 재사용하지 않고 `reserved`로 막으며, 존재 구분이 필요하면 `optional`.
- deadline은 반드시 걸고, 병행할 호출이 있을 때만 future 스텁을 쓴다.

관련 글: [Spring HTTP 클라이언트는 무엇을 골라야 하나](/posts/spring-http-clients/)
{% endraw %}
