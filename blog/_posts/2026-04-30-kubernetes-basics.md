---
title: "쿠버네티스는 왜 Pod, Deployment, Service로 나뉘나 — kind로 로컬에 띄워 보며 이해하기"
date: 2026-04-30 10:00:00 +0900
categories: [인프라]
redirect_from:
  - /posts/kind-local-kubernetes-cluster/
---
{% raw %}

> 이 글이 답하는 질문: 컨테이너 하나 띄우면 될 것 같은데 쿠버네티스는 왜 Pod·Deployment·Service를 따로 두고, 로컬에서 이걸 어떻게 확인하나?
>
> **한 줄 답:** 셋은 각자 다른 문제를 푼다. Pod는 실행 단위, Deployment는 **개수 유지와 배포**, Service는 **IP가 바뀌는 Pod 앞의 고정 주소**다.

## 핵심 개념

| 객체 | 푸는 문제 | 핵심 필드 |
|---|---|---|
| Pod | 컨테이너가 도는 최소 단위 | `containers`, `image` |
| Deployment | Pod가 죽어도 아무도 안 살림 → "N개 유지"를 선언하면 계속 맞춤 | `replicas`, `selector`, `template` |
| Service | Pod는 다시 뜰 때마다 IP가 바뀜 → 라벨로 묶은 고정 주소 | `selector`, `port`, `type` |

쿠버네티스는 선언형이다. "이 상태를 유지하라"를 적으면 컨트롤 플레인이 실제 상태를 목표에 계속 맞춘다.

## 왜 그런가

- **`replicas: 1`은 단일 장애점이다.** replicas는 부하 분산이 아니라 가용성이다.
- **Service `selector`가 Pod 라벨과 다르면 에러 없이 연결 0개다.** 가장 흔한 실수라 `kubectl get endpoints`로 확인한다.
- **kind 노드는 호스트의 도커 이미지를 못 본다.** `kind load docker-image`가 필요하다. 태그가 `latest`면 기본 pull 정책이 `Always`라 원격에서 당기다 `ImagePullBackOff`가 나니 `v1`처럼 태그를 준다.
- **kind의 NodePort는 호스트에서 바로 안 닿는다.** 노드가 컨테이너라서다. `kubectl port-forward`나 `extraPortMappings`를 쓴다.

## 직접 해 본 것

- **상황:** 개념만 알던 쿠버네티스를 kind로 로컬 클러스터를 띄워 직접 배포해 봤다.
- **판단:** JRE 기반 이미지를 만들고 `kind load` → `kubectl apply -k .` → `port-forward` 순으로 띄웠다.
- **배운 것:** `ImagePullBackOff`와 NodePort 접근 실패를 차례로 겪으며 "노드가 컨테이너"라는 kind 구조를 이해했다.

## 요약

- Pod는 실행, Deployment는 개수 유지와 배포, Service는 고정 주소.
- replicas 1은 단일 장애점, selector와 라벨이 어긋나면 조용히 0개.
- kind는 `kind load`, 이미지 태그, NodePort 접근을 챙긴다.

관련 글: [EKS는 무엇을 대신 해 주나](/posts/aws-eks-basics/) · [Pod가 여러 대일 때 DB 커넥션 풀](/posts/db-connection-pool-sizing-multi-pod/)
{% endraw %}
