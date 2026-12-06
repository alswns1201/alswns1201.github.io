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

## 핵심 개념: 저장 위치마다 열리는 공격이 다르다

| 저장 위치 | JS가 읽을 수 있나 | 요청에 자동으로 실리나 | 막아야 하는 공격 |
|---|---|---|---|
| localStorage | 예 | 아니오 | **XSS**로 토큰 탈취 |
| JS 메모리(변수) | 예 | 아니오 | XSS(단, 새로고침하면 사라져 노출 시간이 짧음) |
| HttpOnly 쿠키 | **아니오** | 예 | **CSRF**(다른 사이트가 쿠키 실린 요청을 보냄) |

어느 곳도 공짜가 아니다. 저장 위치를 바꾸는 건 공격 표면을 **옮기는** 일이다. 그리고 HttpOnly나 메모리는 토큰을 **밖으로 빼가는 것**을 막을 뿐, XSS 스크립트가 그 페이지 안에서 사용자 권한으로 API를 부르는 것까지 막지는 못한다. XSS 자체는 출력 이스케이프와 CSP로 막는다.

## 왜 이렇게 고르나

**SPA가 API를 직접 부르는 구조**라면 흔한 절충은 이렇다.

- access 토큰(짧은 수명)은 **메모리**에, refresh 토큰은 **`HttpOnly; Secure; SameSite` 쿠키**에.
- XSS로 훔칠 수 있는 건 잠깐 쓰는 access 토큰뿐이고, refresh 토큰은 JS가 못 읽는다.

**BFF(Backend for Frontend)를 두면** 토큰이 아예 브라우저 밖으로 나간다.

```
[브라우저] --(HttpOnly 쿠키)--> [BFF] --(Authorization 헤더)--> [백엔드 API]
```

- 브라우저는 쿠키만 보내고 토큰의 존재를 모른다. 백엔드는 쿠키를 몰라도 된다.
- CSRF 방어(SameSite, CSRF 토큰, Origin 검증)를 **BFF 한 곳**에서만 하면 된다.
- 대가: 네트워크 홉 하나, 운영할 서버 하나가 는다. 클라이언트가 하나뿐이고 화면-API가 1:1에 가까우면 과하다.

### "쿠키가 있다" ≠ "로그인돼 있다"

BFF 미들웨어가 쿠키 존재만 보고 통과시키면 만료·위조·강제 로그아웃된 토큰도 들어온다. 발급한 서버에 검증을 물어야 하는데, 이때 검증 API가 **서명·만료만 보면 로컬 검증과 결과가 같다.** 강제 로그아웃까지 반영하려면 검증에서 세션 저장소를 확인해야 한다([세션과 JWT](/posts/session-vs-jwt/)). 이 검증 API는 인증 없이 열리므로 요청량 제한도 건다.

### localStorage가 맞는 곳

다크 모드·언어 설정처럼 노출돼도 위험 없는 값은 localStorage, 새로고침엔 살아야 하지만 탭을 닫으면 사라져도 되는 다단계 폼 값은 sessionStorage가 간단하다. `storage` 이벤트로 다른 탭의 로그아웃을 감지하는 데도 쓸 수 있다.

## 요약

- localStorage는 XSS에, HttpOnly 쿠키는 CSRF에 열려 있다. 어느 쪽이든 짝이 되는 방어를 같이 둔다.
- SPA라면 access는 메모리, refresh는 HttpOnly 쿠키. BFF를 두면 토큰을 서버 자산으로 만들고 CSRF 방어를 한 곳에 모은다.
- BFF의 토큰 검증은 서버 쪽 세션 상태까지 확인해야 의미가 있다.

관련 글: [CORS와 SameSite는 브라우저가 지키는 규칙이다](/posts/cors-samesite-browser-rules/) · [세션과 JWT는 무엇이 다른가](/posts/session-vs-jwt/)
{% endraw %}
