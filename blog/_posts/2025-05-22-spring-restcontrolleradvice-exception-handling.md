---
title: "Spring 예외 처리: 어디서 판단하고 어디서 응답할까 — @ExceptionHandler, @RestControllerAdvice, ErrorCode"
date: 2025-05-22
categories: [Java/Spring]
redirect_from:
  - /posts/controlleradvice-exception-handling/
---

예외 처리를 "어디서 잡을 것인가"는 생각보다 설계 질문이다. 컨트롤러 안에서 잡을지,
전역으로 잡을지, 서비스 계층에서 잡을지에 따라 코드 구조 자체가 달라진다.

## Error와 Exception은 다른 층위의 문제다

`java.lang.Error`의 하위 클래스(`OutOfMemoryError` 등)는 JVM이 던지는 것이고,
애플리케이션 코드로 복구할 수 없는 상황을 뜻한다. 그래서 이건 "잡아서 처리"하는
대상이 아니다 — 잡아봤자 할 수 있는 게 없다. 예외 처리 논의는 항상 `Exception`
계열에 한정된다.

체크 예외(Checked)와 언체크 예외(RuntimeException, Unchecked)의 구분도 마찬가지로
"복구 가능성"의 문제다. 체크 예외는 파일 I/O, DB 연결처럼 **외부 시스템과의 상호작용에서
발생할 수 있는, 호출자가 미리 대비해야 하는 상황**이라 컴파일러가 처리를 강제한다.
언체크 예외는 잘못된 인자, null 참조처럼 **코드 결함**에 가깝다 — 컴파일러가 강제하지
않는 이유는, 애초에 이건 "처리"가 아니라 "수정"의 대상이기 때문이다.

실무에서 커스텀 예외를 `RuntimeException`을 상속해서 만드는 경우가 많은데, 이건
"이 예외는 호출자가 매번 catch를 강제당하지 않아도 된다"는 설계 선택이다. 대신 그만큼
어디서 이 예외가 터질 수 있는지를 문서나 명명 규칙으로 드러내야 한다 — 컴파일러가
안 잡아주는 걸 사람이 잡아야 하기 때문이다.

## 예외는 어디서 터질 수 있는가: Filter와 DispatcherServlet의 경계

Spring MVC 요청은 `Filter` → `DispatcherServlet` → `Controller/Service/Repository`
순으로 흐른다. 이 경계가 중요한 이유는, **`@ExceptionHandler`와 `@ControllerAdvice`는
`DispatcherServlet` 내부에서 발생한 예외만 잡는다**는 것이다. `Filter` 단계(예: 인증
필터, CORS 필터)에서 던진 예외는 `DispatcherServlet`에 도달하기 전에 발생하므로
`@RestControllerAdvice`로 처리되지 않는다. 이 경계를 모르면 "왜 전역 예외 핸들러를
만들었는데 이 예외는 안 잡히지?"라는 상황을 겪는다 — Filter 단의 예외는 Filter 안에서
직접 try-catch로 응답을 만들거나, `HandlerExceptionResolver`를 별도로 연결해야 한다.

## 지역 처리 vs 전역 처리: 우선순위 규칙

```java
@RestController
public class UserController {
    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<?> handleEntityNotFound(EntityNotFoundException exception) {
        Map<String, String> errors = Map.of("message", "Entity Not Found in UserController");
        return new ResponseEntity<>(errors, HttpStatus.NOT_FOUND);
    }
}
```

컨트롤러 내부에 이렇게 지역 핸들러를 두면, 같은 예외에 대해 전역 `@RestControllerAdvice`가
있어도 **지역 핸들러가 우선 적용**된다. 이 우선순위가 실무에서 중요한 이유는, 대부분의
예외는 전역으로 통일된 응답 포맷을 쓰되, 특정 컨트롤러만 다른 응답이 필요할 때(예:
파일 업로드 API는 에러 메시지에 특정 필드가 더 필요하다든가) 지역 핸들러로 예외적으로
오버라이드할 수 있다는 뜻이기 때문이다. 반대로, 이 우선순위를 모르고 지역 핸들러를
남발하면 "왜 전역 규칙이 안 먹히지"라는 디버깅 시간을 낭비하게 된다.

## 전역 처리: @RestControllerAdvice

```java
@RestControllerAdvice
@Log4j2
public class APIControllerAdvice {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<?> handleArgsException(MethodArgumentNotValidException exception) {
        Map<String, Object> errors = new HashMap<>();
        exception.getBindingResult().getFieldErrors().forEach(fieldError ->
            errors.put(fieldError.getField(), fieldError.getDefaultMessage()));
        return new ResponseEntity<>(errors, HttpStatus.BAD_REQUEST);
    }
}
```

`@RestControllerAdvice`는 `@ControllerAdvice` + `@ResponseBody`다. 그래서
`@Controller` 선언이 따로 필요 없다. 둘의 실질적 차이는 응답 형태다:

- `@RestControllerAdvice` — JSON을 반환하는 REST API용. 메서드 반환값이 그대로
  응답 바디가 된다.
- `@ControllerAdvice` — HTML 뷰를 반환하는 전통적인 MVC 컨트롤러용. 반환값이
  뷰 이름으로 해석된다.

REST API 프로젝트에서 `@ControllerAdvice`를 잘못 쓰면, 에러 응답이 JSON이 아니라
뷰 이름을 찾다가 실패하는 이상한 결과로 이어진다 — 에러 상황에서 또 다른 에러가
발생하는 셈이다.

## 어디서 예외를 잡아야 하는가: 서비스 vs 컨트롤러

```java
public TodoDTO read(Long mno) {
    Optional<TodoDTO> result = todoRepository.getDTO(mno);
    TodoDTO todoDTO = result.orElseThrow(() -> new EntityNotFoundException("todo not found"));
    return todoDTO;
}
```

이 예시처럼 "존재하지 않으면 예외를 던진다"는 서비스 계층에서 하는 게 자연스럽다 —
컨트롤러는 이 데이터가 어디서 왔는지, 왜 없을 수 있는지 알 필요가 없다. 원칙을 정리하면:

- **예외는 발생 가능성이 있는 가장 가까운 곳에서 판단**하되(여기가 "존재하지 않는다"를
  가장 잘 아는 곳이므로), **처리(응답 변환)는 전역에서** 한다. 판단과 처리를 분리하는
  것이 핵심이다.
- 컨트롤러에서 서비스의 예외를 다시 try-catch로 감싸는 건 대개 관심사 침범이다 —
  컨트롤러가 서비스 내부 실패 사유까지 알아야 할 이유가 없다.
- `@ControllerAdvice`는 **예상치 못했거나, 여러 컨트롤러에 공통되는** 예외에 쓴다.
  특정 API에만 있는 특이 케이스까지 전역으로 몰아넣으면 전역 핸들러가 점점
  if-else 덩어리가 된다.

### 서비스에서 잡아서 삼키면 트랜잭션이 조용히 깨진다

```java
// 나쁜 예: 서비스가 예외를 잡아 로그만 남긴다
@Transactional
public void createCrew(CrewCreateDto dto) {
    try {
        if (crewRepository.existsByName(dto.getName())) {
            throw new IllegalStateException("이미 존재하는 크루 이름입니다.");
        }
        crewRepository.save(newCrew);
    } catch (IllegalStateException e) {
        log.error("크루 생성 실패: {}", e.getMessage());   // 그다음 뭘 반환해야 할지 애매해진다
    }
}
```

가장 위험한 건 트랜잭션이다. 서비스 안에서 예외를 catch해 삼키면 `@Transactional`은 메서드가
정상 종료했다고 보고 **롤백하지 않는다.** "잡아서 로깅만 했을 뿐인데" DB에는 일부만 반영된 채로
커밋될 수 있다. 서비스가 "사용자에게 뭐라고 보여 줄지"까지 고민하게 되는 것도 문제다.
그래서 서비스는 **던지기만 하고**, 컨트롤러는 **통과시키고**, 전역 핸들러가 **응답으로 바꾼다.**

## ErrorCode로 실패 케이스를 한 곳에 모은다

서비스가 던질 예외를 매번 새로 만들지 않고, 실패 케이스와 HTTP 상태·메시지를 enum 한 곳에 모은다.

```java
@Getter
@RequiredArgsConstructor
public enum ErrorCode {
    CREW_NOT_FOUND(HttpStatus.NOT_FOUND, "해당 크루를 찾을 수 없습니다."),
    CREW_NAME_DUPLICATED(HttpStatus.CONFLICT, "이미 존재하는 크루 이름입니다.");

    private final HttpStatus status;
    private final String message;
}

@Getter
public class BusinessException extends RuntimeException {
    private final ErrorCode errorCode;
    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }
}
```

```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)          // 우리가 예상한 실패
    public ResponseEntity<ErrorResponse> handleBusiness(BusinessException ex) {
        ErrorCode code = ex.getErrorCode();
        return ResponseEntity.status(code.getStatus())
                .body(new ErrorResponse(code.name(), code.getMessage()));
    }

    @ExceptionHandler(Exception.class)                  // 예상 못 한 실패
    public ResponseEntity<ErrorResponse> handleUnknown(Exception ex) {
        log.error("처리되지 않은 예외", ex);
        return ResponseEntity.internalServerError()
                .body(new ErrorResponse("INTERNAL_SERVER_ERROR", "서버 내부 오류입니다."));
    }
}
```

- 새 실패 케이스는 enum 상수 하나로 추가되고, 서비스는 고르기만 하면 된다.
- `code.name()`(enum 상수 이름)을 응답의 오류 코드로 쓰면 클라이언트가 문자열로 분기할 수 있다.
- **예상한 실패**는 구체적인 메시지를, **예상 못 한 실패**는 내부 정보 없이 일반화된 500만 준다.
  이 구분이 없으면 스택트레이스나 예외 원문이 클라이언트에 그대로 노출된다.

응답 본문 형식을 표준(RFC 9457)에 맞추는 방법은
[Spring Boot Problem Details 글](/posts/spring-boot-problem-details/)에 정리했다.

## 실무에서 자주 놓치는 지점: 예외 타입의 세분화

`MethodArgumentNotValidException`과 `MethodArgumentTypeMismatchException`처럼
Spring이 이미 세분화해서 던져주는 예외를 뭉뚱그려 하나의 `Exception.class` 핸들러로
잡으면, 클라이언트에게 "정확히 뭐가 잘못됐는지"를 전달할 수 없다. 유효성 검증 실패
(400, 필드별 메시지)와 인증 실패(401)와 서버 내부 오류(500)는 근본적으로 다른
클라이언트 대응을 요구하므로, 예외 타입을 세분화해서 매핑하는 만큼 API 사용성이
좋아진다. 반대로 너무 잘게 쪼개면 `@ExceptionHandler` 메서드가 수십 개로 늘어나는데,
이 균형점은 "클라이언트가 이 에러를 보고 다르게 행동해야 하는가"를 기준으로 잡는
게 실용적이다 — 클라이언트 대응이 같다면 같은 핸들러로 묶어도 된다.

## 정리

- 예외는 **판단은 가장 가까운 곳(보통 서비스)에서 던지고, 응답 변환은 전역 핸들러에서** 한다.
- 서비스에서 예외를 삼키면 `@Transactional` 롤백이 일어나지 않는다.
- `@ExceptionHandler`·`@ControllerAdvice`는 DispatcherServlet 안의 예외만 잡는다. 필터 예외는 따로 처리한다.
- 실패 케이스는 ErrorCode로 모으고, 예상 못 한 예외는 내부 정보 없이 500으로 응답한다.
