---
title: "EKS는 무엇을 대신 해 주고, 서비스를 올릴 때 개발자는 무엇을 정해야 하나"
date: 2026-12-05 14:00:00 +0900
categories: [인프라]
---
{% raw %}

> 이 글이 답하는 질문: 쿠버네티스 중 EKS가 맡는 부분은 어디까지이고, 신규 서비스를 EKS에 올릴 때 백엔드 개발자가 DevOps에 무엇을 정리해 줘야 하나?
>
> **한 줄 답:** EKS는 **컨트롤 플레인을 대신 운영**하고 Ingress → ALB, Pod → VPC IP, ServiceAccount → IAM 역할로 AWS 자원과 잇는다. Deployment 나누기, 권한, probe, 배포 중 DB 연결 수는 여전히 우리 몫이다.

## 핵심 개념

| 쿠버네티스 개념 | EKS에서 |
|---|---|
| 컨트롤 플레인 설치·이중화·업그레이드 | **AWS가 관리** |
| 워커 노드 | 직접 고름: 관리형 노드 그룹, Fargate, Karpenter |
| Pod 네트워크 | VPC CNI: Pod가 VPC IP를 직접 받음 |
| Ingress | Load Balancer Controller가 **ALB** 생성 |
| ServiceAccount | **IRSA / Pod Identity**로 IAM 역할 연결 |

## 왜 그런가

- **역할이 다르면 Deployment를 나눈다.** 기준은 "따로 늘리고 싶은가, 외부에 노출하는가". 외부 API·내부 호출·큐 워커·사내 어드민으로 나누면 큐가 밀릴 때 워커만 늘리고 장애도 한쪽에 갇힌다. 외부용과 사내용은 다른 ALB·도메인으로 나눠 WAF 규칙을 단순하게 한다.
- **AWS 권한은 키가 아니라 Deployment별 ServiceAccount로.** 액세스 키는 유출·교체가 어렵다. 큐를 읽기만 하는 워커에게 보내기 권한은 필요 없다.
- **쿠버네티스 Secret은 base64일 뿐이다.** 실제 값은 Parameter Store·Secrets Manager에 두고 External Secrets가 가져오게 한다([둘의 차이](/posts/secrets-manager-vs-parameter-store/)).
- **배포에서 개발자가 챙길 것.** readiness probe는 DB 준비 후에만 성공하게, liveness는 너무 공격적이지 않게, graceful shutdown으로 처리 중인 일을 마무리, `maxSurge`만큼 늘어나는 Pod의 DB 연결까지 [커넥션 풀](/posts/db-connection-pool-sizing-multi-pod/)로 계산한다.

## 직접 해 본 것

- **상황:** 실무에서 신규 서비스를 EKS에 올리며 DevOps에 요청 자료를 정리해야 했다.
- **판단:** Deployment와 역할, Pod 수·자원, 외부 노출(도메인·WAF), Deployment별 AWS 권한, 설정·비밀값 위치, 헬스 체크 경로, 외부 의존(DB 연결 상한, 큐)을 표로 정리했다. 공개·사내 도메인을 나눠 WAF 규칙을 신청하고, 배포는 CI 이미지를 ArgoCD가 반영하게 맞췄다.
- **배운 것:** 인프라 요청서를 쓰는 과정이 곧 서비스 구조를 확정하는 과정이었다. 표의 빈칸이 설계에서 아직 안 정한 부분이다.

## 요약

- EKS는 컨트롤 플레인을 맡고 ALB·VPC·IAM과 잇는다.
- Deployment는 역할별로, 권한은 Deployment별 ServiceAccount로, 비밀값은 외부 저장소에.
- probe·graceful shutdown·배포 중 DB 연결 수는 개발자가 챙긴다.

관련 글: [쿠버네티스는 왜 Pod, Deployment, Service로 나뉘나](/posts/kubernetes-basics/)
{% endraw %}
