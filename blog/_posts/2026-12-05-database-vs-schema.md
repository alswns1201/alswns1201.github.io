---
title: "데이터베이스와 스키마는 무엇이 다른가 — MySQL과 PostgreSQL에서 뜻이 다른 이유, 서비스 계정 권한까지"
date: 2026-12-05 13:30:00 +0900
categories: [DB]
---
{% raw %}

신규 서비스를 위해 DBA에게 DB를 신청하면 이런 질문을 받는다. "**DB를 새로 만들까요, 기존 DB에 스키마만 만들까요? 접속 계정은 어떤 권한으로 드릴까요?**"
그런데 "데이터베이스"와 "스키마"라는 단어는 DBMS마다 가리키는 대상이 다르다. MySQL에서는 같은 말이고, PostgreSQL에서는 전혀 다른 층이다.
이 차이를 모르면 DB 종류를 바꿀 때 설정 몇 줄이 아니라 **연결 구조와 권한 설계**를 다시 해야 한다.

이 글은 데이터베이스·스키마·계정의 관계를 정리하고, MySQL과 PostgreSQL에서 그게 어떻게 다른지, 서비스 계정 권한을 어떻게 나누는지 정리한다.

> 글에 나오는 DB·스키마·계정 이름은 모두 예시다.

## 1. 층으로 보면 — 서버, 데이터베이스, 스키마, 테이블

DBMS 대부분은 이런 층을 가진다.

```
DB 서버(인스턴스)
 └─ 데이터베이스 (database / catalog)
     └─ 스키마 (schema) — 테이블·뷰·함수를 묶는 이름공간
         └─ 테이블, 인덱스, 뷰, 시퀀스 …
```

- **스키마**는 "이름공간"이다. 같은 이름의 테이블 `orders`가 `sales.orders`와 `archive.orders`로 함께 있을 수 있다.
- **데이터베이스**는 스키마들을 담는 더 큰 단위다. DBMS에 따라 **연결(커넥션)의 단위**가 된다.

이 층을 DBMS마다 다르게 접어 놓았기 때문에 용어가 헷갈린다.

## 2. MySQL: 데이터베이스 = 스키마

MySQL에서는 `CREATE DATABASE`와 `CREATE SCHEMA`가 **같은 명령**이다. 층이 하나 접혀 있다.

```sql
CREATE DATABASE app_notify;   -- CREATE SCHEMA app_notify; 와 같다
```

```
MySQL 서버
 ├─ app_notify   (= database = schema)
 │   ├─ subscription
 │   └─ subscription_history
 └─ app_main
     └─ users
```

- 한 연결에서 **다른 데이터베이스의 테이블을 바로 조회할 수 있다**: `SELECT * FROM app_main.users`. 권한만 있으면 된다.
- 접속 URL의 데이터베이스(`jdbc:mysql://host:3306/app_notify`)는 **기본으로 쓸 곳**일 뿐이다.
- 그래서 MySQL에서 "스키마를 하나 더 만든다"는 곧 "데이터베이스를 하나 더 만든다"다.

## 3. PostgreSQL: 데이터베이스 안에 스키마

PostgreSQL은 층을 다 가지고 있다.

```
PostgreSQL 서버(클러스터)
 ├─ database: app            ← 연결은 여기에 붙는다
 │   ├─ schema: public
 │   ├─ schema: notify
 │   │   ├─ subscription
 │   │   └─ subscription_history
 │   └─ schema: main
 │       └─ users
 └─ database: analytics
```

- **연결은 데이터베이스 하나에 붙는다.** 한 연결로 다른 데이터베이스의 테이블을 직접 조인할 수 없다(별도 확장이 필요하다).
- 같은 데이터베이스 안의 **스키마끼리는 자유롭게 조인**한다: `SELECT … FROM notify.subscription d JOIN main.users u …`.
- 테이블 이름에 스키마를 안 붙이면 **`search_path`** 순서(기본 `"$user", public`)로 찾는다. 설정을 잘못하면 엉뚱한 스키마의 같은 이름 테이블을 읽는다.
- 그래서 PostgreSQL에서 서비스끼리 나눌 때는 보통 **같은 데이터베이스, 다른 스키마**를 쓰고, 완전히 떼어 놓을 때만 데이터베이스를 나눈다.

### 같은 말, 다른 결과

| 하고 싶은 일 | MySQL | PostgreSQL |
|---|---|---|
| 서비스별로 테이블 묶기 | 데이터베이스(=스키마) 하나씩 | 한 데이터베이스 안에 스키마 하나씩 |
| 다른 묶음의 테이블 조인 | `db.table`로 바로 | 같은 DB 안 스키마끼리만 바로 |
| 접속 URL의 DB 이름 | 기본 스키마 | 연결 단위 (바꾸려면 다시 연결) |
| 테이블 이름 찾는 규칙 | 현재 데이터베이스 | `search_path` |

DB 종류를 PostgreSQL에서 MySQL로 바꾸면 "스키마 `notify`"라고 부르던 것이 "데이터베이스 `notify`"가 된다. JPA 엔티티의 `@Table(schema = "notify")`, Flyway·DDL 스크립트의 `CREATE SCHEMA`, 접속 URL, 계정 권한 범위를 함께 고쳐야 하는 이유다.
(Oracle은 또 다르다. **사용자(계정)가 곧 스키마**라서, 계정을 만들면 같은 이름의 스키마가 생긴다.)

## 4. 계정은 서버 단위, 권한은 데이터베이스·스키마 단위

DB 계정(사용자, role)은 보통 **서버 단위**로 만들고, 어디에 무엇을 할 수 있는지는 데이터베이스·스키마·테이블 단위로 준다.

### 사람이 쓰는 계정과 서비스 계정을 나눈다

| 계정 | 쓰는 쪽 | 권한 |
|---|---|---|
| DDL(소유자) 계정 | 마이그레이션 도구, DBA | 테이블 생성·변경 |
| 서비스 계정 | 애플리케이션 | 자기 스키마에 `SELECT/INSERT/UPDATE/DELETE`만 |
| 조회 계정 | 운영·분석 | `SELECT`만, 필요하면 민감 칼럼 제외 |

애플리케이션이 쓰는 계정에 DDL 권한을 주지 않으면, 애플리케이션이 털려도 테이블을 지우거나 구조를 바꿀 수 없다. 서비스 계정이 **자기 스키마만** 볼 수 있으면 다른 서비스 데이터도 못 읽는다.

```sql
-- MySQL: 서비스 계정은 자기 데이터베이스(=스키마)에 DML만
CREATE USER 'notify_app'@'10.0.%' IDENTIFIED BY '…';
GRANT SELECT, INSERT, UPDATE, DELETE ON app_notify.* TO 'notify_app'@'10.0.%';
```

```sql
-- PostgreSQL: 데이터베이스 접속 + 스키마 사용 + 테이블 DML, 앞으로 만들 테이블까지
GRANT CONNECT ON DATABASE app TO notify_app;
GRANT USAGE ON SCHEMA notify TO notify_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA notify TO notify_app;
ALTER DEFAULT PRIVILEGES FOR ROLE notify_owner IN SCHEMA notify
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO notify_app;
ALTER ROLE notify_app SET search_path = notify;
```

PostgreSQL에서 자주 빠뜨리는 게 `USAGE ON SCHEMA`와 `DEFAULT PRIVILEGES`다. 앞의 것이 없으면 테이블 권한이 있어도 스키마 안을 못 보고, 뒤의 것이 없으면 **나중에 마이그레이션으로 만든 테이블**에 권한이 없다.

### 계정에는 연결 수 상한도 걸린다

DBA는 계정마다 **동시 연결 수 상한**을 둘 수 있다(MySQL `MAX_USER_CONNECTIONS`, PostgreSQL `ALTER ROLE … CONNECTION LIMIT`). 서비스 계정 하나를 여러 서버(Pod)가 같이 쓰면, **모든 서버의 커넥션 풀 합계가 이 상한 안에** 들어와야 한다. 배포 중에 서버가 잠깐 늘어나는 것까지 계산해야 한다. ([Pod가 여러 대일 때 DB 커넥션 풀 크기 정하기](/posts/db-connection-pool-sizing-multi-pod/) 참고)

## 5. 환경마다 DB를 바꿔 붙일 때

로컬, 개발, 테스트(외부 연동 검증용), 운영처럼 환경마다 DB가 다르면, 애플리케이션은 같은 코드로 **접속 대상만 바꿔** 붙어야 한다.

- **스키마·테이블 이름은 코드에 고정하지 않는다.** 환경마다 스키마 이름이 다르면 `@Table(schema=…)`에 박지 말고 접속 URL의 기본 스키마나 `search_path`, Hibernate `default_schema` 설정으로 넘긴다.
- **접속 정보는 환경별 비밀 저장소에서** 읽는다. URL·계정·비밀번호가 함께 바뀌므로 한 묶음으로 관리한다.
- **DDL은 같은 스크립트를 순서대로** 모든 환경에 적용한다. 환경마다 손으로 고치면 "개발에서는 되는데 운영에서는 칼럼이 없다"가 생긴다. 롤백 스크립트도 같이 둔다.
- **계정 권한도 환경마다 같은 모양으로** 받는다. 개발 계정만 DDL 권한이 있으면, 개발에서는 되던 것이 운영에서 권한 오류로 실패한다.

## 예시: 로직 중간에 다른 팀 데이터베이스의 테이블을 조회해야 할 때

서비스가 자기 데이터베이스만 쓰다가, 어떤 로직에서 **다른 팀이 관리하는 데이터베이스의 테이블**을 읽어야 하는 경우가 있다. DBMS에 따라 방법이 달라진다.

- **MySQL**: 데이터베이스가 곧 스키마라서, 같은 서버라면 한 연결에서 `other_db.some_table`처럼 이름을 붙여 바로 조회할 수 있다. 서비스 계정에 그 테이블의 `SELECT` 권한만 받으면 된다. 서버가 다르면 그 서버용 DataSource를 따로 둔다.
- **PostgreSQL**: 연결이 데이터베이스 단위라서, 다른 데이터베이스면 **연결(DataSource)을 따로** 만들어야 한다. 같은 데이터베이스 안의 다른 스키마라면 `other_schema.some_table`로 조회한다.

어느 쪽이든 지킬 것:

- **읽기 전용 권한만** 받는다. 다른 팀 데이터를 우리 서비스가 바꾸면 소유 경계가 무너진다.
- **필요한 테이블·칼럼만** 받는다. `other_db.*` 전체 조회 권한은 과하다.
- DataSource를 따로 두면 **트랜잭션이 따로**다. 우리 쪽 쓰기와 다른 쪽 조회를 한 트랜잭션으로 묶을 수 없다는 걸 전제로 로직을 짠다.
- 다른 팀 테이블 구조가 바뀌면 우리 쿼리가 깨진다. 조회하는 칼럼을 그 팀과 공유해 두거나, 가능하면 그 팀이 제공하는 API·뷰를 쓰는 쪽이 결합이 약하다.

## 흔한 실수

- **MySQL의 "데이터베이스"와 PostgreSQL의 "데이터베이스"를 같은 단위로 생각한다.** PostgreSQL에서 서비스마다 데이터베이스를 나누면 서로 조인할 수 없다.
- **`search_path`를 신경 쓰지 않는다.** `public`에 같은 이름 테이블이 있으면 그쪽을 읽는다.
- **애플리케이션 계정에 DDL·전체 권한을 준다.**
- **PostgreSQL에서 `DEFAULT PRIVILEGES`를 안 준다.** 다음 마이그레이션 테이블에서 권한 오류가 난다.
- **계정 연결 수 상한을 모르고 풀 크기를 정한다.** 배포 중에 연결이 거부된다.

## 정리

> 스키마는 테이블을 묶는 이름공간이고, 데이터베이스는 스키마를 담는 더 큰 단위다. **MySQL은 둘이 같고**(`db.table`로 서로 조회), **PostgreSQL은 데이터베이스 안에 스키마**가 있어 연결은 데이터베이스 단위, 나누기는 보통 스키마 단위로 한다.
> 계정은 서버 단위로 만들고 권한은 데이터베이스·스키마 단위로 준다. 애플리케이션용 서비스 계정에는 자기 스키마의 DML만 주고, 계정 연결 수 상한 안에서 커넥션 풀을 나눈다.
> DB 종류를 바꾸면 이 단위가 바뀌니 DDL·접속 URL·매핑·권한을 함께 고친다.

## 참고

- [MySQL — CREATE DATABASE Statement](https://dev.mysql.com/doc/refman/8.0/en/create-database.html)
- [MySQL — Account Resource Limits](https://dev.mysql.com/doc/refman/8.0/en/user-resources.html)
- [PostgreSQL — Schemas](https://www.postgresql.org/docs/current/ddl-schemas.html)
- [PostgreSQL — ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html)
- [PostgreSQL — Managing Databases](https://www.postgresql.org/docs/current/managing-databases.html)
{% endraw %}
