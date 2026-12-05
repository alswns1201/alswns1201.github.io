---
title: "/.well-known/ 은 무엇인가 — 정해진 주소로 사이트 정보를 알려 주는 약속"
date: 2026-12-05 12:30:00 +0900
categories: [네트워크]
---
{% raw %}

앱 링크를 설정하다 보면 `https://example.com/.well-known/apple-app-site-association` 같은 주소를 만나게 된다.
HTTPS 인증서를 발급받을 때도 `/.well-known/acme-challenge/…`, 로그인 연동을 할 때도 `/.well-known/openid-configuration`이 나온다.
전혀 다른 기능인데 주소 앞부분이 똑같다. 우연이 아니라 **웹 표준으로 정한 약속**이다.

이 글은 `/.well-known/`이 왜 생겼는지, 어떤 것들이 여기에 있는지, 서버에서 내려 줄 때 무엇을 조심해야 하는지 정리한다.

> 글에 나오는 도메인은 모두 예시다. 앱 링크 확인 파일 두 개는 [QR 하나로 "앱이 있으면 열고, 없으면 스토어로"](/posts/universal-links-app-links-qr/)에 자세히 정리했다.

## 1. 왜 필요한가 — "어디를 보면 되는지"에 대한 약속

어떤 프로그램(브라우저, 휴대폰 OS, 인증서 발급 기관, 로그인 클라이언트)이 **처음 보는 사이트에 대해 정보를 알아내야 하는** 상황을 생각해 보자.

- 휴대폰 OS: "이 도메인은 이 앱이 열어도 된다고 허락했나?"
- 인증서 발급 기관: "인증서를 신청한 사람이 정말 이 도메인을 관리하나?"
- 로그인 클라이언트: "이 인증 서버의 토큰 발급 주소, 공개 키 주소는 어디인가?"

이걸 알아내려면 **사이트마다 같은 위치**에 정보가 있어야 한다. 사이트를 뒤져서 찾을 수는 없기 때문이다.
그런데 아무 경로나 정하면 문제가 생긴다. 예전 `robots.txt`, `favicon.ico`처럼 루트에 파일 이름을 하나씩 정해 쓰는 방식은, 이런 약속이 늘어날수록 **사이트가 원래 쓰던 경로와 부딪힌다.** 누군가 이미 `/config`라는 페이지를 쓰고 있을 수 있다.

그래서 **RFC 8615**(이전 RFC 5785)는 이런 용도로 쓸 경로 접두사를 하나로 모았다.

> 사이트 전체에 대한 정보(메타데이터)는 `/.well-known/` 아래에 둔다. 그 아래 이름은 IANA 등록부에 등록해 서로 겹치지 않게 한다.

`.`으로 시작하는 이름은 일반 페이지 경로로 쓰는 일이 거의 없어서 기존 경로와 부딪힐 가능성이 낮다.

## 2. 자주 만나는 well-known 주소

| 주소 | 누가 읽나 | 무엇을 위해 |
|---|---|---|
| `/.well-known/acme-challenge/{토큰}` | 인증서 발급 기관 (Let's Encrypt 등) | HTTP-01 방식 도메인 소유 확인. 발급 기관이 준 토큰 파일을 이 주소에 올려 두면, 기관이 요청해 보고 도메인 관리자가 맞는지 판단 |
| `/.well-known/openid-configuration` | OIDC 로그인 클라이언트 | 인증 서버의 로그인·토큰·사용자 정보 주소, 공개 키(`jwks_uri`) 주소, 지원 방식 목록. 클라이언트는 이것만 읽고 나머지 설정을 자동으로 채움 |
| `/.well-known/oauth-authorization-server` | OAuth 클라이언트 | OAuth 인증 서버 메타데이터 (RFC 8414) |
| `/.well-known/apple-app-site-association` | iOS (Apple CDN) | 유니버설 링크. 이 도메인의 어떤 경로를 어떤 앱이 열지 |
| `/.well-known/assetlinks.json` | Android | 앱 링크. 이 도메인을 어떤 앱(서명 지문)이 대표하는지 |
| `/.well-known/security.txt` | 보안 연구자 | 취약점을 발견했을 때 연락할 곳 (RFC 9116) |
| `/.well-known/change-password` | 브라우저·비밀번호 관리자 | 비밀번호 변경 페이지로 바로 보내 주는 주소 (리다이렉트로 응답) |
| `/.well-known/mta-sts.txt` | 메일 서버 | 이 도메인으로 메일을 보낼 때 TLS를 강제할지 (RFC 8461, `mta-sts.` 하위 도메인에서 제공) |

공통점은 **사람이 아니라 프로그램이 읽는다**는 것이다. 그래서 형식·헤더·응답 코드가 조금만 달라도 조용히 실패한다.

## 3. 규칙 — 출처(origin) 단위, 공개, 규격은 이름마다 다르다

### origin 단위다

`/.well-known/`은 **그 origin(스킴 + 호스트 + 포트)** 에 대한 정보다.
`example.com`에 파일을 올렸다고 `www.example.com`이나 `api.example.com`에도 적용되지 않는다. 앱 링크를 여러 도메인에 걸려면 **도메인마다** 확인 파일을 내려 줘야 한다.

### 누구나 읽는다

인증 없이 열려야 의미가 있다. 반대로 말하면 **여기에 올린 건 전부 공개 정보**다.
앱 ID, 인증서 지문, 공개 키 주소는 공개돼도 괜찮은 값이라 이 방식이 성립한다. 비밀값을 넣을 자리가 아니다.

### 응답 규격은 이름마다 따로 정한다

RFC 8615는 경로 접두사만 정하고, 그 아래 내용·형식·리다이렉트 허용 여부는 **각 이름의 규격**이 정한다.

| 주소 | 리다이렉트 | 형식 |
|---|---|---|
| `apple-app-site-association` | 허용 안 함 (200으로 바로) | JSON, 확장자 없음 |
| `assetlinks.json` | 허용 안 함 | JSON |
| `acme-challenge` | 따라감 (http → https 리다이렉트도 동작) | 토큰 문자열 |
| `change-password` | **리다이렉트가 정답** (변경 페이지로 보냄) | — |
| `openid-configuration` | 규격상 직접 응답 | JSON |

그래서 "`/.well-known/` 전체를 https로 리다이렉트"나 "전체를 로그인 필요"처럼 **한꺼번에 규칙을 거는 건 위험하다.** 이름마다 확인한다.

## 4. 서버에서 내려 줄 때 자주 막히는 곳

### 점(.)으로 시작하는 경로를 막는 설정

`.git`, `.env` 같은 숨김 파일 노출을 막으려고 많은 서버 설정이 점으로 시작하는 경로를 차단한다. 이 규칙에 `/.well-known/`도 같이 걸린다.

```nginx
# 숨김 파일 차단
location ~ /\. {
    deny all;
}

# well-known은 예외로 먼저 열어 준다 (^~ 는 정규식 location보다 우선)
location ^~ /.well-known/ {
    default_type application/json;   # 확장자 없는 파일 대비 (acme-challenge는 별도 location 권장)
    try_files $uri =404;
}
```

정적 사이트 생성기도 비슷하다. Jekyll은 점으로 시작하는 폴더를 기본으로 빌드에서 뺀다. `_config.yml`에 `include: [".well-known"]`을 넣어야 결과물에 포함된다.

### 확장자 없는 파일의 Content-Type

`apple-app-site-association`처럼 확장자가 없으면 정적 파일 서버가 `application/octet-stream`으로 내려 보내기 쉽다. 경로별로 Content-Type을 지정하거나, 애플리케이션에서 직접 응답한다.

### 보안 필터·WAF·로그인 리다이렉트

Spring Security 같은 인증 필터가 모든 경로에 로그인을 요구하면 `/.well-known/` 요청이 로그인 페이지로 302 된다. 리다이렉트를 허용하지 않는 규격에서는 그대로 실패다.

```java
http.authorizeHttpRequests(auth -> auth
        .requestMatchers("/.well-known/**").permitAll()
        .anyRequest().authenticated());
```

WAF·CDN도 확인한다. 봇 차단 규칙이 OS나 인증서 발급 기관의 요청을 봇으로 보고 막는 경우가 있다.

### 환경마다 내용이 다르다

개발계·운영계가 서로 다른 앱, 다른 인증 서버를 가리키는 경우가 많다. 파일을 정적 자원으로 고정해 두기보다 **환경 설정값으로 만들어 응답**하면 환경을 잘못 섞을 일이 줄어든다.

### 캐시

읽는 쪽이 오래 캐시하는 경우가 있다(Apple CDN의 앱 링크 파일, OIDC 클라이언트의 메타데이터·공개 키). 파일을 바꿔도 바로 반영되지 않을 수 있다는 걸 전제로, 바꾸기 전에 반영 시간을 확인한다.

## 5. 확인하는 방법

프로그램이 읽는 주소라서 **프로그램처럼 요청해 보는 게** 가장 확실하다.

```bash
curl -i https://link.example.com/.well-known/apple-app-site-association
```

보는 것:

- 상태 코드가 200인가 (301·302·403·404가 아닌가)
- `Content-Type`이 규격대로인가
- 본문이 규격 형식(JSON 등)으로 파싱되는가
- 다른 하위 도메인에서도 필요하다면 그 도메인에서도 같은가

규격 제공자가 검증 도구를 주는 경우도 많다(Google Digital Asset Links 검증 API, Apple 개발자 문서의 AASA 확인 방법, OIDC 클라이언트 라이브러리의 discovery 로그).

## 예시

QR로 앱을 여는 서비스에서 API 서버가 두 앱 링크 확인 파일(`apple-app-site-association`, `assetlinks.json`)을 직접 응답하게 만들었다.
정적 파일 대신 컨트롤러로 응답해 Content-Type을 JSON으로 고정하고, 개발 도메인은 개발계 앱, 운영 도메인은 운영계 앱을 가리키도록 앱 식별값을 환경 설정으로 뺐다. 같은 공개 도메인에서 앱이 없을 때의 스토어 이동 주소와 약관 페이지도 함께 제공한다.

## 흔한 실수

- **숨김 파일 차단 규칙에 같이 걸린다.** nginx `location ~ /\.`, Jekyll의 점 폴더 제외.
- **`/.well-known/` 전체에 리다이렉트나 인증을 건다.** 이름마다 리다이렉트 허용 여부가 다르다.
- **루트 도메인에만 올린다.** origin 단위라서 하위 도메인마다 필요하다.
- **비밀값을 넣는다.** 누구나 읽는 주소다.
- **브라우저로만 확인한다.** 브라우저는 리다이렉트를 따라가고 Content-Type을 알아서 해석해서 문제가 안 보인다. `curl -i`로 응답 그대로 본다.

## 정리

> `/.well-known/`은 프로그램이 처음 보는 사이트에서 정보를 찾을 수 있게 **모든 사이트가 같은 위치를 쓰기로 한 약속**(RFC 8615)이다. 경로 접두사를 하나로 모아 사이트의 원래 경로와 부딪히지 않게 했고, 그 아래 이름은 IANA에 등록해 관리한다.
> 앱 링크, 인증서 발급, OIDC 설정, 보안 연락처가 모두 이 위치를 쓴다. 정보는 origin 단위로, 인증 없이 공개하고, 응답 형식과 리다이렉트 허용 여부는 이름마다 다른 규격을 따른다.
> 서버에서는 숨김 경로 차단·확장자 없는 Content-Type·인증 필터·WAF가 주로 막으니, 브라우저가 아니라 `curl -i`로 확인한다.

## 참고

- [RFC 8615 — Well-Known Uniform Resource Identifiers (URIs)](https://www.rfc-editor.org/rfc/rfc8615)
- [IANA — Well-Known URIs registry](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml)
- [RFC 8555 — ACME (HTTP-01 challenge)](https://www.rfc-editor.org/rfc/rfc8555#section-8.3)
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)
- [RFC 9116 — security.txt](https://www.rfc-editor.org/rfc/rfc9116)
- [W3C — A Well-Known URL for Changing Passwords](https://w3c.github.io/webappsec-change-password-url/)
- [Let's Encrypt — Challenge Types](https://letsencrypt.org/docs/challenge-types/)
{% endraw %}
