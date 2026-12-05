---
title: "QR 하나로 \"앱이 있으면 열고, 없으면 스토어로\" — iOS 유니버설 링크와 Android 앱 링크"
date: 2026-12-05 10:00:00 +0900
categories: [개발 고민/설계]
---
{% raw %}

QR 코드를 휴대폰 **기본 카메라**로 찍었을 때 이렇게 동작하길 바라는 경우가 많다.

- 앱이 설치돼 있으면 → 앱이 바로 열리고, QR에 담긴 값으로 다음 화면(예: 기기 연결)이 진행된다.
- 앱이 없으면 → 휴대폰 OS에 맞는 스토어(App Store / Google Play)로 간다.

QR 하나에 주소는 하나만 담을 수 있다. 그 주소 하나로 두 경우를 모두 처리하는 장치가 **iOS 유니버설 링크(Universal Links)** 와 **Android 앱 링크(App Links)** 다.
이 글은 두 장치가 왜 필요한지, 어떻게 "이 주소는 이 앱이 연다"를 증명하는지, 서버가 무엇을 내려 줘야 하는지 정리한다.

> 글에 나오는 도메인·앱 ID·경로는 모두 예시다.

## 1. 왜 커스텀 스킴(`myapp://`)으로는 부족한가

예전에는 앱마다 `myapp://connect?token=…` 같은 **커스텀 URL 스킴**을 등록하고, 그 주소를 QR에 담았다. 문제가 세 가지 있다.

| 문제 | 설명 |
|---|---|
| 앱이 없으면 아무 데도 못 간다 | OS가 `myapp://`을 처리할 앱을 찾지 못해 오류를 띄우거나 아무 반응이 없다. "없으면 스토어로"를 할 방법이 없다 |
| 누구나 같은 스킴을 등록할 수 있다 | 스킴은 선착순이고 소유 확인이 없다. 다른 앱이 같은 스킴을 등록하면 그 앱이 링크를 가로챌 수 있다 |
| 카메라·브라우저마다 동작이 다르다 | 기본 카메라가 커스텀 스킴을 열지 않거나, 열기 전에 확인 창을 띄우는 경우가 있다 |

해결 방향은 **일반 `https://` 주소를 쓰되, 그 도메인의 주인이 "이 주소는 이 앱이 열어도 된다"고 증명**하게 하는 것이다.
앱이 있으면 OS가 앱을 열고, 없으면 그냥 웹 주소이므로 브라우저가 열린다. 브라우저로 들어온 요청은 서버가 받아서 스토어로 보내면 된다.

## 2. 양쪽 확인 — 앱의 선언과 도메인의 증명

유니버설 링크와 앱 링크는 구조가 같다. **양쪽이 서로를 가리켜야** 연결된다.

```
앱 (설치 패키지 안)                          도메인 (https://link.example.com)
"link.example.com 의 /qr/* 는 내가 연다"  ⇄  "/.well-known/... 파일: 이 앱 ID가 맞다"
```

- 앱만 선언하면 아무 앱이나 남의 도메인을 가로챌 수 있다. 그래서 도메인 쪽 확인 파일이 필요하다.
- 도메인만 선언해도 앱이 그 도메인을 처리하겠다고 하지 않으면 연결되지 않는다.

| | iOS 유니버설 링크 | Android 앱 링크 |
|---|---|---|
| 앱 쪽 선언 | Associated Domains 권한: `applinks:link.example.com` | `AndroidManifest.xml`의 `intent-filter` + `android:autoVerify="true"` |
| 도메인 쪽 파일 | `/.well-known/apple-app-site-association` | `/.well-known/assetlinks.json` |
| 앱을 식별하는 값 | Team ID + Bundle ID | 패키지명 + **앱 서명 인증서 SHA-256 지문** |
| OS가 파일을 확인하는 시점 | 앱 설치·업데이트 시 (Apple CDN을 거쳐 가져옴) | 앱 설치 시 (Android 12부터 도메인별로 확인) |

## 3. 서버가 내려 줘야 하는 파일

### iOS — apple-app-site-association (AASA)

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["ABCDE12345.com.example.app"],
        "components": [
          { "/": "/qr/*", "comment": "연결 QR만 앱으로 연다" }
        ]
      }
    ]
  }
}
```

- 주소는 정확히 `https://link.example.com/.well-known/apple-app-site-association` — **확장자(.json)가 없다.**
- `Content-Type: application/json`, **리다이렉트 없이 200**으로 응답해야 한다. HTTPS 필수.
- `components`로 **앱이 열 경로만** 적는다. `/*`로 다 열면 약관·다운로드 페이지까지 앱으로 열리려고 한다.
- iOS 14부터 기기가 우리 서버에서 직접 가져가지 않고 **Apple CDN이 캐시한 파일**을 받는다. 파일을 고쳐도 바로 반영되지 않을 수 있다. 개발 중에는 Associated Domains에 `?mode=developer`를 붙이면 CDN을 거치지 않는다.

### Android — assetlinks.json

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.app",
      "sha256_cert_fingerprints": ["AB:CD:…:EF"]
    }
  }
]
```

- 주소는 `https://link.example.com/.well-known/assetlinks.json`, `Content-Type: application/json`, 리다이렉트 없이 200.
- **지문은 실제로 사용자 기기에 설치되는 APK의 서명 키 기준이다.** Play 앱 서명(Play App Signing)을 쓰면 개발자가 올리는 업로드 키가 아니라 **Google이 다시 서명하는 앱 서명 키**의 지문을 넣어야 한다. Play Console의 "앱 무결성" 화면에 나온다. 업로드 키 지문을 넣으면 스토어에서 받은 앱만 링크가 안 열린다.
- 확인에 실패하면 Android는 링크를 앱으로 바로 열지 않고 브라우저로 열거나 앱 선택 창을 띄운다.

### Spring에서 내려 주기

파일을 정적 자원으로 두면 확장자 없는 AASA의 Content-Type이 `application/octet-stream`으로 나가기 쉽다. 컨트롤러에서 명시적으로 응답하는 쪽이 안전하다.
앱 ID·지문은 환경마다 다르니 설정값으로 뺀다.

```java
@RestController
@RequiredArgsConstructor
class WellKnownController {

    private final AppLinkProperties props;   // 환경별 teamId, bundleId, packageName, sha256 지문

    @GetMapping(value = "/.well-known/apple-app-site-association",
                produces = MediaType.APPLICATION_JSON_VALUE)
    Map<String, Object> aasa() {
        return Map.of("applinks", Map.of("details", List.of(Map.of(
                "appIDs", List.of(props.teamId() + "." + props.bundleId()),
                "components", List.of(Map.of("/", "/qr/*"))))));
    }

    @GetMapping(value = "/.well-known/assetlinks.json",
                produces = MediaType.APPLICATION_JSON_VALUE)
    List<Map<String, Object>> assetLinks() {
        return List.of(Map.of(
                "relation", List.of("delegate_permission/common.handle_all_urls"),
                "target", Map.of(
                        "namespace", "android_app",
                        "package_name", props.packageName(),
                        "sha256_cert_fingerprints", props.sha256Fingerprints())));
    }
}
```

두 경로는 **인증 없이 공개**해야 한다. Spring Security나 WAF가 막거나 로그인 페이지로 리다이렉트하면 확인이 실패한다.

## 4. 앱이 없을 때 — 같은 주소를 서버가 받는다

앱이 없으면 OS는 QR 주소를 그냥 웹 주소로 보고 브라우저를 연다. 그러면 `GET /qr/{token}` 요청이 **서버로 들어온다.**
서버는 User-Agent로 OS를 판별해 스토어로 보낸다.

```java
@GetMapping("/qr/{token}")
ResponseEntity<Void> qrFallback(@RequestHeader(value = "User-Agent", defaultValue = "") String ua) {
    String target;
    if (ua.contains("iPhone") || ua.contains("iPad")) target = props.appStoreUrl();
    else if (ua.contains("Android")) target = props.playStoreUrl();
    else target = props.landingUrl();     // PC 등: 안내 페이지
    return ResponseEntity.status(HttpStatus.FOUND).location(URI.create(target)).build();
}
```

- iPadOS Safari는 기본으로 데스크톱 User-Agent(Macintosh)를 보낸다. iPad 사용자를 놓치기 싫다면 안내 페이지에서 두 스토어 버튼을 다 보여 주는 방식이 안전하다.
- 이 요청에는 **QR 토큰이 경로에 들어 있다.** 응답이나 접속 로그에 토큰을 남기지 않는다.
- 스토어로 넘어가면 토큰은 이어지지 않는다. 설치 후 "QR을 다시 찍어 주세요"로 안내하는 게 가장 단순하다.
  설치 전 링크 값을 설치 후 앱에 넘기는 것(지연 딥링크, deferred deep link)은 Android의 Install Referrer나 별도 서비스가 필요하고, iOS는 공식 방법이 없다. 토큰이 짧게 만료되는 QR이라면 굳이 이어 붙일 이유도 적다.

## 5. 앱이 있는데도 안 열리는 경우

유니버설 링크는 "사용자가 다른 곳에서 이 주소로 들어오려 할 때" 앱을 연다. 다음 경우에는 앱이 아니라 웹이 열린다.

- **Safari 주소창에 직접 입력**하거나, **같은 도메인 페이지 안에서** 링크를 눌렀을 때.
- 사용자가 한 번 앱 대신 웹으로 열기를 고른 뒤(iOS는 이 선택을 기억한다).
- QR에 **다른 주소(단축 URL 등)** 를 담고 그 주소가 우리 도메인으로 리다이렉트할 때. QR에 담는 주소 자체가 확인 파일이 있는 도메인이어야 한다.
- 일부 앱의 인앱 브라우저가 링크를 자체 웹뷰로 여는 경우.

그래서 **앱 안에도 QR 스캐너**를 두는 경우가 많다. 앱 안에서 찍으면 링크 확인 없이 토큰을 꺼내 바로 연결 API를 호출하면 되므로, 위 예외와 상관없이 동작한다.

## 6. 환경 분리

개발계 앱과 운영계 앱을 같이 깔아 두는 경우, **도메인 단위로 나누는 것**이 가장 깔끔하다.

| 도메인 | 확인 파일에 들어가는 앱 |
|---|---|
| `link-dev.example.com` | 개발계 앱 (`com.example.app.dev`, 디버그/내부 배포 서명) |
| `link.example.com` | 운영계 앱 (`com.example.app`, 스토어 서명) |

같은 도메인에 두 앱을 다 넣으면 두 앱이 같은 주소를 서로 열겠다고 해서 어느 앱이 열릴지 알기 어렵다.

## 예시

로그인 없이 "매장 화면에 뜬 QR을 찍으면 이 휴대폰이 그 매장에 연결되는" 앱을 생각해 보자.
QR에는 `https://link.example.com/qr/{짧게 유효한 토큰}`을 담고, 서버는 두 확인 파일과 `/qr/{token}` 스토어 이동 API를 공개 경로로 제공한다.
앱이 있으면 OS가 앱을 열어 토큰으로 연결 API를 호출하고, 없으면 같은 요청이 서버로 와서 스토어로 이동한다. 앱 안 스캐너는 링크를 거치지 않고 바로 연결 API를 부른다.
이렇게 하면 QR 하나·주소 하나로 세 경로(기본 카메라+앱 있음 / 기본 카메라+앱 없음 / 앱 안 스캐너)가 모두 처리된다.

## 흔한 실수

- **AASA에 `.json` 확장자를 붙이거나 Content-Type이 JSON이 아니다.** 경로와 헤더가 정확해야 한다.
- **확인 파일 경로가 리다이렉트된다.** `http → https`, `www` 붙이기, 로그인 페이지 리다이렉트 모두 실패 원인이다.
- **Play 업로드 키 지문을 넣는다.** 스토어 설치본은 앱 서명 키로 서명된다.
- **AASA를 고친 뒤 바로 안 된다고 판단한다.** Apple CDN 캐시 때문에 반영이 늦을 수 있다. 앱 재설치와 developer 모드로 확인한다.
- **경로를 `/*`로 다 연다.** 웹으로 보여야 할 페이지까지 앱으로 열린다.
- **QR 토큰이 담긴 주소를 로그에 그대로 남긴다.**

## 정리

> 커스텀 스킴은 소유 확인이 없고 앱이 없을 때 갈 곳이 없다. 유니버설 링크·앱 링크는 **일반 https 주소 + 앱의 선언 + 도메인의 확인 파일** 세 가지로 "이 주소는 이 앱이 연다"를 증명한다.
> 서버는 `/.well-known/` 아래 두 파일을 **리다이렉트 없이 JSON으로, 인증 없이** 내려 주고, 앱이 없어 브라우저로 들어온 같은 주소는 OS를 판별해 스토어로 보낸다.
> 링크가 안 열리는 예외가 있으니 앱 안 스캐너를 함께 두면 어떤 경로로 찍어도 연결된다.

## 참고

- [Apple — Supporting associated domains](https://developer.apple.com/documentation/xcode/supporting-associated-domains)
- [Apple — Allowing apps and websites to link to your content](https://developer.apple.com/documentation/xcode/allowing-apps-and-websites-to-link-to-your-content)
- [Android Developers — Verify Android App Links](https://developer.android.com/training/app-links/verify-android-applinks)
- [Google — Digital Asset Links](https://developers.google.com/digital-asset-links/v1/getting-started)
- [Play Console Help — Use Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756)
{% endraw %}
