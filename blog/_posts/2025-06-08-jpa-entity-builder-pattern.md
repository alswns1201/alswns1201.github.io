---
title: "빌더 패턴으로 JPA 엔터티 안전하게 생성하기"
date: 2025-06-08
categories: [Java/Spring]
---

빌더 패턴 자체는 새로울 게 없다. 진짜 흥미로운 지점은 **JPA 엔터티, 그중에서도 연관관계
중간 엔터티에 빌더를 어떻게 적용하느냐**에 있다.

## 빌더가 푸는 두 가지 문제

생성자 파라미터가 늘어나면 두 가지 방식 중 하나로 가게 된다.

**점층적 생성자(Telescoping Constructor)** — 파라미터 조합별로 생성자를 여러 개 두는
방식. 파라미터 개수가 늘수록 생성자가 기하급수적으로 늘고, `new User(email, pw, null,
phone)`처럼 어떤 인자가 뭔지 호출부만 보고는 알기 어려워진다.

**자바빈즈 패턴(setter)** — 기본 생성자로 만든 뒤 setter로 채우는 방식. 문제는 두
가지다. 첫째, setter 호출이 끝나기 전까지 객체가 불완전한 상태로 존재할 수 있다(일관성
붕괴). 둘째, setter가 열려 있는 한 불변 객체를 만들 수 없다.

빌더는 `builder().field(value).field(value).build()` 형태로 이 둘을 동시에 해결한다
— 어떤 필드에 뭐가 들어가는지 호출부에서 명확하고, `build()` 시점에 한 번에 생성되므로
중간 상태가 노출되지 않는다.

## Lombok @Builder + JPA 엔터티

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED) // (1)
public class Post {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String title;

    @Column(nullable = false, columnDefinition = "TEXT")
    private String content;

    private String author;

    @Builder // (2)
    public Post(String title, String content, String author) {
        this.title = title;
        this.content = content;
        this.author = author;
    }
}
```

여기서 `@NoArgsConstructor(access = AccessLevel.PROTECTED)`가 왜 필요한지가 핵심이다.
JPA는 DB에서 엔터티를 조회할 때 리플렉션으로 객체를 생성하기 때문에 기본 생성자가
반드시 있어야 한다. 문제는 이걸 `public`으로 열어두면, 개발자가 실수로 `new Post()`처럼
불완전한 객체를 만들 수 있다는 것이다. `PROTECTED`로 좁혀두면 JPA 스펙(같은 패키지/상속
관계에서는 접근 가능해야 함)은 만족시키면서, 애플리케이션 코드에서의 오용은 막을 수
있다.

## 생성자에 @Builder 붙이기 — 그리고 그것만으로는 필수값이 강제되지 않는다

`Member`가 `Post`에 좋아요를 누르는 `PostLike` 중간 엔터티를 생각해보자. `member`와
`post`는 이 엔터티의 존재 이유 그 자체라서 **둘 다 없으면 안 되는 필수 값**이다.

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class PostLike {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "member_id", nullable = false)
    private Member member;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "post_id", nullable = false)
    private Post post;

    @Builder // 클래스가 아니라 이 생성자에만 적용
    private PostLike(Member member, Post post) {
        this.member = Objects.requireNonNull(member, "member는 필수다");
        this.post = Objects.requireNonNull(post, "post는 필수다");
    }
}
```

`@Builder`를 클래스가 아니라 생성자에 붙이면, Lombok은 **그 생성자의 파라미터만** 빌더 메서드로 만든다.
클래스에 붙였다면 `id`까지 `.id(…)`로 넣을 수 있었을 것이다. 즉 생성자 레벨 `@Builder`가 하는 일은
**"밖에서 채울 수 있는 필드를 좁히는 것"** 이다.

여기서 흔한 오해가 있다. 생성자 레벨 `@Builder`를 써도 `PostLike.builder().build()`는 **컴파일된다.**
Lombok 빌더는 값을 안 넣은 필드를 `null`로 생성자에 넘길 뿐, 필수 여부를 모른다. 그래서 위 코드처럼
생성자 안에서 `Objects.requireNonNull`로 검사해야 **객체를 만드는 순간** 막힌다. DB 제약(`nullable = false`)까지
가서야 터지는 것보다 훨씬 빨리, 원인이 분명한 위치에서 실패한다.

**컴파일 시점에 강제하고 싶다면 빌더 대신 정적 팩토리**를 쓴다. 필수값이 두 개뿐인 중간 엔터티에는 이쪽이 더 단순하다.

```java
public static PostLike of(Member member, Post post) {   // 인자를 빼먹으면 컴파일 오류
    return new PostLike(member, post);
}
```

| 방법 | 필수값을 빼먹으면 | 어울리는 경우 |
|---|---|---|
| 클래스 레벨 `@Builder` | 통과 (null로 생성) | 거의 없음 — `id` 같은 필드까지 열린다 |
| 생성자 레벨 `@Builder` + 생성자 검사 | **생성 시점** 예외 | 필드가 많고 선택값이 섞인 엔터티 |
| 정적 팩토리 `of(...)` | **컴파일** 오류 | 필수값 몇 개로 정의되는 중간 엔터티 |

## 언제 이 패턴이 과한가

모든 엔터티에 이렇게까지 할 필요는 없다. 필드가 몇 개 안 되면 빌더보다 생성자나 정적 팩토리가 읽기 쉽고,
빌더는 **선택 필드가 많아 어떤 값을 넣는지 호출부에서 드러나야 할 때** 값어치가 있다. 필수 연관관계는
빌더를 쓰든 안 쓰든 생성 경로 안에서 검사하는 게 핵심이다.
