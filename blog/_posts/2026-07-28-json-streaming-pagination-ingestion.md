---
title: "대용량 페이지네이션 API를 끝까지 안전하게 적재하려면 — 스트리밍 파싱과 체크포인트"
date: 2026-07-28
categories: [개발 고민/설계]
---
{% raw %}

> 이 글이 답하는 질문: `nextUrl`로 이어지는 큰 응답을 수많은 페이지에 걸쳐 DB에 적재할 때, 메모리를 일정하게 유지하고 중간에 죽어도 이어서 하려면 어떻게 짜야 하나?

## 핵심 개념: 두 개의 다른 문제

| 문제 | 축 | 해법 |
|---|---|---|
| 응답 하나가 크다 | **메모리** | HTTP와 파싱 **둘 다** 스트리밍, 청크 단위 적재 |
| 페이지가 아주 많다 | **안정성·복구** | 체크포인트 + 멱등 적재 + 재시도 |

`readAllBytes()` + `readTree()`는 응답 크기만큼 연속 메모리를 잡고, 파싱하면서 자바 객체 오버헤드로 몇 배가 된다. 최대 메모리가 **응답 크기에 비례해** 커진다.

## 왜 둘 다 스트리밍이어야 하나

**`ofInputStream()`만으로는 부족하다.** `BodyHandlers.ofString()`은 응답을 끝까지 모은 뒤 문자열로 만든다. `ofInputStream()`은 읽을 때 소켓에서 가져오지만, 받은 스트림에 `readAllBytes()`를 부르면 똑같아진다. **파싱 계층도** 필요한 만큼만 읽어야 한다.

**`JsonParser`는 고정 크기 버퍼로 토큰 단위로 읽는다.** `nextToken()`이 버퍼가 비면 그때 스트림에서 더 읽는다. 배열 원소 하나는 `objectMapper.readValue(parser, Dto.class)`로 객체 하나로 조립하고, 청크가 차면 배치 insert 후 비운다.

```java
try (JsonParser parser = jsonFactory.createParser(response.body())) {
    while (parser.nextToken() != null) {
        if ("result".equals(parser.currentName())) {
            parser.nextToken();                                   // START_ARRAY
            while (parser.nextToken() != JsonToken.END_ARRAY) {
                chunk.add(objectMapper.readValue(parser, ResultDto.class));
                if (chunk.size() >= 500) { batchInsert(chunk); chunk.clear(); }
            }
        } else if ("nextUrl".equals(parser.currentName())) {
            parser.nextToken(); nextUrl = parser.getValueAsString();
        }
    }
}
```

지나간 토큰은 버려지고 객체도 청크만큼만 살아 있으니, 메모리 상한은 **파서 버퍼 + 청크 크기**로 고정되고 응답이 얼마나 크든 바뀌지 않는다.

**체크포인트는 "적재 → 저장" 순서.** 마지막으로 성공한 URL을 DB·Redis에 남겨 재시작 시 이어 간다. 순서를 뒤집으면 체크포인트만 저장되고 적재에 실패한 페이지를 영영 건너뛴다. 적재 후 저장 전에 죽으면 그 페이지를 한 번 더 처리하는데, 이건 **멱등 적재**(UNIQUE + upsert)로 흡수한다.

**순차 구조에선 처리량보다 안정성.** 다음 URL을 응답에서만 알 수 있으면 본질적으로 순차다. 일시 오류·429에 대비한 지수 백오프 재시도와 반복 실패 시 차단([재시도와 서킷 브레이커](/posts/retry-circuit-breaker/))에 집중한다.

**프레임워크에 맡길 수도 있다.** Spring Batch의 Chunk-oriented Step에서 `ItemReader`가 `nextUrl`을 따라 스트리밍으로 읽고 `ItemWriter`가 청크로 쓰면, 체크포인트·재시작·트랜잭션 경계를 프레임워크가 관리한다.

## 요약

- 큰 응답은 HTTP(`ofInputStream`)와 파싱(`JsonParser`) 모두 스트리밍으로 읽고 청크로 적재해 메모리 상한을 고정한다.
- 많은 페이지는 "적재 → 체크포인트 저장" 순서와 멱등 적재로 중간에 죽어도 이어서 한다.
- 순차 구조라면 재시도·차단으로 안정성을 챙기고, 규모가 크면 Spring Batch를 검토한다.

관련 글: [오래된 데이터를 지우는 배치를 왜 Airflow로 돌리나](/posts/airflow-data-retention-delete/)
{% endraw %}
