---
title: "useQuery는 무엇을 캐시하고 언제 다시 가져오나 — 서버 상태, queryKey, staleTime"
date: 2025-06-02
categories: [프론트엔드]
---
{% raw %}

> 이 글이 답하는 질문: 서버 데이터를 `useState` 대신 React Query로 다루면 무엇이 달라지고, 캐시가 언제 낡고 언제 다시 가져오는지는 무엇이 정하나?

## 핵심 개념: 서버 상태는 내 것이 아니라 스냅샷이다

`useState`의 값(입력값, 모달 열림)은 클라이언트가 원본이다. 서버 데이터는 원본이 서버에 있고 클라이언트가 가진 건 **그 시점의 스냅샷**이라, 시간이 지나면 낡는다. React Query가 관리하는 건 이 "낡음"이다.

| 개념 | 뜻 |
|---|---|
| `queryKey` | 캐시의 **좌표**. 같은 키면 캐시를 즉시 보여 주고 백그라운드에서 재검증(stale-while-revalidate) |
| `staleTime` (기본 0) | 이 시간이 지나야 "다시 가져올 대상"이 된다 |
| `gcTime` (기본 5분, v4 `cacheTime`) | 아무도 쓰지 않는 캐시를 메모리에서 지우기까지 |
| `isPending` / `isFetching` | 데이터가 한 번도 없음(v4 `isLoading`) / 지금 요청 중(캐시를 보여 주며 재검증할 때도 true) |

```jsx
const { isPending, isError, data, error } = useQuery({
  queryKey: ['posts', { page, filter }],
  queryFn: () => fetchPosts(page, filter),
  staleTime: 5 * 60 * 1000,
});
```

## 왜 이렇게 설정하나

**파라미터는 반드시 키에 넣는다.** `['posts', { page, filter }]`면 조건마다 별개 캐시가 된다. 키에서 빼먹으면 필터를 바꿔도 이전 결과를 보여 주는 버그가 난다. 가장 흔한 실수다.

**`staleTime`을 정하지 않으면 캐싱 이점의 절반만 얻는다.** 기본값 0이면 마운트나 창 포커스 때마다 재요청이 나간다. 카테고리 목록처럼 잘 안 바뀌는 데이터는 "몇 분은 신선하다"고 알려 준다. `staleTime`이 `gcTime`보다 길어도 쓰는 곳이 없어 캐시가 지워지면 다음엔 다시 가져온다.

**새로고침 버튼은 무효화 설계를 안 했다는 신호다.** 글 작성·삭제 같은 변경 뒤에는 사용자에게 `refetch`를 누르게 하지 말고 `queryClient.invalidateQueries({ queryKey: ['posts'] })`로 무효화한다(v5는 객체 인자만). `['posts']`로 무효화하면 그 키로 시작하는 쿼리가 모두 무효화된다.

**서버와 무관한 상태엔 쓰지 않는다.** 폼 입력·탭 선택은 낡을 대상이 아니라 캐시·재검증이 과하다. `useState`·`useReducer`로 충분하다([상태를 어디에 둘까](/posts/react-state-management/)).

## 요약

- 서버 데이터는 낡는 스냅샷이고, React Query는 그 낡음을 queryKey·staleTime으로 관리한다.
- 파라미터는 키에 넣고, 잘 안 바뀌는 데이터엔 staleTime을 준다.
- 변경 후엔 invalidateQueries로 무효화하고, 클라이언트 상태엔 쓰지 않는다.

관련 글: [React useEffect](/posts/react-useeffect-deep-dive/)
{% endraw %}
