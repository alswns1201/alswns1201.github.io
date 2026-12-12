---
title: "다른 시스템 화면 안에 우리 화면을 iframe으로 띄우려면 — frame-ancestors, 쿠키 대신 토큰, srcdoc"
date: 2026-11-28 11:00:00 +0900
categories: [프론트엔드]
---
{% raw %}

> 이 글이 답하는 질문: 파트너(또는 다른 팀)의 화면 안에 우리 화면을 iframe으로 넣을 때, 브라우저가 무엇을 막고 서버는 무엇을 열어 줘야 하나?
>
> **한 줄 답:** 띄우기는 HTML 응답의 **`frame-ancestors`**로 허용할 부모만 열고, 로그인 유지는 서드파티 쿠키 대신 **짧은 토큰을 헤더로** 보낸다. `srcdoc`으로 넣으면 부모 origin을 물려받아 규칙이 바뀐다.

## 핵심 개념

| 막히는 것 | 원인 | 서버가 하는 일 |
|---|---|---|
| 아예 안 뜬다 | 클릭재킹 방어로 기본이 삽입 금지(`X-Frame-Options: DENY`) | HTML 응답에 `Content-Security-Policy: frame-ancestors <허용할 부모>` |
| 로그인이 안 유지된다 | 서드파티 쿠키는 `Lax`면 안 실리고 Safari는 막음 | 짧게 유효한 토큰을 `Authorization` 헤더로 |
| 부모와 대화가 안 된다 | origin이 달라 DOM 접근 불가 | `postMessage(data, 정확한 origin)` + `event.origin` 검사 |

## 왜 그런가

- **`frame-ancestors`는 HTTP 헤더여야 한다.** `<meta>`로는 무시되고, JSON API가 아니라 HTML 문서 응답에 붙인다. `*`는 클릭재킹 방어 포기다. Spring Security에선 iframe 경로만 별도 체인으로 나눠 그 체인에서만 `X-Frame-Options`를 끈다.
- **서버가 HTML을 내려주면 진입을 검증할 수 있다.** 통과했을 때만 화면을 주고, HTML에 넣는 토큰은 이스케이프하고 `Cache-Control: no-store`. 화면과 API를 같은 빌드로 묶으면 배포 중 버전이 섞이지 않는다.
- **`srcdoc` 문서는 부모의 origin을 물려받는다.** 우리 API 호출이 cross-origin이 되어 CORS 허용이 필요하고, `frame-ancestors`가 걸릴 자리가 없어 진입 검증이 방어선이다. 부모가 내용(토큰 포함)을 읽을 수 있으니 신뢰하는 상대일 때만 쓰고 토큰은 짧게. 상대 경로도 부모 기준으로 풀린다.
- **높이를 단말 전체로 고정하면** 부모 헤더 아래에서 전체 스크롤이 생긴다. iframe 안인지 확인해 높이를 맞춘다.

## 직접 해 본 것

- **상황:** 실무에서 결제 단말기의 기존 웹뷰 안에 새 화면(연결 QR과 연결된 휴대폰 목록)을 띄워야 했다. 다른 시스템 안이라 그냥 띄울 수 없었다.
- **판단:** 기존 웹뷰의 인증 체계를 따랐다. 기존 웹뷰가 진입 API를 부르면 서버가 기존 인증 API로 검증하고 React 빌드 HTML에 짧은 토큰을 넣어 응답하고, 기존 웹뷰가 이를 `srcdoc` iframe에 띄운다. 별도 웹뷰 서버가 필요 없고, 화면 빌드는 CI에서 버전 태그로 API에 묶었다.
- **배운 것:** 개발 서버에선 [Requestly](/posts/requestly-intercept-http-requests/)로 기존 웹뷰 요청을 재현해 CORS를 맞췄다. "어느 origin에서 실행되는가"를 먼저 그려야 문제가 풀린다.

## 요약

- 띄우기는 HTML 응답의 `frame-ancestors`로. `*`나 meta는 안 된다.
- 상태 유지는 짧은 토큰을 헤더로, 부모와는 origin 지정 `postMessage`로.
- `srcdoc`은 부모 origin을 물려받아 CORS·상대 경로·토큰 노출 규칙이 바뀐다.

관련 글: [CORS와 SameSite는 브라우저가 지키는 규칙이다](/posts/cors-samesite-browser-rules/) · [Spring Security 필터 체인](/posts/spring-security-filter-chain/)
{% endraw %}
