---
title: "JVM 메모리 구조로 에러 읽기 — StackOverflowError, OutOfMemoryError, 컨테이너 OOMKilled"
date: 2026-07-27
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: JVM 메모리 영역은 어떻게 나뉘고, 에러 메시지에 적힌 영역 이름만으로 원인을 어떻게 좁히나?
>
> **한 줄 답:** Heap·Metaspace는 공유, Stack은 스레드별이다. **에러 메시지 뒤의 영역 이름이 곧 조사 방향**이고, 컨테이너에서는 Heap 밖 메모리 때문에 에러 없이 OOMKilled될 수 있다.

## 핵심 개념

| 영역 | 범위 | 담는 것 |
|---|---|---|
| Heap | 공유 | `new`로 만든 객체(Young → Old), static 변수, 문자열 상수 풀. GC 대상 |
| Metaspace | 공유(네이티브 메모리) | 클래스 메타데이터. Java 8부터 고정 크기 PermGen을 대체 |
| Stack | 스레드별 | 메서드 호출마다 프레임(지역 변수·매개변수) |
| PC Register / Native Stack | 스레드별 | 실행 중인 명령 주소 / JNI 호출 |

| 메시지 | 원인 방향 |
|---|---|
| `StackOverflowError` | 거의 항상 **종료 조건이 잘못된 재귀** |
| `OOM: Java heap space` | 참조가 남은 누수 또는 `-Xmx` 부족 → **힙 덤프** |
| `OOM: Metaspace` | 동적 클래스 생성 남용, 클래스로더 누수 |
| `OOM: GC overhead limit exceeded` | heap space의 전조 |
| `OOM: unable to create native thread` | Heap이 아니라 OS 스레드 한도 |

## 왜 그런가

- **`-Xss`나 `-Xmx`를 늘리는 건 증상만 늦춘다.** 재귀나 누수가 원인이면 더 늦게 터질 뿐이다. 먼저 스택 트레이스와 힙 덤프로 무엇이 반복되고 무엇이 살아 있는지 본다.
- **Metaspace는 늘어나지만 누수는 그대로다.** PermGen 시절의 `OOM: PermGen`이 `OOM: Metaspace`로 이름만 바뀌어 재발한다.
- **컨테이너는 Heap 밖까지 센다.** Metaspace·스레드 스택·Direct 버퍼·코드 캐시는 Heap 밖이다. 한도 1GB에 `-Xmx1g`면 JVM이 OOM을 남기기 전에 쿠버네티스가 OOMKilled로 죽인다. 로그에 OOM이 없는데 Pod가 재시작됐다면 이 경우다.
- **그래서 `-XX:MaxRAMPercentage=70~75`로 Heap을 한도의 일부로 잡고**, `-XX:+HeapDumpOnOutOfMemoryError`를 켜 둔다.

## 요약

- Heap·Metaspace는 공유, Stack·PC는 스레드별.
- OOM은 뒤의 문구가 조사 방향이다. 늘리기 전에 덤프부터.
- 컨테이너에선 `MaxRAMPercentage`로 Heap 밖 여유를 둔다.

관련 글: [long과 Long은 무엇이 다른가](/posts/java-primitive-wrapper-value-reference/) · [NHN Forward 22 후기](/posts/nhn-forward-22-review/)
{% endraw %}
