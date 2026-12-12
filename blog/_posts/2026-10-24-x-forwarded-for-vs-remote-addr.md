---
title: "ALB 뒤에서 클라이언트 IP는 어디서 읽어야 하나 — X-Forwarded-For, getRemoteAddr(), native 설정"
date: 2026-10-24 10:00:00 +0900
categories: [네트워크]
---
{% raw %}

> 이 글이 답하는 질문: 로드밸런서 뒤의 서버가 클라이언트 IP를 위조당하지 않고 읽으려면 무엇을 믿어야 하고, Spring Boot에서는 어떻게 설정하나?
>
> **한 줄 답:** 믿을 수 있는 건 **우리 프록시가 붙인 값**뿐이라 `X-Forwarded-For`를 오른쪽부터 읽어야 한다. ALB는 append, Spring Boot는 `native`로 두고 코드는 `getRemoteAddr()`만 쓴다.

## 핵심 개념

```
curl -H "X-Forwarded-For: 1.1.1.1" …  →  서버가 받는 헤더: 1.1.1.1, 203.0.113.7
                                                  지어낸 값 ↑   ↑ ALB가 TCP에서 직접 본 IP
```

| 설정 | 값 | 결과 |
|---|---|---|
| ALB `xff_header_processing.mode` | **append**(기본) | ALB가 본 IP를 끝에 붙임 → 오른쪽 값을 믿을 수 있음 |
| | preserve / remove | 오른쪽도 위조 가능 / 클라이언트 IP를 알 수 없음 |
| `server.forward-headers-strategy` | **native** | 톰캣 `RemoteIpValve`가 신뢰 프록시 기준 **오른쪽부터** 읽음 |
| | framework | `ForwardedHeaderFilter`가 **맨 왼쪽** 값 → 위조에 뚫림 |

## 왜 그런가

- **`getRemoteAddr()`는 TCP 연결 상대다.** ALB는 연결을 끊고 새로 맺으니 그대로면 모두가 ALB IP로 보여 IP별 제한이 전원에게 걸린다.
- **맨 왼쪽 값은 클라이언트가 지어낼 수 있다.** 그걸 쓰면 헤더만 바꿔 IP 제한·허용 IP 검증을 피한다.
- **`RemoteIpValve`는 연결 상대가 신뢰 프록시일 때만 헤더를 본다.** 오른쪽부터 읽다 신뢰하지 않는 첫 IP에서 멈추고, 그 값으로 `getRemoteAddr()`를 바꾼다. `internal-proxies`는 우리 VPC 대역으로 좁히고, CloudFront 같은 앞단이 생기면 신뢰 목록도 바꾼다.
- **헤더를 직접 파싱하는 유틸은 지운다.** 톰캣 단계에서 바뀌니 어디서든 `getRemoteAddr()` 하나면 된다. 헤더를 위조해 보내도 로그에 내 실제 IP가 찍히면 정상이다.

## 직접 해 본 것

- **상황:** 실무 보안 점검에서 허용 IP 검증과 감사 로그가 `X-Forwarded-For` 맨 앞 값을 쓴다는 항목을 받았다. 헤더만 바꾸면 허용 장소 밖에서도 통과하는 상태였다.
- **판단:** 인프라팀과 ALB가 append인지 먼저 확인하고, 헤더 파싱 코드를 걷어 내 `native` 설정의 `getRemoteAddr()`로 검증과 감사 로그가 같은 기준을 쓰게 했다.
- **배운 것:** 위조 요청은 막히고 정상 요청은 그대로인 걸 확인했다. 같은 기준을 [IP별 요청 제한](/posts/redis-lua-cluster/)에도 썼다.

## 요약

- `X-Forwarded-For` 맨 왼쪽 값은 믿지 않는다.
- ALB는 append여야 오른쪽 값을 믿을 수 있다.
- Spring Boot는 `native`, 코드는 `getRemoteAddr()`만.

관련 글: [IPv4와 IPv6는 무엇이 다른가](/posts/ipv4-vs-ipv6/) · [Spring 요청 흐름](/posts/spring-request-flow/)
{% endraw %}
