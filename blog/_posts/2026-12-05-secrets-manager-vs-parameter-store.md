---
title: "Secrets Manager와 Parameter Store는 무엇이 다른가 — 비용, 교체, 처리량, 공유로 고르기"
date: 2026-12-05 13:00:00 +0900
categories: [AWS]
---
{% raw %}

> 이 글이 답하는 질문: 둘 다 값을 암호화해 저장하고 IAM으로 읽게 하는데, 무엇이 달라서 언제 어느 쪽을 써야 하나?

## 핵심 개념: 출발점이 다르다

- **Parameter Store**: 애플리케이션 **설정 값 전반**을 경로 계층으로 모아 두는 저장소. 비밀도 넣을 수 있다.
- **Secrets Manager**: **비밀 값의 수명 주기**(교체·버전 전환·복제·공유)를 관리하는 서비스. 저장은 그 일부다.

| | Parameter Store | Secrets Manager |
|---|---|---|
| 구조 | 경로 `/myapp/prod/db/url`, 경로 단위 일괄 조회·권한 | 시크릿 하나에 함께 바뀌는 값을 JSON으로 묶음 |
| 크기 | 표준 4KB / 고급 8KB | 64KB |
| 비용 | 표준 무료 | 시크릿당 월 요금 + 호출 요금 |
| 자동 교체 | 없음 | Lambda 교체, RDS 등은 관리형 교체 |
| 기본 처리량 | 낮음(초당 수십 건 수준) | 높음 |
| 다른 계정 | 고급 파라미터 + AWS RAM | 리소스 정책으로 직접 허용 |
| 다른 리전 | 직접 복사 | 복제본 시크릿 |

(수치는 대략값. 정확한 값은 요금·할당량 문서를 본다.)

## 왜 이 차이가 선택을 가르나

**교체가 가장 큰 차이다.** Secrets Manager는 `AWSPENDING`에 새 값을 만들고 → 대상 시스템에 반영 → 접속 테스트 → `AWSCURRENT`로 전환하며, 직전 값은 `AWSPREVIOUS`로 남는다. 앱은 항상 `AWSCURRENT`를 읽으면 된다. 다만 "자동"은 교체 Lambda, 대상 시스템 반영, 앱 캐시 갱신까지 설계했을 때 얘기다.

| 값의 성격 | 적합 |
|---|---|
| 우리가 바꿀 수 있는 DB 비밀번호 | Secrets Manager (관리형 교체) |
| 외부 회사가 발급한 API 키 | 우리 마음대로 못 바꾼다. Parameter Store로도 충분 |
| 우리가 만든 서명·암호화 키 | 둘 다 가능. "구 키·신 키 공존" 앱 설계가 핵심 |
| URL·기능 플래그 | Parameter Store |

**처리량과 비용은 "얼마나 자주 읽나"에서 터진다.** 요청마다 읽으면 Parameter Store는 `ThrottlingException`, Secrets Manager는 호출 비용이 쌓인다. 특히 배포 때 Pod 수십 개가 동시에 뜨며 한꺼번에 읽는 순간이 위험하다. 정답은 **시작 시 읽고 캐시**하는 것이다. Secrets Manager는 값마다 시크릿을 만들면 개수만큼 과금되니 함께 바뀌는 값끼리 묶는다.

**읽는 쪽은 거의 같다.** Spring Cloud AWS `spring.config.import`, ECS `secrets.valueFrom`, EKS External Secrets·CSI Driver, Lambda 확장 모두 둘 다 지원한다. Parameter Store `GetParameter`로 `/aws/reference/secretsmanager/{이름}`을 읽을 수도 있어, 설정은 Parameter Store 체계로 통일하고 교체가 필요한 값만 Secrets Manager에 두는 **혼합 구성**이 흔하다.

**고르는 순서**
1. 자동 교체가 필요한가 → Secrets Manager
2. 다른 계정·리전에서 같은 값을 읽나 → Secrets Manager가 편하다
3. 8KB를 넘나 → Secrets Manager
4. 아니면 → Parameter Store `SecureString`(비밀을 `String`으로 넣으면 평문으로 보인다)

어느 쪽이든 고객 관리형 KMS 키를 쓰면 읽는 역할에 **KMS 복호화 권한**도 줘야 한다.

## 예시

실무에서 여러 AWS 계정의 서비스가 같은 키를 읽어야 했을 때는 리소스 정책 공유가 되는 Secrets Manager를 썼다. 그 구조와 무중단 키 교체 순서는 [계정이 다른 여러 서비스가 같은 키를 쓰려면](/posts/aws-secrets-manager-shared-key/)에 정리했다.

## 요약

- Parameter Store는 설정 저장소(경로·무료·낮은 처리량), Secrets Manager는 비밀 수명 주기 관리(교체·복제·공유·과금)다.
- 교체·계정 간 공유·리전 복제·큰 값이 필요하면 Secrets Manager, 아니면 Parameter Store로 충분하다.
- 어느 쪽이든 캐시해서 읽고, 섞어 쓸 땐 읽는 방법을 하나로 맞춘다.

관련 글: [EKS는 무엇을 대신 해 주나](/posts/aws-eks-basics/)
{% endraw %}
