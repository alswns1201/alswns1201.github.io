---
title: "안내 메일을 코드 배포 없이 바꾸며 보내려면 — AWS SES 템플릿과 커밋 후 비동기 발송"
date: 2026-10-17
categories: [AWS]
---
{% raw %}

> 이 글이 답하는 질문: 서비스 안내 메일을 SES로 보낼 때, 문구·디자인 변경에 배포가 필요 없게 하고 본 로직의 트랜잭션과 엉키지 않게 하려면 어떻게 구성하나?

## 핵심 개념: 템플릿은 SES에, 서버는 "이름 + 변수"만

```
디자이너 HTML → {{name}} 같은 변수 자리 정의 → SES 템플릿으로 등록(create/update-template)
서버: sendTemplatedEmail(템플릿 이름, {"name":"홍길동","processedAt":"…"})
```

메일 HTML이 서버 코드에 문자열로 있으면 문구 하나 바꾸는 데도 배포가 필요하다. 템플릿을 SES에 두면 **템플릿만 다시 올리면 된다.** 서버는 어떤 템플릿에 어떤 값을 넣을지만 안다.

| 준비 | 이유 |
|---|---|
| 도메인 인증(DKIM CNAME) + SPF·DMARC | 스팸함으로 덜 빠진다 |
| 샌드박스 해제(프로덕션 액세스 요청) | 해제 전엔 인증된 주소로만 보낼 수 있다. 승인에 시간이 걸리니 일정 전에 |
| 서버 IAM 역할에 `ses:SendTemplatedEmail` | SMTP 비밀번호를 따로 관리하지 않으려고 SDK 방식을 고름 |
| 리전 일치 | 인증·템플릿 모두 리전별이다. 다르면 "인증되지 않은 주소" 에러 |

## 왜 이렇게 구현하나

**`SesClient`는 빈 하나로 재사용한다.** 스레드 안전하고 커넥션 풀을 들고 있다. 의존성은 AWS SDK v2 BOM 아래 `ses` 모듈인데, 여기서 "v1"은 SDK가 아니라 SES API 버전이다(`sesv2` 모듈이 따로 있다). 템플릿 발송까지는 v1 API로 충분하다.

**`templateData`는 `ObjectMapper`로 만든다.** 문자열을 이어 붙이면 이름에 따옴표가 들어갈 때 깨진다. 템플릿에 있는 변수를 빠뜨리면 호출은 성공해도 SES가 렌더링 단계에서 발송을 실패 처리해 **에러 없이 메일만 안 나간다.** 템플릿을 바꿀 때는 개발 환경에서 먼저 보내 본다.

**발송은 커밋 이후, 별도 스레드에서.** 서비스에서 바로 SES를 부르면 발송 실패가 본 로직을 롤백시키거나, 롤백됐는데 메일은 나가는 일이 생긴다.

```java
@Transactional
public void complete(Long id) {
    // ... 본 로직
    events.publishEvent(new NoticeMailEvent(user.getEmail(), user.getName(), LocalDateTime.now()));
}

@Async
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void handle(NoticeMailEvent e) {
    try { sesMailSender.send(e.email(), "notice-complete", Map.of("name", e.name(), …)); }
    catch (Exception ex) { log.warn("안내 메일 발송 실패 to={}", e.email(), ex); }   // 본 로직에 영향 없음, 기록만
}
```

이벤트에는 "무슨 일이 있었는지"만 담고, 템플릿 이름과 변수 매핑은 리스너가 정한다. 알림 채널이 늘어도 리스너만 추가하면 된다. 응답의 `messageId`를 로그에 남기면 "메일이 안 왔다" 문의 때 SES 기록과 맞춰 볼 수 있다.

**운영에서 챙길 것.** 계정별 초당 발송 한도가 있어 대량 발송은 큐로 나눠 보낸다. 반송·스팸 신고 비율이 높으면 SES가 계정을 막으니, SNS로 반송을 받아 없는 주소로 계속 보내지 않게 한다.

## 예시

실무에서 사용자 안내 메일을 이 방식으로 붙였다. 디자이너·기획자에게 받은 HTML에서 사용자마다 달라지는 자리를 변수로 정의해 SES 템플릿으로 등록하고, 서버는 이벤트 리스너에서 템플릿 이름과 변수만 넘겨 보낸다. 도메인·주소·템플릿 이름은 예시로 바꿔 적었다.

실습 코드: [ses-template-mail](https://github.com/alswns1201/ses-template-mail)

## 요약

- 메일 HTML은 SES 템플릿으로 두고 서버는 템플릿 이름과 변수만 보낸다. 문구 변경에 배포가 필요 없다.
- 도메인 인증·샌드박스 해제·리전 일치를 먼저 하고, 변수 누락은 에러 없이 발송만 실패한다는 걸 안다.
- 발송은 `AFTER_COMMIT` + `@Async` 리스너에서 해 본 로직과 분리하고, 실패는 기록만 한다.

관련 글: [대량 앱 푸시를 API 서버에서 떼어 내려면](/posts/aws-sqs-lambda-app-push/) · [외부 API 호출을 DB 트랜잭션 밖으로 빼는 이유](/posts/external-api-call-outside-transaction/)
{% endraw %}
