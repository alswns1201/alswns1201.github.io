---
title: "대용량 페이지네이션 API를 끝까지 안전하게 적재하려면 — 스트리밍 파싱과 체크포인트"
date: 2026-07-28
categories: [개발 고민/설계]
---
{% raw %}

> 이 글이 답하는 질문: `nextUrl`로 이어지는 큰 응답을 수많은 페이지에 걸쳐 DB에 적재할 때, 메모리를 일정하게 유지하고 중간에 죽어도 이어서 하려면 어떻게 짜야 하나?
>
> **한 줄 답:** 메모리는 HTTP와 파싱 **둘 다** 스트리밍해 "파서 버퍼 + 청크 크기"로 고정하고, 복구는 **적재 → 체크포인트 저장** 순서와 멱등 적재로 해결한다.

## 핵심 개념

| 문제 | 축 | 해법 |
|---|---|---|
| 응답 하나가 크다 | 메모리 | HTTP·파싱 모두 스트리밍, 청크 단위 적재 |
| 페이지가 아주 많다 | 안정성·복구 | 체크포인트 + 멱등 적재 + 재시도 |

```java
try (JsonParser parser = jsonFactory.createParser(response.body())) {   // ofInputStream()
    while (parser.nextToken() != null) {
        if ("result".equals(parser.currentName())) {
            parser.nextToken();                                          // START_ARRAY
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

## 왜 그런가

- **`readAllBytes()` + `readTree()`는 응답 크기에 비례해 메모리를 쓴다.** 연속 메모리에 객체 오버헤드까지 몇 배가 된다.
- **`ofInputStream()`만으로는 부족하다.** 받은 스트림에 `readAllBytes()`를 부르면 같아진다. `JsonParser`는 고정 버퍼로 토큰 단위로 읽고 지나간 토큰은 버리니, 응답이 얼마나 크든 상한이 바뀌지 않는다.
- **체크포인트는 적재 뒤에 저장한다.** 뒤집으면 체크포인트만 저장되고 적재에 실패한 페이지를 영영 건너뛴다. 적재 후 저장 전에 죽으면 한 번 더 처리하는데, 이건 UNIQUE + upsert로 흡수한다.
- **다음 URL을 응답에서만 알면 본질적으로 순차다.** 처리량보다 지수 백오프 재시도와 반복 실패 차단에 집중한다([재시도와 서킷 브레이커](/posts/retry-circuit-breaker/)). 규모가 크면 Spring Batch Chunk Step이 체크포인트·재시작을 대신 관리한다.

## 요약

- 큰 응답은 HTTP와 파싱 모두 스트리밍, 청크로 적재.
- "적재 → 체크포인트 저장" 순서와 멱등 적재로 이어서 한다.
- 순차 구조라면 재시도·차단으로 안정성을 챙긴다.

관련 글: [오래된 데이터를 지우는 배치를 왜 Airflow로 돌리나](/posts/airflow-data-retention-delete/) · [배치 중복 방지](/posts/batch-multi-instance-idempotency/)
{% endraw %}
