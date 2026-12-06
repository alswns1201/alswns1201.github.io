---
title: "useEffect는 언제 다시 실행되나 — 의존성 배열, 클린업, StrictMode 두 번 실행"
date: 2025-06-16
categories: [프론트엔드]
---
{% raw %}

> 이 글이 답하는 질문: `useEffect`는 무엇을 "변화"로 보고 다시 실행되며, 클린업과 개발 모드의 두 번 실행은 왜 생기고 어떻게 대비하나?

## 핵심 개념: 렌더링 밖의 일을 렌더 후로 미루고, 의존성으로 재실행을 정한다

컴포넌트는 렌더마다 처음부터 다시 실행된다. 데이터 가져오기·구독·타이머처럼 **바깥 세계에 영향을 주는 일**을 렌더 중에 하면 렌더가 순수하지 않게 된다. `useEffect`는 이를 렌더가 끝난 뒤로 분리한다.

| 의존성 배열 | 실행 | 주의 |
|---|---|---|
| `[]` | 마운트 1회(+ 언마운트 때 클린업) | StrictMode 개발 모드에선 두 번 |
| 생략 | **매 렌더** | 안에서 `setState`하면 무한 루프 |
| `[a, b]` | 마운트 + a·b가 바뀔 때 | 객체·배열·함수는 **참조** 비교 |

React는 이전 렌더의 배열과 **같은 위치끼리** `Object.is`로 비교한다. 원시값은 값으로, 객체·배열·함수는 참조로 비교하니, 렌더마다 새로 만드는 객체를 넣으면 매번 다시 돈다.

## 왜 이렇게 대비하나

**클린업은 다음 실행 직전에도 돈다.** 반환한 함수는 언마운트 때뿐 아니라 **의존성이 바뀌어 다시 실행되기 직전**에도 실행된다. 없으면 이전 타이머·구독·리스너가 남은 채 새것이 쌓여 누수와 중복 실행이 된다.

**새 참조가 곧 변화다.** Next.js의 `useSearchParams()`는 쿼리가 바뀔 때 **새 객체**를 돌려줘서, OAuth 콜백으로 `?code=…`가 붙으면 그 자체가 재실행 트리거가 된다. `router`는 참조가 거의 안 바뀌지만 콜백에서 쓰니 `exhaustive-deps` 규칙대로 넣는다.

**StrictMode는 개발 모드에서 마운트를 두 번 한다.** 클린업을 제대로 짰는지 드러내려는 장치다(운영 빌드는 한 번). 그런데 OAuth 인가 코드는 **한 번만 교환**할 수 있어서, 두 번째 요청이 실패해 "로컬에서만 로그인이 깨지는" 일이 생긴다.

```jsx
const handled = useRef(false);
useEffect(() => {
  const code = searchParams.get('code');
  if (!code || handled.current) return;
  handled.current = true;                 // 이미 처리했으면 건너뜀
  exchangeCode(code).then(() => router.push('/'));
}, [searchParams, router]);
```

`useRef`로 처리 여부를 표시하거나, 코드 교환을 서버(Route Handler)에서 한 번만 하도록 옮긴다. 서버 데이터를 가져오는 이펙트는 응답 순서가 뒤바뀌는 경쟁 상태도 생기니, 이 부담이 커지면 [React Query](/posts/react-query-usequery/)로 넘긴다.

## 예시

사이드 프로젝트의 소셜 로그인 콜백 페이지에서 `searchParams`를 의존성으로 두고 인가 코드를 서버에 넘겼는데, 로컬에서만 두 번째 교환이 실패했다. StrictMode의 두 번 실행이 원인이었고, `useRef`로 한 번만 처리하게 고쳤다. 가입 폼 값을 `localStorage`에 잠깐 두던 방식의 위험은 [브라우저 토큰 저장 위치](/posts/browser-token-storage/)에 정리했다.

## 요약

- `useEffect`는 렌더 밖의 일을 렌더 후로 미루고, 의존성 배열의 같은 위치를 `Object.is`로 비교해 재실행한다.
- 클린업은 언마운트와 재실행 직전에 돈다. 타이머·구독은 반드시 정리한다.
- StrictMode 두 번 실행에 대비해 한 번만 해야 하는 일(인가 코드 교환)은 `useRef`나 서버로 막는다.

관련 글: [React 상태는 어디에 둘까](/posts/react-state-management/) · [소셜 로그인 전략 패턴](/posts/social-login-strategy-pattern/)
{% endraw %}
