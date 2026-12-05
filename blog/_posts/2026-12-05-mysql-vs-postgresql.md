---
title: "MySQL과 PostgreSQL은 무엇이 다른가 — 저장 구조, MVCC, 격리 수준, 그리고 옮길 때 깨지는 것들"
date: 2026-12-05 14:30:00 +0900
categories: [DB]
---
{% raw %}

둘 다 오래된 오픈소스 관계형 DB이고, SQL도 비슷하고, Spring Data JPA로 붙이면 코드도 거의 같다. 그래서 "어느 쪽을 써도 비슷하다"고 생각하기 쉽다.
그런데 내부 구조가 꽤 달라서, **같은 코드가 다르게 동작하는 지점**이 있다. 기본 격리 수준이 다르고, 문자열 비교 규칙이 다르고, DDL을 트랜잭션으로 묶을 수 있는지도 다르다.

이 글은 백엔드 개발자가 알아야 할 차이를 **구조 → 동작 → 기능 → 옮길 때 깨지는 것** 순서로 정리한다.

> 버전은 MySQL 8.0 이상(InnoDB), PostgreSQL 14 이상 기준이다. 데이터베이스와 스키마라는 말이 두 DB에서 다른 뜻이라는 점은 [데이터베이스와 스키마는 무엇이 다른가](/posts/database-vs-schema/)에 따로 정리했다.

## 1. 한눈에 보기

| | MySQL (InnoDB) | PostgreSQL |
|---|---|---|
| 연결 처리 | 연결당 **스레드** | 연결당 **프로세스** (연결이 더 무겁다) |
| 테이블 저장 | **PK 순서로 데이터를 저장**(클러스터드 인덱스) | 힙(순서 없음) + 인덱스가 행 위치를 가리킴 |
| 옛 버전(MVCC) 보관 | undo 로그에 따로 | **테이블 안에 새 행 버전을 추가** → VACUUM 필요 |
| 기본 격리 수준 | **REPEATABLE READ** | **READ COMMITTED** |
| DDL과 트랜잭션 | DDL이 **암묵적 커밋** | DDL도 트랜잭션 안에서 롤백 가능 |
| 문자열 비교(기본) | 대소문자 **구분 안 함**(`utf8mb4_0900_ai_ci`) | 대소문자 **구분** |
| 데이터베이스 vs 스키마 | 같은 것 | 데이터베이스 안에 스키마 |
| 타입 | 실용적인 기본 타입 + JSON | JSONB, 배열, UUID, 범위 타입, 사용자 정의 타입 |
| 확장 | 스토리지 엔진 교체 | 확장(extension): PostGIS, pg_trgm 등 |

## 2. 저장 구조 — PK가 곧 데이터 순서인가

### MySQL: 클러스터드 인덱스

InnoDB는 테이블 데이터 자체를 **PK 기준 B-Tree**로 저장한다. 행은 PK 순서대로 놓이고, 보조 인덱스는 행 위치 대신 **PK 값**을 가진다.

- PK로 찾거나 PK 범위로 읽는 쿼리가 매우 빠르다.
- 보조 인덱스로 찾으면 "보조 인덱스 → PK → 실제 행"으로 한 번 더 찾아간다.
- **PK가 크면 모든 보조 인덱스가 커진다.** PK 값이 모든 보조 인덱스에 복사되기 때문이다.
- **무작위 PK(UUID v4)를 쓰면 삽입이 느려진다.** 새 행이 테이블 중간 아무 데나 끼어들어 페이지 분할이 잦아진다. 순차 증가 값이나 시간순 UUID(v7)를 쓰는 이유다. ([UUID vs Sequential ID](/posts/uuid-vs-sequential-id/))

### PostgreSQL: 힙 + 인덱스

PostgreSQL 테이블은 순서 없는 **힙**이고, 모든 인덱스(PK 포함)는 힙 안의 행 위치를 가리킨다. PK가 특별하지 않다.

- 무작위 PK의 삽입 비용이 MySQL만큼 크지 않다(인덱스는 여전히 영향을 받는다).
- 대신 "PK 순서로 읽으면 디스크에서도 붙어 있다"는 보장이 없다.

## 3. MVCC — 옛 버전을 어디에 두나

두 DB 모두 MVCC(다중 버전 동시성 제어)로 "읽는 쪽이 쓰는 쪽을 기다리지 않게" 한다. 차이는 **옛 버전을 어디에 두느냐**다.

| | MySQL | PostgreSQL |
|---|---|---|
| UPDATE 하면 | 행을 제자리에서 바꾸고, 옛 값은 undo 로그에 | **새 행 버전을 추가**하고 옛 버전은 "죽은 행"으로 남김 |
| 청소 | 백그라운드 purge가 undo 정리 | **VACUUM**(autovacuum)이 죽은 행 정리 |
| 운영 포인트 | 긴 트랜잭션이 있으면 undo가 쌓임 | 긴 트랜잭션이 있으면 VACUUM이 못 지워 **테이블이 부풂(bloat)** |

PostgreSQL에서 자주 바뀌는 테이블(상태 칼럼을 계속 갱신하는 테이블)은 autovacuum 설정을 따로 본다. 그리고 두 DB 모두 **오래 열린 트랜잭션이 청소를 막는다**는 점은 같다. 트랜잭션 안에서 외부 API를 기다리면 안 되는 이유 중 하나다. ([외부 API 호출을 DB 트랜잭션 밖으로 빼는 이유](/posts/external-api-call-outside-transaction/))

## 4. 기본 격리 수준 — 같은 코드가 다르게 동작한다

| | MySQL | PostgreSQL |
|---|---|---|
| 기본값 | REPEATABLE READ | READ COMMITTED |
| 한 트랜잭션 안에서 같은 SELECT를 두 번 | 같은 결과(처음 읽은 시점 기준) | 그사이 다른 트랜잭션이 커밋했으면 **다른 결과** |
| 범위 조건 잠금 | `SELECT … FOR UPDATE`가 **갭 락·넥스트 키 락**으로 범위까지 잠글 수 있음 | 존재하는 행만 잠금 |

실무에서 드러나는 차이:

- MySQL에서 `WHERE status = 'READY' FOR UPDATE`처럼 범위를 잠그면, **그 범위에 새 행을 넣으려는 다른 트랜잭션도 기다린다.** 예상 못 한 대기·데드락의 흔한 원인이다.
- PostgreSQL에서 "읽고 판단하고 쓰기"를 하면 그사이 다른 트랜잭션의 커밋이 끼어들 수 있다. 중복 방지는 **UNIQUE 제약**이나 명시적 잠금으로 해야 한다. (사실 MySQL에서도 마찬가지다. 격리 수준에 기대기보다 제약으로 막는 쪽이 DB를 바꿔도 안전하다. [배치 서버가 여러 대일 때 같은 알림을 두 번 보내지 않기](/posts/batch-multi-instance-idempotency/))
- Spring `@Transactional(isolation = …)`를 지정하지 않으면 **DB 기본값**을 따른다. DB를 바꾸면 격리 수준도 바뀐다.

## 5. DDL과 트랜잭션 — 마이그레이션이 중간에 실패하면

PostgreSQL은 `CREATE TABLE`, `ALTER TABLE`도 트랜잭션 안에서 실행되고 **롤백된다.** 마이그레이션 스크립트가 중간에 실패하면 처음 상태로 돌아간다.

MySQL은 대부분의 DDL이 **실행 전후로 암묵적 커밋**을 한다. 스크립트에 DDL 5개가 있고 3번째에서 실패하면, 앞의 2개는 이미 반영된 채로 남는다.

그래서 MySQL에서는:

- DDL 스크립트마다 **롤백 스크립트를 짝으로** 둔다.
- 한 마이그레이션 파일에 DDL을 여러 개 몰아넣지 않는다.
- 대형 테이블 변경은 온라인 DDL(`ALGORITHM=INSTANT/INPLACE`) 가능 여부를 먼저 확인한다. PostgreSQL에서는 인덱스를 `CREATE INDEX CONCURRENTLY`로 만들어 쓰기 잠금을 피한다.

## 6. 문자열 — 대소문자와 문자셋

- MySQL 8의 기본 정렬 규칙(`utf8mb4_0900_ai_ci`)은 **대소문자·악센트를 구분하지 않는다.** `WHERE email = 'A@x.com'`이 `a@x.com`도 찾고, **UNIQUE 제약도 둘을 같은 값으로 본다.** PostgreSQL은 기본으로 구분한다.
  같은 데이터를 옮기면 MySQL에서 UNIQUE 위반이 나거나, 반대로 PostgreSQL에서 대소문자만 다른 중복이 생길 수 있다.
- MySQL의 `utf8`은 **3바이트까지만** 저장하는 옛 문자셋이다. 이모지·일부 한자는 `utf8mb4`여야 한다.
- 식별자: PostgreSQL은 따옴표 없는 테이블·칼럼 이름을 **소문자로** 바꾼다(`"UserId"`처럼 따옴표로 만들면 매번 따옴표가 필요). MySQL은 테이블 이름 대소문자 구분이 OS·설정(`lower_case_table_names`)에 따라 다르다. 이름은 **소문자 + 밑줄**로 통일하는 게 안전하다.

## 7. 타입과 기능

| 필요한 것 | MySQL | PostgreSQL |
|---|---|---|
| JSON 저장·검색 | `JSON` 타입, 생성 칼럼·다중값 인덱스로 일부 인덱싱 | **`JSONB` + GIN 인덱스**로 내부 키 검색이 자연스러움 |
| 불리언 | `BOOLEAN` = `TINYINT(1)` 별칭 | 진짜 `boolean` |
| UUID | `BINARY(16)`/`CHAR(36)`로 저장 | `uuid` 타입 |
| 자동 증가 ID | `AUTO_INCREMENT` | 시퀀스(`IDENTITY`) |
| 시간대 | `DATETIME`(시간대 없음), `TIMESTAMP`(UTC 변환, 2038년 한계) | `timestamptz`(UTC 저장 + 세션 시간대로 표시) |
| 업서트 | `INSERT … ON DUPLICATE KEY UPDATE` | `INSERT … ON CONFLICT … DO UPDATE` |
| 전문·유사 검색, 지리 정보 | 기본 전문 검색 | `pg_trgm`, PostGIS 등 확장 |

불리언처럼 DB마다 표현이 다른 값은 사내 표준으로 `CHAR(1)` Y/N 같은 형식을 정해 두는 경우도 많다. 어느 DB로 옮겨도 의미가 같기 때문이다.

### JPA에서 영향을 받는 곳

- **ID 생성 전략**: MySQL은 `GenerationType.IDENTITY`가 자연스럽다. 그런데 IDENTITY는 insert 직후 ID를 받아야 해서 **Hibernate의 insert 배치가 꺼진다.** PostgreSQL은 `SEQUENCE` 전략으로 ID를 미리 받아 배치 insert를 할 수 있다.
- **방언(dialect)과 네이티브 쿼리**: JPQL은 대부분 그대로지만, 네이티브 SQL(업서트, JSON 연산자, `LIMIT` 잠금 구문)은 다시 써야 한다.
- **JSON 칼럼 매핑**: PostgreSQL `jsonb`는 별도 타입 매핑이 필요하다.

## 8. 어느 쪽을 고르나

기술적 우열보다 **이미 운영 중인 것**이 먼저다. 회사에 MySQL 운영 경험·백업·모니터링·DBA 표준이 있다면, 새 서비스도 MySQL로 맞추는 게 운영 비용이 가장 낮다.

그 위에서 기술적으로 보면:

- **PostgreSQL이 유리한 경우**: JSON 내부 검색이 많다, 지리 정보·유사 검색 확장이 필요하다, 복잡한 쿼리·윈도 함수·CTE를 많이 쓴다, DDL을 트랜잭션으로 묶고 싶다.
- **MySQL이 유리한 경우**: 단순한 PK 조회·쓰기 위주의 OLTP, 연결 수가 많은 환경(연결이 가볍다), 팀·회사의 기존 운영 표준이 MySQL이다.
- PostgreSQL은 연결이 무거워서 Pod가 많으면 **PgBouncer 같은 연결 풀러**를 앞에 두는 경우가 많다. MySQL도 계정 연결 수 상한 안에서 풀을 나눠야 하는 건 같다. ([Pod가 여러 대일 때 DB 커넥션 풀 크기 정하기](/posts/db-connection-pool-sizing-multi-pod/))

## 예시

기존 서비스는 PostgreSQL을 쓰고 있었고, 신규 서비스 설계도 처음엔 PostgreSQL 기준(공용 데이터베이스 안의 서비스 전용 스키마)으로 잡았다. 이후 사내 운영 표준에 맞춰 MySQL로 확정되면서 바뀐 것들:

- "스키마"가 "데이터베이스"가 되면서 DDL의 생성 구문, 접속 URL, 권한 범위를 다시 정리했다.
- 테이블·칼럼 이름을 사내 데이터 거버넌스 단어 사전 기준으로 맞추고, 불리언 성격의 칼럼은 `CHAR(1)` Y/N으로 통일했다.
- DDL마다 롤백 스크립트를 두고, 빈 DB에 순서대로 적용해 오류가 없는지 확인한 뒤 DBA에 제출했다.
- 다른 팀 테이블은 같은 MySQL 서버의 다른 데이터베이스라서, 조회 권한을 받아 데이터베이스 이름을 붙여 읽었다.

## 흔한 실수

- **격리 수준이 같다고 생각한다.** DB 기본값이 다르다. 중복 방지는 제약으로 한다.
- **MySQL 마이그레이션에서 DDL 실패를 롤백될 거라 믿는다.** 암묵적 커밋이다.
- **MySQL의 대소문자 무시 비교를 모른다.** UNIQUE 제약도 같은 값으로 본다.
- **MySQL에서 `utf8`을 쓴다.** `utf8mb4`.
- **PostgreSQL에서 긴 트랜잭션을 방치한다.** VACUUM이 막혀 테이블이 부푼다.
- **MySQL에서 무작위 UUID를 PK로 쓴다.** 삽입 성능과 보조 인덱스 크기에 바로 영향이 간다.

## 정리

> MySQL(InnoDB)은 PK 순서로 데이터를 저장하고 옛 버전은 undo 로그에 둔다. 기본 격리 수준은 REPEATABLE READ, DDL은 암묵적 커밋, 기본 문자열 비교는 대소문자를 구분하지 않는다.
> PostgreSQL은 힙에 새 행 버전을 쌓고 VACUUM으로 치운다. 기본 격리 수준은 READ COMMITTED, DDL도 롤백되고, 데이터베이스 안에 스키마가 있으며, JSONB·확장 같은 기능이 넓다.
> 고를 때는 회사의 운영 표준이 먼저고, 옮길 때는 격리 수준·DDL·문자열 비교·ID 전략·네이티브 쿼리를 꼭 다시 본다.

## 참고

- [MySQL — InnoDB Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- [MySQL — Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [MySQL — Statements That Cause an Implicit Commit](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)
- [PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL — Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [PostgreSQL — JSON Types](https://www.postgresql.org/docs/current/datatype-json.html)
- [Hibernate — Identifier generators and JDBC batching](https://docs.jboss.org/hibernate/orm/6.4/userguide/html_single/Hibernate_User_Guide.html#batch)
{% endraw %}
