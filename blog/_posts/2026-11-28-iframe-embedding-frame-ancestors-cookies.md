---
title: "다른 시스템 화면 안에 우리 화면을 iframe으로 띄우려면 — frame-ancestors, 쿠키 대신 토큰, srcdoc"
date: 2026-11-28 11:00:00 +0900
categories: [프론트엔드]
---
{% raw %}

> 이 글이 답하는 질문: 파트너(또는 다른 팀)의 화면 안에 우리 화면을 iframe으로 넣을 때, 브라우저가 무엇을 막고 서버는 무엇을 열어 줘야 하나?

## 핵심 개념: 다른 사이트 안의 iframe은 "의심받는 위치"다

| 막히는 것 | 원인 | 서버가 하는 일 |
|---|---|---|
| 아예 안 뜬다 | 클릭재킹 방어로 기본이 삽입 금지(Spring Security `X-Frame-Options: DENY`) | iframe에 들어갈 **HTML 응답**에 `Content-Security-Policy: frame-ancestors <허용할 부모>` |
| 로그인이 유지 안 된다 | 서드파티 위치의 쿠키는 `SameSite=Lax`면 안 실리고, Safari 등은 아예 막음 | 쿠키에 기대지 말고 **짧게 유효한 토큰**을 `Authorization` 헤더로 |
| 부모와 대화가 안 된다 | origin이 달라 서로의 DOM에 접근 불가 | `postMessage(data, 정확한 origin)` + 받는 쪽 `event.origin` 검사 |

- `frame-ancestors`는 `<meta>`로는 무시된다. HTTP 헤더여야 하고, JSON API가 아니라 **HTML 문서 응답**에 붙인다. `*`로 열면 클릭재킹 방어를 포기한 것과 같다.
- Spring Security에서는 iframe 경로만 별도 필터 체인으로 나눠 그 체인에서만 `X-Frame-Options`를 끄고 `frame-ancestors`를 건다.
- 부모가 거는 `sandbox` 속성도 동작을 바꾼다. `allow-same-origin`이 빠지면 우리 화면이 origin 없는 문서가 되어 스토리지·API 호출이 막힌다.

## 왜 서버가 HTML을 내려주는 구조를 고르나

iframe의 내용을 정적 호스팅 대신 **서버 엔드포인트가 HTML로 응답**하게 하면, 진입 요청을 서버에서 검증하고 통과했을 때만 화면을 줄 수 있다. 이때:

- HTML에 값(토큰 등)을 넣으면 반드시 이스케이프하고, 요청마다 다른 값이면 `Cache-Control: no-store`.
- SPA 빌드의 JS·CSS 경로를 서빙 경로에 맞춘다(Vite `base`). 어긋나면 빈 화면이다.
- 화면과 API를 같은 빌드 산출물로 묶어 배포하면 배포 순간 버전이 섞이지 않는다.

**부모가 HTML을 받아 `srcdoc`에 넣는 방식**도 있다. 진입 값을 URL에 안 남길 수 있지만 규칙이 달라진다.

- `srcdoc` 문서는 **부모의 origin을 물려받는다.** 그래서 우리 API 호출은 "부모 사이트 → 우리 API"가 되어 CORS 허용이 필요하고, `frame-ancestors`가 걸릴 자리가 없으니 진입 요청 검증이 방어선이다.
- 부모가 iframe 내용을 읽을 수 있다(토큰 포함). 신뢰하는 상대일 때만 쓰고 토큰은 짧게.
- 상대 경로가 부모 도메인 기준으로 풀린다. 자원 주소는 절대 주소로.
- 화면 높이를 단말 전체 크기로 고정해 두면 부모 헤더 아래에 들어갔을 때 전체 스크롤이 생긴다. iframe 안인지 확인해 높이를 맞추고 목록만 스크롤되게 한다.

## 예시: 단말기 웹뷰 안에 새 화면 띄우기

결제 단말기의 기존 웹뷰 안에 새 화면(연결 QR과 연결된 휴대폰 목록)을 띄우는 기능을 설계·개발했다. 다른 시스템 안에 그냥 띄울 수는 없어서 **기존 웹뷰의 인증 체계를 따랐다.** 기존 웹뷰가 우리 진입 API를 호출하면 서버가 기존 인증 API와 통신해 검증하고, React로 만든 화면의 빌드 HTML에 짧게 유효한 토큰을 넣어 응답한다. 기존 웹뷰는 그 HTML을 헤더 아래 iframe(`srcdoc`)에 띄우고, 이후 API는 이 토큰으로 호출한다. 별도 웹뷰 서버가 필요 없다. 화면 빌드는 CI에서 버전 태그로 API 빌드에 묶었고, 개발 서버에서는 [Requestly](/posts/requestly-intercept-http-requests/)로 기존 웹뷰 요청을 재현해 테스트하며 CORS를 맞췄다. iframe 안의 전체 스크롤은 높이를 iframe 크기에 맞춰 해결했다.

## 요약

- 띄우기는 HTML 응답의 `frame-ancestors`로 허용할 부모만 연다. `*`나 meta 태그는 안 된다.
- 상태 유지는 서드파티 쿠키에 기대지 말고 짧은 토큰을 헤더로 보낸다. 부모와는 origin을 지정한 `postMessage`로.
- `srcdoc`은 부모 origin을 물려받아 CORS·상대 경로·토큰 노출 규칙이 바뀐다.

관련 글: [CORS와 SameSite는 브라우저가 지키는 규칙이다](/posts/cors-samesite-browser-rules/) · [Spring Security 필터 체인](/posts/spring-security-filter-chain/)
{% endraw %}
