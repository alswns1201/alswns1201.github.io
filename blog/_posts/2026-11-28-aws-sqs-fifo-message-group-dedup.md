---
title: "SQS FIFO 큐의 메시지 그룹 ID와 중복 제거 ID — 순서를 어디까지 지킬 것인가"
date: 2026-11-28 12:00:00 +0900
categories: [AWS]
---
{% raw %}

SQS FIFO 큐를 처음 쓰면 이름 그대로 "들어온 순서대로 나오는 큐"라고 생각하기 쉽다. 반은 맞다.
FIFO 큐는 **큐 전체의 순서**를 지키지 않는다. 지키는 건 **메시지 그룹 안의 순서**다. 그리고 그 그룹이 곧 **병렬 처리의 단위**이기도 하다.

FIFO 큐에 메시지를 넣을 때 정해야 하는 값은 두 개다.

- `MessageGroupId`: 이 메시지가 **어느 줄**에 서는가
- `MessageDeduplicationId`: 이 메시지가 **이미 들어온 것과 같은가**

이 두 값을 무엇으로 정하느냐에 따라 순서 보장 범위, 처리량, 중복 처리 방식이 모두 달라진다. 이 글은 두 값의 의미와 고르는 기준, 그리고 FIFO 큐가 보장하지 않는 것을 정리한다.

> 글에 나오는 큐 이름·이벤트·ID는 모두 예시다. 일반(Standard) 큐로 푸시를 비동기 발송하는 구조는 [SQS + Lambda + DynamoDB로 앱 푸시 보내기](/posts/aws-sqs-lambda-app-push/)에 정리했다.

## Standard 큐와 FIFO 큐

| | Standard | FIFO |
|---|---|---|
| 순서 | 최대한 지키려고 하지만 **보장 안 함** | **메시지 그룹 안에서** 보장 |
| 전달 | 최소 한 번 (같은 메시지가 두 번 올 수 있음) | 중복 제거 시간 안에서 한 번 |
| 처리량 | 사실상 제한 없음 | 고처리량 모드를 안 켜면 API 동작당 초당 300건, 배치(10건)로 초당 3,000메시지. 고처리량 모드는 리전별 한도 확인 |
| 큐 이름 | 자유 | `.fifo`로 끝나야 함 |
| 메시지별 지연(DelaySeconds) | 가능 | 불가 (큐 단위 지연만) |

순서가 중요하지 않고 중복을 소비자에서 걸러낼 수 있다면 Standard가 더 단순하고 빠르다. FIFO는 **같은 대상에 대한 이벤트가 순서대로 처리되어야 할 때** 쓴다.
예를 들어 주문 하나에 "결제 완료 → 배송 시작 → 배송 완료"가 이어지는데, 소비자가 "배송 완료"를 "결제 완료"보다 먼저 처리하면 상태가 거꾸로 된다.

## MessageGroupId: 순서의 단위이자 병렬의 단위

FIFO 큐 안에는 그룹 ID마다 **보이지 않는 줄**이 생긴다. 그룹 수에는 제한이 없고, 메시지를 넣을 때 붙인 값으로 줄이 자동으로 만들어진다.

```
그룹 order-1001:  [결제 완료] → [배송 시작] → [배송 완료]
그룹 order-1002:  [결제 완료] → [주문 취소]
그룹 order-1003:  [결제 완료]

소비자 A ─┐   같은 그룹은 한 번에 한 소비자만, 앞 메시지가 끝나야 다음 메시지
소비자 B ─┤   다른 그룹은 동시에
소비자 C ─┘
```

동작 규칙은 이렇다.

- 같은 그룹의 메시지는 **넣은 순서대로** 전달된다.
- 같은 그룹에 **아직 처리 중(in flight)인 메시지가 있으면**, 그 그룹의 다음 메시지는 누구에게도 전달되지 않는다. 앞 메시지가 삭제되거나 표시 제한 시간(visibility timeout)이 지나 다시 보이게 될 때까지 기다린다.
- 다른 그룹끼리는 아무 상관없이 동시에 전달된다.

즉 그룹 ID를 고르는 건 **"어떤 것끼리 순서를 지켜야 하는가"** 를 정하는 일이고, 동시에 **"최대 몇 줄로 나눠 병렬 처리할 수 있는가"** 를 정하는 일이다.

### 너무 굵게 잡으면: 한 줄짜리 큐

```java
.messageGroupId("all")   // 모든 메시지가 같은 그룹
```

모든 메시지가 한 줄에 선다. 소비자를 10대 띄워도 한 번에 한 메시지만 처리된다. 메시지 하나가 느리면 전체가 밀린다.

### 너무 잘게 잡으면: 순서 보장이 없다

```java
.messageGroupId(UUID.randomUUID().toString())   // 메시지마다 다른 그룹
```

메시지마다 줄이 따로라서 전부 병렬로 처리된다. 처리량은 좋지만 순서 보장이 사라진다. 이럴 거면 Standard 큐와 다를 게 없다.

### 순서가 필요한 대상을 그룹으로

**상태가 바뀌는 대상의 ID**를 그룹으로 잡는다. 주문 이벤트라면 주문 ID, 계좌 입출금이라면 계좌 ID, 사용자별 알림이라면 사용자 ID처럼.
"이 대상의 이벤트끼리는 순서가 중요하고, 다른 대상과는 상관없다"는 단위다.

### 뜨거운 그룹

그룹 하나의 처리는 결국 한 줄이다. 특정 대상에 이벤트가 몰리면(큰 거래처 하나에 주문이 쏟아지는 경우 등) 그 그룹만 밀린다.
FIFO 큐의 처리량 한도도 그룹 단위로 나뉘어 적용되므로, 그룹 하나에 몰리는 양이 많다면 그룹을 더 잘게 나눌 수 있는지(대상 ID + 하위 구분) 검토한다.

## 독 메시지는 그룹 전체를 막는다

FIFO 큐에서 가장 조심해야 할 점이다. 어떤 메시지가 처리할 때마다 실패한다고 하자.

1. 소비자가 받아서 실패하고, 삭제하지 않는다.
2. 표시 제한 시간이 지나 다시 보인다. 같은 그룹의 다음 메시지들은 **그 사이 계속 대기**한다.
3. 다시 받아서 또 실패한다. 반복.

DLQ 설정(`maxReceiveCount`)이 있으면 정해진 횟수 뒤 DLQ로 옮겨지고 그제야 줄이 풀린다. 그동안 그룹이 멈춰 있는 시간은 대략 **표시 제한 시간 × 최대 수신 횟수**다.
DLQ 설정이 없으면 보존 기간(기본 4일)이 끝날 때까지 그 그룹은 멈춘다.

그래서 FIFO 소비자는 **다시 해도 성공할 수 없는 오류(메시지 형식 오류, 대상이 없는 경우 등)는 바로 삭제하고 기록을 남기는** 편이 낫다.
어떤 오류를 재시도하고 어떤 오류를 버릴지는 [큐 컨슈머는 재시도를 언제까지 해야 할까](/posts/queue-consumer-retry-limits/)에서 이어서 다룬다.

FIFO 큐의 DLQ도 FIFO 큐여야 한다. DLQ에서 원래 큐로 다시 넣을 때(redrive)는 그 사이 같은 그룹의 뒤 메시지가 이미 처리됐을 수 있다는 점, 즉 **순서가 이미 깨졌다는 점**을 감안해야 한다.

## MessageDeduplicationId: 5분 안의 같은 메시지를 거른다

FIFO 큐는 같은 중복 제거 ID를 가진 메시지가 **5분 안에** 다시 들어오면, `SendMessage`에는 성공으로 응답하지만 큐에는 넣지 않는다.

이게 필요한 이유는 보내는 쪽의 재시도다.

```
프로듀서 ── SendMessage ──▶ SQS (저장 성공)
        ◀── 응답 유실 (네트워크 타임아웃) ──
프로듀서: "실패했나?" → 다시 SendMessage
```

응답만 유실됐을 뿐 메시지는 이미 들어가 있다. 재시도하면 같은 메시지가 두 번 들어간다. 중복 제거 ID가 같으면 두 번째는 걸러진다.
AWS SDK가 자동 재시도를 하므로 이 상황은 생각보다 자주 생긴다.

### 무엇으로 정하나

| 방식 | 동작 | 주의 |
|---|---|---|
| 직접 지정 | 내가 넣은 값으로 판단 | 값이 무엇을 대표하는지가 곧 중복의 정의 |
| 내용 기반(ContentBasedDeduplication) | 메시지 본문의 SHA-256으로 판단 | 본문에 생성 시각·요청 ID 같은 매번 바뀌는 값이 있으면 **절대 중복으로 안 걸린다** |

중복 제거 ID는 **업무상 같은 일을 가리키는 키**로 정한다. 주문 이벤트라면 `주문 ID + 이벤트 종류`, 외부에서 받은 통지라면 그 통지의 고유 ID.
이렇게 하면 SDK 재시도뿐 아니라 **업스트림이 같은 이벤트를 두 번 보낸 경우**도 5분 안이면 같이 걸러진다.

반대로 요청마다 새로 만드는 UUID를 쓰면 SDK 재시도는 걸러지지 않는다(재시도 때 UUID를 다시 만들면). 재시도를 내가 직접 구현한다면 **재시도할 때 같은 ID를 재사용**해야 한다.

### 중복 제거 범위

기본은 큐 전체에서 중복 ID를 비교한다. 고처리량 모드를 쓰려면 범위를 **메시지 그룹 단위**(`DeduplicationScope=messageGroup`)로 바꿔야 한다. 이때는 다른 그룹에 같은 중복 ID가 있어도 다른 메시지로 본다.
중복 ID가 그룹 ID를 포함하는 값(주문 ID 기반 등)이라면 실질적인 차이는 없다.

## "정확히 한 번"의 범위

FIFO 큐 문서에 나오는 exactly-once processing은 범위가 좁다.

- **보내는 쪽**: 5분 안의 같은 중복 ID만 거른다. 6분 뒤 같은 이벤트가 오면 새 메시지다.
- **받는 쪽**: 소비자가 메시지를 받아 처리하다가 **표시 제한 시간 안에 삭제하지 못하면** 메시지는 다시 보이고, 다시 처리된다. 처리 결과(DB 저장, 외부 호출)는 이미 한 번 일어났는데 말이다.

그래서 FIFO 큐를 써도 소비자는 여전히 **멱등**해야 한다. 처리 결과를 저장할 때 메시지의 업무 키로 중복을 막거나, "이미 처리됨" 상태를 확인한다.
DB UNIQUE 키로 결과를 한 번만 남기는 방법은 [배치 서버가 여러 대일 때 같은 알림을 두 번 보내지 않기](/posts/batch-multi-instance-idempotency/)에서 다뤘다.

그리고 **메시지 하나의 처리 시간 상한을 표시 제한 시간보다 충분히 짧게** 잡는다. 처리 중 외부 호출이 타임아웃까지 걸리는 최악의 경우를 더해도 표시 제한 시간 안에 끝나야 한다.

## 코드

AWS SDK for Java v2 기준 프로듀서:

```java
public void publish(OrderEvent event) {
    sqsClient.sendMessage(SendMessageRequest.builder()
            .queueUrl(queueUrl)                                         // ...order-events.fifo
            .messageGroupId("order-" + event.orderId())                 // 주문 단위로 순서 보장
            .messageDeduplicationId(event.orderId() + ":" + event.type()) // 같은 주문의 같은 이벤트는 1번만
            .messageBody(objectMapper.writeValueAsString(event))
            .build());
}
```

소비자 쪽 규칙:

```java
void handle(Message message) {
    OrderEvent event;
    try {
        event = parse(message.body());
    } catch (InvalidMessageException e) {
        log.warn("버릴 메시지 id={}", message.messageId(), e);
        delete(message);              // 다시 받아도 소용없음 → 줄을 막지 않게 바로 삭제
        return;
    }

    processIdempotently(event);       // 두 번 처리돼도 결과가 같게
    delete(message);                  // 성공했을 때만 삭제
    // 일시 오류로 예외가 나면 삭제하지 않음 → 표시 제한 시간 뒤 다시 받음
}
```

### Lambda로 소비할 때

SQS FIFO를 Lambda 이벤트 소스로 붙이면 Lambda가 그룹 순서를 지켜서 배치를 넘겨준다. 부분 실패 응답(`ReportBatchItemFailures`)을 쓸 때 FIFO에서는 규칙이 하나 더 있다.
**배치 안에서 실패가 하나 나오면 그 뒤 메시지는 처리하지 말고, 실패한 메시지와 처리하지 않은 메시지를 모두 실패로 돌려줘야 한다.** 뒤 메시지만 성공시키면 같은 그룹 안에서 순서가 뒤집힌다.

## 예시: 매장별 결제 알림

결제가 승인되면 그 매장에 연결된 휴대폰들에 푸시를 보내는 서비스를 설계하면서, **메시지 그룹 ID = 매장, 중복 제거 ID = 거래 ID**로 잡았다.
같은 매장의 알림은 순서대로, 다른 매장끼리는 동시에 처리된다. 결제 통지를 보내는 쪽이 재전송하거나 우리 쪽 발행이 재시도돼도, 5분 안에 들어온 같은 거래는 큐에 한 번만 들어간다.
5분이 지난 재통지는 큐가 막아 주지 못하므로 수신 로그로 감지하도록 했고, 앱도 같은 거래 ID는 한 번만 저장하게 맞췄다.

## 흔한 실수

- **그룹 ID를 상수 하나로 둔다.** 순서는 지켜지지만 소비자를 늘려도 처리량이 안 늘어난다.
- **그룹 ID를 메시지마다 랜덤으로 둔다.** FIFO 큐를 쓰는 의미가 사라진다.
- **내용 기반 중복 제거를 켜 놓고 본문에 타임스탬프를 넣는다.** 중복이 하나도 안 걸러진다.
- **재처리할 수 없는 메시지를 계속 실패시킨다.** 그 그룹 전체가 DLQ로 넘어갈 때까지 멈춘다.
- **FIFO니까 소비자는 멱등하지 않아도 된다고 생각한다.** 표시 제한 시간을 넘기면 다시 처리된다.
- **고처리량 모드 한도를 그룹 하나에도 적용된다고 생각한다.** 처리량은 그룹 수에 걸쳐 나뉜다. 그룹 하나는 결국 한 줄이다.

## 정리

> FIFO 큐는 큐 전체가 아니라 **메시지 그룹 안의 순서**를 지킨다. 그룹 ID는 순서를 지킬 범위이자 병렬 처리의 단위라서, **상태가 바뀌는 대상의 ID**로 잡는 게 기본이다.
> 중복 제거 ID는 5분 안의 같은 메시지를 거르는 장치로, **업무상 같은 일을 가리키는 키**로 정해야 SDK 재시도와 업스트림 중복을 함께 거를 수 있다.
> 그래도 소비 쪽 재처리는 막지 못하므로 소비자는 멱등하게 만들고, 다시 해도 소용없는 메시지는 바로 지워서 그룹이 멈추지 않게 한다.

## 참고

- [Amazon SQS FIFO queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html)
- [Using the message group ID](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagegroupid-property.html)
- [Using the message deduplication ID](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagededuplicationid-property.html)
- [High throughput for FIFO queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/high-throughput-fifo.html)
- [Using Lambda with Amazon SQS — partial batch responses](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)
{% endraw %}
