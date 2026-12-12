---
title: "브라우저는 인증 토큰을 어디에 저장해야 하나 — localStorage, HttpOnly 쿠키, BFF"
date: 2025-12-16 10:00:00 +0900
categories: [보안]
redirect_from:
  - /posts/localstorage-vs-sessionstorage/
  - /posts/bff-architecture-and-auth/
---
{% raw %}

> 이 글이 답하는 질문: 브라우저에서 로그인 토큰을 localStorage, 메모리, HttpOnly 쿠키 중 어디에 둬야 하고, BFF는 이 문제를 어떻게 바꾸나?
>
> **한 줄 답:** 저장 위치를 바꾸는 건 공격 표면을 **옮기는** 일이다. SPA라면 access는 메모리·refresh는 HttpOnly 쿠키, BFF를 두면 토큰이 아예 브라우저 밖으로 나간다.

## 핵심 개념

| 저장 위치 | JS가 읽나 | 요청에 자동으로 실리나 | 막아야 하는 공격 |
|---|---|---|---|
| localStorage | 예 | 아니오 | **XSS**로 토큰 탈취 |
| JS 메모리 | 예 | 아니오 | XSS(새로고침하면 사라져 노출이 짧음) |
| HttpOnly 쿠키 | **아니오** | 예 | **CSRF** |

```
BFF 구조: [브라우저] --HttpOnly 쿠키--> [BFF] --Authorization 헤더--> [백엔드 API]
```

## 왜 그런가

- **HttpOnly·메모리도 XSS를 막지는 못한다.** 토큰을 밖으로 빼가는 것만 막을 뿐, 스크립트가 그 페이지에서 사용자 권한으로 API를 부르는 건 그대로다. XSS 자체는 출력 이스케이프와 CSP로 막는다.
- **SPA 절충:** 짧은 access 토큰은 메모리, refresh 토큰은 `HttpOnly; Secure; SameSite` 쿠키. 훔칠 수 있는 건 잠깐 쓰는 토큰뿐이다.
- **BFF는 CSRF 방어를 한 곳에 모은다.** 브라우저는 토큰을 모르고, 백엔드는 쿠키를 모른다. 대가는 홉 하나와 운영할 서버 하나다.
- **"쿠키가 있다" ≠ "로그인돼 있다".** BFF가 쿠키 존재만 보고 통과시키면 만료·강제 로그아웃된 토큰도 들어온다. 강제 로그아웃까지 반영하려면 서버 쪽 세션 상태를 확인해야 한다([세션과 JWT](/posts/session-vs-jwt/)).

노출돼도 괜찮은 다크 모드·언어 설정은 localStorage, 탭을 닫으면 사라져도 되는 다단계 폼 값은 sessionStorage가 간단하다.

## 요약

- localStorage는 XSS에, HttpOnly 쿠키는 CSRF에 열려 있다.
- SPA는 access 메모리 + refresh HttpOnly 쿠키, BFF는 토큰을 서버 자산으로.
- 토큰 검증은 서버 쪽 세션 상태까지 확인해야 의미가 있다.

관련 글: [CORS와 SameSite는 브라우저가 지키는 규칙이다](/posts/cors-samesite-browser-rules/) · [세션과 JWT는 무엇이 다른가](/posts/session-vs-jwt/)
{% endraw %}
