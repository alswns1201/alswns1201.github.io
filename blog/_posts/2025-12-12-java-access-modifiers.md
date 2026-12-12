---
title: "Java 접근 제어자는 왜 private부터 시작하나 — 설계 의도를 컴파일러에 맡기기"
date: 2025-12-12
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: private·default·protected·public은 각각 어디까지 열어 주고, 왜 가장 좁은 범위에서 시작해야 하나?
>
> **한 줄 답:** 접근 제어자는 **누가 이것에 의존할 수 있나**를 선언한다. 넓히긴 쉬워도 좁히긴 어려우니 `private`에서 시작한다.

## 핵심 개념

| | 같은 클래스 | 같은 패키지 | 다른 패키지의 하위 클래스 | 그 밖 |
|---|---|---|---|---|
| `private` | O | X | X | X |
| (default) | O | O | X | X |
| `protected` | O | O | O (자기 타입을 통해서만) | X |
| `public` | O | O | O | O |

`protected`의 함정: 다른 패키지의 하위 클래스 `Admin` 안에서 `this.role`은 되지만 `new User().role`은 안 된다.

## 왜 그런가

- **처음에 `public`이면 곧 누군가 의존한다.** 그 뒤엔 누가 쓰는지 몰라 바꿀 수 없다. 필드를 `private`으로 두고 비즈니스 메서드로만 상태를 바꾸면 변경 경로가 한 클래스에 모인다.
- **default는 패키지를 작은 모듈로 쓰는 도구다.** 외부에는 숨기고 같은 패키지의 클래스·테스트에서는 쓴다. 밖으로는 `public` 계약만 노출한다.
- **package-private은 약속이지 강제가 아니다.** 다른 jar에 같은 이름의 패키지를 만들면 접근할 수 있다. 컴파일러가 지키는 경계가 필요하면 Java 9+ 모듈 시스템의 `exports`로 공개 패키지만 내보낸다.

## 요약

- 접근 제어자는 의존 범위를 선언하는 설계 도구다.
- `private`에서 시작하고, default는 패키지를 모듈 경계로 쓸 때.
- 더 강한 경계는 모듈 시스템 `exports`.

관련 글: [Java record로 DTO 만들기](/posts/java-record-dto/)
{% endraw %}
