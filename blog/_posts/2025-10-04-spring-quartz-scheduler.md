---
title: "@Scheduled로 안 되는 스케줄링은 언제인가 — Quartz의 동적 Job 관리와 운영 함정"
date: 2025-10-04
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: `@Scheduled`와 Quartz는 무엇으로 고르고, Quartz를 쓰면 misfire·클러스터·상태 저장을 어떻게 설계해야 하나?

## 핵심 개념: Job이 코드 배포에 묶여 있나, 런타임에 관리되나

스케줄러는 "**언제**", 배치는 "**무엇을 어떻게**"를 다룬다. "매일 2시에 전체 회원 분석"은 둘이 결합된 요구다.

| | `@Scheduled` | Quartz |
|---|---|---|
| 스케줄 위치 | 코드(설정값으로 빼도 바꾸려면 재시작) | 런타임 데이터(API로 등록·삭제·조회) |
| 여러 서버 | 각자 실행 → ShedLock 등 별도 도구 | `JDBCJobStore` 클러스터 모드로 DB 락 |
| 맞는 곳 | "매일 2시에 배치 하나" | 사용자가 알림 주기를 직접 정하는 기능, 반복 횟수·상태 추적 |

Quartz에서는 Job 클래스(실행 방법)와 `JobDataMap`(실행 조건)을 나눠, 같은 Job을 인스턴스마다 다른 주기·횟수로 돌린다. `JobKey("sendEmail", "dailyJobs")`의 group으로 묶어 두면 Job이 늘었을 때 `GroupMatcher`로 그룹 단위 조회·삭제가 된다.

## 왜 운영에서 막히나

**misfire 정책을 정하지 않으면** 서버가 멈춘 동안 놓친 트리거를 재시작 직후 한꺼번에 실행할 수 있다. 놓친 건 즉시 한 번 실행할지 건너뛸지 Job 성격에 맞게 고른다.

**`RAMJobStore`는 재시작하면 Job이 사라지고, 여러 대면 중복 실행된다.** 영속·단일 실행이 필요하면 `JDBCJobStore` 클러스터 모드를 켠다.

**상태를 `JobDataMap`에 들고 다니는 건 트레이드오프다.** 남은 실행 횟수를 API로 보여 주려고 `TimerInfo`(총 횟수·남은 횟수·간격)를 `JobDataMap`에 담고 `TriggerListener.triggerFired()`에서 매번 줄여 갱신하는 방식은 간단하다. 하지만 `JobDataMap`은 직렬화돼 JobStore에 저장되므로 상태가 크거나 자주 바뀌면 비용이 커진다. 이력을 자주 조회해야 하면 상태는 별도 테이블에 두고 Quartz는 트리거만 맡긴다.

**어느 쪽이든 여러 번 실행돼도 결과가 같아야 한다.** 스케줄러가 한 번만 돌리게 해도 재시도·배포 중 겹침은 남는다([배치 중복 방지](/posts/batch-multi-instance-idempotency/)).

## 예시

Job을 API로 등록·조회·삭제하고 남은 실행 횟수를 보여 주는 타이머 기능을 Quartz로 만들며, `TimerInfo`를 `JobDataMap`에 담고 `TriggerListener`로 남은 횟수를 갱신하는 구조를 썼다. 그 과정에서 위의 misfire·JobStore·상태 저장 트레이드오프를 정리했다.

## 요약

- 스케줄이 고정이면 `@Scheduled`, Job을 런타임에 동적으로 관리해야 하면 Quartz.
- Quartz는 misfire 정책, `JDBCJobStore` 클러스터, 상태 저장 위치를 직접 설계해야 한다.
- 스케줄러와 별개로 작업 자체는 멱등하게 만든다.

관련 글: [오래된 데이터를 지우는 배치를 왜 Airflow로 돌리나](/posts/airflow-data-retention-delete/)
{% endraw %}
