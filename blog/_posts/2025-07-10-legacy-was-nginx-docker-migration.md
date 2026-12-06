---
title: "서버에 직접 설치한 Nginx·Tomcat을 Docker로 옮길 때 — 바뀌는 한 줄과 놓치기 쉬운 곳"
date: 2025-07-10
categories: [인프라]
---
{% raw %}

> 이 글이 답하는 질문: 서버에 직접 깔아 쓰던 Nginx와 Tomcat을 Docker Compose로 옮기면 무엇이 좋아지고, 옮길 때 무엇을 바꾸고 무엇을 확인해야 하나?

## 핵심 개념: 실행 환경을 이미지로 묶어 어디서나 같게

직접 설치 방식의 비용은 서버를 옮기거나 복제할 때 드러난다. OS·라이브러리 버전에 따라 동작이 달라지고(의존성), 개발·운영 환경이 미묘하게 어긋나며(환경 불일치), 이관 때마다 설정을 손으로 다시 한다. 컨테이너는 애플리케이션과 실행 환경을 한 단위로 묶어 이걸 없앤다.

```
my-app/
├── docker-compose.yml
├── was/      Dockerfile, ROOT.war
├── nginx/    nginx.conf      ← 이미지에 굽지 않고 볼륨으로
├── ssl/      인증서
└── logs/nginx/
```

| 단계 | 할 일 |
|---|---|
| AS-IS 파악 | `nginx -v`, `nginx -t`(설정 경로), Tomcat `version.sh`, `proxy_pass`, 인증서 경로 |
| 이미지 | **기존과 같은 버전**의 베이스 이미지(`tomcat:9.0-jdk11-temurin`) |
| 연결 | `proxy_pass http://127.0.0.1:8080` → **`http://was:8080`** |
| 전환 | DNS TTL을 미리 낮춘 뒤 A 레코드 변경 |

## 왜 여기서 막히나

**"최신으로 새로 깔자"가 장애를 만든다.** 버전이 다르면 설정 문법·기본 동작이 달라져 원인 모를 장애가 된다. 먼저 기존 환경을 그대로 확인하고 같은 버전으로 맞춘다. HTTPS 인증서 파일을 빠뜨리면 새 서버에서 HTTPS가 통째로 안 뜬다.

**`127.0.0.1`은 Nginx 컨테이너 자기 자신이다.** Compose 내부 네트워크에선 **서비스 이름이 DNS 이름**이라 `proxy_pass`를 `was:8080`으로 바꿔야 한다. 가장 흔한 실수다.

**볼륨과 시간대.** `nginx.conf`를 볼륨으로 마운트하면 설정만 바꿀 때 재빌드가 필요 없다. `/etc/localtime:ro`를 마운트하지 않으면 컨테이너가 UTC를 써 로그 시각이 어긋나 장애 추적이 꼬인다.

**`depends_on`은 시작 순서일 뿐이다.** Tomcat이 떠 있어도 앱 배포 중이면 Nginx가 넘긴 요청이 502가 된다. healthcheck를 두고 `condition: service_healthy`로 기다리게 한다.

```yaml
was:
  healthcheck: { test: ["CMD", "curl", "-f", "http://localhost:8080/health"], interval: 10s, retries: 5 }
nginx:
  depends_on: { was: { condition: service_healthy } }
```

**DNS는 캐시된다.** TTL이 하루면 전환 후 하루 동안 일부 사용자는 예전 서버로 간다. 하루 이틀 전에 TTL을 60~300초로 낮추고, 전환 뒤에도 예전 서버를 바로 내리지 않는다.

## 예시

실무에서 서버에 직접 설치해 운영하던 Nginx·Tomcat을 새 서버로 옮기며 Docker Compose로 바꿨다. 기존 버전을 확인해 같은 버전 이미지를 쓰고, `proxy_pass`를 서비스 이름으로 바꾸고, 설정·인증서·로그를 볼륨으로 분리한 뒤 DNS를 전환했다.

## 요약

- 컨테이너화의 이득은 의존성·환경 불일치·이관 비용 제거다. 먼저 AS-IS 버전과 설정을 그대로 확인한다.
- `proxy_pass`는 컨테이너 이름으로, 설정은 볼륨으로, `depends_on`엔 healthcheck를 더한다.
- DNS 전환 전에 TTL을 낮추고 예전 서버를 잠시 살려 둔다.

관련 글: [MariaDB와 Elasticsearch를 다른 서버로 옮길 때](/posts/mariadb-elasticsearch-server-migration/) · [원격 저장소와 Gitea](/posts/git-remote-and-gitea/)
{% endraw %}
