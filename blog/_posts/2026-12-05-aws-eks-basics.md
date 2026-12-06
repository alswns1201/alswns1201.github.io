---
title: "EKS는 무엇을 대신 해 주고, 서비스를 올릴 때 개발자는 무엇을 정해야 하나"
date: 2026-12-05 14:00:00 +0900
categories: [인프라]
---
{% raw %}

> 이 글이 답하는 질문: 쿠버네티스 중 EKS가 맡는 부분은 어디까지이고, 신규 서비스를 EKS에 올릴 때 백엔드 개발자가 DevOps에 무엇을 정리해 줘야 하나?

## 핵심 개념: 컨트롤 플레인은 AWS가, 나머지는 AWS 자원과 이어 준다

쿠버네티스는 "이 상태를 유지하라"를 선언하면 계속 맞춰 주는 시스템이다([Pod·Deployment·Service](/posts/kubernetes-basics/)). 컨트롤 플레인(API 서버·스케줄러·etcd)과 Pod가 도는 워커 노드로 나뉜다.

| 쿠버네티스 개념 | EKS에서 이어지는 것 |
|---|---|
| 컨트롤 플레인 설치·이중화·업그레이드 | **AWS가 관리** |
| 워커 노드 | 직접 고름: 관리형 노드 그룹, Fargate, Karpenter |
| Pod 네트워크 | VPC CNI — **Pod가 VPC IP를 직접** 받는다 |
| Ingress | AWS Load Balancer Controller가 **ALB**를 만든다(대상 타입 `ip`면 Pod로 바로) |
| ServiceAccount | **IRSA / Pod Identity**로 IAM 역할과 연결 |

노드 크기, Pod 수, 배포 전략은 여전히 우리가 정한다.

## 왜 이렇게 나누고 설정하나

**역할이 다르면 Deployment를 나눈다.** 기준은 "따로 늘리거나 줄이고 싶은가, 외부에 노출하는가"다. 외부 API·내부 호출·큐 워커·사내 어드민으로 나누면 큐가 밀릴 때 워커만 늘리고, 워커 배포가 외부 API에 영향을 주지 않으며, 장애도 한쪽에 갇힌다.

**외부용과 사내용은 다른 ALB(다른 도메인)로.** WAF는 ALB에 붙는다. 도메인을 나누면 "공개 도메인에서 관리 경로 차단" 같은 규칙이 단순해진다. ALB 뒤의 클라이언트 IP는 [X-Forwarded-For 글](/posts/x-forwarded-for-vs-remote-addr/)대로 읽는다.

**AWS 권한은 키가 아니라 Pod 단위 IAM 역할로.** 액세스 키를 환경변수에 넣으면 유출·교체가 어렵다. ServiceAccount에 역할을 연결하면 SDK가 임시 자격 증명을 알아서 받는다. **Deployment마다 다른 ServiceAccount**를 써야 최소 권한이 된다. 큐를 읽기만 하는 워커에게 보내기 권한은 필요 없다.

**쿠버네티스 Secret은 base64일 뿐 암호화가 아니다.** 실제 값은 Parameter Store·Secrets Manager에 두고 External Secrets Operator나 CSI Driver가 가져오게 한다([둘의 차이](/posts/secrets-manager-vs-parameter-store/)).

**배포에서 개발자가 챙길 것**
- **readiness probe**: DB·캐시 준비 후에만 성공하게(Actuator `/actuator/health/readiness`). 없으면 배포 때마다 준비 안 된 Pod로 요청이 간다.
- **liveness probe**: 너무 공격적이면 느린 시작이나 GC 한 번에 재시작된다. 시작이 느리면 startup probe를 둔다.
- **graceful shutdown**: 처리 중인 요청·메시지를 마무리하고 내린다. 워커는 새 메시지 수신부터 멈춘다.
- **`maxSurge`만큼 늘어나는 Pod**: DB 연결도 그만큼 는다. HPA 최대치까지 포함해 [커넥션 풀](/posts/db-connection-pool-sizing-multi-pod/)을 계산한다.

**DevOps에 정리해 줄 목록**

| 항목 | 예 |
|---|---|
| Deployment와 역할 | api(외부), internal(내부), worker(큐), admin(사내) |
| Pod 수·자원 | 최소 개수, CPU·메모리 요청 |
| 외부 노출 | 도메인·경로, 공개/사내, WAF 규칙 |
| AWS 권한 | Deployment별 서비스·동작·자원 |
| 설정·비밀값 | 키 목록과 환경별 저장 위치 |
| 헬스 체크 | readiness·liveness 경로 |
| 외부 의존 | DB 연결 상한, 큐, 외부 API 호출 IP 고정 여부 |

## 예시

신규 서비스를 EKS에 올리며 DevOps 요청 자료를 위 표 형태로 정리했다. 외부 API·내부 발송·큐 워커·사내 어드민으로 Deployment를 나누고, 공개·사내 도메인을 분리해 WAF 규칙(통지 경로 IP 제한, 공개 도메인의 관리 경로 차단, 요청량 제한)을 신청했다. 비밀값은 환경별 저장소에 등록하고, 배포는 CI가 만든 이미지를 ArgoCD가 반영하는 방식으로 맞췄다.

## 요약

- EKS는 컨트롤 플레인을 맡고, Ingress → ALB, Pod → VPC IP, ServiceAccount → IAM 역할로 AWS와 잇는다.
- Deployment는 역할별로 나누고, 권한은 Deployment별 ServiceAccount로 최소화하며, 비밀값은 외부 저장소에 둔다.
- probe·graceful shutdown·배포 중 늘어나는 Pod의 DB 연결 수까지 개발자가 챙긴다.

관련 글: [쿠버네티스는 왜 Pod, Deployment, Service로 나뉘나](/posts/kubernetes-basics/)
{% endraw %}
