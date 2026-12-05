---
title: "외부 API 호출을 DB 트랜잭션 밖으로 빼는 이유"
date: 2026-11-28 12:30:00 +0900
categories: [Java/Spring]
---
{% raw %}

이런 코드는 자연스러워 보인다.

```java
@Transactional
public void approve(Long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    PaymentResult result = paymentClient.approve(order.paymentKey(), order.amount()); // 외부 HTTP 호출
    order.markPaid(result.approvedAt());
    pushClient.send(order.userId(), "결제가 완료됐어요");                            // 외부 HTTP 호출
}
```

조회하고, 외부에 요청하고, 결과를 저장한다. 하나의 업무니까 하나의 트랜잭션으로 묶는 게 맞아 보인다.
그런데 이 구조는 **외부 시스템이 느려지는 순간 우리 서비스 전체를 멈추게 하고**, 실패했을 때는 **롤백이 되는 것처럼 보이지만 실제로는 되돌릴 수 없는 상태**를 만든다.

이 글은 트랜잭션 안의 외부 호출이 만드는 문제 세 가지와, Spring에서 호출을 밖으로 빼는 방법을 정리한다.

> 글에 나오는 클래스·메서드 이름은 모두 예시다. 외부 API는 결제 승인, 푸시 발송, 메일 발송처럼 HTTP로 다른 시스템을 부르는 모든 호출을 뜻한다.

## 문제 1. 외부 호출 시간만큼 DB 연결을 붙잡는다

`@Transactional` 메서드에 들어가면 Spring은 커넥션 풀에서 연결을 하나 빌려 트랜잭션을 시작하고, **메서드가 끝나 커밋할 때까지 그 연결을 돌려주지 않는다.**
트랜잭션 안에서 외부 API를 2초 동안 기다리면, 그 2초 동안 DB 연결 하나가 **아무 쿼리도 안 하면서** 묶여 있다.

커넥션 풀 크기가 10이라고 하자. (리틀의 법칙으로 계산하면)

| 외부 호출 시간 | 요청 하나가 연결을 잡는 시간 | 이 API가 감당하는 최대 처리량 |
|---|---|---|
| 50ms (평소) | 약 60ms | 초당 약 160건 |
| 2초 (외부가 느려짐) | 약 2초 | 초당 **5건** |
| 10초 (외부 타임아웃) | 약 10초 | 초당 **1건** |

외부 시스템이 느려지면 이 API만 느려지는 게 아니다. 풀이 바닥나면 **외부 호출과 아무 상관없는 다른 API들도** 연결을 못 받아 `connectionTimeout`에 걸린다.
외부 장애가 우리 서비스 전체 장애로 번지는 전형적인 경로다. 풀 크기와 점유 시간의 관계는 [Pod가 여러 대일 때 DB 커넥션 풀 크기 정하기](/posts/db-connection-pool-sizing-multi-pod/)에서 더 자세히 다뤘다.

`SELECT ... FOR UPDATE`로 행을 잠근 상태라면 더 나쁘다. 외부 호출을 기다리는 동안 **행 잠금까지** 유지되어, 같은 행을 건드리는 다른 요청이 줄줄이 기다린다.

## 문제 2. 롤백은 외부 호출을 되돌리지 못한다

트랜잭션의 롤백은 **이 DB 안에서 한 일**만 되돌린다. 이미 나간 HTTP 요청은 되돌릴 방법이 없다.

```
결제 승인 API 호출 ── 성공 (외부에서는 돈이 빠져나감)
order.markPaid(...)
푸시 발송 ── 성공 (사용자는 "결제 완료" 알림을 받음)
커밋 ── 실패 (제약 조건 위반, 데드락, 커밋 시점 타임아웃 …)
→ 롤백: DB에는 결제 안 된 주문
```

외부에서는 결제가 됐고 사용자는 알림까지 받았는데, 우리 DB에는 결제 기록이 없다. 트랜잭션으로 묶었으니 "전부 아니면 전무"라고 생각했지만, 실제로는 **외부 쪽만 남은 반쪽 상태**다.

그럼 순서를 바꿔서 커밋 뒤에 호출하면 될까?

```
DB 커밋 (결제 완료로 저장) → 결제 승인 API 호출 ── 실패
→ DB에는 결제 완료, 외부에는 결제 없음
```

이번엔 반대쪽 반쪽 상태다. **DB와 외부 시스템을 하나의 원자적 작업으로 묶는 방법은 없다.** (분산 트랜잭션은 외부 API가 그 프로토콜을 지원해야 하고, 일반적인 HTTP API는 지원하지 않는다.)

그래서 질문을 바꿔야 한다. "어떻게 하면 둘 다 성공하거나 둘 다 실패하게 할까"가 아니라 **"중간에 실패하면 어떤 상태가 남고, 그 상태에서 어떻게 복구할까"** 다.

## 문제 3. 실패의 경계가 흐려진다

트랜잭션 안에서 외부 호출이 예외를 던지면 트랜잭션 전체가 롤백된다. 외부 호출 전 DB 작업도 같이 사라진다.

- "결제 요청을 보냈다"는 기록조차 남지 않아, 외부에서는 승인됐는데 타임아웃으로 응답만 못 받은 경우를 나중에 추적할 수 없다.
- 반대로 외부 호출의 사소한 실패(푸시 발송 실패)가 핵심 작업(결제 저장)까지 롤백시킨다.

## 해결: 트랜잭션을 나누고 상태로 잇는다

외부 호출 전후로 트랜잭션을 나누고, 중간 상태를 DB에 남긴다.

```
[트랜잭션 1] 조회 + 상태를 PENDING으로 저장 → 커밋 (연결 반납)
[트랜잭션 없음] 외부 API 호출
[트랜잭션 2] 결과 저장 (PAID / FAILED) → 커밋
```

- 외부 호출 동안 **DB 연결을 잡고 있지 않다.**
- 외부 호출 전에 "요청을 보내려 한다"는 사실이 **커밋된 상태로 남는다.** 서버가 외부 호출 직후 죽어도 `PENDING`으로 남은 주문을 찾아 외부에 상태를 조회하거나 다시 요청할 수 있다.
- 다시 요청할 때 외부 API가 **멱등 키**(같은 키로 두 번 요청하면 한 번만 처리)를 지원하면, 주문 ID 같은 값을 멱등 키로 보내 중복 승인을 막는다.

### Spring에서 쪼개는 방법 1: TransactionTemplate

한 메서드 안에서 트랜잭션 범위를 직접 정한다. 가장 명시적이다.

```java
@Service
@RequiredArgsConstructor
public class ApproveService {

    private final TransactionTemplate tx;
    private final OrderRepository orderRepository;
    private final PaymentClient paymentClient;

    public void approve(Long orderId) {
        // 1) 짧은 트랜잭션: 상태 표시
        PaymentRequest request = tx.execute(status -> {
            Order order = orderRepository.findById(orderId).orElseThrow();
            order.markPending();
            return PaymentRequest.of(order);
        });

        // 2) 트랜잭션 밖: 외부 호출 (타임아웃은 클라이언트에 반드시 설정)
        PaymentResult result = paymentClient.approve(request, /* idempotencyKey */ "order-" + orderId);

        // 3) 짧은 트랜잭션: 결과 저장
        tx.executeWithoutResult(status -> {
            Order order = orderRepository.findById(orderId).orElseThrow();
            if (result.success()) order.markPaid(result.approvedAt());
            else order.markFailed(result.reason());
        });
    }
}
```

`approve()` 자체에는 `@Transactional`을 붙이지 않는다. 붙이면 바깥 트랜잭션이 전체를 감싸서 쪼갠 의미가 없어진다.

### 방법 2: 트랜잭션 메서드를 다른 빈으로 분리

```java
public void approve(Long orderId) {
    PaymentRequest request = orderTxService.markPending(orderId);   // @Transactional, 다른 빈
    PaymentResult result = paymentClient.approve(request, ...);
    orderTxService.saveResult(orderId, result);                     // @Transactional, 다른 빈
}
```

여기서 흔한 함정은 **같은 클래스 안의 `@Transactional` 메서드를 호출하는 것**이다. 프록시를 거치지 않아서 트랜잭션이 적용되지 않는다.
반드시 다른 빈으로 분리하거나 방법 1을 쓴다. 원리는 [private 메서드에 @Transactional을 걸면 안 되는 이유](/posts/transactional-private-method/)와 같다.

### 방법 3: 커밋 뒤에 하면 되는 일은 이벤트로

푸시·메일처럼 **"DB 작업이 확정된 뒤에 알리기만 하면 되는"** 호출은 커밋 이후 이벤트로 뺀다.

```java
@Transactional
public void complete(Long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    order.complete();
    events.publishEvent(new OrderCompleted(order.getId(), order.getUserId()));
}

@Component
class OrderCompletedListener {
    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void on(OrderCompleted event) {
        pushClient.send(event.userId(), "주문이 완료됐어요");
    }
}
```

- 커밋이 실패하면 리스너가 실행되지 않으니 **"저장 안 됐는데 알림은 간" 상태가 없다.**
- 대신 커밋 후 서버가 죽거나 발송이 실패하면 알림이 빠진다. 반드시 가야 하는 알림이면 아래 아웃박스 패턴을 쓴다.
- `AFTER_COMMIT` 리스너 안에서 DB에 다시 쓰려면 `REQUIRES_NEW`로 새 트랜잭션을 열어야 한다. 원래 트랜잭션은 이미 끝났기 때문이다.

### 방법 4: 반드시 보내야 한다면 아웃박스

비즈니스 데이터와 "보낼 메시지"를 **같은 트랜잭션에서 같은 DB에 저장**하고, 별도 프로세스가 저장된 메시지를 읽어 외부로 보낸다.
DB 커밋과 메시지 기록이 원자적이니 빠지는 일이 없고, 보내는 쪽은 재시도하면 된다(대신 최소 한 번 전달이므로 받는 쪽이 멱등해야 한다).

## 놓치기 쉬운 곳: Open Session In View

Spring Boot는 `spring.jpa.open-in-view`가 기본으로 `true`다(그래서 기동할 때 경고 로그를 남긴다). 이 설정이 켜져 있으면 JPA 영속성 컨텍스트가 **HTTP 요청이 끝날 때까지** 열려 있고,
한 번 DB 연결을 받은 요청은 트랜잭션이 끝난 뒤에도 **응답을 다 쓸 때까지 연결을 유지할 수 있다.**

서비스 계층에서 트랜잭션을 잘 쪼개도, 컨트롤러가 그 뒤에 외부 API를 호출하면 그 시간만큼 연결이 묶인다. 트랜잭션 경계를 신경 쓰는 서비스라면 `open-in-view: false`로 끄고,
지연 로딩이 필요한 데이터는 트랜잭션 안에서 미리 DTO로 바꿔서 반환한다.

## 그래도 안에 두어도 되는 경우가 있나

- **같은 DB를 쓰는 내부 호출**(사실상 같은 트랜잭션 자원)이 아니라면, "빠른 외부 호출이니까 괜찮다"는 대부분 틀린다. 평소 50ms인 호출도 장애 때는 타임아웃까지 간다. 위험은 평균 시간이 아니라 **최악의 시간**이 결정한다.
- 외부 시스템이 분산 트랜잭션에 참여하는 특수한 경우(XA를 지원하는 메시지 브로커 등)는 예외지만, 일반적인 HTTP API에는 해당하지 않는다.

## 예시: 푸시 발송 워커

결제 알림을 보내는 워커에서 FCM 발송을 트랜잭션 밖으로 뺐다. 매장에 연결된 기기 목록을 조회하고 **연결을 반납한 뒤** 발송하고, 토큰이 무효인 기기가 있을 때만 짧은 쓰기 트랜잭션으로 연결을 해제한다.
발송을 기다리는 동안 DB 연결을 붙잡지 않으므로, 외부 푸시 서버가 느려져도 커넥션 풀이 마르지 않고 풀 크기도 작게 유지할 수 있다.

## 흔한 실수

- **클래스 전체에 `@Transactional`을 붙인다.** 외부 호출 메서드까지 트랜잭션에 들어간다.
- **같은 클래스 안에서 트랜잭션 메서드를 나눠 호출한다.** 프록시를 안 거쳐 쪼갠 게 무효가 된다.
- **외부 클라이언트에 타임아웃을 안 건다.** 트랜잭션 밖으로 뺐어도 요청 스레드가 무한정 묶인다.
- **`readOnly = true`면 괜찮다고 생각한다.** 읽기 전용 트랜잭션도 연결을 잡는다.
- **중간 상태 없이 쪼갠다.** 트랜잭션 1과 2 사이에 실패하면 무슨 일이 있었는지 아무 흔적이 없다.

## 정리

> 트랜잭션 안의 외부 호출은 **외부가 느려지는 시간만큼 DB 연결과 잠금을 붙잡아** 장애를 우리 서비스 전체로 번지게 하고, 롤백은 이미 나간 호출을 되돌리지 못해 **반쪽 상태**를 만든다.
> 외부 호출 전후로 트랜잭션을 나누고 `PENDING` 같은 중간 상태를 커밋해 두면, 연결은 짧게 쓰고 실패는 상태로 추적해 복구할 수 있다. 알림처럼 커밋 뒤에 하면 되는 일은 `AFTER_COMMIT` 이벤트로, 반드시 가야 하는 메시지는 아웃박스로 보낸다.

## 참고

- [Spring Framework — Programmatic Transaction Management (TransactionTemplate)](https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html)
- [Spring Framework — Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [HikariCP — About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
- [microservices.io — Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
{% endraw %}
