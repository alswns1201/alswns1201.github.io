---
title: "React 상태는 어디에 둘까 — useState, Context, Zustand를 가르는 기준"
date: 2025-06-01
categories: [프론트엔드]
redirect_from:
  - /posts/react-state-management-basics/
  - /posts/react-global-state-management/
---
{% raw %}

> 이 글이 답하는 질문: React 상태를 컴포넌트 안, Context, 외부 스토어 중 어디에 둬야 하고, 각각 리렌더링에서 무엇을 치르나?

## 핵심 개념: 상태가 바뀌면 그 상태를 쓰는 컴포넌트가 다시 그려진다

| 위치 | 맞는 상태 | 리렌더링 범위 |
|---|---|---|
| `useState` | 한 컴포넌트에서만 쓰는 값(입력값, 토글, 모달) | 그 컴포넌트와 하위 |
| Context | 넓게 쓰지만 **거의 안 바뀌는** 값(테마, 로그인 사용자, 언어) | 그 Context를 쓰는 **모든** 컴포넌트 (어느 필드를 쓰든) |
| Zustand 등 외부 스토어 | 넓게 쓰고 **자주 바뀌는** 값(장바구니, 실시간 카운트) | 선택자로 고른 값이 바뀐 컴포넌트만 |
| React Query | **서버에서 온** 데이터 | 해당 쿼리를 쓰는 컴포넌트 ([useQuery 글](/posts/react-query-usequery/)) |

기준은 두 가지다. **누가 공유하나**(한 컴포넌트 / 트리 전체), 그리고 **얼마나 자주 바뀌나**.

## 왜 Context만으로는 부족해지나

Context의 value가 바뀌면 그 Context를 `useContext`로 쓰는 컴포넌트는 **전부** 다시 그려진다. `theme`만 읽는 컴포넌트도 같은 객체 안의 `count`가 바뀌면 다시 그려진다. Context는 "필드 일부만 구독"을 지원하지 않는다.

- value에 객체를 넘길 땐 `useMemo`로 감싼다. 안 그러면 내용이 같아도 렌더마다 새 객체라 소비자가 전부 다시 그려진다.
- Context를 쓰지 않는 하위 컴포넌트까지 다시 그려진다면 그건 Context가 아니라 **Provider를 가진 부모의 state가 바뀌어서**다. Provider를 별도 컴포넌트로 빼고 `children`으로 받으면 막힌다.

자주 바뀌는 값을 일부 컴포넌트만 구독해야 하면 선택자 기반 스토어가 맞다.

```js
const useStore = create((set) => ({
  count: 0, cartItems: [],
  increment: () => set((s) => ({ count: s.count + 1 })),
}));
const count = useStore((s) => s.count);   // cartItems가 바뀌어도 이 컴포넌트는 그대로
```

Provider로 감쌀 필요도 없다. (Recoil은 2025년에 유지보수가 끝나 새로 고를 이유가 없다. Redux는 복잡한 상태 전이와 디버깅 도구가 필요한 큰 팀에 맞는다.)

### 같이 알아 둘 것

- **`useCallback`은 기본값이 아니다.** 함수를 `React.memo`로 감싼 자식에 넘길 때만 의미가 있다. memo가 없으면 자식은 어차피 다시 그려진다.
- **`useEffect`로 서버 데이터를 가져온다면** 응답 순서가 뒤바뀌는 경쟁 상태를 막는다. 클린업에서 `ignore = true`로 이전 요청 응답을 버린다. 이 부담이 커지면 React Query로 넘긴다.

## 요약

- 한 컴포넌트 값은 useState, 넓게 쓰지만 드물게 바뀌면 Context, 자주 바뀌고 일부만 구독하면 선택자 기반 스토어, 서버 데이터는 React Query.
- Context는 쓰는 컴포넌트를 필드와 무관하게 전부 다시 그린다. value는 useMemo로, Provider는 분리한다.
- 처음부터 무거운 스토어를 깔지도, 커진 뒤 useState로 버티지도 않는다. 공유 범위와 갱신 빈도로 옮긴다.

관련 글: [React useEffect](/posts/react-useeffect-deep-dive/) · [useQuery로 서버 상태 관리하기](/posts/react-query-usequery/)
{% endraw %}
