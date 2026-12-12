---
title: "Swagger(springdoc)로 API 문서를 자동화할 때 챙길 것 — DTO 노출, 인증, 운영 차단"
date: 2025-08-02
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: springdoc-openapi는 어떻게 코드에서 문서를 만들고, 붙일 때 무엇을 놓치면 문서가 쓸모없어지거나 위험해지나?
>
> **한 줄 답:** 매핑 정보에서 문서를 **파생**시켜 코드와 어긋나지 않게 한다. 대신 의도는 어노테이션으로 채우고, 운영에서는 UI뿐 아니라 `/v3/api-docs`까지 막아야 한다.

## 핵심 개념

| 리플렉션으로 아는 것 | 어노테이션으로 채울 것 |
|---|---|
| 경로, 메서드, 파라미터, 응답 타입 | 이 API가 **무엇을 하는지**(`@Operation`, `@Tag`), 예시, 에러 코드 |

`springdoc-openapi-starter-webmvc-ui` 하나면 `/swagger-ui/index.html`이 열린다. Spring Boot와 버전이 안 맞으면 기동 중 `NoSuchMethodError`가 나니 호환 표를 보고 고른다. 얼마나 자세히 채울지는 독자(내부 개발자 / 외부 파트너)가 정한다.

## 왜 그런가

- **응답 스키마에 엔티티가 보이면 설계 누락 신호다.** springdoc은 반환 타입을 그대로 그린다. 문서에 비밀번호 해시가 보이면 실제 응답도 엔티티를 직렬화하고 있다는 뜻이다.
- **인증 API는 `SecurityScheme`(bearer JWT)을 등록한다.** 없으면 UI에서 토큰을 넣을 수 없어 매번 다른 도구로 테스트한다.
- **UI만 끄면 명세는 그대로 나간다.** `swagger-ui.enabled=false`여도 `/v3/api-docs`가 전체 명세 JSON을 준다. 운영에서는 `api-docs.enabled=false`도 끄거나 두 경로를 인증·IP 제한으로 막는다. 열린 문서는 공격자에게 API 지도를 준다.

## 요약

- 매핑 정보로 문서를 만들고, 의도는 어노테이션으로 독자에 맞게 채운다.
- 응답 스키마의 엔티티 필드는 DTO 분리 누락 신호다.
- 운영에서는 UI와 `/v3/api-docs`를 함께 끄거나 보호한다.

관련 글: [Java record로 DTO 만들기](/posts/java-record-dto/) · [Spring Security 필터 체인](/posts/spring-security-filter-chain/)
{% endraw %}
