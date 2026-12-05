---
title: "Pod가 여러 대일 때 DB 커넥션 풀 크기 정하기 — 풀 크기 × Pod 수가 DB 한도를 넘지 않게"
date: 2026-11-28 10:00:00 +0900
categories: [DB]
---
{% raw %}

Spring Boot는 HikariCP를 기본 커넥션 풀로 쓰고, 풀 크기(`maximumPoolSize`) 기본값은 **10**이다.
서버가 한 대일 때는 이 값을 건드릴 일이 거의 없다. 그런데 쿠버네티스에서 같은 애플리케이션을 Pod 여러 대로 띄우고,
API · 워커 · 스케줄러처럼 서비스가 나뉘면 이야기가 달라진다. **풀은 Pod마다 따로** 만들어지기 때문이다.

```
api       Pod 3대 × 풀 10 = 30
worker    Pod 2대 × 풀 10 = 20
scheduler Pod 1대 × 풀 10 = 10
                          ----
                           60개
```

DB가 이 계정에 허용하는 연결이 40개라면, 마지막에 뜬 Pod는 연결을 못 받는다. 이 글은 **DB 한도 안에서 서비스별 풀 크기를 나누는 방법**과,
"풀을 줄여도 괜찮은가"를 판단하는 기준을 정리한다.

> 글에 나오는 서비스 이름·Pod 수·한도 값은 모두 설명을 위한 예시다. 예시는 PostgreSQL 기준이다.

## 커넥션 풀이 하는 일

DB 연결 하나를 새로 맺으려면 TCP 연결, TLS, 인증, DB 쪽 세션(PostgreSQL은 프로세스 하나) 생성까지 거쳐야 한다. 요청마다 이걸 하면 느리다.
커넥션 풀은 연결을 **미리 만들어 두고 빌려주고 돌려받는다.**

- 애플리케이션 스레드는 `getConnection()`으로 연결을 빌리고, 트랜잭션이 끝나면 돌려준다.
- 빌릴 연결이 없으면 `connectionTimeout`(Hikari 기본 30초) 동안 **기다린다.** 그래도 없으면 예외가 난다.
- 풀은 `maximumPoolSize`보다 많은 연결을 만들지 않는다. 즉 **풀 크기 = 이 Pod가 DB에 거는 최대 연결 수**다.

중요한 건 두 번째 줄이다. 풀이 작다고 요청이 바로 실패하지는 않는다. **잠깐 기다릴 뿐**이다. 풀 크기를 줄이는 것이 생각보다 덜 위험한 이유이기도 하다.

## DB 쪽 한도는 두 단계다

| 한도 | PostgreSQL | 넘으면 |
|---|---|---|
| 서버 전체 | `max_connections` (관리자용 예약분 `superuser_reserved_connections` 포함) | `FATAL: sorry, too many clients already` |
| 계정(role)별 | `ALTER ROLE app_user CONNECTION LIMIT 40` | `FATAL: too many connections for role "app_user"` |

- 관리형 DB(RDS 등)는 인스턴스 메모리에 따라 `max_connections` 기본값이 정해진다. 같은 DB를 다른 서비스와 같이 쓰면 그중 **우리 몫**만 쓸 수 있다.
- DBA가 계정별 한도를 걸어 두는 경우가 많다. 한 서비스가 연결을 다 가져가 다른 서비스까지 멈추는 걸 막기 위해서다.
- 연결을 못 받으면 애플리케이션은 기동 중 커넥션 풀 초기화에 실패하거나, 실행 중에 새 연결을 만들려다 예외가 난다. **새로 뜬 Pod가 기존 Pod 때문에 죽는** 모양이 된다.

## 기본 공식

```
Σ (서비스별 최대 Pod 수 × 서비스별 maximumPoolSize) + 여유분 ≤ DB 계정 한도
```

여기서 놓치기 쉬운 게 "최대 Pod 수"와 "여유분"이다.

### 최대 Pod 수: 평소 대수가 아니다

- **롤링 배포**: 쿠버네티스 Deployment는 기본으로 `maxSurge: 25%`다. replica 3이면 배포 중에 새 Pod 1대가 먼저 뜨고, 잠깐 **4대**가 같이 돈다. 새 Pod도 기동하자마자 풀을 채운다.
- **오토스케일링(HPA)**: 지금 3대여도 최대 6대까지 늘어날 수 있다면 6대로 계산해야 한다.
- **서비스가 동시에 배포되는 경우**: api와 worker를 같은 릴리스로 함께 배포하면 둘의 surge가 겹친다.

### 여유분: 애플리케이션 말고도 연결하는 쪽이 있다

- 운영자가 DB 클라이언트로 붙는 연결, 장애 대응 중 수동 쿼리
- 배포 시 실행되는 마이그레이션 도구(Flyway 등)
- 모니터링 에이전트, 배치성 스크립트

### 계산 예시

DB 계정 한도 40, 운영 여유분 5 → 애플리케이션 몫 35라고 하자.

| 서비스 | 평소 Pod | 배포 중 최대 | 풀 크기 | 최대 연결 |
|---|---|---|---|---|
| api | 3 | 4 | 5 | 20 |
| worker | 2 | 3 | 3 | 9 |
| scheduler | 1 | 2 | 2 | 4 |
| 합계 | | | | **33 ≤ 35** |

기본값 10을 그대로 두면 배포 중 최대 90개가 된다. 서비스별로 **필요한 만큼만** 나눠 줘야 한다.
그럼 "api 풀 5개로 충분한가?"를 판단할 기준이 필요하다.

## 풀은 크다고 빨라지지 않는다

DB가 실제로 동시에 처리할 수 있는 쿼리 수는 DB 서버의 CPU 코어 수와 디스크에 묶여 있다. 연결을 100개 열어도 코어가 8개면 나머지는 DB 안에서 기다린다.
기다리는 위치가 애플리케이션의 풀에서 DB 내부로 바뀔 뿐이고, DB 쪽 대기는 컨텍스트 스위칭과 락 경합 때문에 오히려 더 비싸다.
HikariCP 문서가 "풀은 생각보다 훨씬 작아야 한다"고 하면서 출발점으로 `코어 수 × 2 + 유효 디스크 수`를 제시하는 이유다.

애플리케이션 쪽에서 필요한 연결 수는 **리틀의 법칙**으로 어림할 수 있다.

```
평균 동시 사용 연결 수 = 초당 요청 수 × 요청 하나가 연결을 잡고 있는 평균 시간
```

- 초당 200건 × 연결 점유 10ms = 평균 **2개**. 순간 몰림을 감안해도 Pod당 5개면 넉넉하다.
- 같은 초당 200건인데 점유 시간이 500ms라면 평균 **100개**가 필요하다. 풀을 키워서 해결할 수 있는 숫자가 아니다.

결국 풀 크기를 결정하는 건 요청 수보다 **연결을 얼마나 오래 잡고 있느냐**다. 트랜잭션 안에서 외부 API를 호출하면 그 시간 동안 연결을 놓지 않는다.
이 부분은 [외부 API 호출을 DB 트랜잭션 밖으로 빼는 이유](/posts/external-api-call-outside-transaction/)에서 따로 정리했다.

## 서비스 성격별로 다르게 잡는다

### API 서버: 스레드 수와 풀 크기는 다르다

Tomcat 요청 스레드는 기본 200개인데 풀은 5개라면, 200개 스레드가 5개 연결을 나눠 쓴다. DB를 쓰지 않는 요청도 많고, 쓰는 요청도 연결을 짧게 잡으면 문제가 없다.
연결 대기 시간이 길어지는지는 아래 "모니터링"의 `pending` 지표로 확인한다.

### 큐 워커: 동시 처리 수를 본다

메시지를 동시에 20개 처리하는 워커라면 "풀도 20이어야 하나?"라는 질문이 나온다. 답은 **메시지 처리 시간 중 DB를 쓰는 비율**에 달려 있다.

- 메시지 하나 처리에 200ms, 그중 DB 조회가 10ms → 동시 20개 × (10/200) = 평균 1개. 풀 3~5개로 충분하다.
- 처리 전체를 트랜잭션으로 감쌌다면 → 20개 내내 연결을 잡는다. 풀 20이 필요하고, 그만큼 DB 한도를 먹는다.

워커는 처리 로직에서 **DB 구간을 짧게 끊는 게** 풀 크기를 줄이는 가장 확실한 방법이다.

### 스케줄러: 작게, 하지만 1은 피한다

스케줄러는 보통 동시에 도는 작업이 적다. 다만 풀을 1로 두면 작업 하나가 연결을 잡고 있는 동안 다른 작업은 무조건 기다린다. 헬스 체크(Actuator의 DB 헬스 인디케이터)도 연결을 하나 빌린다는 점을 생각하면 최소 2는 둔다.

## 풀 데드락: 한 스레드가 연결을 두 개 원할 때

풀이 작을 때만 드러나는 함정이 있다. **한 스레드가 연결 하나를 잡은 채로 연결을 하나 더 빌리려는** 경우다.

```java
@Transactional
public void process() {
    repository.save(...);          // 연결 1 사용 중
    auditService.write(...);       // REQUIRES_NEW → 연결 2를 새로 빌림
}
```

`REQUIRES_NEW`는 바깥 트랜잭션을 잠시 멈추고 **새 연결**로 새 트랜잭션을 연다. 풀이 4개이고 스레드 4개가 동시에 `process()`에 들어오면,
4개 스레드가 연결을 하나씩 잡은 채로 두 번째 연결을 기다린다. 아무도 돌려주지 않으니 `connectionTimeout`이 지날 때까지 전부 멈춘다.

HikariCP 문서는 이 경우의 최소 풀 크기를 다음처럼 계산한다.

```
풀 크기 ≥ 동시 스레드 수 × (스레드 하나가 동시에 잡는 최대 연결 수 − 1) + 1
```

풀을 줄이기 전에 `REQUIRES_NEW`, 트랜잭션 안에서 다른 DataSource 호출처럼 **연결을 겹쳐 잡는 코드**가 있는지 먼저 확인한다.

## 설정

풀 크기는 서비스와 환경마다 다르니 **환경변수로 주입**하고, Deployment마다 값을 다르게 둔다.

```yaml
spring:
  datasource:
    hikari:
      pool-name: order-api-pool
      maximum-pool-size: ${DB_POOL_MAX_SIZE:5}
      minimum-idle: ${DB_POOL_MAX_SIZE:5}   # 고정 크기 풀
      connection-timeout: 3000              # 3초 기다려도 없으면 실패
      max-lifetime: 1500000                 # 25분, DB·네트워크 장비의 유휴 끊김보다 짧게
      keepalive-time: 300000                # 5분마다 유휴 연결 확인
      data-source-properties:
        ApplicationName: order-api          # DB에서 어느 서비스 연결인지 보이게
```

- **`minimum-idle`을 줄여도 한도 계산은 바뀌지 않는다.** 바쁠 때는 결국 `maximum-pool-size`까지 늘어나기 때문이다. HikariCP도 `minimum-idle`을 따로 두지 말고 고정 크기 풀을 권한다.
- **`connection-timeout` 기본 30초는 길다.** 풀이 바닥났을 때 요청이 30초씩 붙잡혀 있으면 앞단 타임아웃이 먼저 터지고, 원인이 풀이라는 게 잘 안 보인다. 몇 초 안에 실패하게 두고 지표로 잡는 편이 낫다.
- **`max-lifetime`** 은 DB나 중간 장비(로드밸런서, NAT)가 유휴 연결을 끊는 시간보다 짧게 둔다. 그래야 끊긴 연결을 빌려주는 일이 줄어든다.

## 모니터링: 줄였으면 확인한다

애플리케이션 쪽 (Actuator + Micrometer):

| 지표 | 의미 | 볼 것 |
|---|---|---|
| `hikaricp_connections_active` | 지금 빌려 간 연결 | 최대치가 풀 크기에 자주 닿는가 |
| `hikaricp_connections_pending` | 연결을 기다리는 스레드 | 0이 아닌 시간이 길어지는가 |
| `hikaricp_connections_timeout_total` | 기다리다 실패한 횟수 | 0이어야 한다 |
| `hikaricp_connections_usage_seconds` | 연결을 잡고 있던 시간 | 특정 구간이 길게 잡는가 |

DB 쪽:

```sql
SELECT application_name, state, count(*)
FROM pg_stat_activity
WHERE usename = 'app_user'
GROUP BY application_name, state
ORDER BY count(*) DESC;
```

`ApplicationName`을 서비스마다 다르게 넣어 두면 **어느 서비스가 연결을 몇 개 쓰는지**가 바로 보인다. `idle in transaction`이 많다면 트랜잭션을 열어 둔 채 다른 일을 하는 코드가 있다는 신호다.

## 한도가 정말 모자랄 때

- **연결 점유 시간부터 줄인다.** 트랜잭션 범위, 외부 호출 위치, N+1 쿼리, 느린 쿼리. 대부분은 여기서 해결된다.
- **커넥션 프록시를 둔다.** PgBouncer, RDS Proxy처럼 애플리케이션과 DB 사이에서 연결을 모아 주는 계층이다. 애플리케이션 연결 수천 개를 DB 연결 수십 개로 줄일 수 있다. 다만 트랜잭션 단위로 연결을 돌려 쓰는 모드에서는 세션 상태(서버 측 prepared statement, `SET` 설정, 세션 락)를 쓰는 코드와 충돌할 수 있어서 드라이버 설정을 같이 봐야 한다.
- **한도 상향을 요청한다.** DB 메모리와 다른 서비스 몫을 같이 따져야 하니, 위의 계산표와 지표를 근거로 요청한다.

## 예시: 계정 상한이 기본 풀 하나 크기였을 때

역할별로 Deployment를 나눈 신규 서비스(외부 API, 내부 발송, 큐 워커)에서, 처음 받은 DB 계정의 연결 상한이 **HikariCP 기본 풀 하나 크기**밖에 되지 않았다. 모든 Pod가 기본값으로 뜨면 그것만으로 상한을 몇 배 넘는 상황이었다.
인프라팀·DBA와 협의해 계정 상한을 올리는 것으로 정리한 뒤, 요청을 받는 API는 크게, 큐 워커는 작게 최대 풀을 나눴다. 최소 풀은 평소 유휴 연결을 줄이려고 작게 두었지만, 위에서 말했듯 한도 계산은 **최대 풀 기준**으로 했다. 그리고 **롤링 배포로 Pod가 잠깐 늘어나는 순간의 합계**까지 상한 안에 들어오는지 계산해 맞췄다.

## 흔한 실수

- **풀 크기를 기본값 10으로 둔 채 Pod 수만 늘린다.** 스케일 아웃 순간 DB 한도에 부딪힌다.
- **평소 Pod 수로 계산한다.** 롤링 배포의 surge, HPA 최대치, 동시 배포를 빼먹는다. 장애는 보통 배포 중에 난다.
- **"느리니까 풀을 키운다."** DB가 병목이면 풀을 키울수록 DB 안 대기가 늘고 더 느려진다. 점유 시간과 DB CPU를 먼저 본다.
- **`REQUIRES_NEW`가 있는 코드에서 풀을 줄인다.** 풀 데드락으로 멈춘다.
- **여러 서비스가 같은 `ApplicationName`(또는 이름 없음)을 쓴다.** 연결이 모자랄 때 누가 쓰고 있는지 알 수 없다.

## 정리

> 커넥션 풀은 Pod마다 따로 만들어지므로, DB 한도는 **서비스별 (최대 Pod 수 × 풀 크기)의 합 + 운영 여유분**으로 나눠야 한다. 최대 Pod 수에는 롤링 배포의 surge와 오토스케일링 최대치가 들어간다.
> 풀 크기는 요청 수가 아니라 **연결을 잡고 있는 시간**이 결정한다. 트랜잭션을 짧게 끊으면 작은 풀로도 충분하고, 줄인 뒤에는 `pending`·`timeout` 지표와 `pg_stat_activity`로 확인한다.

## 참고

- [HikariCP — About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
- [HikariCP — Configuration](https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby)
- [PostgreSQL — Connections and Authentication (max_connections)](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [PostgreSQL — ALTER ROLE (CONNECTION LIMIT)](https://www.postgresql.org/docs/current/sql-alterrole.html)
- [Kubernetes — Deployment rolling update (maxSurge)](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-update-deployment)
{% endraw %}
