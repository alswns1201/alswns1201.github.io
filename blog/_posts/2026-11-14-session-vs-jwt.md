---
title: "세션과 JWT는 무엇이 다른가 — 서버가 여러 대일 때 로그인 상태를 어디에 둘까"
date: 2026-11-14 11:00:00 +0900
categories: [보안]
redirect_from:
  - /posts/cookie-vs-session-explained/
  - /posts/jwt-authentication-spring-security/
  - /posts/redis-session-multi-server/
---
{% raw %}

> 이 글이 답하는 질문: 로그인 상태를 서버가 기억하는 세션과 토큰이 들고 다니는 JWT는 무엇이 다르고, 서버가 여러 대일 때 무엇을 골라야 하나?
>
> **한 줄 답:** JWT의 장점(저장소 없는 검증)과 약점(만료 전까지 못 끊음)은 같은 성질에서 나온다. 즉시 무효화가 필요하면 **토큰에 세션 ID를 넣고 생사는 Redis가 정하게** 섞는다.

## 핵심 개념

| | 세션 | JWT |
|---|---|---|
| 상태 위치 | 서버 저장소 | 토큰 안(서명된 클레임) |
| 요청 검증 | 저장소 조회 | 서명·만료만 |
| 강제 로그아웃 | 지우면 즉시 | **만료 전까지 못 끊음** |
| 서버 여러 대 | 공유 저장소 필요 | 그대로 확장 |

```
JWT = { sub: userId, sid: 세션ID, typ: "access", exp }
매 요청: 서명·만료 검증 → typ 검사 → Redis에 sid가 살아 있나
```

## 왜 그런가

- **로그아웃·비밀번호 변경·권한 회수 중 하나라도 "즉시"면 JWT만으론 부족하다.** 섞으면 위조는 서명이 거르고, 끊을 세션은 Redis 키를 지우면 끝난다.
- **Redis가 인증 경로의 필수 의존성이 된다.** 장애 시엔 거부(fail-closed)해야 한다. 통과시키면 끊었던 토큰이 다 살아난다.
- **`typ`을 검사하지 않으면** 수명이 긴 refresh 토큰으로 일반 API를 부를 수 있다.
- **만료 정책을 같이 정한다.** access는 분 단위, refresh는 재발급마다 바꾼다(rotation). 오래 작업하는 관리 화면은 쓰는 동안 연장(sliding)하되 최대 수명을 따로 둔다. Redis Cluster라면 한 사용자의 세션 키를 해시 태그로 묶는다([Redis Lua와 Cluster](/posts/redis-lua-cluster/)).

## 직접 해 본 것

- **상황:** 실무 보안 점검에서 "로그아웃해도 토큰이 계속 쓰인다", "refresh 토큰을 access 자리에 넣어도 통과한다"는 항목을 받았다.
- **판단:** 로그아웃 때 서버 세션을 실제로 지우고, 토큰 용도를 검사하고, 비밀번호·권한 변경 시 기존 세션을 폐기했다. 관리자 화면은 운영자 요청으로 사용 중 자동 연장을 넣었다.
- **배운 것:** 모든 조치가 "토큰은 세션을 가리키고, 살아 있는지는 저장소가 정한다"는 구조여야 가능했다.

## 요약

- 세션은 즉시 끊을 수 있고, JWT는 확장되지만 못 끊는다.
- 즉시 무효화가 필요하면 세션 ID + Redis로 섞고, 장애 시엔 거부한다.
- access는 짧게, refresh는 회전, sliding엔 최대 수명.

관련 글: [브라우저는 토큰을 어디에 저장해야 하나](/posts/browser-token-storage/) · [Spring Security 필터 체인과 401/403](/posts/spring-security-filter-chain/)
{% endraw %}
