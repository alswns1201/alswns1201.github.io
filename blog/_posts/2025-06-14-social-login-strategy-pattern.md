---
title: "소셜 로그인이 늘어나도 기존 코드를 안 고치려면 — 전략 패턴과 List 주입, 그리고 남는 보안 문제"
date: 2025-06-14
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: 카카오·네이버·구글 로그인을 분기문 없이 확장하려면 어떻게 설계하고, 그 설계가 해결해 주지 않는 것은 무엇인가?

## 핵심 개념: 변하는 것을 전략으로, 반환 형태는 하나로

| 변하는 것 | 변하지 않는 것 |
|---|---|
| 플랫폼과의 통신 방식, 응답 형식 | 우리 회원가입·로그인, JWT 발급 |

```java
public interface OAuthProvider {
    SocialType getProviderType();
    String getAccessToken(String authorizationCode);
    OAuthUserProfile getUserProfile(String accessToken);   // 플랫폼별 응답을 표준 DTO로
}

@Component
public class OAuthProviderFactory {
    private final Map<SocialType, OAuthProvider> providers;
    public OAuthProviderFactory(List<OAuthProvider> list) {          // 모든 구현체가 주입된다
        this.providers = list.stream().collect(toUnmodifiableMap(OAuthProvider::getProviderType, identity()));
    }
    public OAuthProvider getProvider(SocialType type) {
        return Optional.ofNullable(providers.get(type))
                .orElseThrow(() -> new BusinessException(ErrorCode.UNSUPPORTED_SOCIAL_TYPE));
    }
}
```

인터페이스를 나누는 것만큼 **반환 데이터를 `OAuthUserProfile` 하나로 통일하는 것**이 중요하다. 아니면 회원가입·JWT 로직이 다시 플랫폼별로 갈라진다.

## 왜 이렇게 설계하나

**`List<OAuthProvider>` 주입이 핵심 트릭이다.** 같은 타입 빈이 여러 개면 단일 주입은 `NoUniqueBeanDefinitionException`이다. 리스트로 받으면 **모든 구현체가 빠짐없이** 들어온다. 이를 타입별 Map으로 바꿔 두면 애플 로그인은 `AppleOAuthProvider`에 `@Component`만 붙이면 끝이고 팩토리·서비스는 한 줄도 안 바뀐다(OCP).

**외부 호출은 트랜잭션 밖에서.** `login()` 전체에 `@Transactional`을 붙이면 카카오·구글 응답을 기다리는 동안 DB 연결을 쥔다. 토큰·프로필 조회는 밖에서 하고, 회원가입·조회만 다른 빈의 짧은 트랜잭션으로 둔다([외부 API 호출을 트랜잭션 밖으로](/posts/external-api-call-outside-transaction/)).

**전략 패턴은 구조를 해결할 뿐, 보안은 별개다.**
- **`state` 파라미터**: 인증 페이지로 보낼 때 예측 불가능한 값을 넣고 콜백에서 대조해야 한다. 없으면 공격자가 자기 인가 코드를 피해자 세션에 흘려 넣는 CSRF가 된다. 인터페이스 어디에도 이 책임이 없어 필터나 서비스 진입점에 따로 넣어야 한다. 인가 코드 가로채기까지 막으려면 **PKCE**를 함께 쓴다.
- **redirect_uri**: 로컬·스테이징·운영 URI를 운영 앱에 모두 등록해 두면 검증이 느슨해진다. 환경별로 앱을 나눈다.
- **발급한 JWT의 저장 위치**는 XSS 노출을 가르는 별개 결정이다([브라우저 토큰 저장](/posts/browser-token-storage/)).

## 예시

사이드 프로젝트에서 카카오 로그인 하나로 시작했다가 네이버·구글을 붙이며 `AuthService`의 분기문이 길어져 위 구조로 바꿨다. 이후 플랫폼 추가는 구현체 하나로 끝났고, 별도로 `state` 검증을 진입점에 넣었다.

## 요약

- 플랫폼 통신은 전략 인터페이스로, 응답은 표준 DTO 하나로 통일한다.
- `List<인터페이스>` 주입 + Map으로 분기문 없이 확장하고, 외부 호출은 트랜잭션 밖에 둔다.
- 구조와 보안은 다른 축이다. `state`·PKCE·redirect_uri·토큰 저장은 따로 챙긴다.

관련 글: [세션과 JWT는 무엇이 다른가](/posts/session-vs-jwt/) · [React useEffect](/posts/react-useeffect-deep-dive/)
{% endraw %}
