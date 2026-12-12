---
title: "QR 하나로 \"앱이 있으면 열고, 없으면 스토어로\" — 유니버설 링크·앱 링크와 /.well-known/"
date: 2026-12-05 10:00:00 +0900
categories: [개발 고민/설계]
redirect_from:
  - /posts/well-known-uri/
---
{% raw %}

> 이 글이 답하는 질문: QR 주소 하나로 앱이 깔려 있으면 앱을 열고, 없으면 스토어로 보내려면 앱·서버가 각각 무엇을 해야 하나?
>
> **한 줄 답:** 일반 `https://` 주소를 쓰고, **앱의 선언 + `/.well-known/` 확인 파일**로 "이 주소는 이 앱이 연다"를 양쪽에서 증명한다. 앱이 없으면 같은 주소가 서버로 와서 스토어로 보낸다.

## 핵심 개념

```
앱(설치 패키지): "link.example.com 의 /qr/* 는 내가 연다"
도메인:          /.well-known/ 아래 확인 파일 "이 앱이 맞다"
→ 양쪽이 서로를 가리키면 OS가 앱을 연다. 아니면 브라우저가 열린다.
```

| | iOS 유니버설 링크 | Android 앱 링크 |
|---|---|---|
| 앱 쪽 선언 | Associated Domains `applinks:…` | `intent-filter` + `autoVerify="true"` |
| 서버 파일 | `/.well-known/apple-app-site-association` | `/.well-known/assetlinks.json` |
| 앱 식별 | Team ID + Bundle ID | 패키지명 + 앱 서명 인증서 SHA-256 |

커스텀 스킴(`myapp://`)은 앱이 없으면 갈 곳이 없고 누구나 같은 스킴을 등록할 수 있다.

## 왜 그런가

- **프로그램이 읽는 파일이라 조금만 달라도 조용히 실패한다.** 리다이렉트 없이 200, `Content-Type: application/json`, 인증 없이. 확장자 없는 AASA는 정적 서빙 시 `octet-stream`이 되기 쉬워 컨트롤러로 직접 응답하는 게 안전하다.
- **막히는 곳이 정해져 있다.** nginx 숨김 파일 차단(`location ~ /\.`)에 `/.well-known/`도 걸린다. Security·WAF도 열어 둔다. Android 지문은 Play 앱 서명 키 기준이고, iOS는 Apple CDN이 캐시해 바로 안 바뀐다.
- **앱이 없으면 서버가 받는다.** 같은 `GET /qr/{token}`을 User-Agent로 OS를 보고 스토어로 302. 경로의 토큰은 로그에 남기지 않는다.
- **앱이 있어도 안 열리는 경우가 있다.** 같은 도메인 페이지 안 클릭, 단축 URL 리다이렉트, 인앱 브라우저. 그래서 앱 안 스캐너도 둔다.

## 직접 해 본 것

- **상황:** 실무에서 로그인 없이 "매장 화면의 QR을 찍으면 휴대폰이 그 매장에 연결되는" 앱을 만들었다.
- **판단:** API 서버가 두 확인 파일을 컨트롤러로 응답하고, 개발·운영 도메인마다 다른 앱을 가리키게 앱 식별값을 설정으로 뺐다. 같은 도메인에서 미설치 시 스토어 이동과 약관 페이지도 제공했다.
- **배운 것:** 기본 카메라(앱 있음/없음)와 앱 안 스캐너, 세 경로가 QR 하나로 처리되도록 경로마다 흐름을 그려 두는 게 핵심이었다.

## 요약

- 일반 https 주소 + 앱의 선언 + `/.well-known/` 확인 파일.
- 확인 파일은 리다이렉트 없이 JSON으로, 인증 없이, 도메인마다.
- 앱이 없으면 서버가 스토어로, 안 열리는 경우를 위해 앱 안 스캐너.

관련 글: [앱 강제 업데이트는 어떻게 판단할까](/posts/app-force-update-version-policy/) · [결제 통지(웹훅) 검증](/posts/webhook-notification-verification/)
{% endraw %}
