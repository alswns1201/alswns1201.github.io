---
title: "MySQL 인덱스는 어떻게 걸고, 뒤 페이지가 느려지면 어떻게 하나 — 복합 인덱스, 커버링 인덱스, 키셋 페이지네이션"
date: 2026-04-11 10:00:00 +0900
categories: [DB]
redirect_from:
  - /posts/mysql-index-fundamentals/
  - /posts/large-offset-pagination-covering-index/
---
{% raw %}

> 이 글이 답하는 질문: 어떤 컬럼에 어떤 순서로 인덱스를 걸어야 하고, 인덱스를 탔는데도 OFFSET이 커지면 왜 다시 느려지나?

## 핵심 개념: 보조 인덱스 → PK → 실제 행

InnoDB 테이블은 **PK 순서로 저장**되고(클러스터드 인덱스), 보조 인덱스에는 키 값과 **PK**만 들어 있다. 보조 인덱스로 찾으면 "보조 인덱스 → PK로 본체 찾기"를 행마다 한 번 더 한다. 이 두 번째 단계가 랜덤 I/O다.

```
idx(board_id, article_id) ──▶ [1, 9998] [1, 9997] ... ──PK로──▶ 본체에서 행 전체 읽기
```

| 개념 | 핵심 |
|---|---|
| 카디널리티 | "값 종류가 적으면 나쁜 인덱스"가 아니라 **그 조건으로 걸러지는 비율**이 기준. 95%가 해당하면 풀 스캔이 낫고 3%면 인덱스가 낫다 |
| 복합 인덱스 순서 | 왼쪽부터 순서대로 쓰인다(최좌측 접두사). `(status, created_at)`은 `WHERE status=? ORDER BY created_at`에는 정렬까지 해결하지만 `WHERE created_at=?`만으로는 못 쓴다. `=` 조건 컬럼을 앞에, 범위·정렬 컬럼을 뒤에 |
| 비용 | 쓰기마다 인덱스도 갱신, 공간 차지. 쿼리 패턴에 필요한 것만 건다 |

옵티마이저는 **통계**로 판단한다. 대량 삭제 직후처럼 통계가 실제와 어긋나면 적절한 인덱스가 있어도 풀 스캔을 고른다. `EXPLAIN`으로 확인하고 필요하면 `ANALYZE TABLE`.

## 왜 OFFSET은 인덱스를 타도 느려지나

1,200만 건 게시판에서 `WHERE board_id=1 ORDER BY article_id DESC LIMIT 30 OFFSET 1499980`은 인덱스 없이 7초였고, `(board_id, article_id DESC)` 인덱스로 앞 페이지는 0.04초가 됐다. 그런데 뒤 페이지는 다시 6초를 넘었다.

OFFSET은 **앞의 150만 행을 실제로 읽고 버린다.** `SELECT *`이면 그 150만 행마다 PK로 본체를 찾아간다.

| 단계 | 방법 | 효과 |
|---|---|---|
| 1. 인덱스 | 조건·정렬을 인덱스에 맞춤 | 풀 스캔·filesort 제거 |
| 2. 커버링 인덱스 | 인덱스에 있는 컬럼(`article_id`)만으로 30건을 먼저 고르고, 그 30건만 본체와 조인 | 버리는 행의 본체 접근이 사라짐(7초 → 0.1초). 하지만 여전히 OFFSET만큼 인덱스를 훑는다 |
| 3. 키셋 페이지네이션 | `WHERE article_id < :lastSeenId ORDER BY article_id DESC LIMIT 30` | 건너뛸 행 자체가 없다. 몇 페이지든 거의 일정 |

```sql
SELECT a.* FROM (
  SELECT article_id FROM article WHERE board_id = 1
  ORDER BY article_id DESC LIMIT 30 OFFSET 1499980
) t JOIN article a ON a.article_id = t.article_id;     -- 2단계: 커버링 인덱스로 PK만 먼저
```

키셋 방식의 대가는 **임의 페이지 번호로 점프할 수 없다**는 것이다. 무한 스크롤·"다음" 버튼 UI에는 딱 맞고, 페이지 번호를 눌러 이동하는 UI라면 커버링 인덱스 방식까지가 현실적이다. 정렬 기준은 `created_at`보다 시간순으로 증가하는 유일한 ID가 좋다. 같은 시각 행이 여럿이면 순서가 흔들린다.

## 요약

- 보조 인덱스는 PK를 거쳐 본체를 찾는다. 인덱스 기준은 카디널리티 자체가 아니라 걸러지는 비율, 복합 인덱스는 `=` 컬럼 먼저.
- OFFSET은 앞 행을 읽고 버리므로 커질수록 느려진다. 커버링 인덱스는 비용을 줄일 뿐, 키셋이 건너뛰기 자체를 없앤다.
- 키셋은 페이지 점프를 포기하는 대신 일정한 속도를 얻는다. UI 요구로 고른다.

관련 글: [PK는 무엇으로 만들까](/posts/id-strategy/) · [MySQL과 PostgreSQL은 무엇이 다른가](/posts/mysql-vs-postgresql/)
{% endraw %}
