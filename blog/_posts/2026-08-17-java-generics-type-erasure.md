---
title: "제네릭은 왜 필요하고, 왜 런타임엔 사라지나 — 타입 소거와 그 우회법"
date: 2026-08-17
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 제네릭은 어떤 실수를 막으려고 생겼고, 왜 `Map<String, Object>.class`나 `instanceof List<String>`은 안 되며, 그럴 땐 어떻게 우회하나?

## 핵심 개념: 컴파일 타임에만 있는 타입

```java
List list = new ArrayList();  list.add(42);
String s = (String) list.get(0);      // 제네릭 이전: 컴파일 통과, 실행 시 ClassCastException

List<String> list = new ArrayList<>();
list.add(42);                          // 제네릭: 여기서 컴파일 에러
```

제네릭은 **캐스팅 실수를 런타임 예외에서 컴파일 에러로** 끌어올린다. `Function<T, R>`처럼 표준 인터페이스도 제네릭이라, `Function<RewardAccount, RewardEvent>`로 선언하면 "받는 것과 돌려주는 것"이 컴파일러 수준에서 고정된다. 제네릭이 없었다면 `Object apply(Object)`에 호출부마다 손으로 캐스팅을 넣어야 했다.

그런데 이 타입 정보는 컴파일이 끝나면 지워진다(**타입 소거**).

```java
new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()   // true
```

제네릭은 Java 5에 들어왔고, 그전에 컴파일된 코드와 JVM은 제네릭을 몰랐다. 런타임 타입 정보까지 남기려면 바이트코드 형식을 바꿔야 해 호환이 깨지므로, "검사는 컴파일러가 철저히, 바이트코드는 옛날처럼 `Object` 기반으로"를 택했다.

## 왜 이런 코드가 안 되나

| 안 되는 코드 | 이유 |
|---|---|
| `Map<String, Object>.class` | `.class`는 런타임에 존재하는 타입을 가리키는데, 런타임엔 `Map`만 있다 |
| `obj instanceof List<String>` | 검사할 타입 정보가 런타임에 없다. `List<?>`까지만 |
| `new T[10]` | 배열은 런타임에 원소 타입을 기억해야 하는데 `T`는 지워졌다 |
| `m(List<String>)`와 `m(List<Integer>)` 오버로딩 | 소거 후 둘 다 `m(List)`로 같은 시그니처 |

## 어떻게 우회하나

**`Class<T>`만 받는 API라면 `Class<?>`를 거친 캐스팅.** `Class<Map>`에서 `Class<Map<String, Object>>`로 바로 캐스팅하면 무관한 타입이라 거부되니, 와일드카드를 한 번 거친다. 컴파일러가 안전을 증명할 수 없다는 경고는 `@SuppressWarnings("unchecked")`로 누르되, **그 메서드 하나에만** 붙인다. 넓게 붙이면 진짜 오류도 숨는다.

```java
(Class<Map<String, Object>>) (Class<?>) Map.class
```

**`Type`을 받는 API라면 슈퍼 타입 토큰.** Jackson `TypeReference`, Spring `ParameterizedTypeReference`가 이 방식이다.

```java
List<Order> orders = objectMapper.readValue(json, new TypeReference<List<Order>>() {});
```

뒤의 `{}`로 `TypeReference<List<Order>>`를 상속한 익명 클래스가 생긴다. 소거는 **객체의** 타입 인자를 지우지만 **클래스 선언 때 부모에 적은** 타입 인자는 클래스 파일에 남아, `getGenericSuperclass()`로 `List<Order>`를 복원할 수 있다. 토큰을 받는 API가 있으면 강제 캐스팅보다 이쪽이 안전하다.

**애초에 구체 타입으로 받는다.** 결과 구조가 정해져 있으면 `Map` 대신 DTO 클래스로 받아 문제 자체를 없앤다.

## 예시

Elasticsearch 검색 결과를 `Map<String, Object>`로 받으려다 `Map<String, Object>.class`가 컴파일되지 않는 문제를 만났고, 클라이언트가 `Class<T>`만 받아서 `Class<?>` 경유 캐스팅으로 해결했다([ES 클라이언트 글](/posts/elasticsearch-java-typesafe-client/)). `Function<T, R>` 예시는 [이벤트 소싱 실습](/posts/event-sourcing-reward-points/)의 `handle(accountId, now, Function<RewardAccount, RewardEvent> decide)`에서 썼다.

## 요약

- 제네릭은 캐스팅 실수를 컴파일 타임으로 끌어올린다.
- 타입 정보는 하위 호환 때문에 컴파일 후 지워져, `.class`·`instanceof`·제네릭 배열·소거 후 같은 오버로딩이 불가능하다.
- `Class<T>`만 받으면 좁은 범위 캐스팅, `Type`을 받으면 슈퍼 타입 토큰, 가능하면 DTO로 받는다.

관련 글: [자바 기본형과 래퍼 타입](/posts/java-primitive-wrapper-value-reference/)
{% endraw %}
