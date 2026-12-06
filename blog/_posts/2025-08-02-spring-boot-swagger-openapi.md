---
title: "Swagger(springdoc)로 API 문서를 자동화할 때 챙길 것 — DTO 노출, 인증, 운영 차단"
date: 2025-08-02
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: springdoc-openapi는 어떻게 코드에서 문서를 만들고, 붙일 때 무엇을 놓치면 문서가 쓸모없어지거나 위험해지나?

## 핵심 개념: 문서를 코드에서 파생시킨다

손으로 쓴 API 문서는 코드가 바뀔 때 같이 안 바뀌어 금방 신뢰를 잃는다. springdoc은 런타임에 Spring MVC의 매핑 정보(경로·메서드·파라미터·반환 타입)를 스캔해 OpenAPI 스펙으로 만든다. 의존성 하나면 `/swagger-ui/index.html`이 열린다.

```gradle
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:<Boot 버전과 맞는 버전>'
```

버전이 Spring Boot와 안 맞으면 기동 중 `NoSuchMethodError`가 난다. 호환 표를 보고 고른다.

| 리플렉션으로 아는 것 | 어노테이션으로 채울 것 |
|---|---|
| 경로, 메서드, 파라미터, 응답 타입 | 이 API가 **무엇을 하는지**(`@Operation`, `@Tag`), 예시, 에러 코드 |

얼마나 자세히 채울지는 **누가 보느냐**로 정한다. 내부 개발자용이면 요약 한 줄, 외부 파트너 계약 문서면 요청·응답 예시와 에러 코드까지.

## 왜 이것들을 챙겨야 하나

**엔티티가 응답 스키마에 보이면 설계 누락 신호다.** springdoc은 반환 타입을 그대로 스키마로 만든다. 문서에 비밀번호 해시·감사 칼럼이 보인다면 실제 응답도 엔티티를 그대로 직렬화하고 있다는 뜻이다. 문서 검토가 응답 DTO 분리 누락을 발견하는 계기가 된다.

**인증 API는 `SecurityScheme`을 등록한다.** 없으면 UI에 토큰을 넣을 방법이 없어 매번 다른 도구로 테스트해야 한다.

```java
new OpenAPI().addSecurityItem(new SecurityRequirement().addList("bearerAuth"))
    .components(new Components().addSecuritySchemes("bearerAuth",
        new SecurityScheme().type(SecurityScheme.Type.HTTP).scheme("bearer").bearerFormat("JWT")));
```

**운영에서는 UI와 api-docs를 함께 막는다.** 인증 없이 열린 문서는 공격자에게 전체 API 목록과 파라미터 구조를 주는 정찰 자료다. `springdoc.swagger-ui.enabled=false`만 끄면 화면은 안 보여도 `/v3/api-docs`에서 **전체 명세 JSON**이 그대로 나온다(UI는 그 JSON을 그리는 껍데기다). 운영 프로필에서 `springdoc.api-docs.enabled=false`도 함께 끄거나, 두 경로를 Security에서 인증·IP 제한으로 보호한다.

## 요약

- springdoc은 매핑 정보로 문서를 만들고, 의도는 어노테이션으로 독자에 맞게 채운다.
- 응답 스키마에 엔티티 필드가 보이면 DTO 분리를 놓친 것이다. 인증 API는 SecurityScheme을 등록한다.
- 운영에서는 UI와 `/v3/api-docs`를 함께 끄거나 보호한다.

관련 글: [Java record로 DTO 만들기](/posts/java-record-dto/) · [Spring Security 필터 체인](/posts/spring-security-filter-chain/)
{% endraw %}
