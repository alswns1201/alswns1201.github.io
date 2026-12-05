---
title: "Airflow로 오래된 데이터 지우기 — DAG 개념부터 안전한 배치 삭제 설계까지"
date: 2026-12-05 12:00:00 +0900
categories: [데이터 파이프라인]
---
{% raw %}

서비스가 오래 돌면 지워야 하는 데이터가 쌓인다. 로그 테이블, 발송 이력, 만료된 인증 기록, 원본 보관 기간이 지난 개인정보 같은 것들이다.
"매일 새벽에 90일 지난 행을 지운다"는 요구는 단순해 보이지만, 막상 운영하면 질문이 이어진다.

- 어젯밤 삭제가 **실패했다는 걸** 누가, 언제 알아차리나?
- 실패한 날을 **나중에 다시 돌릴 때**, 오늘 기준 90일이 아니라 그날 기준 90일로 지울 수 있나?
- 테이블 A를 S3에 옮긴 **다음에만** A를 지우고 싶다면?
- 한 번에 수백만 행을 지우다가 **DB가 멈추면?**

이런 반복 작업을 "언제, 어떤 순서로, 실패하면 어떻게"까지 포함해 관리하는 도구가 **워크플로 오케스트레이터**이고, 가장 널리 쓰이는 것이 **Apache Airflow**다.
실무에서는 데이터 엔지니어나 플랫폼 담당자가 Airflow를 운영하고, 서비스 개발자는 "이 테이블은 이 기준으로 지워 달라"는 요구를 내거나 DAG를 직접 작성하는 경우가 많다.
이 글은 Airflow의 핵심 개념을 먼저 정리하고, 그 개념이 **데이터 삭제 배치**에서 어떻게 쓰이는지 정리한다.

> 글에 나오는 테이블·기간·연결 이름은 모두 예시다. 코드는 Airflow 2.x 후반 ~ 3.x 기준이며, 버전에 따라 기본값이 다를 수 있다.

## 1. Airflow는 무엇을 해 주나 — cron과의 차이

cron도 "매일 새벽 3시에 이 스크립트 실행"은 할 수 있다. 차이는 그다음이다.

| | cron + 스크립트 | Airflow |
|---|---|---|
| 실행 기록 | 직접 로그를 남겨야 함 | 실행(run)마다 상태·로그가 UI에 남음 |
| 실패 처리 | 직접 구현 | 작업(task)별 재시도 횟수·간격 설정, 실패 알림 콜백 |
| 순서·의존 | 스크립트 안에서 직접 | "A가 성공하면 B" 를 그래프로 선언 |
| 과거 날짜 재실행 | 날짜 인자를 직접 설계 | 실행마다 **논리 날짜(데이터 구간)** 가 있어 그날 기준으로 다시 돌림 |
| 서버 여러 대 | 중복 실행 방지를 직접 | 스케줄러가 실행을 하나로 관리 |

핵심은 **"이 작업이 어떤 데이터 구간을 위해 실행됐는가"** 를 Airflow가 기억한다는 점이다. 삭제 배치에서 이게 왜 중요한지는 4절에서 다룬다.

## 2. 핵심 개념 다섯 가지

- **DAG (Directed Acyclic Graph)**: 작업들과 그 순서를 정의한 워크플로 하나. 순환이 없는 그래프라서 이름이 DAG다. 파이썬 파일로 작성한다.
- **Task**: DAG 안의 작업 단위. "S3로 내보내기", "행 삭제", "결과 검증" 각각이 task다.
- **Operator**: task를 만드는 틀. SQL 실행, 파이썬 함수 실행, 셸 명령 실행 등 종류별로 있다. `@task` 데코레이터로 파이썬 함수를 바로 task로 만들 수도 있다(TaskFlow API).
- **DAG Run / 데이터 구간(data interval)**: DAG가 한 번 실행된 것. 실행마다 `data_interval_start`~`data_interval_end`가 붙는다. 매일 도는 DAG라면 "12월 4일 실행분"은 12월 4일 00:00~12월 5일 00:00 구간을 담당한다. 이 구간의 시작 시각을 **논리 날짜(logical date)** 라고 부른다.
- **Scheduler / Executor / Worker**: 스케줄러가 언제 무엇을 돌릴지 정하고, executor가 worker에게 실제 실행을 맡긴다. 상태는 **메타데이터 DB**에 저장된다.

```
스케줄러 ──(이번 구간 실행할 때 됐다)──▶ DAG Run 생성 ──▶ task 실행 순서대로 worker에 배정
   │                                                         │
   └────────────── 메타데이터 DB (run·task 상태, 재시도 횟수, 로그 위치) ◀────┘
```

## 3. 삭제 DAG 한 개 그려 보기

"보관 기간 90일이 지난 발송 이력을 S3에 보관한 뒤 삭제하고, 삭제 건수를 검증한다"를 DAG로 쓰면 이렇다.

```python
from datetime import datetime, timedelta
from airflow.decorators import dag, task
from airflow.providers.common.sql.operators.sql import SQLExecuteQueryOperator

RETENTION_DAYS = 90

@dag(
    schedule="0 3 * * *",              # 매일 03:00
    start_date=datetime(2026, 12, 1),
    catchup=False,                     # 밀린 과거 구간을 한꺼번에 돌리지 않음 (명시하는 게 안전)
    max_active_runs=1,                 # 같은 DAG가 동시에 두 번 돌지 않게
    default_args={"retries": 2, "retry_delay": timedelta(minutes=10)},
    tags=["retention"],
)
def purge_send_history():

    @task
    def export_to_s3(data_interval_end=None):
        cutoff = data_interval_end - timedelta(days=RETENTION_DAYS)
        # cutoff 이전 행을 S3에 날짜 경로로 저장 (같은 경로에 덮어쓰므로 재실행해도 결과가 같음)
        ...
        return cutoff.isoformat()

    delete_rows = SQLExecuteQueryOperator(
        task_id="delete_rows",
        conn_id="service_db",
        sql="sql/purge_send_history.sql",   # 4·5절의 조건·분할 삭제
        parameters={"cutoff": "{{ ti.xcom_pull(task_ids='export_to_s3') }}"},
    )

    @task
    def verify(cutoff: str):
        # cutoff 이전 행이 0건인지, 보관 파일 건수와 삭제 건수가 맞는지 확인. 아니면 예외 → 실패 알림
        ...

    cutoff = export_to_s3()
    cutoff >> delete_rows >> verify(cutoff)

purge_send_history()
```

이 DAG 하나로 얻는 것:

- **순서 보장**: 보관이 성공해야 삭제가 돈다. 보관이 실패하면 삭제는 실행되지 않는다.
- **재시도**: 일시적인 DB·S3 오류는 task 단위로 두 번 더 시도한다. 삭제가 실패해도 보관부터 다시 하지 않는다.
- **기록**: 어느 날 실행분이 몇 시에 무엇 때문에 실패했는지 UI에 남는다.

## 4. 기준 시각은 `now()`가 아니라 데이터 구간으로

삭제 조건을 이렇게 쓰기 쉽다.

```sql
DELETE FROM send_history WHERE created_at < NOW() - INTERVAL 90 DAY;
```

평소엔 문제없다. 하지만 이 쿼리는 **언제 실행하느냐에 따라 지우는 범위가 달라진다.**
12월 4일 실행분이 실패해서 12월 6일에 다시 돌리면, 12월 4일 기준이 아니라 12월 6일 기준으로 지운다. 결과가 실행 시각에 묶여 있으면 재실행 결과를 예측할 수 없다.

Airflow는 실행마다 데이터 구간을 넘겨주므로, 기준 시각을 **그 구간에서 계산**한다.

```sql
-- cutoff = data_interval_end - 90일 (3절에서 계산해 넘김)
DELETE FROM send_history WHERE created_at < %(cutoff)s;
```

이렇게 하면 같은 실행분을 몇 번 다시 돌려도 지우는 범위가 같다. 이게 Airflow 문서가 강조하는 **멱등성(idempotency)** 이다. 같은 입력으로 다시 실행해도 결과가 같아야 재시도·재실행을 안심하고 쓸 수 있다.

### catchup과 backfill

- **catchup**: DAG를 켰을 때 `start_date`부터 지금까지 **실행되지 않은 과거 구간을 모두 자동 실행**할지 정하는 옵션. 삭제 DAG에서 `start_date`를 1년 전으로 잡고 catchup이 켜져 있으면, 켜자마자 1년치 실행이 줄줄이 생긴다. 버전마다 기본값이 다르니 **명시적으로 `False`** 를 적는 게 안전하다.
- **backfill**: 특정 과거 구간만 골라 **의도적으로** 다시 돌리는 기능. "12월 4일~6일이 실패했으니 그 구간만 다시"에 쓴다. 기준 시각이 데이터 구간에서 나와야 의미가 있다.

## 5. 한 번에 지우지 않는다 — DB 쪽 설계

Airflow는 "언제, 어떤 순서로"를 관리할 뿐, **삭제 쿼리가 DB에 주는 부담**은 해결해 주지 않는다. 대량 삭제는 DB 쪽에서 따로 설계해야 한다.

### 왜 한 번에 지우면 안 되나

- 하나의 긴 트랜잭션이 되어 **잠금이 오래 유지**되고, 같은 테이블에 쓰는 서비스 요청이 기다린다.
- 실행 취소용 기록(undo/WAL)이 크게 쌓이고, **복제(replica) 지연**이 커져 읽기 서버가 오래된 데이터를 보여 준다.
- 중간에 실패하면 **전부 롤백**되고, 그 롤백도 오래 걸린다.

### 방법 1: 작은 묶음으로 나눠 지우기

```sql
-- MySQL: 묶음 단위로 반복 (affected rows가 0이 될 때까지)
DELETE FROM send_history
WHERE created_at < %(cutoff)s
ORDER BY id
LIMIT 5000;
```

```sql
-- PostgreSQL: DELETE에 LIMIT이 없으므로 PK를 먼저 고른다
DELETE FROM send_history
WHERE id IN (
  SELECT id FROM send_history WHERE created_at < %(cutoff)s ORDER BY id LIMIT 5000
);
```

- 묶음마다 커밋해 트랜잭션을 짧게 유지하고, 묶음 사이에 잠깐 쉬어 복제 지연을 따라잡게 한다.
- `created_at`(또는 PK 범위)에 **인덱스**가 있어야 한다. 없으면 묶음마다 테이블 전체를 훑는다.
- 서비스 트래픽이 적은 시간에 돌린다. Airflow 스케줄로 시간대를 정하는 이유다.
- 실패해도 이미 지운 묶음은 그대로다. 기준이 같으니 다시 돌리면 남은 것만 지운다(4절의 멱등성).

### 방법 2: 파티션 통째로 버리기

테이블을 날짜(월) 단위로 파티션해 두면, 오래된 파티션을 **DROP / DETACH** 하는 것으로 끝난다. 행 단위 삭제가 아니라서 빠르고 DB 부담이 거의 없다.
대신 테이블을 처음부터 파티션 구조로 설계해야 하고, 파티션 키가 삭제 기준과 같아야 한다. 보관 기간이 정해진 로그성 데이터라면 처음부터 고려할 만하다.

### 방법 3: 보관 후 삭제

규정이나 분석 때문에 원본을 어딘가 남겨야 하면 **내보내기 → 확인 → 삭제** 순서를 DAG로 묶는다(3절). 내보내기가 성공한 것을 확인한 뒤에만 지운다는 의존 관계가 Airflow를 쓰는 대표적인 이유다.

## 6. Airflow 자신의 데이터도 지워야 한다

Airflow 메타데이터 DB에도 실행 기록·task 기록·XCom(task 간에 넘긴 값)이 계속 쌓인다. 오래 운영하면 이 DB가 커져 UI와 스케줄러가 느려진다.
Airflow는 이를 위한 `airflow db clean` 명령을 제공한다. 특정 시각 이전 기록을 지우고, 필요하면 지우기 전에 보관 테이블로 옮긴다. 이것도 결국 **보관 기간이 지난 데이터 삭제**라서, 많은 팀이 이 명령을 실행하는 DAG를 따로 둔다.
로그 파일(로컬 디스크나 S3)도 별도로 보관 기간을 정해 정리해야 한다.

## 7. 흔한 실수

- **기준 시각을 `NOW()`로 쓴다.** 재실행·backfill 결과가 실행 시각에 따라 달라진다.
- **catchup을 명시하지 않는다.** 켜자마자 과거 구간 실행이 몰려 대량 삭제가 연달아 돈다.
- **한 번에 전부 지운다.** 잠금·복제 지연·긴 롤백.
- **삭제 후 검증이 없다.** "성공"은 쿼리가 오류 없이 끝났다는 뜻일 뿐, 의도한 범위를 지웠다는 뜻이 아니다. 남은 건수·삭제 건수를 확인하는 task를 둔다.
- **보관 실패를 무시하고 삭제한다.** 의존 관계로 막는다.
- **동시 실행을 허용한다.** 같은 테이블을 두 실행이 동시에 지우면 잠금 경합이 커진다. `max_active_runs=1`.

## 정리

> Airflow는 반복 작업을 DAG(작업과 순서)로 정의하고, 실행마다 **데이터 구간**을 붙여 기록·재시도·재실행을 관리하는 오케스트레이터다.
> 데이터 삭제 배치에서는 기준 시각을 `NOW()`가 아니라 데이터 구간에서 계산해 **멱등하게** 만들고, catchup을 명시하고, 보관 → 삭제 → 검증을 의존 관계로 묶는다.
> 다만 DB 부담은 Airflow가 해결해 주지 않으니 묶음 삭제·인덱스·파티션 같은 DB 쪽 설계를 함께 해야 한다.

## 참고

- [Apache Airflow — Core Concepts: DAGs](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html)
- [Apache Airflow — DAG Runs (data interval, catchup, backfill)](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html)
- [Apache Airflow — Best Practices](https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html)
- [Apache Airflow — CLI: db clean](https://airflow.apache.org/docs/apache-airflow/stable/cli-and-env-variables-ref.html)
- [MySQL — DELETE Statement](https://dev.mysql.com/doc/refman/8.0/en/delete.html)
- [PostgreSQL — Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
{% endraw %}
