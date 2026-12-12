---
title: "Spring 예외는 어디서 던지고 어디서 응답으로 바꾸나 — @RestControllerAdvice, ErrorCode, Problem Details"
date: 2026-09-24 10:00:00 +0900
categories: [Java/Spring]
redirect_from:
  - /posts/controlleradvice-exception-handling/
  - /posts/spring-restcontrolleradvice-exception-handling/
  - /posts/spring-boot-problem-details/
---
{% raw %}

> 이 글이 답하는 질문: 예외를 서비스·컨트롤러·전역 핸들러 중 어디서 다뤄야 하고, 에러 응답 형식은 무엇으로 통일하나?
>
> **한 줄 답:** **판단은 가까운 곳(서비스)에서 던지고, 응답 변환은 한 곳(`@RestControllerAdvice`)에서** 한다. 형식은 표준인 Problem Details(RFC 9457)로 통일한다.

## 핵심 개념

| 계층 | 하는 일 |
|---|---|
| Service | 업무 규칙 위반을 판단해서 던진다 (`throw new BusinessException(ErrorCode.X)`) |
| Controller | 아무것도 안 하고 통과시킨다 |
| `@RestControllerAdvice` | 예외를 HTTP 상태와 본문으로 바꾼다 |

```json
{ "type": "https://example.com/errors/crew-not-found", "title": "Not Found",
  "status": 404, "detail": "해당 크루를 찾을 수 없습니다.", "instance": "/crews/7", "code": "CREW_NOT_FOUND" }
```

## 왜 그런가

- **서비스에서 잡아 삼키면 롤백이 안 된다.** `@Transactional`은 정상 종료로 보고 일부만 저장된 채 커밋한다. 서비스가 "사용자에게 뭐라고 보일지"까지 고민하게 되는 것도 문제다.
- **실패 케이스는 `ErrorCode` enum에 모은다.** 상태 코드와 메시지를 상수 하나로 늘리고, 예상 못 한 예외는 `Exception` 핸들러에서 로그만 남기고 내부 정보 없이 500으로 응답한다.
- **Problem Details는 클라이언트 파싱을 하나로 만든다.** `type`·`title`은 에러 종류, `detail`·`instance`는 이번 발생 건이고 `code` 같은 확장 필드를 붙일 수 있다. `spring.mvc.problemdetails.enabled=true`면 검증 실패 같은 표준 예외도 같은 형식이 된다. 기존 API는 계약이 깨지니 신규부터 적용한다.
- **전역 핸들러는 DispatcherServlet 안 예외만 잡는다.** 인증 필터에서 난 예외는 안 온다. Security EntryPoint·AccessDeniedHandler도 같은 형식으로 맞춘다([Spring Security 필터 체인](/posts/spring-security-filter-chain/)).

## 요약

- 서비스는 던지고, 컨트롤러는 통과시키고, 전역 핸들러가 바꾼다.
- 실패 케이스는 ErrorCode enum에, 예상 못 한 예외는 내부 정보 없이 500.
- 형식은 Problem Details, 필터 예외는 Security 처리기에서 맞춘다.

관련 글: [Spring 프록시와 AOP가 동작하지 않는 경우](/posts/spring-proxy-aop/) · [Spring 요청은 어떤 순서로 처리되나](/posts/spring-request-flow/)
{% endraw %}
