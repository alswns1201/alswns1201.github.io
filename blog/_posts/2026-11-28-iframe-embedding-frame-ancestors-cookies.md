---
title: "다른 사이트 안에 우리 화면을 iframe으로 띄울 때 — frame-ancestors, 쿠키, postMessage"
date: 2026-11-28 11:00:00 +0900
categories: [프론트엔드]
---
{% raw %}

파트너 사이트(또는 다른 회사의 웹뷰) 화면 한가운데에 **우리 서비스의 화면을 iframe으로** 넣어야 하는 경우가 있다.
파트너는 자기 화면을 크게 고치지 않아도 되고, 우리는 우리 화면을 우리 서버에서 계속 관리할 수 있어서 자주 쓰는 방식이다.

```html
<!-- 파트너 페이지 (https://partner.example.com) -->
<iframe src="https://embed.example.com/connect?storeId=123" width="400" height="600"></iframe>
```

막상 띄워 보면 세 군데에서 막힌다.

1. **아예 안 뜬다.** 빈 칸이 나오고 콘솔에 `Refused to display ... in a frame` 이 찍힌다.
2. **떠도 로그인이 풀린다.** 쿠키가 안 실려서 세션이 유지되지 않는다.
3. **부모 화면과 대화가 안 된다.** 높이를 맞추거나 "완료됐으니 닫아 달라"고 알릴 방법이 필요하다.

셋 다 원인은 같다. 브라우저는 다른 사이트 안에 들어간 iframe을 **신뢰하지 않는 위치**로 보고, 서버가 응답 헤더로 허락한 만큼만 동작시킨다.
이 글은 각각을 어떤 헤더와 API로 푸는지 정리한다.

> 글에 나오는 도메인·경로는 모두 예시다. origin과 site의 차이, SameSite의 기본 동작은 [CORS와 SameSite는 브라우저가 지키는 규칙이다](/posts/cors-samesite-browser-rules/)에 정리했다.

## 1. 띄워도 되는가 — X-Frame-Options와 frame-ancestors

### 왜 기본이 "금지"인가: 클릭재킹

공격자가 자기 페이지에 은행 화면을 투명한 iframe으로 겹쳐 놓고, 그 위에 "경품 받기" 버튼을 그려 둔다고 하자.
사용자는 경품 버튼을 눌렀다고 생각하지만 실제로는 그 아래 은행 화면의 "송금" 버튼을 누른다. 이게 **클릭재킹**이다.
막는 방법은 하나다. **내 화면이 다른 사이트의 iframe 안에 들어가지 못하게 하는 것.** 그래서 보안 프레임워크는 기본으로 iframe 삽입을 막는다.
Spring Security도 기본 응답 헤더에 `X-Frame-Options: DENY`를 넣는다.

### 두 가지 헤더

| 헤더 | 값 | 특징 |
|---|---|---|
| `X-Frame-Options` | `DENY` / `SAMEORIGIN` | 오래된 방식. **특정 다른 사이트만 허용하는 방법이 없다** (`ALLOW-FROM`은 현대 브라우저가 지원하지 않는다) |
| `Content-Security-Policy: frame-ancestors` | `'none'` / `'self'` / origin 목록 | 허용할 부모 origin을 여러 개 적을 수 있다. 두 헤더가 같이 있으면 브라우저는 `frame-ancestors`를 따른다 |

특정 파트너에게만 허락하려면 `frame-ancestors`를 쓴다.

```
Content-Security-Policy: frame-ancestors https://partner.example.com https://partner-dev.example.com
```

- **iframe에 들어갈 HTML 문서 응답**에 붙여야 한다. 그 화면이 호출하는 JSON API 응답에 붙여 봐야 의미가 없다.
- `frame-ancestors`는 `<meta http-equiv>`로 넣으면 무시된다. **반드시 HTTP 응답 헤더**여야 한다.
- 부모가 여러 겹이면(웹뷰 → 파트너 페이지 → 우리 iframe) **모든 조상**이 허용 목록에 있어야 한다. 이름이 "ancestors"인 이유다.
- `*`나 `https:` 같은 넓은 값은 클릭재킹 방어를 포기하는 것과 같다. 환경별 파트너 origin만 적는다.

### Spring Security에서 특정 경로만 열기

전체 설정을 풀지 말고, iframe으로 나가는 경로만 별도 필터 체인으로 분리한다.

```java
@Bean
@Order(1)
SecurityFilterChain embedChain(HttpSecurity http,
                               @Value("${embed.allowed-ancestors}") String ancestors) throws Exception {
    http.securityMatcher("/embed/**")
        .headers(headers -> headers
            .frameOptions(frame -> frame.disable())   // X-Frame-Options: DENY 제거
            .contentSecurityPolicy(csp -> csp.policyDirectives("frame-ancestors " + ancestors)))
        .authorizeHttpRequests(auth -> auth.anyRequest().permitAll());
    return http.build();
}
```

나머지 경로는 기본 체인이 그대로 `DENY`를 붙인다. 필터 체인을 경로별로 나누는 원리는 [Spring Security FilterChainProxy 글](/posts/spring-security-filterchainproxy/)에 있다.

## 2. 상태를 어떻게 유지하나 — iframe 안의 쿠키

### iframe 안은 "서드파티" 위치다

`partner.example.com` 안에 들어간 `embed.example.com` iframe이 우리 서버로 요청을 보내면, 브라우저 입장에서는 **최상위 사이트(partner)와 요청 대상 사이트(example.com 쪽)가 다르다.**
이 위치의 쿠키를 서드파티 쿠키라고 한다.

- `SameSite=Lax`(브라우저 기본값)나 `Strict` 쿠키는 **실리지 않는다.** 로그인 쿠키를 구워도 다음 요청에 안 따라온다.
- 실으려면 `SameSite=None; Secure`가 필요하다.
- 그래도 끝이 아니다. 브라우저마다 서드파티 쿠키를 **막거나(Safari 기본 차단), 최상위 사이트별로 분리해서 저장하는(Firefox 등)** 정책이 있고, 이 정책은 계속 바뀌고 있다.
- 분리 저장을 명시적으로 쓰는 `Partitioned` 속성(CHIPS)도 있다. "이 쿠키는 partner 안에서만 쓰는 쿠키"로 저장되어, 같은 파트너 안에서는 유지된다.

모바일 웹뷰도 같다. Android WebView는 서드파티 쿠키가 기본으로 꺼져 있고(앱이 `CookieManager.setAcceptThirdPartyCookies`로 켜야 한다), iOS WKWebView는 Safari와 같은 추적 방지 정책을 따른다.

### 그래서: iframe 화면은 쿠키에 기대지 않는다

iframe 화면에서 인증 상태를 유지하는 방법은 보통 이렇게 고른다.

| 방법 | 장점 | 주의 |
|---|---|---|
| `SameSite=None; Secure; Partitioned` 쿠키 | 기존 세션 구조를 그대로 쓴다 | 브라우저·웹뷰마다 동작이 다를 수 있다. 실기기 확인 필수 |
| 진입 URL에 **짧게 유효한 1회용 토큰** → 화면이 받아서 메모리에 보관, 이후 요청은 `Authorization` 헤더 | 쿠키 정책과 무관하다 | URL은 서버 접속 로그·브라우저 기록에 남는다. 짧은 만료 + 1회 사용 + 로그 마스킹 |
| 부모가 `postMessage`로 토큰 전달 | URL에 남지 않는다 | 부모 쪽 개발이 필요하고, 받는 쪽에서 origin 검증 필수 |

iframe 화면은 대부분 **한 가지 일을 짧게 하고 끝나는 화면**이다. 긴 로그인 세션보다 "이 진입 한 번에만 유효한 토큰"이 구조상 더 잘 맞는다.
`localStorage`·`sessionStorage`도 서드파티 iframe에서는 최상위 사이트별로 분리되거나 막힐 수 있으니, 토큰은 메모리(JS 변수)에 두는 쪽이 예측 가능하다.

## 3. 부모와 대화하기 — postMessage

iframe과 부모는 origin이 달라서 서로의 DOM이나 변수에 접근할 수 없다. 대신 브라우저가 **메시지 통로**를 열어 준다.

```javascript
// iframe 안 (https://embed.example.com) — 부모에게 알리기
const PARENT_ORIGIN = 'https://partner.example.com';

function notifyParent(type, payload) {
  window.parent.postMessage({ type, payload }, PARENT_ORIGIN); // '*' 쓰지 않기
}

new ResizeObserver(() => {
  notifyParent('resize', { height: document.documentElement.scrollHeight });
}).observe(document.body);

notifyParent('done', { result: 'connected' });
```

```javascript
// 부모 (https://partner.example.com) — 받기
window.addEventListener('message', (event) => {
  if (event.origin !== 'https://embed.example.com') return; // 보낸 쪽 확인
  const { type, payload } = event.data ?? {};
  if (type === 'resize') iframe.style.height = `${payload.height}px`;
  if (type === 'done') closeModal();
});
```

- **보낼 때 `targetOrigin`을 `'*'`로 두지 않는다.** 부모 페이지가 다른 곳으로 이동했거나 다른 사이트가 우리 화면을 감쌌다면, 그 사이트가 메시지를 받는다.
- **받을 때 `event.origin`을 반드시 검사한다.** 누구나 `postMessage`를 보낼 수 있다.
- 메시지는 데이터로만 다룬다. 받은 문자열을 `innerHTML`에 넣거나 URL로 바로 이동하면 XSS·오픈 리다이렉트가 된다.

## 4. 부모가 거는 제약 — sandbox와 allow

iframe 태그의 속성은 **부모가** 정한다. 우리 화면이 이상하게 동작하면 부모 쪽 태그도 확인해야 한다.

```html
<iframe src="https://embed.example.com/connect"
        sandbox="allow-scripts allow-same-origin allow-forms"
        allow="clipboard-write"
        referrerpolicy="strict-origin-when-cross-origin"></iframe>
```

- `sandbox`를 값 없이 쓰면 스크립트·폼·팝업이 모두 막힌다. 필요한 것만 `allow-*`로 연다.
- `allow-same-origin`이 빠지면 우리 화면이 **origin이 없는 문서(opaque origin)** 로 취급되어 쿠키·스토리지를 못 쓰고, 우리 API 호출도 CORS에 걸린다.
- `allow`는 카메라·클립보드 같은 브라우저 기능 권한이다. iframe 안에서 카메라로 QR을 찍어야 한다면 부모가 `allow="camera"`를 줘야 한다.
- iframe 안에서 `window.top.location = ...`으로 **부모 페이지 자체를 이동시키는 것**은 막힌다(`allow-top-navigation` 없이는). 화면 전환이 필요하면 iframe 안에서 하거나 `postMessage`로 부모에게 요청한다.

## 5. iframe 화면을 서버가 HTML로 내려줄 때

iframe의 `src`가 정적 파일 호스팅이 아니라 **서버 엔드포인트**인 경우가 있다. 진입 파라미터를 서버에서 검증하고, 통과했을 때만 화면 HTML을 응답하는 구조다.

```
부모 → iframe src = /embed/connect?storeId=…&token=…
         ↓ 서버: 파라미터·토큰 검증
         ├ 실패 → 안내용 HTML (또는 4xx)
         └ 성공 → 화면 HTML (React 빌드 결과 index.html 등) + 필요한 설정 값 주입
```

이때 신경 쓸 것:

- **헤더는 이 HTML 응답에 붙는다.** `Content-Type: text/html; charset=UTF-8`, `Content-Security-Policy: frame-ancestors …`, 그리고 요청마다 다른 값(1회용 토큰 등)이 들어가면 `Cache-Control: no-store`.
- **HTML에 값을 주입할 때는 이스케이프한다.** 쿼리 파라미터를 그대로 `<script>window.__CONFIG__ = "…"</script>`에 넣으면 XSS다. 템플릿 엔진의 이스케이프를 쓰거나 JSON 직렬화 후 `<`를 `<`로 바꾼다.
- **정적 자원 경로를 맞춘다.** SPA 빌드 결과의 JS·CSS 경로가 `/assets/…` 같은 절대 경로면, HTML을 내려준 경로와 자원을 서빙하는 경로가 어긋나 빈 화면이 된다. 빌드 도구의 base 경로(Vite의 `base`)를 서빙 경로에 맞춘다.
- **HTML과 JS의 버전을 맞춘다.** HTML은 서버가, JS는 CDN이 따로 배포하면 배포 순간 서로 다른 버전이 섞일 수 있다. 파일 이름에 해시를 넣고, HTML과 자원을 같은 산출물로 묶어 배포하면 이 문제가 사라진다.

## 6. `src` 대신 `srcdoc`으로 넣을 때

부모가 iframe 주소를 여는 대신, **우리 서버에서 HTML을 받아 와서 `srcdoc` 속성에 통째로 넣는** 방식도 있다.

```javascript
// 부모 페이지: 우리 서버에 진입 요청 → 받은 HTML을 그대로 iframe에 넣는다
const res = await fetch('https://embed.example.com/embed/entry', { method: 'POST', body: form });
iframe.srcdoc = await res.text();
```

부모가 진입 요청을 서버 간 호출이나 POST로 보낼 수 있어 URL에 값이 남지 않는다는 장점이 있다. 대신 규칙이 꽤 달라진다.

- **iframe 문서의 origin이 부모 origin이 된다.** `srcdoc` 문서는 별도 주소가 없어서 부모의 origin을 물려받는다. 그래서 iframe 안 화면이 우리 API를 부르면 브라우저 입장에서는 **부모 사이트 → 우리 API** 요청이다. 우리 API에 부모 origin을 허용하는 CORS 설정이 필요하다.
- **`frame-ancestors`가 걸릴 자리가 없다.** iframe 문서를 HTTP 응답으로 받은 게 아니라 부모가 문자열로 넣었기 때문이다. 대신 진입 요청 자체를 검증하고(어느 부모가, 어떤 값으로 불렀는지), 그 결과로만 HTML을 내준다.
- **부모가 iframe 내용을 읽을 수 있다.** 같은 origin이라 부모 스크립트가 iframe DOM에 접근할 수 있다. HTML에 넣은 토큰도 부모에게 보인다. 부모가 신뢰하는 협업 상대일 때만 쓰고, 토큰은 짧게 유효하게 만든다.
- **쿠키는 더 기대하기 어렵다.** 우리 API 입장에서 요청은 부모 사이트에서 온 cross-site 요청이다. 토큰을 HTML에 넣어 두고 `Authorization` 헤더로 보내는 방식이 자연스럽다.
- **상대 경로가 부모 기준으로 풀린다.** HTML 안의 `/assets/app.js`는 부모 도메인에서 찾는다. JS·CSS 경로는 우리 도메인의 **절대 주소**로 넣거나 `<base href>`를 지정한다.
- **화면 높이는 부모가 준 공간에 맞춘다.** 단독 화면 기준으로 높이를 고정해 두면 부모 헤더 아래 들어갔을 때 전체 스크롤이 생긴다. iframe 안인지(`window.self !== window.top`) 확인해 높이를 `100%`로 바꾸고, 목록 같은 본문 영역만 스크롤되게 한다.

## 예시: 단말기 웹뷰 안에 신규 화면 띄우기

결제 단말기의 기존 웹뷰 안에 새 화면(연결 QR과 연결된 휴대폰 목록)을 띄우는 기능을 설계·개발했다. 다른 시스템 안에 그냥 띄울 수는 없어서 **기존 웹뷰의 인증 체계를 그대로 따랐다.**
- 기존 웹뷰가 우리 진입 API를 호출하면, 서버가 기존 인증 API와 통신해 요청을 검증한다.
- 통과하면 React로 만든 화면의 빌드 HTML에 짧게 유효한 토큰을 넣어 응답하고, 기존 웹뷰가 그 HTML을 헤더 아래 iframe(`srcdoc`)에 띄운다. 이후 API는 이 토큰으로 호출한다. 별도 웹뷰 서버가 필요 없다.
- 화면 빌드는 CI에서 버전 태그로 API 빌드에 묶어, 화면과 API 버전이 어긋나지 않게 했다.
- 개발 서버에서는 Requestly로 기존 웹뷰 요청을 재현해 테스트했고, 그 과정에서 서버 CORS 설정을 맞췄다. iframe 안에서 생기던 전체 스크롤은 iframe 크기 기준으로 높이를 맞춰 해결했다.

## 흔한 실수

- **`X-Frame-Options`만 지우고 `frame-ancestors`를 안 넣는다.** 어떤 사이트든 우리 화면을 감쌀 수 있게 되어 클릭재킹에 그대로 노출된다.
- **API 응답에 `frame-ancestors`를 넣는다.** iframe에 들어가는 건 HTML 문서다.
- **PC 크롬에서만 확인한다.** Safari와 모바일 웹뷰에서 쿠키·스토리지 동작이 다르다. 실제로 띄워질 환경에서 확인한다.
- **`postMessage(data, '*')`와 `event.origin` 미검사.** 메시지 통로가 아무에게나 열린다.
- **진입 토큰을 URL에 넣고 로그를 그대로 남긴다.** 접속 로그에서 쿼리 문자열을 마스킹한다.

## 정리

> 다른 사이트 안의 iframe은 브라우저가 가장 의심하는 위치다. **띄우기**는 iframe에 들어갈 HTML 응답의 `Content-Security-Policy: frame-ancestors`로 허락할 부모만 적어서 열고,
> **상태 유지**는 서드파티 쿠키 정책에 기대지 말고 짧은 1회용 토큰이나 `Partitioned` 쿠키를 실기기에서 확인해서 쓰고, **부모와의 대화**는 origin을 지정한 `postMessage`로 한다.
> 부모가 거는 `sandbox`·`allow`도 우리 화면의 동작을 바꾸니 협업할 때 태그 속성까지 같이 맞춘다.

## 참고

- [MDN — CSP: frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-ancestors)
- [MDN — X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options)
- [MDN — Window.postMessage()](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)
- [MDN — iframe sandbox](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#sandbox)
- [MDN — Cookies Having Independent Partitioned State (CHIPS)](https://developer.mozilla.org/en-US/docs/Web/Privacy/Privacy_sandbox/Partitioned_cookies)
- [OWASP — Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html)
- [Spring Security — Headers](https://docs.spring.io/spring-security/reference/servlet/exploits/headers.html)
{% endraw %}
