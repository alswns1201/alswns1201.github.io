---
title: "Elasticsearch 쿼리를 Map 조립에서 elasticsearch-java로 옮길 때 — httpclient4/5 혼동과 제네릭 캐스팅"
date: 2026-04-23
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: RestTemplate + 중첩 `Map`으로 짜던 ES 쿼리를 공식 `elasticsearch-java` 클라이언트로 옮기면 무엇이 좋아지고, 어디서 막히나?
>
> **한 줄 답:** 쿼리 구조 실수를 **컴파일 타임에** 잡는다. 막히는 곳은 두 군데로, 8.x가 httpclient**4** 기반이라 5와 섞이는 것, 그리고 타입 소거로 `Map<String, Object>.class`가 없다는 것이다.

## 핵심 개념

```java
// 전: 오타·구조 실수를 ES가 에러를 뱉어야 안다
Map.of("query", Map.of("bool", Map.of("filter", List.of(Map.of("term", Map.of("user_id", userId))))));
// 후: 빌더라 잘못된 구조는 컴파일이 안 된다
esClient.search(s -> s.index(index).query(q -> q.match(m -> m.field(field).query(keyword))), Doc.class);
```

| 계층 | 역할 |
|---|---|
| `ElasticsearchClient` | 타입세이프 쿼리 빌더 |
| `RestClientTransport` + `JacksonJsonpMapper` | 전송과 JSON 직렬화 |
| low-level `RestClient` | HTTP·SSL·인증. **8.x는 Apache HttpAsyncClient 4 기반** |

## 왜 그런가

- **IDE 자동 임포트가 httpclient5를 고른다.** Spring Boot 3 프로젝트엔 `org.apache.hc.*`(5)도 들어와 있고 같은 이름 클래스가 두 패키지에 있다. `HttpHost`·`CredentialsProvider`를 `org.apache.http.*`(4)로 통일하면 풀린다. 5 기반 `Rest5Client`는 9.x에서 추가됐다.
- **`Map<String, Object>.class`는 존재하지 않는다.** 제네릭은 런타임에 지워진다. `(Class<Map<String, Object>>) (Class<?>) Map.class`로 우회하고 `@SuppressWarnings`는 그 메서드에만 좁게 붙인다. 구조가 정해져 있으면 DTO로 받는 게 낫다([제네릭과 타입 소거](/posts/java-generics-type-erasure/)).
- **"모든 인증서 신뢰"는 개발용이다.** 운영에서는 ES의 CA를 트러스트스토어에 넣고 호스트 검증도 켠다.
- **`ping()`을 가장 먼저 테스트한다.** 실패했을 때 연결·SSL·인증 문제와 쿼리 문제를 바로 나눌 수 있다.

## 직접 해 본 것

- **상황:** 실무에서 센서 데이터를 조회하던 RestTemplate 기반 ES 호출을 `elasticsearch-java` 8.x로 옮겼다.
- **판단:** 두 함정을 모두 만났다. SSL 설정 클래스를 httpclient4로 통일하고, 결과 매핑은 좁은 범위 캐스팅으로 처리했다.
- **배운 것:** `ping()` 테스트를 먼저 둔 덕에 "연결이 안 되나, 쿼리가 틀렸나"를 매번 바로 구분할 수 있었다.

## 요약

- 빌더 기반 클라이언트는 쿼리 실수를 컴파일 타임에 잡는다.
- 8.x RestClient는 httpclient4. SSL·인증 클래스를 `org.apache.http.*`로 통일한다.
- 타입 소거 때문에 좁은 캐스팅이나 DTO로 받는다.

관련 글: [Spring HTTP 클라이언트는 무엇을 골라야 하나](/posts/spring-http-clients/)
{% endraw %}
