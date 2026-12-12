---
title: "CORS와 SameSite는 무엇을 막고 무엇을 못 막나 — 둘 다 브라우저가 지키는 규칙"
date: 2026-10-31 10:00:00 +0900
categories: [프론트엔드]
---
{% raw %}

> 이 글이 답하는 질문: CORS와 SameSite는 각각 무엇을 막는 규칙이고, 왜 둘 다 API 접근 제어나 CSRF 방어를 대신하지 못하나?
>
> **한 줄 답:** CORS는 "다른 origin의 응답을 **JS가 읽어도** 되나", SameSite는 "cross-site 요청에 **쿠키를 실어도** 되나"다. 둘 다 **브라우저가 지키는 규칙**이라 브라우저 밖에는 효과가 없다.

## 핵심 개념

| | CORS | SameSite |
|---|---|---|
| 서버가 하는 일 | `Access-Control-Allow-*` 응답 헤더 | `Set-Cookie` 속성 |
| 기준 | origin (scheme + host + port) | site (scheme + 등록 도메인) |
| 막는 것 | 남의 사이트가 응답을 **읽기** | 남의 사이트가 쿠키 실어 **보내기** |
| 못 막는 것 | 요청이 서버에 도착하는 것, curl | 같은 site 서브도메인, Lax의 GET |

`www.example.com` → `api.example.com`은 다른 origin이지만 같은 site다.

## 왜 그런가

- **CORS 에러가 났을 때 요청은 이미 처리됐다.** JSON·`Authorization` 헤더는 preflight로 먼저 묻지만, 단순 요청(form POST)은 CORS가 실패해도 서버에서 실행된다. 그래서 CORS는 접근 제어도 CSRF 방어도 아니다.
- **쿠키를 보내려면 정확한 origin이 필요하다.** `Allow-Origin: *`는 안 되고 `Allow-Credentials: true` + `Vary: Origin`. 요청 `Origin`을 그대로 되돌려 주면 `*`보다 위험하니 허용 목록과 비교한다.
- **Security를 쓰면 `http.cors()`로 인증보다 앞에서 처리한다.** preflight엔 토큰이 없어 인증 뒤면 401이다. 콘솔에 CORS 에러만 보이면 네트워크 탭의 실제 상태 코드를 먼저 본다.
- **SameSite만으로 CSRF는 안 끝난다.** `Lax`(Chrome 기본)는 최상위 GET에 쿠키를 싣고, 같은 site 다른 서브도메인의 XSS는 same-site다. 쿠키 인증이면 상태 변경 요청에 CSRF 토큰이나 `Origin` 검증을 같이 둔다. 프론트와 API의 site가 다르면 `SameSite=None; Secure`가 필요하고 Safari는 그래도 막을 수 있다.

## 직접 해 본 것

- **상황:** 실무에서 다른 시스템 웹뷰 안에 우리 화면을 `srcdoc` iframe으로 띄우자, 부모의 origin을 물려받아 API 호출이 cross-origin이 됐다.
- **판단:** 개발 서버에서 이 호출을 재현하며 허용할 origin만 CORS에 열고, 서드파티 쿠키에 기대지 않도록 짧은 토큰을 헤더로 보내게 했다.
- **배운 것:** CORS·쿠키 문제는 "어느 origin·site에서 실행되는가"를 먼저 그려 봐야 풀린다([iframe 글](/posts/iframe-embedding-frame-ancestors-cookies/)).

## 요약

- CORS는 읽기, SameSite는 쿠키 싣기. 기준도 origin과 site로 다르다.
- 둘 다 브라우저 밖엔 효과가 없다. 접근 제어는 인증·인가로.
- CSRF는 SameSite + CSRF 토큰/Origin 검증, CORS는 Security 안에서 인증보다 먼저.

관련 글: [Spring Security 필터 체인](/posts/spring-security-filter-chain/) · [브라우저 토큰 저장](/posts/browser-token-storage/)
{% endraw %}
