---
title: "EKS는 무엇을 대신 해 주나 — 쿠버네티스 기본 개념부터 ALB, IAM, 배포까지 백엔드 개발자 관점으로"
date: 2026-12-05 14:00:00 +0900
categories: [인프라]
---
{% raw %}

신규 서비스를 EKS에 올린다고 하면 백엔드 개발자가 받는 질문이 한꺼번에 몰려온다.
"Deployment 몇 개로 나눌까요? Pod는 몇 개? 외부에 열 서비스는? SQS 권한은 어떻게 드릴까요? 비밀값은 어디서 읽나요?"
인프라 설정은 DevOps가 하더라도, 이 질문에 답하려면 **쿠버네티스가 무엇을 하고 EKS가 그중 무엇을 대신 해 주는지** 알아야 한다.

이 글은 백엔드 개발자가 알아야 할 만큼의 쿠버네티스 개념과, EKS에서 그 개념이 AWS 자원과 어떻게 이어지는지 정리한다.

> 글에 나오는 서비스·도메인·자원 이름과 숫자는 모두 예시다.

## 1. 쿠버네티스가 하는 일: "원하는 상태"를 계속 맞춘다

쿠버네티스의 핵심은 **선언**이다. "이 이미지로 컨테이너 3개를 항상 띄워 둬"라고 적어 두면, 쿠버네티스가 현재 상태를 계속 보면서 그 상태를 맞춘다.
컨테이너가 죽으면 다시 띄우고, 서버(노드)가 죽으면 다른 노드에 옮겨 띄운다. 사람이 서버에 들어가 재시작하는 대신, **원하는 상태와 실제 상태의 차이를 쿠버네티스가 메운다.**

## 2. 백엔드 개발자가 알아야 할 쿠버네티스 객체

Pod·Deployment·Service가 각각 왜 필요한지는 [쿠버네티스 기본기](/posts/kubernetes-basics/)에 정리했다. 여기서는 서비스를 올릴 때 개발자가 정해야 하는 값 위주로 본다.

| 객체 | 한 줄 설명 | 개발자가 정할 것 |
|---|---|---|
| **Pod** | 컨테이너가 실제로 도는 가장 작은 단위. 언제든 죽고 새로 생긴다 | 컨테이너 이미지, CPU·메모리 요청/제한 |
| **Deployment** | "이 Pod를 N개 유지"와 롤링 배포를 담당 | 서비스를 몇 개의 Deployment로 나눌지, 각 몇 개(replica) |
| **Service** | 계속 바뀌는 Pod들 앞의 고정 주소(클러스터 내부 DNS) | 어떤 포트를 노출할지 |
| **Ingress** | 외부 HTTP(S) 요청을 도메인·경로별로 Service에 연결 | 어떤 도메인·경로를 외부에 열지 |
| **ConfigMap / Secret** | 설정 값과 비밀 값을 Pod에 환경변수·파일로 전달 | 어떤 값이 필요한지 |
| **HPA** | 부하(CPU 등)에 따라 Pod 수를 자동 조절 | 최소·최대 Pod 수, 기준 지표 |
| **Probe** | Pod가 살아 있는지(liveness), 요청 받을 준비가 됐는지(readiness) 확인 | 헬스 체크 경로, 시작 대기 시간 |

### 왜 Deployment를 나누나

같은 코드베이스라도 **역할이 다르면 Deployment를 나눈다.** 기준은 "따로 늘리거나 줄이고 싶은가, 외부에 노출하는가"다.

```
api           — 외부 요청을 받음. Ingress에 연결. 요청량에 따라 늘림
internal      — 내부 서비스끼리만 호출. 외부 노출 없음
worker        — 큐를 소비해 처리. 외부 노출 없음. 큐 적체에 따라 늘림
admin         — 사내망 전용. 별도 도메인·접근 제한
```

이렇게 나누면 큐가 밀릴 때 worker만 늘릴 수 있고, worker를 배포해도 외부 API에는 영향이 없다. 장애도 한쪽에 갇힌다.

## 3. EKS가 대신 해 주는 것과 안 해 주는 것

쿠버네티스는 **컨트롤 플레인**(API 서버, 스케줄러, 상태 저장소 etcd)과 **워커 노드**(Pod가 실제로 도는 서버)로 나뉜다.

| | 직접 구축한 쿠버네티스 | EKS |
|---|---|---|
| 컨트롤 플레인 설치·이중화·백업·업그레이드 | 직접 | **AWS가 관리** |
| 워커 노드 | 직접 | 직접 고름: 관리형 노드 그룹(EC2), Fargate(서버 없음), Karpenter 같은 자동 프로비저너 |
| 네트워크 | CNI 직접 선택 | VPC CNI — **Pod가 VPC IP를 직접 받음** |
| 로드밸런서 | 직접 | AWS Load Balancer Controller로 Ingress → **ALB** 생성 |
| AWS 자원 권한 | — | **IRSA / EKS Pod Identity** — Pod 단위 IAM 역할 |

즉 EKS는 **쿠버네티스의 가장 어려운 부분(컨트롤 플레인 운영)** 을 맡고, 나머지를 AWS 자원과 이어 주는 장치를 제공한다. 노드 크기, Pod 수, 배포 전략은 여전히 우리가 정한다.

## 4. 외부 요청이 Pod까지 오는 길 — Ingress와 ALB

```
사용자 ─▶ Route 53 (api.example.com) ─▶ ALB (+ WAF) ─▶ Pod (api)
                                                    └▶ Pod (api)
사내망 ─▶ admin.example.com ─▶ 내부 ALB ─▶ Pod (admin)
```

- Ingress 리소스를 만들면 AWS Load Balancer Controller가 **ALB를 만들고 규칙을 설정**한다. 인증서(ACM), 대상 그룹, 헬스 체크도 Ingress의 annotation으로 정한다.
- 대상 타입을 `ip`로 하면 ALB가 **Pod IP로 바로** 보낸다(VPC CNI 덕분).
- WAF는 ALB에 붙인다. 경로별 IP 제한, 요청량 제한 같은 규칙이 여기서 걸린다.
- 외부용과 사내용을 **다른 ALB(다른 도메인)** 로 나누면, 공개 도메인에서 관리 경로를 아예 막는 규칙을 단순하게 걸 수 있다.

ALB 뒤에서 애플리케이션이 실제 클라이언트 IP를 얻는 방법은 [X-Forwarded-For와 getRemoteAddr() 차이](/posts/x-forwarded-for-vs-remote-addr/)에 정리했다.

## 5. Pod가 AWS를 호출할 때의 권한 — IRSA / Pod Identity

worker가 SQS를 읽고 api가 SQS에 쓰려면 AWS 권한이 필요하다. 액세스 키를 환경변수에 넣는 건 피해야 한다(유출되면 끝이고, 교체가 어렵다).

EKS는 **Pod(정확히는 쿠버네티스 ServiceAccount)에 IAM 역할을 연결**하는 방법을 준다.

```
ServiceAccount: worker  ──연결──▶  IAM Role: worker-role
                                          └ sqs:ReceiveMessage, sqs:DeleteMessage (해당 큐만)
ServiceAccount: api          ──연결──▶  IAM Role: api-role
                                          └ sqs:SendMessage (해당 큐만)
```

- AWS SDK는 이 연결을 자동으로 인식해 임시 자격 증명을 받는다. 코드에 키가 없다.
- **Deployment마다 다른 ServiceAccount**를 쓰면 최소 권한을 지킬 수 있다. 큐를 읽기만 하는 worker에게 보내기 권한은 필요 없다.
- 방법은 두 가지다. IRSA(OIDC 기반, 오래된 방식)와 EKS Pod Identity(설정이 더 단순한 최신 방식). 어느 쪽이든 개발자 입장에서는 "Deployment별로 어떤 AWS 권한이 필요한지" 목록을 정리해 주면 된다.

## 6. 설정과 비밀값

- 비밀이 아닌 설정은 ConfigMap, 비밀값은 Secret으로 Pod에 전달한다.
- 쿠버네티스 Secret은 기본적으로 **base64 인코딩일 뿐 암호화가 아니다.** 그래서 실제 값은 AWS의 Parameter Store·Secrets Manager에 두고, **External Secrets Operator**나 **Secrets Store CSI Driver**가 가져와 Pod에 넣는 구성을 많이 쓴다. ([Secrets Manager와 Parameter Store 차이](/posts/secrets-manager-vs-parameter-store/) 참고)
- 이 도구들도 5절의 Pod 권한으로 AWS 저장소를 읽는다.

## 7. 배포 — 롤링 업데이트와 probe

Deployment 이미지를 바꾸면 쿠버네티스가 **새 Pod를 띄우고, 준비되면 옛 Pod를 내리는** 롤링 업데이트를 한다.

```yaml
strategy:
  rollingUpdate:
    maxSurge: 1          # 배포 중 원래 개수보다 잠깐 1개 더
    maxUnavailable: 0    # 준비 안 된 상태로 내리지 않음
```

백엔드 개발자가 챙길 것:

- **readiness probe**: 앱이 DB 연결·캐시 준비를 마친 뒤에만 성공하게 한다. 그래야 준비 안 된 Pod로 요청이 가지 않는다. Spring Boot Actuator의 `/actuator/health/readiness`를 쓰면 된다.
- **liveness probe**: 너무 공격적으로 잡으면 느린 시작이나 GC 한 번에 Pod가 재시작된다. 시작이 느리면 startup probe를 따로 둔다.
- **graceful shutdown**: Pod를 내릴 때 처리 중인 요청·메시지를 마무리하게 한다(`server.shutdown=graceful`, 종료 대기 시간). 큐 worker라면 새 메시지 수신을 멈추고 처리 중인 것만 끝낸다.
- **배포 중 잠깐 늘어나는 Pod**: `maxSurge`만큼 Pod가 더 뜨면 **DB 연결 수도 그만큼 늘어난다.** 커넥션 풀 크기는 이 순간까지 계산한다. ([Pod가 여러 대일 때 DB 커넥션 풀 크기 정하기](/posts/db-connection-pool-sizing-multi-pod/))

배포 자체는 GitOps 도구(ArgoCD 등)가 저장소의 매니페스트와 클러스터 상태를 맞추는 방식으로 많이 한다. CI가 이미지를 만들어 태그를 올리면, ArgoCD가 그 태그를 클러스터에 반영한다.

## 8. 서비스를 올리기 전에 개발자가 정리할 목록

DevOps에 요청할 때 이 정도가 정리돼 있으면 대화가 빠르다.

| 항목 | 예 |
|---|---|
| Deployment 목록과 역할 | api(외부), internal(내부), worker(큐 소비), admin(사내) |
| 각 Pod 수·자원 | 최소 개수, CPU·메모리 요청 |
| 외부 노출 | 도메인, 경로, 공개/사내 구분, WAF 규칙 |
| AWS 권한 | Deployment별 필요한 서비스·동작·자원 |
| 설정·비밀값 | 키 목록과 저장 위치(환경별) |
| 헬스 체크 | readiness·liveness 경로 |
| 외부 의존 | DB(연결 수 상한), 큐, 메일, 외부 API(호출 IP 고정 필요 여부) |

## 예시: 신규 서비스를 EKS에 올리며 정리한 것

신규 서비스를 EKS에 올리면서 DevOps 요청 자료를 8절 표 형태로 정리했다. 외부 API·내부 발송·큐 워커·사내 어드민으로 Deployment를 나누고, 공개 도메인과 사내 도메인을 분리해 WAF 규칙(통지 경로 IP 제한, 공개 도메인에서 관리 경로 차단, 요청량 제한)을 보안팀에 신청했다.
비밀값은 환경별 저장소에 등록을 신청하고, 배포는 GitLab CI가 만든 이미지를 ArgoCD가 반영하는 방식으로 맞췄다. 계정 연결 상한과 Pod 수에 맞춘 커넥션 풀 배분은 [커넥션 풀 글](/posts/db-connection-pool-sizing-multi-pod/)의 예시에 적었다.

## 흔한 실수

- **Pod에 AWS 액세스 키를 환경변수로 넣는다.** Pod 단위 IAM 역할을 쓴다.
- **모든 Deployment가 같은 ServiceAccount·같은 IAM 역할을 쓴다.** 최소 권한이 깨진다.
- **readiness probe 없이 배포한다.** 준비 안 된 Pod로 요청이 가서 배포 때마다 오류가 난다.
- **쿠버네티스 Secret을 암호화된 저장소로 생각한다.**
- **Pod 수를 늘리면서 DB 연결 수 상한을 안 본다.** HPA로 Pod가 늘어나는 순간 연결이 거부된다.

## 정리

> 쿠버네티스는 "원하는 상태"를 선언하면 계속 맞춰 주는 시스템이고, 개발자는 Deployment(역할별 분리, 개수)·Service·Ingress·probe를 정한다.
> EKS는 그중 **컨트롤 플레인 운영을 AWS가 맡고**, Ingress → ALB, Pod → VPC IP, ServiceAccount → IAM 역할처럼 쿠버네티스 개념을 AWS 자원과 이어 준다.
> 개발자는 역할별 Deployment, Pod별 AWS 권한, 비밀값 위치, probe와 graceful shutdown, 배포 중 늘어나는 Pod까지 포함한 DB 연결 수를 정리하면 된다.

## 참고

- [Kubernetes — Concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes — Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [Amazon EKS — Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
- [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)
- [Spring Boot — Kubernetes Probes](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes)
{% endraw %}
