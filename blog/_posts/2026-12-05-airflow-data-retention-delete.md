---
title: "오래된 데이터를 지우는 배치를 왜 Airflow로 돌리나 — DAG, 데이터 구간, 안전한 대량 삭제"
date: 2026-12-05 12:00:00 +0900
categories: [데이터 파이프라인]
---
{% raw %}

> 이 글이 답하는 질문: "매일 90일 지난 행 삭제"를 cron 대신 Airflow로 돌리면 무엇이 달라지고, 삭제 배치를 안전하게 만들려면 Airflow와 DB가 각각 무엇을 맡아야 하나?
>
> **한 줄 답:** Airflow는 실행마다 **"어떤 데이터 구간을 위한 실행인가"**를 기억해 재시도·재실행을 멱등하게 만든다. 대량 삭제의 DB 부담은 Airflow가 아니라 묶음 삭제·인덱스·파티션으로 따로 푼다.

## 핵심 개념

| 개념 | 뜻 |
|---|---|
| DAG | 작업과 순서를 정의한 워크플로. 파이썬 파일 |
| Task / Operator | 작업 단위와 그 틀(SQL 실행, `@task` 등) |
| DAG Run / 데이터 구간 | 한 번의 실행. "12월 4일 실행분"은 4일 00:00~5일 00:00 담당 |
| Scheduler / Worker / 메타 DB | 언제 돌릴지, 실행, 상태·로그 저장 |

```python
@dag(schedule="0 3 * * *", start_date=datetime(2026, 12, 1), catchup=False, max_active_runs=1,
     default_args={"retries": 2, "retry_delay": timedelta(minutes=10)})
def purge_send_history():
    cutoff = export_to_s3()                   # data_interval_end - 90일 이전 행 보관
    cutoff >> delete_rows >> verify(cutoff)   # 보관 성공 → 삭제 → 남은 건수 검증
```

## 왜 그런가

- **기준은 `NOW()`가 아니라 데이터 구간에서.** `NOW() - 90일`은 4일 실행분을 6일에 다시 돌리면 6일 기준으로 지운다. `data_interval_end - 90일`이면 몇 번 다시 돌려도 범위가 같다.
- **catchup은 명시적으로 끈다.** 켜져 있으면 DAG를 켜는 순간 과거 구간이 전부 실행된다. 버전마다 기본값이 다르다. `max_active_runs=1`로 두 실행이 같은 테이블을 동시에 지우지 않게 한다.
- **보관 → 삭제 → 검증을 의존으로 묶는다.** 보관이 실패하면 삭제가 안 돈다. "성공"은 오류 없이 끝났다는 뜻일 뿐이라 남은 건수를 확인하는 task를 둔다.
- **수백만 행 한 번 삭제는 DB를 괴롭힌다.** 긴 트랜잭션, 복제 지연, 긴 롤백. `DELETE … LIMIT 5000` 묶음 반복(기준 컬럼 인덱스 필수)이나 날짜 파티션 DROP으로 나눈다. Airflow 자신의 메타 DB도 `airflow db clean`으로 정리한다.

## 요약

- Airflow는 실행마다 데이터 구간을 붙여 기록·재시도·재실행을 관리한다.
- 기준은 데이터 구간에서, catchup은 명시, 보관 → 삭제 → 검증.
- 대량 삭제는 묶음·인덱스·파티션으로 따로 설계한다.

관련 글: [배치 중복 방지](/posts/batch-multi-instance-idempotency/) · [MySQL 인덱스와 페이지네이션](/posts/mysql-index/)
{% endraw %}
