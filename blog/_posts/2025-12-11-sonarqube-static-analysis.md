---
title: "코드 리뷰가 있는데 SonarQube는 왜 따로 두나 — 정적 분석의 역할과 Quality Gate"
date: 2025-12-11
categories: [인프라]
---
{% raw %}

> 이 글이 답하는 질문: IDE 린트와 사람의 코드 리뷰가 있는데도 SonarQube 같은 정적 분석 서버를 두는 이유는 무엇이고, 어떻게 써야 효과가 나나?

## 핵심 개념: 질문이 다르다

| | 묻는 것 | 범위 |
|---|---|---|
| IDE 플러그인(SonarLint) | "지금 이 파일이 괜찮은가" | 열어 둔 파일, 즉시 피드백 |
| SonarQube 서버 | "이 프로젝트가 시간이 갈수록 건강해지고 있나" | 프로젝트 전체, 추이, 신규 이슈, 품질 게이트 |
| 코드 리뷰(사람) | "요구사항·설계·팀 컨벤션에 맞나" | 맥락이 필요한 판단 |

정적 분석은 **패턴으로 감지되는 문제**(null 체크 누락, 미사용 코드, 지나친 복잡도, SQL 문자열 조합 같은 보안 패턴)에 강하고, **맥락이 필요한 판단**은 못 한다. 그래서 리뷰를 대체하는 게 아니라, 리뷰어가 "이 변수 안 쓰네요" 같은 기계적 지적에 시간을 쓰지 않고 설계에 집중하게 해 준다.

## 왜 CI에 묶어야 하나

로컬에서 가끔 돌리는 건 **확인용**이고, CI에서 Quality Gate를 통과해야 머지되게 막는 건 **강제**다. "SonarQube 확인했어?"를 사람이 매번 묻는 방식은 오래가지 못한다. 기준을 실제로 지키게 하는 건 머지를 막는 구조다.

로컬에서 붙여 보는 건 간단하다.

```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:community   # 초기 계정 admin/admin
./gradlew sonar -Dsonar.projectKey=myapp -Dsonar.host.url=http://localhost:9000 -Dsonar.token=<토큰>
```

`build.gradle`에 `org.sonarqube` 플러그인을 추가하고 프로젝트 토큰을 발급받으면 된다(예전 버전은 `sonar.login`). 브랜치·PR 단위 분석은 Developer 에디션 이상이라, Community 에디션은 기본 브랜치 하나만 분석한다는 점도 도입 전에 확인한다.

## 요약

- IDE는 지금 이 파일, SonarQube는 프로젝트 전체와 추이, 리뷰는 맥락을 본다.
- 정적 분석은 패턴 문제를 걸러 리뷰어가 설계에 집중하게 한다.
- 효과는 CI Quality Gate로 머지를 막을 때 나온다.

관련 글: [Spring 테스트는 어느 계층에서 무엇을 확인하나](/posts/spring-test-layers/)
{% endraw %}
