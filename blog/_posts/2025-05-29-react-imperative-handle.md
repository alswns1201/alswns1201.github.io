---
title: "부모가 자식 컴포넌트를 명령으로 제어해야 할 때 — forwardRef와 useImperativeHandle"
date: 2025-05-29
categories: [프론트엔드]
---
{% raw %}

> 이 글이 답하는 질문: 단방향 데이터 흐름이 원칙인 React에서 부모가 자식의 "열어라/닫아라"를 호출해야 할 때 무엇을 쓰고, 언제는 쓰면 안 되나?
>
> **한 줄 답:** `forwardRef`로 ref를 받고 `useImperativeHandle`로 **노출할 메서드만** 연다. 부모가 자식의 데이터를 바꾸려는 거라면 ref가 아니라 props다.

## 핵심 개념

| 도구 | 하는 일 |
|---|---|
| `forwardRef` | 함수형 컴포넌트가 부모의 `ref`를 받게 해 준다(`ref`는 일반 prop이 아니므로) |
| `useImperativeHandle` | 부모의 `ref.current`에 **DOM 대신 내가 정한 객체**를 넣는다 |

```jsx
function BottomToast(props, ref) {
  const [open, setOpen] = useState(false);
  const openToast = useCallback(() => setOpen(true), []);
  const closeToast = useCallback(() => setOpen(false), []);
  useImperativeHandle(ref, () => ({ openToast, closeToast }), [openToast, closeToast]);
  return open ? <div>…</div> : null;
}
export default forwardRef(BottomToast);
```

## 왜 그런가

- **`forwardRef`만 쓰면 캡슐화가 없다.** 부모가 자식 DOM을 마음대로 만진다. `useImperativeHandle`은 클래스의 `public` 메서드처럼 필요한 것만 연다.
- **핸들을 안정시킨다.** 의존성 배열이 없으면 렌더마다 핸들이 새로 만들어져, 부모가 이를 의존하는 이펙트가 매번 돈다. 노출 함수를 `useCallback`으로 고정한다.
- **결과는 자식의 state로.** DOM `style`을 직접 바꾸지 말고 열림 여부를 state로 두고 렌더링으로 표현한다. 핸들은 명령만 받는다.
- **쓸지 말지의 기준:** 부모는 "언제"만 정하고 "무엇을 그릴지"는 자식이 소유하는가. 토스트·모달·포커스는 맞고, 보여 줄 목록을 바꾸는 건 props다. React 19부터는 `ref`를 prop으로 바로 받을 수 있어 `forwardRef`가 필수는 아니지만 노출 범위를 좁히는 원칙은 같다.

## 요약

- 명령형 동작이 자연스러울 때 `useImperativeHandle`로 노출할 메서드만 연다.
- 핸들 함수는 `useCallback`으로 고정하고, 결과는 자식 state로 표현한다.
- 부모가 데이터를 바꾸려는 거라면 props다.

관련 글: [React 상태는 어디에 둘까](/posts/react-state-management/) · [React useEffect](/posts/react-useeffect-deep-dive/)
{% endraw %}
