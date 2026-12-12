---
title: "대량 앱 푸시를 API 서버에서 떼어 내려면 — SQS + Lambda + DynamoDB 구조"
date: 2026-10-17
categories: [AWS]
---
{% raw %}

> 이 글이 답하는 질문: 수만 명에게 보내는 앱 푸시를 API 서버가 직접 보내면 왜 문제가 되고, 큐와 Lambda로 나누면 각 단계는 무엇을 맡나?
>
> **한 줄 답:** **누구에게 보낼지(API)**와 **실제 발송(Lambda)**을 큐로 나눈다. API는 넣고 바로 응답하고, 발송은 큐가 트리거한다. 최소 한 번 전달이라 중복을 전제로 설계한다.

## 핵심 개념

![앱 푸시 발송 흐름: Producer → SQS → Lambda → FCM, 결과는 DynamoDB](/assets/img/posts/aws-sqs-lambda-app-push.png)

| 단계 | 하는 일 |
|---|---|
| API 서버·배치 | 대상을 골라 메시지로 묶어 SQS에 넣고 바로 응답 |
| SQS | 보낼 일을 들고 있는 버퍼. 실패하면 다시 보여서 재시도 |
| Lambda | FCM `send_each`로 발송, 결과를 DynamoDB에 기록 |
| DynamoDB | 발송 건별 통계, 사용자별 알림함 |

## 왜 그런가

- **API가 직접 보내면 요청 하나가 수만 건을 붙잡는다.** 재시작되면 어디까지 보냈는지 모르고, 다른 요청의 자원도 같이 쓴다. 큐를 두면 발송이 느려도 API는 영향이 없고, Lambda가 여러 개 떠서 나눠 처리한다.
- **메시지 하나에 여러 명을 묶는다.** 1명 = 1건이면 호출이 너무 많고, 너무 많이 묶으면 크기 한도와 재시도 단위가 커진다. `sendMessageBatch`는 일부만 실패할 수 있으니 `failed()`를 확인한다.
- **통계는 `ADD`로 원자적으로 더한다.** 동시에 뜬 Lambda가 "읽고 더하고 쓰기"를 하면 서로 덮어써 숫자가 빠진다.
- **재시도는 중복을 만든다.** 이미 받은 사람에게 또 가고 통계도 두 번 더해질 수 있다. DLQ를 붙이고 알림함은 `(알림 ID, 사용자 ID)` 키로 덮어쓰기가 되게 한다([큐 컨슈머 재시도](/posts/queue-consumer-retry-limits/)).

## 직접 해 본 것

- **상황:** 실무에서 관리자 전체 푸시와 조건 기반 자동 푸시를 만들어야 했다.
- **판단:** 두 경로가 같은 큐·같은 Lambda를 쓰게 해 발송 로직을 한 곳에 뒀다. 토큰이 없는 사용자도 알림함에서는 보이도록 발송과 기록을 분리했다. DynamoDB 키는 "내 알림 최신순" 같은 조회 방식부터 정하고 설계했다.
- **배운 것:** 이후 관리자 등록형 알림 엔진도 이 큐·Lambda를 그대로 재사용할 수 있었다([배치 중복 방지](/posts/batch-multi-instance-idempotency/)). 실습 코드: [sqs-lambda-push](https://github.com/alswns1201/sqs-lambda-push) (이름·숫자는 예시)

## 요약

- API는 대상만 골라 큐에 넣고, 발송은 Lambda가 한다.
- 묶음 크기는 호출 수·크기 한도·재시도 단위 사이에서, 통계는 `ADD`로.
- 재시도 중복을 전제로 DLQ와 멱등 저장.

관련 글: [SQS FIFO 메시지 그룹과 중복 제거 ID](/posts/aws-sqs-fifo-message-group-dedup/) · [AWS SES로 안내 메일 보내기](/posts/aws-ses-notice-mail/)
{% endraw %}
