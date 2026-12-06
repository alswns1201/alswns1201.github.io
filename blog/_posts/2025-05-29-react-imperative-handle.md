---
title: "부모가 자식 컴포넌트를 명령으로 제어해야 할 때 — forwardRef와 useImperativeHandle"
date: 2025-05-29
categories: [프론트엔드]
---
{% raw %}

> 이 글이 답하는 질문: 단방향 데이터 흐름이 원칙인 React에서 부모가 자식의 "열어라/닫아라"를 호출해야 할 때 무엇을 쓰고, 언제는 쓰면 안 되나?

## 핵심 개념: ref로 넘기되, 노출할 것만 고른다

토스트 열기·닫기, input 포커스, 비디오 재생처럼 **명령형**이 자연스러운 동작이 있다.

| 도구 | 하는 일 |
|---|---|
| `forwardRef` | 함수형 컴포넌트가 부모의 `ref`를 두 번째 인자로 받게 해 준다(`ref`는 일반 prop이 아니므로) |
| `useImperativeHandle` | 부모의 `ref.current`에 **DOM 대신 내가 정한 객체**를 넣는다 |

```jsx
function BottomToast(props, ref) {
  const [open, setOpen] = useState(false);
  const [texts, setTexts] = useState([]);
  const openToast = useCallback((list) => { setTexts([].concat(list)); setOpen(true); }, []);
  const closeToast = useCallback(() => setOpen(false), []);

  useImperativeHandle(ref, () => ({ openToast, closeToast }), [openToast, closeToast]);
  return <div style={{ display: open ? 'block' : 'none' }}>{texts.map((t, i) => <p key={i}>{t}</p>)}</div>;
}
export default forwardRef(BottomToast);
```

`forwardRef`만 쓰면 부모가 자식의 DOM에 직접 손댈 수 있어 캡슐화가 없다. `useImperativeHandle`은 클래스의 `public` 메서드처럼 **노출할 인터페이스만** 열고 나머지는 숨긴다.

## 왜 이렇게 써야 하나

**핸들을 안정시킨다.** 의존성 배열이 없으면 매 렌더마다 핸들 객체가 새로 만들어져, 부모가 이를 의존성으로 쓰는 이펙트가 매번 다시 돈다. 노출할 함수를 `useCallback`으로 고정하고 그 함수들을 의존성에 넣는다. 여기서 `useCallback`은 노출 API의 참조를 고정하는 장치다.

**결과는 자식의 state로.** DOM의 `style.display`를 직접 바꾸기보다 열림 여부를 state로 두고 렌더링에서 표현한다. 핸들은 명령만 받는다.

**쓸지 말지의 기준.** 부모는 **"언제"만 정하고, "무엇을 어떻게 그릴지"는 자식이 계속 소유하는가.** 토스트·모달·포커스처럼 자식이 자기 타이밍을 관리하면 맞다. 부모가 자식의 **데이터**(보여 줄 목록)를 바꾸려는 거라면 props로 풀어야 한다. ref로 우회하면 선언적 상태 추적과 테스트가 어려워진다.

**React 19부터는** 함수형 컴포넌트가 `ref`를 prop으로 바로 받아 `forwardRef`가 필수는 아니다. 그래도 `useImperativeHandle`로 노출 범위를 좁히는 원칙은 그대로다.

## 요약

- 명령형 동작이 자연스러울 때 `forwardRef`로 ref를 받고 `useImperativeHandle`로 노출할 메서드만 연다.
- 핸들 함수는 `useCallback`으로 고정하고, 결과는 자식 state로 표현한다.
- 부모가 데이터를 바꾸려는 거라면 ref가 아니라 props다.

관련 글: [React 상태는 어디에 둘까](/posts/react-state-management/) · [React useEffect](/posts/react-useeffect-deep-dive/)
{% endraw %}
