---
title: "제네릭은 왜 필요하고, 왜 런타임엔 사라지나 — 타입 소거와 그 우회법"
date: 2026-08-17
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 제네릭은 어떤 실수를 막으려고 생겼고, 왜 `Map<String, Object>.class`나 `instanceof List<String>`은 안 되며, 그럴 땐 어떻게 우회하나?
>
> **한 줄 답:** 제네릭은 캐스팅 실수를 **런타임 예외에서 컴파일 에러로** 끌어올린다. 대신 하위 호환 때문에 타입 정보가 컴파일 후 지워져서(타입 소거) 런타임에 타입을 묻는 코드는 안 된다.

## 핵심 개념

```java
new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()   // true
```

| 안 되는 코드 | 이유 |
|---|---|
| `Map<String, Object>.class` | 런타임엔 `Map`만 있다 |
| `obj instanceof List<String>` | 검사할 타입 정보가 없다. `List<?>`까지만 |
| `new T[10]` | 배열은 원소 타입을 기억해야 하는데 `T`는 지워졌다 |
| `m(List<String>)` / `m(List<Integer>)` 오버로딩 | 소거 후 둘 다 `m(List)` |

## 왜 그런가

- **제네릭 이전엔 `(String) list.get(0)`이 실행 중에 터졌다.** 제네릭은 `list.add(42)`를 그 자리에서 컴파일 에러로 만든다. `Function<T, R>`처럼 받는 것과 돌려주는 것도 컴파일러가 고정한다.
- **지워지는 이유는 하위 호환이다.** Java 5 이전 바이트코드와 JVM은 제네릭을 몰랐다. 그래서 "검사는 컴파일러가, 바이트코드는 옛날처럼 `Object`로"를 택했다.
- **`Class<T>`만 받는 API는 좁은 캐스팅으로.** `(Class<Map<String, Object>>) (Class<?>) Map.class`처럼 와일드카드를 한 번 거치고, `@SuppressWarnings("unchecked")`는 그 메서드 하나에만 붙인다.
- **`Type`을 받는 API는 슈퍼 타입 토큰으로.** `new TypeReference<List<Order>>() {}`의 `{}`는 익명 하위 클래스를 만든다. 소거는 객체의 타입 인자를 지우지만 **클래스 선언 때 부모에 적은 타입 인자는 남아서** `getGenericSuperclass()`로 복원된다. 가능하면 아예 DTO로 받는다.

## 직접 해 본 것

- **상황:** 실무에서 Elasticsearch 검색 결과를 `Map<String, Object>`로 받으려다 `Map<String, Object>.class`가 컴파일되지 않았다.
- **판단:** 클라이언트가 `Class<T>`만 받아서 `Class<?>` 경유 캐스팅으로 해결하고 경고 억제는 그 메서드에만 뒀다([ES 클라이언트 글](/posts/elasticsearch-java-typesafe-client/)).
- **배운 것:** 우회 전에 "토큰을 받는 API가 있나, DTO로 받을 수 있나"를 먼저 본다. 강제 캐스팅은 마지막 수단이다.

## 요약

- 제네릭은 캐스팅 실수를 컴파일 타임으로 끌어올린다.
- 하위 호환 때문에 타입 정보가 지워져 `.class`·`instanceof`·제네릭 배열이 안 된다.
- `Class<T>`면 좁은 캐스팅, `Type`이면 슈퍼 타입 토큰, 가능하면 DTO.

관련 글: [자바 기본형과 래퍼 타입](/posts/java-primitive-wrapper-value-reference/) · [이벤트 소싱 실습](/posts/event-sourcing-reward-points/)
{% endraw %}
