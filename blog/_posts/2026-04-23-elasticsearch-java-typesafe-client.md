---
title: "Elasticsearch 쿼리를 Map 조립에서 elasticsearch-java로 옮길 때 — httpclient4/5 혼동과 제네릭 캐스팅"
date: 2026-04-23
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: RestTemplate + 중첩 `Map`으로 짜던 ES 쿼리를 공식 `elasticsearch-java` 클라이언트로 옮기면 무엇이 좋아지고, 어디서 막히나?

## 핵심 개념: 런타임에 알던 실수를 컴파일 타임에 잡는다

```java
// 전: 오타·구조 실수를 ES가 에러를 뱉어야 안다
Map.of("query", Map.of("bool", Map.of("filter", List.of(Map.of("term", Map.of("user_id", userId))))));

// 후: 빌더라 잘못된 구조는 컴파일이 안 된다
esClient.search(s -> s.index(index).query(q -> q.match(m -> m.field(field).query(keyword))), Doc.class);
```

| 계층 | 역할 |
|---|---|
| `ElasticsearchClient` | 타입세이프한 쿼리 빌더 API |
| `RestClientTransport` + `JacksonJsonpMapper` | 전송과 JSON 직렬화(Jackson) |
| low-level `RestClient` | HTTP 연결·SSL·인증 — **8.x는 Apache HttpAsyncClient 4 기반** |

## 왜 여기서 막히나

**함정 1: httpclient4와 5가 섞인다.** 8.x의 `RestClient.builder()`에 넘기는 `HttpHost`와 콜백 안 `CredentialsProvider`는 전부 `org.apache.http.*`(4)여야 한다. 그런데 Spring Boot 3 프로젝트에는 다른 의존성으로 httpclient5(`org.apache.hc.*`)도 들어와 있고, 같은 이름의 클래스가 두 패키지에 있어서 **IDE 자동 임포트가 5를 고른다.** 타입 불일치 에러는 나지만 "패키지를 잘못 골랐다"는 게 바로 와닿지 않는다. SSL·인증 관련 클래스를 4 패키지로 통일하면 풀린다(httpclient5 기반 `Rest5Client`는 9.x에서 추가됐다).

```java
RestClient restClient = RestClient.builder(new HttpHost(ip, port, scheme))   // org.apache.http.HttpHost
        .setHttpClientConfigCallback(b -> b
                .setSSLContext(sslContext)
                .setDefaultCredentialsProvider(credentialsProvider))          // org.apache.http.impl.client.*
        .build();
```

개발 중에 쓰기 쉬운 "모든 인증서 신뢰 + 호스트 이름 검증 끄기"는 중간자 공격을 못 막는다. 운영에서는 ES의 CA 인증서를 트러스트스토어에 넣어 검증하고 호스트 검증도 켠다.

**함정 2: `Map<String, Object>.class`는 없다.** `search()`는 결과 타입을 `Class<T>`로 받는데, 제네릭은 런타임에 지워져(타입 소거) 그런 클래스 리터럴이 존재하지 않는다. `Class<?>`를 거친 캐스팅으로 우회하고, `@SuppressWarnings("unchecked")`는 그 메서드 하나에만 좁게 붙인다. 넓게 붙이면 진짜 타입 오류도 숨는다. 결과 구조가 정해져 있다면 `Map` 대신 DTO 클래스로 받는 쪽이 이 문제 자체를 없앤다. 원리는 [제네릭과 타입 소거](/posts/java-generics-type-erasure/)에 정리했다.

```java
(Class<Map<String, Object>>) (Class<?>) Map.class
```

**`ping()`을 가장 먼저 테스트한다.** 통합 테스트에서 연결 확인을 검색보다 먼저 두면, 실패했을 때 "버전 불일치·SSL·인증 문제"와 "쿼리 문제"를 바로 나눌 수 있다.

## 예시

실무에서 센서 데이터를 조회하던 RestTemplate 기반 ES 호출을 `elasticsearch-java` 8.x로 옮기며 두 함정을 모두 만났다. SSL 설정 클래스를 httpclient4로 통일하고, 결과 매핑은 좁은 범위 캐스팅으로 처리했으며, `ping()` 테스트를 먼저 둬 연결 문제와 쿼리 문제를 분리했다. 인덱스 이름 등은 예시다.

## 요약

- 빌더 기반 클라이언트로 옮기면 쿼리 구조·필드 실수를 컴파일 타임에 잡는다.
- 8.x의 RestClient는 httpclient4 기반이다. 자동 임포트가 5를 고르지 않게 SSL·인증 클래스를 `org.apache.http.*`로 통일한다.
- 타입 소거 때문에 `Map<String, Object>.class`는 없다. 좁은 캐스팅이나 DTO로 받고, 연결 확인을 먼저 테스트한다.

관련 글: [Spring HTTP 클라이언트는 무엇을 골라야 하나](/posts/spring-http-clients/)
{% endraw %}
