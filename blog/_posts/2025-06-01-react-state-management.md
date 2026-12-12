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
>
> **한 줄 답:** **누가 공유하나**와 **얼마나 자주 바뀌나**로 고른다. 넓게 쓰지만 드물게 바뀌면 Context, 자주 바뀌고 일부만 구독하면 선택자 기반 스토어, 서버 데이터는 React Query.

## 핵심 개념

| 위치 | 맞는 상태 | 다시 그려지는 범위 |
|---|---|---|
| `useState` | 한 컴포넌트 값(입력, 토글, 모달) | 그 컴포넌트와 하위 |
| Context | 넓게 쓰지만 **거의 안 바뀌는** 값(테마, 로그인 사용자) | Context를 쓰는 **모든** 컴포넌트 |
| Zustand 등 | 넓게 쓰고 **자주 바뀌는** 값(장바구니) | 선택자로 고른 값이 바뀐 컴포넌트만 |
| React Query | **서버에서 온** 데이터 | 해당 쿼리를 쓰는 컴포넌트 |

## 왜 그런가

- **Context는 필드 일부만 구독하지 못한다.** value 안의 `count`가 바뀌면 `theme`만 읽는 컴포넌트도 다시 그려진다.
- **Context를 쓸 땐 두 가지를 지킨다.** value 객체는 `useMemo`로 감싼다(안 그러면 렌더마다 새 객체). Context를 안 쓰는 하위까지 다시 그려지면 Provider를 가진 부모 state 때문이니 Provider를 별도 컴포넌트로 빼고 `children`으로 받는다.
- **선택자 기반 스토어는 고른 값만 구독한다.** `useStore((s) => s.count)`는 `cartItems`가 바뀌어도 그대로다. Provider로 감쌀 필요도 없다.
- **고를 이유가 없는 것:** Recoil은 2025년에 유지보수가 끝났다. Redux는 복잡한 상태 전이와 디버깅 도구가 필요한 큰 팀에 맞는다.

## 요약

- 한 컴포넌트 값은 useState, 드물게 바뀌는 전역 값은 Context, 자주 바뀌는 전역 값은 선택자 스토어, 서버 데이터는 React Query.
- Context는 쓰는 컴포넌트를 필드와 무관하게 전부 다시 그린다.
- 공유 범위와 갱신 빈도가 바뀌면 그때 위치를 옮긴다.

관련 글: [React useEffect](/posts/react-useeffect-deep-dive/) · [useQuery로 서버 상태 관리하기](/posts/react-query-usequery/)
{% endraw %}
