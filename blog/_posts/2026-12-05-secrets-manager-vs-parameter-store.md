---
title: "Secrets Manager와 Parameter Store는 무엇이 다른가 — 비용, 교체, 처리량, 공유로 고르기"
date: 2026-12-05 13:00:00 +0900
categories: [AWS]
---
{% raw %}

AWS에서 DB 비밀번호나 외부 API 키를 코드 밖에 두려고 하면 두 서비스가 나온다. **AWS Secrets Manager**와 **Systems Manager Parameter Store**(이하 Parameter Store).
둘 다 값을 암호화해 저장하고, IAM으로 읽기 권한을 주고, 애플리케이션이 실행 중에 읽어 갈 수 있다. 겉으로는 거의 같아 보여서 "그래서 뭘 써야 하지?"가 된다.

결론부터 말하면 둘은 **출발점이 다르다.**

- **Parameter Store**: 애플리케이션 **설정 값 전반**을 계층 구조로 모아 두는 저장소. 비밀 값도 넣을 수 있다.
- **Secrets Manager**: **비밀 값의 수명 주기**(교체, 버전 전환, 복제, 공유)를 관리하는 서비스. 저장은 그 일부다.

이 글은 이 차이가 비용·교체·처리량·공유·연동에서 어떻게 드러나는지 정리하고, 고르는 기준을 정리한다.

> 비용·한도 수치는 글 작성 시점의 서울 리전 기준 대략값이다. 정확한 값은 AWS 요금·할당량 문서를 확인한다.
> 여러 서비스가 같은 키를 읽는 구조와 키 교체 순서는 [Secrets Manager로 여러 서비스가 같은 키 쓰기](/posts/aws-secrets-manager-shared-key/)에 정리했다.

## 1. 한눈에 보기

| | Parameter Store | Secrets Manager |
|---|---|---|
| 출발점 | 설정 값 저장소 (설정 + 비밀) | 비밀 값 수명 주기 관리 |
| 값 타입 | `String`, `StringList`, `SecureString`(KMS 암호화) | 항상 암호화. 문자열(보통 JSON) 또는 바이너리 |
| 구조 | 경로 계층 `/app/prod/db/url` + 경로 단위 일괄 조회 | 시크릿 하나 = 이름 하나. 여러 값은 JSON으로 묶음 |
| 크기 | 표준 4KB / 고급 8KB | 64KB |
| 비용 | 표준 무료 / 고급 파라미터당 월 $0.05 | 시크릿당 월 약 $0.40 + API 호출 1만 건당 $0.05 |
| 자동 교체 | 없음 | Lambda 교체, RDS 등은 관리형 교체 |
| 버전 | 버전 번호 + 레이블 | 버전 + 단계 레이블(`AWSCURRENT`/`AWSPENDING`/`AWSPREVIOUS`) |
| 처리량 | 기본 한도가 낮음(초당 수십 건), 높은 처리량 설정은 호출 과금 | 기본 한도가 높음 |
| 다른 계정 공유 | 고급 파라미터 + AWS RAM | 시크릿 리소스 정책으로 직접 허용 |
| 다른 리전 복제 | 없음 (직접 복사) | 복제본 시크릿(멀티 리전) 지원 |

## 2. 저장 구조 — 계층 경로 vs JSON 묶음

### Parameter Store는 경로로 정리한다

```
/myapp/prod/db/url            String
/myapp/prod/db/password       SecureString
/myapp/prod/feature/new-ui    String  (true/false)
/myapp/dev/db/url             String
```

- **경로 단위로 한 번에 읽는다**(`GetParametersByPath`). "이 서비스의 운영 설정 전부"를 한 번에 가져올 수 있다.
- **IAM 권한도 경로로** 준다. `arn:aws:ssm:…:parameter/myapp/prod/*`만 허용하면 다른 서비스나 개발계 값은 못 읽는다.
- 비밀이 아닌 설정(URL, 기능 플래그, 타임아웃)과 비밀 값을 **같은 체계로** 관리할 수 있는 게 장점이다.

### Secrets Manager는 시크릿 하나에 JSON을 담는다

```json
// 시크릿 이름: myapp/prod/db
{ "username": "app", "password": "…", "host": "…", "port": 3306 }
```

- 함께 바뀌는 값(사용자 이름 + 비밀번호 + 호스트)을 **한 묶음**으로 둔다. 교체할 때 묶음 전체가 새 버전이 된다.
- 묶음 단위로 과금되므로, 값 하나마다 시크릿을 만들면 비용이 늘어난다. **함께 바뀌는 값끼리** 묶는 게 기준이다.

## 3. 비용 — 무료와 유료의 차이는 개수와 호출에서 커진다

- Parameter Store 표준 파라미터는 **저장도 기본 호출도 무료**다. 설정 값이 수백 개라도 비용이 거의 없다.
- Secrets Manager는 **시크릿 개수 × 월 요금 + 호출 요금**이다. 시크릿 몇 개는 부담이 없지만, 서비스·환경·값마다 시크릿을 만들면 개수가 빠르게 늘어난다.
- 둘 다 **매 요청마다 읽으면** 호출 비용(그리고 한도)이 문제가 된다. 시작할 때 읽고 메모리에 캐시하거나, 일정 주기로 다시 읽는 구조가 기본이다.
- 고객 관리형 KMS 키로 암호화하면 KMS 키 비용과 복호화 호출 비용이 따로 붙는다. 두 서비스 모두 해당된다.

## 4. 교체(rotation) — 가장 큰 차이

비밀 값은 주기적으로 바꾸는 게 원칙이지만, 바꾸는 순간에 서비스가 끊기지 않게 하는 게 어렵다. Secrets Manager는 이 과정을 **단계 레이블**로 관리한다.

```
1. createSecret : 새 값을 만들어 AWSPENDING 으로 저장
2. setSecret    : DB 등 대상 시스템에 새 값을 실제로 반영
3. testSecret   : 새 값으로 접속되는지 확인
4. finishSecret : AWSPENDING → AWSCURRENT, 기존 값은 AWSPREVIOUS
```

- 애플리케이션은 항상 `AWSCURRENT`를 읽는다. 전환은 마지막 단계에서 한 번에 일어나고, 직전 값이 `AWSPREVIOUS`로 남아 있어 아직 옛 값을 캐시한 서버도 잠깐 동안 버틸 수 있다(대상 시스템이 두 값을 동시에 허용하도록 교체 전략을 짠다면).
- RDS·Aurora·Redshift·DocumentDB 같은 서비스는 AWS가 교체 Lambda를 제공하는 **관리형 교체**가 된다.

Parameter Store에는 이런 교체 기능이 없다. 값을 바꾸는 건 사람이나 직접 만든 자동화의 몫이다.

그래서 교체 기능이 쓸모 있는지가 첫 번째 기준이다.

| 값의 성격 | 자동 교체 | 적합 |
|---|---|---|
| 우리가 바꿀 수 있는 DB 비밀번호 | 의미 있음 | Secrets Manager |
| 외부 회사가 발급해 준 API 키 | 우리 마음대로 못 바꿈 | 둘 다 가능, 비용상 Parameter Store도 충분 |
| 우리가 만든 서명·암호화 키 | 교체는 하지만 "구 키·신 키 공존"이 필요해 앱 설계가 핵심 | 둘 다 가능 (앱 쪽 설계가 더 중요) |
| URL·기능 플래그 같은 비밀이 아닌 설정 | 해당 없음 | Parameter Store |

## 5. 처리량 — 많이 읽으면 한도에 걸린다

- Parameter Store 조회 API는 **기본 처리량 한도가 낮다**(계정·리전 단위로 초당 수십 건 수준). 서버가 수십 대이고 시작할 때마다 값을 수십 개씩 읽거나, 요청마다 읽으면 `ThrottlingException`이 난다. 높은 처리량 설정을 켜면 한도가 크게 올라가는 대신 호출마다 과금된다.
- Secrets Manager `GetSecretValue`는 기본 한도가 훨씬 높다.
- 어느 쪽이든 정답은 **캐시**다. AWS가 제공하는 캐시 라이브러리, Lambda용 Parameters and Secrets 확장, 또는 애플리케이션 시작 시 한 번 읽어 메모리에 두는 방식을 쓴다.

배포할 때 Pod 수십 개가 동시에 뜨면서 한꺼번에 읽는 순간이 가장 위험하다. Parameter Store를 쓴다면 경로 단위 일괄 조회로 호출 수를 줄인다.

## 6. 공유와 복제

- **다른 계정에서 읽기**: Secrets Manager는 시크릿에 리소스 정책을 붙여 다른 계정의 역할을 직접 허용한다(KMS 키 정책도 같이 열어야 한다). Parameter Store는 고급 파라미터를 AWS RAM으로 공유하는 방식이다.
- **다른 리전에서 읽기**: Secrets Manager는 복제본 시크릿을 만들어 원본이 바뀌면 자동으로 따라가게 할 수 있다. 재해 복구용으로 다른 리전에 같은 서비스를 띄우는 구조라면 차이가 크다. Parameter Store는 직접 복사해야 한다.

## 7. 연동 — 앱 입장에서는 거의 같다

읽는 쪽 도구는 대부분 둘 다 지원한다.

| 실행 환경 | 방법 |
|---|---|
| Spring Boot | Spring Cloud AWS: `spring.config.import=aws-parameterstore:/myapp/prod/` 또는 `aws-secretsmanager:myapp/prod/db` |
| ECS | 작업 정의 `secrets.valueFrom`에 파라미터 이름 또는 시크릿 ARN → 컨테이너 환경변수 |
| EKS | Secrets Store CSI Driver(AWS 제공자) 또는 External Secrets Operator → 파일/쿠버네티스 Secret |
| Lambda | Parameters and Secrets 확장 (로컬 캐시 포함) |

Parameter Store 쪽에서 Secrets Manager 값을 **같은 API로** 읽을 수도 있다. `/aws/reference/secretsmanager/{시크릿 이름}`을 `GetParameter`로 조회하면 된다. 설정은 Parameter Store 경로 체계로 통일하고, 교체가 필요한 값만 Secrets Manager에 두는 혼합 구성이 가능한 이유다.

```yaml
# application.yml — 설정은 Parameter Store, DB 접속 정보만 Secrets Manager
spring:
  config:
    import:
      - aws-parameterstore:/myapp/prod/
      - aws-secretsmanager:myapp/prod/db
```

## 8. 고르는 순서

1. **자동 교체가 필요한 비밀인가?** (특히 RDS 같은 관리형 교체 대상) → Secrets Manager.
2. **다른 계정·다른 리전에서 같은 값을 읽어야 하나?** → Secrets Manager가 편하다.
3. **64KB가 필요한 큰 값인가?** (인증서 묶음, 서비스 계정 JSON 등) → 8KB를 넘으면 Secrets Manager.
4. 위에 해당하지 않으면 → **Parameter Store**(`SecureString`)로 충분하다. 비밀이 아닌 설정은 처음부터 Parameter Store.

많은 팀이 **혼합**으로 간다. 설정과 대부분의 키는 Parameter Store, 교체·공유가 필요한 소수의 비밀만 Secrets Manager.

## 예시

신규 서비스가 쓰는 값이 DB 접속 정보, 서비스 내부 서명 키 몇 개, 외부 연동용 키·인증 파일, 운영 알림 주소 정도라고 해 보자.
대부분은 우리가 정기 교체를 자동화할 대상이 아니고, 같은 계정·같은 리전 안에서만 읽는다. 그렇다면 환경별 경로(`/{서비스}/{dev|prod}/…`)로 Parameter Store `SecureString`에 두고, 서비스는 시작할 때 경로 단위로 읽어 캐시하는 구성이 비용·운영 모두 단순하다.
나중에 DB 비밀번호 자동 교체를 도입하면 그 값만 Secrets Manager로 옮기고, 앱은 `/aws/reference/secretsmanager/…`나 설정 import로 같이 읽으면 된다.

## 흔한 실수

- **요청마다 읽는다.** Parameter Store는 한도에 걸리고, Secrets Manager는 호출 비용이 쌓인다. 캐시한다.
- **값 하나마다 시크릿을 만든다.** Secrets Manager 비용은 시크릿 개수에 비례한다. 함께 바뀌는 값끼리 묶는다.
- **Parameter Store에 비밀을 `String` 타입으로 넣는다.** 콘솔·API에서 평문으로 보인다. 비밀은 `SecureString`.
- **"Secrets Manager를 쓰면 교체가 자동으로 된다"고 생각한다.** 교체 Lambda와 대상 시스템 반영, 앱의 캐시 갱신까지 설계해야 교체가 끊김 없이 된다.
- **KMS 권한을 빼먹는다.** 다른 계정·다른 역할이 읽으려면 시크릿·파라미터 권한과 함께 KMS 키 복호화 권한도 필요하다.

## 정리

> Parameter Store는 **설정 값 저장소**(경로 계층, 표준 무료, 낮은 기본 처리량), Secrets Manager는 **비밀 값 수명 주기 관리**(자동 교체, 단계 레이블, 복제, 리소스 정책 공유, 시크릿당 과금)다.
> 자동 교체·계정 간 공유·리전 복제·큰 값이 필요하면 Secrets Manager, 아니면 Parameter Store `SecureString`으로 충분하다.
> 어느 쪽이든 앱은 캐시해서 읽고, 둘을 섞어 쓸 때는 `/aws/reference/secretsmanager/`나 설정 import로 읽는 방법을 하나로 맞춘다.

## 참고

- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [Parameter Store — Parameter tiers](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-advanced-parameters.html)
- [Parameter Store — Referencing Secrets Manager secrets](https://docs.aws.amazon.com/systems-manager/latest/userguide/integration-ps-secretsmanager.html)
- [AWS Secrets Manager — Rotate secrets](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [AWS Secrets Manager — Replicate secrets across Regions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/create-manage-multi-region-secrets.html)
- [AWS Secrets Manager 요금](https://aws.amazon.com/secrets-manager/pricing/) · [Systems Manager 요금](https://aws.amazon.com/systems-manager/pricing/)
- [Spring Cloud AWS — Parameter Store / Secrets Manager](https://docs.awspring.io/spring-cloud-aws/docs/3.2.0/reference/html/index.html)
{% endraw %}
