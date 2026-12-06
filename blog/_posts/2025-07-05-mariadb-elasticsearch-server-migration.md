---
title: "MariaDB와 Elasticsearch를 다른 서버로 옮길 때 — 덤프를 나누는 이유와 스냅샷 복원의 함정"
date: 2025-07-05
categories: [DB]
---
{% raw %}

> 이 글이 답하는 질문: DB와 검색 인덱스를 다른 서버로 옮길 때 무엇을 몇 개로 나눠 어떤 순서로 옮겨야 복원이 실패하지 않고, 이 방식의 한계는 무엇인가?

## 핵심 개념: 실패 지점을 좁히는 단위로 나눈다

| 대상 | 옮기는 단위 | 복원 순서 |
|---|---|---|
| MariaDB | 스키마 / 데이터 / 프로시저·트리거 **3개 덤프** | 스키마 → 데이터 → 프로시저 |
| Elasticsearch | **특정 인덱스만** 스냅샷 | 저장소 등록 → `_restore` |
| 공통 | 데이터 디렉터리를 호스트 볼륨에 마운트 | 컨테이너는 재생성돼도 데이터는 남게 |

```bash
mysqldump -u root -p --no-data --skip-triggers --databases my_service > schema.sql
mysqldump -u root -p --single-transaction --no-create-info --skip-triggers --databases my_service > data.sql
mysqldump -u root -p --no-data --no-create-info --routines --triggers --databases my_service > routine.sql
docker exec -i mariadb sh -c 'mysql -u root -p"$MARIADB_ROOT_PASSWORD"' < ./schema.sql   # data, routine 순으로 반복
```

## 왜 이렇게 하나

**통짜 덤프는 실패 원인을 찾기 어렵다.** 나눠 두면 단계별로 복원하고 실패해도 어느 단계인지 바로 안다. 데이터는 테이블이 있어야 들어가고, 프로시저는 참조하는 테이블·칼럼이 다 들어온 뒤 만드는 게 안전하다.

**옵션 하나하나가 실패를 막는다.**
- mysqldump는 **트리거를 기본으로 함께 덤프**한다. 데이터 덤프에서 `--skip-triggers`로 빼지 않으면 routine.sql과 중복돼 복원이 실패한다.
- `--single-transaction`이 없으면 덤프 중 바뀐 데이터가 테이블마다 다른 시점으로 섞인다(InnoDB).
- 비밀번호를 `-pP@ssw0rd`로 적으면 셸 히스토리·프로세스 목록에 남는다. 물어보게 하거나 권한 600의 옵션 파일을 쓰고, 복원은 컨테이너 안 환경변수를 쓴다.
- `docker exec -i`로 호스트 파일을 표준입력으로 흘리면 컨테이너로 복사하는 단계가 없다.

**ES 스냅샷은 전역 상태를 빼야 한다.** `include_global_state: false`를 켜지 않으면 템플릿·클러스터 설정까지 묶여, 복원 때 대상 서버의 기존 설정을 덮어쓸 수 있다. 막히는 곳도 정해져 있다.
- `fs` 저장소 경로는 `elasticsearch.yml`의 `path.repo`에 등록돼 있어야 한다.
- 같은 이름의 인덱스가 열려 있으면 복원이 거부된다. 지우거나 닫거나 `rename_pattern`으로 다른 이름으로.
- `number_of_shards`처럼 생성 시점 설정은 원본 그대로 복원된다. 새 서버 규모에 맞추려면 reindex로 조정한다.
- 스냅샷을 만든 버전과 복원할 버전의 호환성을 먼저 확인한다.

**이 방식은 다운타임을 전제로 한다.** 덤프 시작부터 복원 완료까지의 변경분은 반영되지 않는다. 무중단 이관이라면 CDC(Debezium + Kafka)로 변경분을 흘리며 병행 기간을 둬야 한다([Kafka Connect와 CDC](/posts/kafka-connect-pipeline/)).

## 예시

실무에서 MariaDB와 Elasticsearch를 기존 서버에서 새 서버로 옮기며 이 절차를 썼다. 덤프를 셋으로 나눠 `scp`로 옮긴 뒤 Docker Compose로 띄운 컨테이너에 순서대로 복원하고, ES는 필요한 월별 인덱스만 스냅샷으로 옮겼다. 정지 시간을 감수할 수 있는 규모였기에 가능한 방식이었다.

## 요약

- MariaDB는 스키마·데이터·프로시저로 나눠 덤프하고 그 순서로 복원한다. 트리거 중복과 시점 일관성 옵션을 챙긴다.
- ES는 특정 인덱스만 `include_global_state: false`로 스냅샷하고, `path.repo`·이름 충돌·샤드 설정·버전을 확인한다.
- 일괄 이관은 다운타임 전제다. 무중단이면 CDC가 필요하다.

관련 글: [레거시 WAS를 Docker로 옮길 때](/posts/legacy-was-nginx-docker-migration/)
{% endraw %}
