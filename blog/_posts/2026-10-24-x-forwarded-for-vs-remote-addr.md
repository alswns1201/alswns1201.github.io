---
title: "ALB 뒤에서 클라이언트 IP는 어디서 읽어야 하나 — X-Forwarded-For, getRemoteAddr(), native 설정"
date: 2026-10-24 10:00:00 +0900
categories: [네트워크]
---
{% raw %}

> 이 글이 답하는 질문: 로드밸런서 뒤의 서버가 클라이언트 IP를 위조당하지 않고 읽으려면 무엇을 믿어야 하고, Spring Boot에서는 어떻게 설정하나?

## 핵심 개념: 믿을 수 있는 건 "우리 프록시가 붙인 값"뿐

| | `getRemoteAddr()` | `X-Forwarded-For` |
|---|---|---|
| 정체 | **TCP 연결 상대** IP | 프록시들이 적어 준 **HTTP 헤더** |
| 위조 | 사실상 불가 | **가능** — 클라이언트가 직접 넣을 수 있다 |
| ALB 뒤에서 | ALB 사설 IP | `클라이언트가 넣은 값…, ALB가 본 IP` |

ALB는 L7이라 클라이언트와의 TCP를 끊고 서버와 새로 연결한다. 그래서 `getRemoteAddr()`를 그대로 쓰면 모든 사용자가 ALB IP 몇 개로 보이고, IP별 제한이 전원에게 같이 걸린다.

```
curl -H "X-Forwarded-For: 1.1.1.1" …   →   서버가 받는 헤더: 1.1.1.1, 203.0.113.7
                                                   지어낸 값 ↑   ↑ ALB가 TCP에서 직접 본 IP
```

**맨 왼쪽 값을 쓰면 헤더만 바꿔서 IP 제한·허용 IP 검증을 피할 수 있다.** 오른쪽부터 읽으며 우리 프록시가 아닌 첫 IP가 진짜 클라이언트다.

## 왜 ALB는 append, Spring은 native인가

**ALB `routing.http.xff_header_processing.mode`**

| 모드 | 결과 |
|---|---|
| **append** (기본) | ALB가 본 IP를 끝에 붙인다 → 오른쪽 값을 믿을 수 있다 |
| preserve | 받은 헤더를 그대로 → 맨 오른쪽도 클라이언트가 지어낸 값 |
| remove | 헤더 삭제 → 실제 클라이언트 IP를 알 수 없다 |

기본값이 append여도 누가 바꿨을 수 있으니 `aws elbv2 describe-load-balancer-attributes`로 확인한다. `xff_client_port.enabled`가 true면 IP 뒤에 포트가 붙어 파싱이 깨질 수 있다.

**`server.forward-headers-strategy`**

| 값 | 처리 | ALB append 환경에서 |
|---|---|---|
| `none` | 안 함 | ALB IP |
| **`native`** | 톰캣 `RemoteIpValve` | 신뢰 프록시 기준으로 **오른쪽부터** 읽는다 → 안전 |
| `framework` | `ForwardedHeaderFilter` | **맨 왼쪽** 값을 쓴다 → 위조에 뚫림(앞단이 헤더를 정리해 줄 때만) |

```yaml
server:
  forward-headers-strategy: native
  tomcat:
    remoteip:
      internal-proxies: '10\.0\.\d{1,3}\.\d{1,3}'   # 우리 VPC 대역으로 좁혀 명시(예시), YAML은 작은따옴표
```

`RemoteIpValve`는 **연결 상대가 신뢰 프록시일 때만** 헤더를 보고, 오른쪽부터 읽다 신뢰하지 않는 첫 IP에서 멈춰 `getRemoteAddr()`를 그 값으로 바꾼다. 톰캣 단계라 필터·인터셉터·컨트롤러 어디서든 `request.getRemoteAddr()`만 쓰면 된다. `getHeader("X-Forwarded-For").split(",")[0]` 같은 유틸은 지운다. `X-Forwarded-Proto`도 처리돼 리다이렉트가 `http://`로 만들어지는 문제도 풀린다.

CloudFront처럼 앞단 프록시가 더 생기면 그 대역을 `trusted-proxies`에 추가해야 한다. **앞단 구성이 바뀌면 신뢰 목록도 바뀐다.**

**확인**: 헤더를 위조해 요청했을 때 로그에 내 실제 공인 IP가 찍히면 정상이다. 이상하면 `RemoteIpValve` 로그를 debug로 켠다.

## 예시: 허용 IP 검증과 감사 로그가 맨 앞 값을 쓰고 있을 때

보안 점검에서 "특정 장소 IP에서만 허용되는 기능"의 허용 IP 검증과 감사 로그가 `X-Forwarded-For`의 맨 앞 값을 쓴다는 항목을 받았다. 헤더만 바꾸면 허용 장소 밖에서도 통과하고 감사 로그의 IP도 원하는 값으로 남길 수 있는 상태였다. 인프라팀과 ALB가 append인지 먼저 확인하고, 헤더를 직접 파싱하던 코드를 걷어 내 `native` 설정의 `getRemoteAddr()` 하나로 검증과 감사 로그가 **같은 기준**을 쓰게 했다. 위조 요청이 통과하지 못하고 정상 요청은 그대로 동작하는 것을 확인했다. 같은 기준을 [IP별 요청 제한](/posts/redis-lua-cluster/)에도 썼다.

## 요약

- `getRemoteAddr()`는 TCP 연결 상대, `X-Forwarded-For`는 위조 가능한 헤더다. 맨 왼쪽 값은 믿지 않는다.
- ALB는 append여야 맨 오른쪽 값을 믿을 수 있다.
- Spring Boot는 `native`로 톰캣이 신뢰 프록시 기준 오른쪽부터 읽게 하고, 코드는 `getRemoteAddr()`만 쓴다.

관련 글: [IPv4와 IPv6는 무엇이 다른가](/posts/ipv4-vs-ipv6/) · [Redis Lua와 Cluster로 횟수 제한](/posts/redis-lua-cluster/)
{% endraw %}
