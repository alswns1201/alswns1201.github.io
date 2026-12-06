---
title: "JPA 엔티티를 빌더로 만들 때 필수값은 어떻게 지키나 — 생성자 @Builder, 검사, 정적 팩토리"
date: 2025-06-08
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 엔티티 생성에 빌더를 쓰면 무엇이 좋아지고, 연관관계 중간 엔티티처럼 필수값이 있는 경우 빌더만으로는 왜 부족한가?

## 핵심 개념: 빌더는 가독성과 일관성을, 필수값은 따로 지킨다

| 방식 | 문제 |
|---|---|
| 점층적 생성자 | 조합마다 생성자가 늘고, `new User(email, pw, null, phone)`은 무엇이 무엇인지 안 보인다 |
| setter(자바빈즈) | 다 채우기 전까지 불완전한 객체가 존재하고, 불변으로 만들 수 없다 |
| **빌더** | 호출부에서 필드가 보이고 `build()`에서 한 번에 생성 |

엔티티에서는 JPA가 리플렉션으로 생성하니 기본 생성자가 필요한데, `public`이면 `new Post()`로 불완전한 객체를 만들 수 있다. `@NoArgsConstructor(access = PROTECTED)`로 JPA 요구는 만족하면서 애플리케이션 코드의 오용을 막는다.

## 왜 빌더만으로는 필수값이 안 지켜지나

```java
@Entity @Getter @NoArgsConstructor(access = AccessLevel.PROTECTED)
public class PostLike {
    @Id @GeneratedValue private Long id;
    @ManyToOne(fetch = LAZY, optional = false) @JoinColumn(nullable = false) private Member member;
    @ManyToOne(fetch = LAZY, optional = false) @JoinColumn(nullable = false) private Post post;

    @Builder   // 클래스가 아니라 생성자에
    private PostLike(Member member, Post post) {
        this.member = Objects.requireNonNull(member, "member는 필수다");
        this.post = Objects.requireNonNull(post, "post는 필수다");
    }
}
```

- **생성자 레벨 `@Builder`는 채울 수 있는 필드를 좁힌다.** 클래스에 붙이면 `.id(...)`까지 열린다.
- **그래도 `PostLike.builder().build()`는 컴파일된다.** Lombok 빌더는 안 넣은 값을 `null`로 넘길 뿐 필수 여부를 모른다. 생성자 안에서 `requireNonNull`로 검사해야 **만드는 순간** 막힌다. DB 제약(`nullable = false`)까지 가서 터지는 것보다 빠르고 원인이 분명하다.
- **컴파일 시점에 강제하려면 정적 팩토리.** `PostLike.of(member, post)`는 인자를 빼먹으면 컴파일 오류다.

| 방법 | 필수값을 빼먹으면 | 맞는 경우 |
|---|---|---|
| 클래스 레벨 `@Builder` | 통과(null) | 거의 없음 |
| 생성자 레벨 `@Builder` + 검사 | 생성 시점 예외 | 선택 필드가 많은 엔티티 |
| 정적 팩토리 `of(...)` | 컴파일 오류 | 필수값 몇 개로 정의되는 중간 엔티티 |

필드가 몇 개 안 되면 빌더보다 생성자·정적 팩토리가 읽기 쉽다. 빌더는 **선택 필드가 많아 어떤 값을 넣는지 호출부에 드러나야 할 때** 값어치가 있다.

## 요약

- 빌더는 가독성과 생성 일관성을 주고, 기본 생성자는 PROTECTED로 좁힌다.
- `@Builder`는 필수값을 모른다. 생성자 안에서 검사해야 생성 시점에 막힌다.
- 필수값만으로 정의되는 엔티티는 정적 팩토리로 컴파일 시점에 강제한다.

관련 글: [JPA 엔티티 vs 값 객체](/posts/jpa-entity-vs-value-object/) · [요구사항 한 줄을 JPA 엔티티로 옮기는 순서](/posts/jpa-domain-design-thought-process/)
{% endraw %}
