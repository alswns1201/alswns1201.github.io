---
title: "서버에 직접 설치한 Nginx·Tomcat을 Docker로 옮길 때 — 바뀌는 한 줄과 놓치기 쉬운 곳"
date: 2025-07-10
categories: [인프라]
---
{% raw %}

> 이 글이 답하는 질문: 서버에 직접 깔아 쓰던 Nginx와 Tomcat을 Docker Compose로 옮기면 무엇이 좋아지고, 옮길 때 무엇을 확인해야 하나?
>
> **한 줄 답:** 실행 환경을 이미지로 묶어 이관·복제를 쉽게 만든다. 옮길 땐 **기존과 같은 버전**으로 맞추고, `proxy_pass`는 컨테이너 이름으로 바꾸고, DNS TTL을 미리 낮춘다.

## 핵심 개념

| 단계 | 할 일 |
|---|---|
| 기존 환경 파악 | `nginx -v`, `nginx -t`(설정 경로), Tomcat `version.sh`, `proxy_pass`, 인증서 경로 |
| 이미지 | 기존과 **같은 버전**의 베이스 이미지 |
| 연결 | `proxy_pass http://127.0.0.1:8080` → **`http://was:8080`** |
| 분리 | 설정·인증서·로그는 볼륨으로 |
| 전환 | DNS TTL을 미리 낮춘 뒤 레코드 변경 |

## 왜 그런가

- **"최신으로 새로 깔자"가 장애를 만든다.** 버전이 다르면 설정 문법·기본 동작이 달라진다. 인증서 파일을 빠뜨리면 HTTPS가 통째로 안 뜬다.
- **`127.0.0.1`은 Nginx 컨테이너 자기 자신이다.** Compose 네트워크에선 서비스 이름이 DNS 이름이다. 가장 흔한 실수다.
- **`depends_on`은 시작 순서일 뿐이다.** Tomcat이 떠도 앱이 배포 중이면 502다. healthcheck를 두고 `condition: service_healthy`로 기다린다. 시간대는 `/etc/localtime:ro`를 마운트해야 로그 시각이 안 어긋난다.
- **DNS는 캐시된다.** TTL이 하루면 하루 동안 일부는 예전 서버로 간다. 하루 이틀 전에 TTL을 몇 분으로 낮추고, 전환 뒤에도 예전 서버를 바로 내리지 않는다.

## 직접 해 본 것

- **상황:** 실무에서 서버에 직접 설치해 운영하던 Nginx·Tomcat을 새 서버로 옮겨야 했다.
- **판단:** 기존 버전을 먼저 확인해 같은 버전 이미지를 쓰고, `proxy_pass`를 서비스 이름으로, 설정·인증서·로그를 볼륨으로 분리한 뒤 DNS를 전환했다.
- **배운 것:** 이관의 첫 작업은 새 환경 구성이 아니라 기존 환경을 그대로 적어 두는 것이다.

## 요약

- 컨테이너화는 의존성·환경 불일치·이관 비용을 없앤다.
- `proxy_pass`는 컨테이너 이름으로, 설정은 볼륨으로, `depends_on`엔 healthcheck.
- DNS 전환 전에 TTL을 낮추고 예전 서버를 잠시 살려 둔다.

관련 글: [MariaDB와 Elasticsearch를 다른 서버로 옮길 때](/posts/mariadb-elasticsearch-server-migration/) · [원격 저장소와 Gitea](/posts/git-remote-and-gitea/)
{% endraw %}
