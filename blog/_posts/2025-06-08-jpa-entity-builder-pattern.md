---
title: "JPA 엔티티를 빌더로 만들 때 필수값은 어떻게 지키나 — 생성자 @Builder, 검사, 정적 팩토리"
date: 2025-06-08
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 엔티티 생성에 빌더를 쓰면 무엇이 좋아지고, 필수값이 있는 엔티티에서는 빌더만으로 왜 부족한가?
>
> **한 줄 답:** 빌더는 호출부에서 어떤 값을 넣는지 보이게 해 주지만 **필수값은 모른다.** 생성자 안에서 검사하거나, 필수값만으로 정의되는 엔티티는 정적 팩토리로 컴파일 시점에 강제한다.

## 핵심 개념

| 방법 | 필수값을 빼먹으면 | 맞는 경우 |
|---|---|---|
| 클래스 레벨 `@Builder` | 통과(null), `.id()`까지 열림 | 거의 없음 |
| 생성자 레벨 `@Builder` + `requireNonNull` | 생성 시점 예외 | 선택 필드가 많은 엔티티 |
| 정적 팩토리 `of(member, post)` | **컴파일 오류** | 필수값 몇 개로 정의되는 중간 엔티티 |

```java
@Builder   // 클래스가 아니라 생성자에
private PostLike(Member member, Post post) {
    this.member = Objects.requireNonNull(member, "member는 필수다");
    this.post = Objects.requireNonNull(post, "post는 필수다");
}
```

## 왜 그런가

- **점층적 생성자와 setter의 문제를 푼다.** `new User(email, pw, null, phone)`은 무엇이 무엇인지 안 보이고, setter는 다 채우기 전까지 불완전한 객체가 존재한다.
- **`PostLike.builder().build()`도 컴파일된다.** Lombok 빌더는 안 넣은 값을 null로 넘길 뿐이다. 생성자에서 검사하면 DB 제약(`nullable = false`)까지 가서 터지는 것보다 빠르고 원인이 분명하다.
- **기본 생성자는 `PROTECTED`로 좁힌다.** JPA는 리플렉션으로 기본 생성자가 필요하지만, `public`이면 `new Post()`로 불완전한 객체를 만들 수 있다.
- 필드가 몇 개 안 되면 빌더보다 생성자·정적 팩토리가 읽기 쉽다.

## 요약

- 빌더는 가독성을 주고, 기본 생성자는 PROTECTED로 좁힌다.
- `@Builder`는 필수값을 모르니 생성자 안에서 검사한다.
- 필수값만으로 정의되는 엔티티는 정적 팩토리로 강제한다.

관련 글: [JPA 엔티티 vs 값 객체](/posts/jpa-entity-vs-value-object/) · [요구사항 한 줄을 JPA 엔티티로 옮기는 순서](/posts/jpa-domain-design-thought-process/)
{% endraw %}
