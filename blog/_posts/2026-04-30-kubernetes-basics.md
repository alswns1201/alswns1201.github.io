---
title: "쿠버네티스는 왜 Pod, Deployment, Service로 나뉘나 — kind로 로컬에 띄워 보며 이해하기"
date: 2026-04-30 10:00:00 +0900
categories: [인프라]
redirect_from:
  - /posts/kind-local-kubernetes-cluster/
---
{% raw %}

> 이 글이 답하는 질문: 컨테이너 하나 띄우면 될 것 같은데 쿠버네티스는 왜 Pod·Deployment·Service를 따로 두고, 로컬에서 이걸 어떻게 직접 확인하나?

## 핵심 개념: 각자 다른 문제를 푼다

| 객체 | 푸는 문제 | 핵심 필드 |
|---|---|---|
| **Pod** | 컨테이너가 실제로 도는 최소 단위. 생명주기를 같이하는 컨테이너 묶음(보통 1개, 필요하면 사이드카) | `containers`, `image` |
| **Deployment** | Pod가 죽어도 아무도 안 살려 준다 → "N개 유지"를 선언하면 계속 맞춰 줌(자가 치유), 롤링 배포 | `replicas`, `selector`, `template` |
| **Service** | Pod는 다시 뜰 때마다 IP가 바뀐다 → 라벨로 묶은 Pod들 앞의 고정 주소 | `selector`, `port`, `type` |

쿠버네티스는 **선언형**이다. "이 상태를 유지하라"를 YAML로 적으면 컨트롤 플레인이 실제 상태를 계속 그 목표에 맞춘다. `replicas: 3`은 부하 분산만이 아니라 가용성이다. 1이면 그 하나가 죽는 순간 서비스가 끊긴다.

Service 타입은 ClusterIP(클러스터 내부 전용, 기본), NodePort(노드 포트 개방, 개발용), LoadBalancer(클라우드 로드밸런서 생성)다. **Service의 `selector`가 Pod 라벨과 다르면** 에러 없이 "연결된 Pod 0개"인 Service가 만들어진다. 가장 흔한 실수다.

## 로컬에서 확인하기: kind

kind는 도커 컨테이너를 쿠버네티스 노드로 써서 VM 없이 진짜 클러스터를 띄운다.

```bash
kind create cluster
docker build -t my-app:v1 .                 # FROM eclipse-temurin:21-jre-alpine 등 JRE 기반
kind load docker-image my-app:v1            # 노드(컨테이너) 안으로 이미지를 넣는다
kubectl apply -k .                          # deployment.yaml + service.yaml을 kustomization으로 묶어 적용
kubectl port-forward svc/my-app-service 8080:80
```

막히는 곳은 정해져 있다.

- **`ImagePullBackOff`**: kind 노드는 호스트의 도커 이미지를 못 본다. `kind load`가 필요하다. 그리고 태그가 `latest`(또는 생략)면 기본 `imagePullPolicy`가 `Always`라 원격에서 당기려다 실패한다. `v1`처럼 태그를 주거나 `imagePullPolicy: Never`로 명시한다.
- **NodePort로 열었는데 안 열림**: NodePort는 *노드의* 포트를 여는데 kind 노드는 컨테이너라 호스트 `localhost:30001`로 바로 닿지 않는다. `port-forward`를 쓰거나 클러스터 생성 때 `extraPortMappings`로 연결한다.

## 요약

- Pod는 실행 단위, Deployment는 개수 유지와 배포, Service는 바뀌는 Pod 앞의 고정 주소다.
- 선언한 상태를 컨트롤 플레인이 맞춘다. replicas 1은 단일 장애점이고, selector와 라벨이 어긋나면 조용히 연결이 0개다.
- kind에서는 `kind load`, 이미지 태그·pull 정책, NodePort 접근 방법을 챙긴다.

관련 글: [EKS는 무엇을 대신 해 주나](/posts/aws-eks-basics/) · [Pod가 여러 대일 때 DB 커넥션 풀 크기 정하기](/posts/db-connection-pool-sizing-multi-pod/)
{% endraw %}
