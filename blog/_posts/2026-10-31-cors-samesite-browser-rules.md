---
title: "CORS와 SameSite는 무엇을 막고 무엇을 못 막나 — 둘 다 브라우저가 지키는 규칙"
date: 2026-10-31 10:00:00 +0900
categories: [프론트엔드]
---
{% raw %}

> 이 글이 답하는 질문: CORS와 SameSite는 각각 무엇을 막는 규칙이고, 왜 둘 다 API 접근 제어나 CSRF 방어를 대신하지 못하나?

## 핵심 개념: 서버는 헤더로 알리고, 지키는 건 브라우저

| | CORS | SameSite |
|---|---|---|
| 서버가 하는 일 | 응답에 `Access-Control-Allow-*` | `Set-Cookie`에 속성 |
| 브라우저가 정하는 것 | 다른 origin의 응답을 **JS가 읽게 할지** | cross-site 요청에 **쿠키를 실을지** |
| 기준 | origin (scheme + host + port) | site (scheme + 등록 도메인 eTLD+1) |
| 막는 것 | 사용자 권한으로 받은 응답을 남의 사이트가 **읽기** | 사용자 쿠키로 남의 사이트가 요청 **보내기** |
| 못 막는 것 | 요청이 서버에 도착하는 것, curl·서버 간 호출 | 같은 site 서브도메인, Lax의 GET, curl |

`www.example.com` → `api.example.com`은 **다른 origin이지만 같은 site**라 CORS 검사는 받고 SameSite에는 안 걸린다. `a.github.io`와 `b.github.io`는 `github.io`가 공용 접미사라 다른 site다.

## CORS: 왜 접근 제어가 아닌가

CORS 에러가 났을 때 **요청은 이미 서버에서 처리됐다.** 막힌 건 JS가 응답을 읽는 것뿐이다.

- `GET`/`POST` + 기본 헤더 + form 계열 Content-Type인 **단순 요청**은 바로 나간다. JSON, `Authorization` 헤더, `PUT`/`DELETE`는 먼저 `OPTIONS` preflight로 허락을 묻는다. 단순 요청은 CORS가 실패해도 서버에서 실행되므로 **CORS는 CSRF 방어가 아니다.**
- "우리 프론트만 API를 부르게"는 CORS로 안 된다. 인증·인가의 일이다.
- 쿠키까지 보내려면 `credentials: 'include'` + `Allow-Origin`에 **정확한 origin**(`*` 불가) + `Allow-Credentials: true` + `Vary: Origin`. 요청의 `Origin`을 그대로 되돌려 주면 `*`보다 위험하다. 허용 목록과 비교한다.
- Spring Security를 쓰면 `http.cors()`로 **인증 필터보다 앞에서** 처리한다. preflight에는 토큰·쿠키가 없어 인증 뒤에 있으면 401이 되고, `addCorsMappings()`만으로는 Security에서 막힌 응답에 CORS 헤더가 안 붙는다.
- 401·500 응답에 CORS 헤더가 없으면 콘솔엔 CORS 에러만 보인다. **네트워크 탭의 실제 상태 코드**를 먼저 본다.

## SameSite: 왜 CSRF가 끝나지 않나

| 값 | cross-site 요청에 쿠키 |
|---|---|
| `Strict` | 안 실음. 외부 링크로 들어온 첫 요청도 로그아웃 상태처럼 보인다 |
| `Lax` (지정 안 하면 기본) | 최상위 이동의 `GET`에만 실음. iframe·fetch·form `POST`엔 안 실음 |
| `None` | 항상 실음. `Secure` 필수 |

- 같은 site의 다른 서브도메인에 XSS가 있으면 거기서 보낸 요청은 same-site라 쿠키가 실린다.
- `Lax`는 GET을 허용한다. `GET /logout`처럼 GET으로 상태를 바꾸는 API는 뚫린다.
- 그래서 쿠키 인증이면 SameSite는 1차 방어선이고, 상태 변경 요청엔 CSRF 토큰이나 `Origin` 검증을 같이 둔다. `Authorization` 헤더 인증이면 CSRF 걱정은 줄지만 토큰 저장 위치(XSS)가 문제가 된다([브라우저 토큰 저장 위치](/posts/browser-token-storage/)).

**프론트와 API의 site가 다르면**(`my-front.vercel.app` + `api.example.com`) 쿠키가 서드파티 쿠키가 되어 `SameSite=None; Secure`가 필요하고, Safari 등은 그래도 막는다. 같은 site 아래에 두거나 BFF·프록시를 검토한다.

## 예시

다른 시스템 웹뷰 안에 우리 화면을 `srcdoc` iframe으로 띄웠을 때, 그 문서는 부모의 origin을 물려받아 우리 API 호출이 cross-origin이 됐다. 개발 서버에서 이 호출을 재현하며 허용할 origin만 CORS에 열었고, 서드파티 쿠키에 기대지 않도록 짧은 토큰을 헤더로 보내게 했다([iframe 글](/posts/iframe-embedding-frame-ancestors-cookies/)).

## 요약

- CORS는 "다른 origin 응답을 JS가 읽어도 되나", SameSite는 "cross-site 요청에 쿠키를 실어도 되나"다. 기준도 origin과 site로 다르다.
- 둘 다 브라우저 밖에는 효과가 없다. API 접근 제어는 인증·인가로 한다.
- CSRF는 SameSite + CSRF 토큰/Origin 검증으로, CORS 설정은 Security 안에서 인증보다 먼저.

관련 글: [Spring Security 필터 체인](/posts/spring-security-filter-chain/) · [세션과 JWT는 무엇이 다른가](/posts/session-vs-jwt/)
{% endraw %}
