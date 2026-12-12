---
title: "@Scheduled로 안 되는 스케줄링은 언제인가 — Quartz의 동적 Job 관리와 운영 함정"
date: 2025-10-04
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: `@Scheduled`와 Quartz는 무엇으로 고르고, Quartz를 쓰면 misfire·클러스터·상태 저장을 어떻게 설계해야 하나?
>
> **한 줄 답:** 스케줄이 코드에 고정이면 `@Scheduled`, **런타임에 Job을 등록·삭제·조회**해야 하면 Quartz. Quartz를 쓰면 misfire 정책, JobStore, 상태 저장 위치를 직접 정해야 한다.

## 핵심 개념

| | `@Scheduled` | Quartz |
|---|---|---|
| 스케줄 위치 | 코드(바꾸려면 재시작) | 런타임 데이터(API로 관리) |
| 여러 서버 | 각자 실행 → ShedLock 등 별도 도구 | `JDBCJobStore` 클러스터 모드로 DB 락 |
| 맞는 곳 | "매일 2시에 배치 하나" | 사용자가 주기를 정하는 알림, 반복 횟수·상태 추적 |

Quartz는 Job 클래스(실행 방법)와 `JobDataMap`(실행 조건)을 나눠, 같은 Job을 인스턴스마다 다른 주기로 돌린다.

## 왜 그런가

- **misfire 정책을 안 정하면** 서버가 멈춘 동안 놓친 트리거를 재시작 직후 몰아서 실행할 수 있다. 즉시 한 번 실행할지 건너뛸지 Job 성격에 맞게 고른다.
- **`RAMJobStore`는 재시작하면 Job이 사라지고 여러 대면 중복 실행된다.** 영속·단일 실행이 필요하면 `JDBCJobStore` 클러스터.
- **`JobDataMap`에 상태를 두는 건 트레이드오프다.** 간단하지만 직렬화돼 JobStore에 저장되니, 자주 바뀌거나 조회가 많은 상태는 별도 테이블에 두고 Quartz는 트리거만 맡긴다.
- **스케줄러가 한 번만 돌려도 작업은 멱등해야 한다.** 재시도·배포 중 겹침은 남는다([배치 중복 방지](/posts/batch-multi-instance-idempotency/)).

## 직접 해 본 것

- **상황:** Job을 API로 등록·조회·삭제하고 남은 실행 횟수를 보여 주는 타이머 기능을 만들었다.
- **판단:** 총·남은 횟수를 `JobDataMap`에 담고 `TriggerListener.triggerFired()`에서 매번 줄였다.
- **배운 것:** 동작은 단순했지만 상태가 JobStore에 직렬화된다는 걸 알고 나서, 조회가 많아지면 상태를 테이블로 빼야 한다는 기준을 세웠다.

## 요약

- 고정 스케줄은 `@Scheduled`, 런타임 관리가 필요하면 Quartz.
- Quartz는 misfire, `JDBCJobStore` 클러스터, 상태 저장 위치를 설계한다.
- 스케줄러와 별개로 작업 자체는 멱등하게.

관련 글: [오래된 데이터를 지우는 배치를 왜 Airflow로 돌리나](/posts/airflow-data-retention-delete/)
{% endraw %}
