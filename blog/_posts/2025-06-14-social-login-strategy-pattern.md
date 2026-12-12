---
title: "소셜 로그인이 늘어나도 기존 코드를 안 고치려면 — 전략 패턴과 List 주입, 그리고 남는 보안 문제"
date: 2025-06-14
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 카카오·네이버·구글 로그인을 분기문 없이 확장하려면 어떻게 설계하고, 그 설계가 해결해 주지 않는 것은 무엇인가?
>
> **한 줄 답:** 플랫폼과의 통신을 전략 인터페이스로 나누고 **응답을 표준 DTO 하나로** 통일한다. 다만 구조와 보안은 별개라 `state`·PKCE·redirect_uri는 따로 챙긴다.

## 핵심 개념

| 변하는 것 (전략) | 변하지 않는 것 |
|---|---|
| 토큰 발급, 프로필 조회, 응답 형식 | 우리 회원가입·로그인, JWT 발급 |

```java
public interface OAuthProvider {
    SocialType getProviderType();
    String getAccessToken(String authorizationCode);
    OAuthUserProfile getUserProfile(String accessToken);   // 표준 DTO로 변환
}
// 팩토리: List<OAuthProvider>를 주입받아 Map<SocialType, OAuthProvider>로 보관
```

## 왜 그런가

- **`List<인터페이스>` 주입이 핵심이다.** 같은 타입 빈이 여럿이면 단일 주입은 실패하지만, 리스트로 받으면 모든 구현체가 들어온다. 이를 Map으로 바꿔 두면 새 플랫폼은 구현체에 `@Component`만 붙이면 끝이다.
- **반환을 하나로 통일해야 분기가 안 돌아온다.** 플랫폼별 응답을 그대로 쓰면 회원가입·JWT 로직이 다시 갈라진다.
- **외부 호출은 트랜잭션 밖에서.** 토큰·프로필 조회 동안 DB 연결을 쥐지 않게, 회원 저장만 짧은 트랜잭션으로 둔다([외부 API 호출을 트랜잭션 밖으로](/posts/external-api-call-outside-transaction/)).
- **보안은 인터페이스가 대신 안 해 준다.** `state`를 넣고 콜백에서 대조하지 않으면 공격자 인가 코드를 피해자 세션에 흘려 넣는 CSRF가 된다. 코드 가로채기는 PKCE로, redirect_uri는 환경별 앱 분리로 막는다.

## 직접 해 본 것

- **상황:** 사이드 프로젝트에서 카카오 로그인으로 시작해 네이버·구글을 붙이자 인증 서비스의 분기문이 길어졌다.
- **판단:** 위 구조로 바꾸고, 전략 패턴이 다루지 않는 `state` 검증은 진입점에 따로 넣었다.
- **배운 것:** 이후 플랫폼 추가는 구현체 하나로 끝났다. 확장 구조와 보안 체크리스트는 따로 관리해야 한다.

## 요약

- 플랫폼 통신은 전략 인터페이스로, 응답은 표준 DTO 하나로.
- `List` 주입 + Map으로 분기문 없이 확장하고, 외부 호출은 트랜잭션 밖에.
- `state`·PKCE·redirect_uri·토큰 저장은 따로 챙긴다.

관련 글: [세션과 JWT는 무엇이 다른가](/posts/session-vs-jwt/) · [브라우저 토큰 저장](/posts/browser-token-storage/)
{% endraw %}
