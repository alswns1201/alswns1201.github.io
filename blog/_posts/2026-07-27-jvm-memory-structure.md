---
title: "JVM 메모리 구조로 에러 읽기 — StackOverflowError, OutOfMemoryError, 컨테이너 OOMKilled"
date: 2026-07-27
categories: [Java/Spring]
---
{% raw %}

> 이 글이 답하는 질문: JVM 메모리 영역은 어떻게 나뉘고, 에러 메시지에 적힌 영역 이름만으로 원인을 어떻게 좁히나?

## 핵심 개념: 공유 영역과 스레드별 영역

| 영역 | 범위 | 담는 것 |
|---|---|---|
| **Heap** | 공유 | `new`로 만든 객체. Young(Eden, Survivor) → 살아남으면 Old. GC 대상. static 변수·문자열 상수 풀도 여기 |
| **Metaspace** | 공유(네이티브 메모리) | 클래스 메타데이터. Java 8부터 고정 크기 PermGen을 대체 |
| **Stack** | 스레드별 | 메서드 호출마다 프레임(지역 변수·매개변수·중간값) |
| PC Register | 스레드별 | 지금 실행 중인 명령 주소(컨텍스트 스위칭 후 이어 가려고) |
| Native Method Stack | 스레드별 | JNI 등 네이티브 호출 |

PermGen은 `-XX:MaxPermSize`로 고정이라 프록시·스크립트 엔진처럼 클래스를 많이 만들면 자주 찼다. Metaspace는 OS가 허용하는 만큼 늘지만, 클래스로더 누수가 있으면 `OutOfMemoryError: Metaspace`로 형태만 바뀌어 재발한다.

## 왜 메시지가 곧 진단 지점인가

| 메시지 | 원인 방향 | 먼저 할 일 |
|---|---|---|
| `StackOverflowError` | 스레드 스택(`-Xss`) 초과. 거의 항상 **종료 조건이 잘못된 재귀** | 같은 메서드가 반복되는 트레이스 확인. `-Xss` 증가는 증상만 늦추고 스레드당 메모리를 키운다 |
| `OOM: Java heap space` | 누수(참조가 남아 GC 불가) 또는 `-Xmx` 부족 | **힙 덤프**로 무엇이 많이 살아 있나 확인. 누수에 `-Xmx`를 늘리면 늦게 터질 뿐 |
| `OOM: Metaspace` | 동적 클래스 생성 남용, 클래스로더 누수 | 클래스 로딩 수 추이 |
| `OOM: GC overhead limit exceeded` | GC에 98% 이상 쓰고 2% 미만 회수 | heap space의 **전조**로 본다 |
| `OOM: unable to create native thread` | Heap이 아니라 OS 스레드 한도·스택 메모리 | 스레드 수 |

**컨테이너에서는 에러도 없이 죽는다.** Metaspace·스레드 스택·Direct 버퍼·JIT 코드 캐시는 모두 **Heap 밖**이다. 컨테이너 한도 1GB에 `-Xmx1g`를 주면 Heap 밖까지 합쳐 한도를 넘는 순간, JVM이 OOM을 남기기 전에 쿠버네티스가 **OOMKilled**로 죽인다. 로그에 OOM이 없는데 Pod가 재시작됐다면 이 경우다. 고정 `-Xmx` 대신 `-XX:MaxRAMPercentage=70~75`로 Heap을 한도의 일부로 잡는다. 원인 분석을 위해 `-XX:+HeapDumpOnOutOfMemoryError`를 켜 둔다.

## 요약

- Heap·Metaspace는 공유, Stack·PC는 스레드별이다. PermGen은 Metaspace로 바뀌었다.
- `StackOverflowError`는 재귀, OOM은 뒤의 문구(heap space/Metaspace/GC overhead/native thread)가 조사 방향이다.
- 컨테이너에선 Heap 밖 메모리까지 한도에 들어가니 `MaxRAMPercentage`로 여유를 둔다.

관련 글: [long과 Long은 무엇이 다른가](/posts/java-primitive-wrapper-value-reference/) · [NHN Forward 22 후기](/posts/nhn-forward-22-review/)
{% endraw %}
