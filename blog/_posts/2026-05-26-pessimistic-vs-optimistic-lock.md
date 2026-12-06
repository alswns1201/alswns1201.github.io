---
title: "비관적 락과 낙관적 락은 무엇으로 고르나 — '좋아요' 카운트를 세 가지로 구현해 보기"
date: 2026-05-26
categories: [락]
---
{% raw %}

> 이 글이 답하는 질문: 같은 행을 여러 트랜잭션이 동시에 고칠 때 원자적 UPDATE, `SELECT FOR UPDATE`, `@Version` 중 무엇을 쓰고, 각각 무엇을 치르나?

## 핵심 개념: 충돌이 잦다고 가정하나

| 방식 | 잠그는 시점 | 맞는 곳 | 치르는 것 |
|---|---|---|---|
| **원자적 UPDATE** `SET cnt = cnt + 1` | UPDATE 실행 시 행 잠금 | 로직 없는 단순 증감 | 거의 없음 |
| **`SELECT … FOR UPDATE`** | 조회 시점부터 커밋까지 | 읽은 값으로 조건부 로직 후 저장 | 대기, 데드락 위험 |
| **낙관적 락** `@Version` | 잠그지 않고 커밋 때 버전 비교 | 충돌이 드문 리소스(내 프로필 수정) | 충돌 시 예외 → **재시도 구현** |

```java
int updated = likeCountRepository.increase(articleId);        // UPDATE ... SET like_count = like_count + 1
if (updated == 0) likeCountRepository.save(ArticleLikeCount.init(articleId, 1L));   // 첫 요청이면 INSERT
```

낙관적 락은 `UPDATE … WHERE version = 1`로 저장하고, 그사이 누가 먼저 커밋했으면 영향받은 행이 0이라 `OptimisticLockException`이 난다.

## 왜 이렇게 고르나

**낙관적 락은 재시도 없이는 반쪽이다.** 위 코드는 충돌을 감지만 하고, 그대로면 사용자에게 에러를 보여 준다. 그리고 재시도는 **트랜잭션 바깥, 다른 빈**에서 감싸야 한다.

```java
@Retryable(retryFor = ObjectOptimisticLockingFailureException.class,
           maxAttempts = 3, backoff = @Backoff(delay = 50, random = true))
public void likeWithRetry(Long articleId, Long userId) {
    articleLikeService.likeOptimisticLock(articleId, userId);   // 다른 빈 → 시도마다 새 트랜잭션
}
```

트랜잭션 안에서 재시도하면 이미 실패한 트랜잭션에서 옛 버전을 다시 읽고, 같은 클래스 안에서 부르면 `@Transactional`이 안 걸린다([Spring 프록시](/posts/spring-proxy-aop/)). 그래서 낙관적 락의 실제 비용은 "버전 칼럼 하나"가 아니라 재시도까지 포함한 구현 복잡도다.

**핫 로우에는 낙관적 락이 더 나쁘다.** '좋아요'처럼 많은 트랜잭션이 한 행을 두드리면 재시도가 계속 실패하며 쌓이는 **재시도 폭풍**이 생겨, 기다리는 비관적 락보다 처리량이 떨어진다. 반대로 충돌이 드문 곳에서는 잠금 대기 없는 낙관적 락이 가볍다.

**`FOR UPDATE`로 여러 행을 잠그면 순서를 고정한다.** A가 행 1 → 2, B가 행 2 → 1 순으로 잠그면 서로를 기다리는 데드락이다. 항상 ID가 작은 행부터처럼 순서를 정한다. MySQL에서는 범위 조건이면 갭 락까지 걸릴 수 있다([MySQL과 PostgreSQL 차이](/posts/mysql-vs-postgresql/)).

## 요약

- 단순 증감은 원자적 UPDATE, 읽고 판단해서 쓰면 `FOR UPDATE`, 충돌이 드물면 낙관적 락.
- 낙관적 락은 다른 빈에서 새 트랜잭션으로 재시도해야 완성되고, 핫 로우에서는 재시도 폭풍이 난다.
- 여러 행을 잠글 땐 잠금 순서를 고정해 데드락을 막는다.

관련 글: [Redisson으로 분산 락 다루기](/posts/redisson-distributed-lock/) · [PK는 무엇으로 만들까](/posts/id-strategy/)
{% endraw %}
