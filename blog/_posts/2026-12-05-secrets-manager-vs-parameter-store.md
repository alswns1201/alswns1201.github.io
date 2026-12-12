---
title: "Secrets Manager와 Parameter Store는 무엇이 다른가 — 비용, 교체, 처리량, 공유로 고르기"
date: 2026-12-05 13:00:00 +0900
categories: [AWS]
---
{% raw %}

> 이 글이 답하는 질문: 둘 다 값을 암호화해 저장하고 IAM으로 읽게 하는데, 무엇이 달라서 언제 어느 쪽을 써야 하나?
>
> **한 줄 답:** Parameter Store는 **설정 저장소**, Secrets Manager는 **비밀 값의 수명 주기(교체·복제·공유) 관리**다. 자동 교체·계정 간 공유·리전 복제·큰 값이 필요하면 Secrets Manager, 아니면 Parameter Store로 충분하다.

## 핵심 개념

| | Parameter Store | Secrets Manager |
|---|---|---|
| 구조 | 경로 `/myapp/prod/db/url`, 경로 단위 조회·권한 | 함께 바뀌는 값을 JSON으로 묶음 |
| 크기 | 표준 4KB / 고급 8KB | 64KB |
| 비용 | 표준 무료 | 시크릿당 월 요금 + 호출 요금 |
| 자동 교체 | 없음 | Lambda 교체, RDS 등 관리형 교체 |
| 기본 처리량 | 낮음 | 높음 |
| 다른 계정 / 리전 | 고급 + RAM / 직접 복사 | 리소스 정책 / 복제본 시크릿 |

(수치는 대략값. 정확한 값은 요금·할당량 문서를 본다.)

## 왜 그런가

- **교체가 가장 큰 차이다.** Secrets Manager는 `AWSPENDING` 생성 → 대상 반영 → 테스트 → `AWSCURRENT` 전환을 하고 직전 값은 `AWSPREVIOUS`로 남긴다. 단 "자동"은 교체 Lambda와 앱 캐시 갱신까지 설계했을 때다. 외부 회사가 발급한 키는 우리가 못 바꾸니 Parameter Store로도 충분하다.
- **"얼마나 자주 읽나"에서 터진다.** 요청마다 읽으면 Parameter Store는 throttling, Secrets Manager는 호출 비용이 쌓인다. 배포 때 Pod 수십 개가 동시에 읽는 순간이 위험하다. 시작 시 읽고 캐시한다.
- **읽는 쪽은 거의 같다.** `spring.config.import`, ECS `secrets`, External Secrets 모두 둘 다 지원하고, Parameter Store 경로로 Secrets Manager 값을 읽을 수도 있어 혼합 구성이 흔하다.
- **비밀은 `SecureString`으로.** `String`이면 평문으로 보인다. 고객 관리형 KMS 키를 쓰면 읽는 역할에 복호화 권한도 준다.

## 직접 해 본 것

- **상황:** 실무에서 여러 AWS 계정의 서비스가 같은 키를 읽어야 했다. 한편 신규 서비스의 일반 설정은 Parameter Store에 두고 있었다.
- **판단:** 계정 간 공유가 필요한 키는 리소스 정책으로 공유되는 Secrets Manager에, 나머지 설정은 Parameter Store에 뒀다.
- **배운 것:** "어느 서비스가 더 좋나"가 아니라 "이 값은 누가 바꾸고, 누가 읽나"로 나눈다. 공유 구조와 교체 순서는 [공유 키 글](/posts/aws-secrets-manager-shared-key/)에 있다.

## 요약

- Parameter Store는 설정 저장소, Secrets Manager는 비밀 수명 주기 관리.
- 교체·공유·복제·큰 값이면 Secrets Manager, 아니면 Parameter Store.
- 어느 쪽이든 캐시해서 읽는다.

관련 글: [EKS는 무엇을 대신 해 주나](/posts/aws-eks-basics/)
{% endraw %}
