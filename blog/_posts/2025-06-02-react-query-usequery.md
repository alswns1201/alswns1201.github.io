---
title: "useQuery는 무엇을 캐시하고 언제 다시 가져오나 — 서버 상태, queryKey, staleTime"
date: 2025-06-02
categories: [프론트엔드]
---
{% raw %}

> 이 글이 답하는 질문: 서버 데이터를 `useState` 대신 React Query로 다루면 무엇이 달라지고, 캐시가 언제 낡고 언제 다시 가져오는지는 무엇이 정하나?
>
> **한 줄 답:** 서버 데이터는 원본이 서버에 있는 **낡는 스냅샷**이다. React Query는 그 낡음을 `queryKey`(무엇의 캐시인가)와 `staleTime`(언제 낡는가)으로 관리한다.

## 핵심 개념

| 개념 | 뜻 |
|---|---|
| `queryKey` | 캐시의 **좌표**. 같은 키면 캐시를 바로 보여 주고 뒤에서 다시 확인(stale-while-revalidate) |
| `staleTime` (기본 0) | 이 시간이 지나야 "다시 가져올 대상"이 된다 |
| `gcTime` (기본 5분) | 아무도 안 쓰는 캐시를 메모리에서 지우기까지 |
| `isPending` / `isFetching` | 데이터가 아직 없음 / 지금 요청 중(캐시를 보여 주며 재요청할 때도 true) |

## 왜 그런가

- **파라미터는 반드시 키에 넣는다.** `['posts', { page, filter }]`면 조건마다 캐시가 따로 생긴다. 빼먹으면 필터를 바꿔도 이전 결과가 보인다. 가장 흔한 버그다.
- **`staleTime`을 안 주면 캐싱 이점의 절반만 얻는다.** 기본 0이면 마운트·창 포커스 때마다 재요청한다. 카테고리 목록처럼 잘 안 바뀌는 데이터는 "몇 분은 신선하다"고 알려 준다.
- **새로고침 버튼은 무효화 설계를 안 했다는 신호다.** 글 작성·삭제 뒤에는 `invalidateQueries({ queryKey: ['posts'] })`로 그 키로 시작하는 쿼리를 모두 낡은 것으로 만든다.
- **서버와 무관한 상태에는 쓰지 않는다.** 폼 입력·탭 선택은 낡을 대상이 아니다([상태를 어디에 둘까](/posts/react-state-management/)).

## 요약

- 서버 데이터는 낡는 스냅샷이고, React Query는 queryKey·staleTime으로 관리한다.
- 파라미터는 키에 넣고, 잘 안 바뀌는 데이터엔 staleTime을 준다.
- 변경 후엔 invalidateQueries로 무효화한다.

관련 글: [React useEffect](/posts/react-useeffect-deep-dive/)
{% endraw %}
