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

## 핵심 개념: 판단은 가까운 곳, 응답 변환은 한 곳

| 계층 | 하는 일 |
|---|---|
| Service | 업무 규칙 위반을 **판단해서 던진다** (`throw new BusinessException(ErrorCode.X)`) |
| Controller | 아무것도 안 한다. 그대로 통과시킨다 |
| `@RestControllerAdvice` | 던져진 예외를 **HTTP 상태와 응답 본문으로 바꾼다** |

서비스에서 try-catch로 잡아 삼키면 두 가지가 깨진다. `@Transactional`은 메서드가 정상 종료했다고 보고 **롤백하지 않아** 일부만 저장된 채 커밋되고, 서비스가 "사용자에게 뭐라고 보여 줄지"까지 고민하게 된다.

```java
@Getter @RequiredArgsConstructor
public enum ErrorCode {
    CREW_NOT_FOUND(HttpStatus.NOT_FOUND, "해당 크루를 찾을 수 없습니다."),
    CREW_NAME_DUPLICATED(HttpStatus.CONFLICT, "이미 존재하는 크루 이름입니다.");
    private final HttpStatus status;
    private final String message;
}

@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(BusinessException.class)            // 예상한 실패: 구체적 메시지
    ProblemDetail business(BusinessException e) {
        ErrorCode c = e.getErrorCode();
        ProblemDetail p = ProblemDetail.forStatusAndDetail(c.getStatus(), c.getMessage());
        p.setProperty("code", c.name());
        return p;
    }
    @ExceptionHandler(Exception.class)                    // 예상 못 한 실패: 내부 정보 숨김
    ProblemDetail unknown(Exception e) {
        log.error("unhandled", e);
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "서버 내부 오류입니다.");
    }
}
```

새 실패 케이스는 enum 상수 하나로 늘고, 예상 못 한 예외는 스택트레이스나 예외 원문 없이 500만 나간다.

## 왜 Problem Details(RFC 9457)인가

응답 본문을 팀마다 `{code, msg}`, `{error, message}`로 제각각 만들면 클라이언트가 API마다 다르게 파싱해야 한다. Spring 6(Boot 3)은 표준 형식 `ProblemDetail`을 지원한다.

```json
{ "type": "https://example.com/errors/crew-not-found", "title": "Not Found",
  "status": 404, "detail": "해당 크루를 찾을 수 없습니다.", "instance": "/crews/7", "code": "CREW_NOT_FOUND" }
```

- `type`·`title`은 "에러의 종류"(같은 type이면 같은 title), `detail`·`instance`는 "이번 발생 건"이다. 그 밖의 키는 확장 필드로 자유롭게 붙인다.
- `spring.mvc.problemdetails.enabled=true`면 Spring MVC의 표준 예외(검증 실패 등)도 같은 형식으로 나간다. `ResponseEntityExceptionHandler`를 상속하면 그 처리를 이어받고 내 예외만 추가하면 된다.
- 이미 커스텀 형식을 쓰는 API를 한 번에 바꾸면 클라이언트 계약이 깨진다. 신규 API부터 적용한다.

### 전역 핸들러가 못 잡는 예외

`@RestControllerAdvice`는 **DispatcherServlet 안**의 예외만 잡는다. 인증 필터처럼 필터에서 난 예외는 여기까지 오지 않는다. Security 예외는 EntryPoint·AccessDeniedHandler가 같은 형식으로 응답하게 맞춘다([Spring Security 필터 체인](/posts/spring-security-filter-chain/)). 컨트롤러에 둔 `@ExceptionHandler`는 전역보다 우선하므로 예외적인 응답이 필요한 곳에만 쓴다.

## 요약

- 서비스는 판단해서 던지고, 컨트롤러는 통과시키고, 전역 핸들러가 응답으로 바꾼다. 서비스에서 삼키면 롤백이 안 된다.
- 실패 케이스는 ErrorCode enum에 모으고, 예상 못 한 예외는 내부 정보 없이 500으로 응답한다.
- 응답 형식은 Problem Details로 통일하고, 필터 단계 예외는 Security 처리기에서 같은 형식으로 맞춘다.

관련 글: [Spring 프록시와 AOP가 동작하지 않는 경우](/posts/spring-proxy-aop/) · [Spring 요청은 어떤 순서로 처리되나](/posts/spring-request-flow/)
{% endraw %}
