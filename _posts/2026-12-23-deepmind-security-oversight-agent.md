---
layout: post
comments: true
title: "DeepMind 보안 감독 에이전트: 판단의 대부분을 코드로 하고 AI는 필요할 때만 부르는 에이전트 가드레일 설계"
description: "Google DeepMind가 에이전트의 행동을 실행 직전에 검사하는 보안 감독 에이전트의 초기 평가를 공개했다. 판단을 코드와 보안 도구에 맡기고 AI는 선택적으로 호출하는 하이브리드 구조, 순수 AI 모니터 대비 공격 성공률 4배 감소 같은 수치, 그리고 이 수치를 읽을 때 걸러야 할 한계를 정리했다."
img: deepmind-security-oversight_title.webp
date: 2026-12-23 19:20:00 +0900
last_modified_at: 2026-12-23 19:20:00 +0900
tags: [llm, llm-safety, deepmind, google, ai-agent, prompt-injection, guardrail, antigravity]
related: llm-safety
categories: dev
source_url: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
source_date: 2026-12-21
---
에이전트에게 명령 실행과 파일 접근 권한을 주고 있다면, 이번 DeepMind 글에서 가져갈 것은 제품이 아니라 구조다. 웹 페이지나 문서, 코드 저장소 안에 숨은 지시를 에이전트가 따르지 않게 하려면 무엇을 코드로 판단하고 무엇을 AI에게 맡길지가 이 글의 중심이다. 이 글은 DeepMind 블로그 한 편을 읽고 구조와 수치를 정리한 것이며, 연결된 기술 백서는 읽지 않았고 직접 실행해 보지도 않았다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** DeepMind는 에이전트가 행동하기 전에 그 행동을 검사하는 보안 감독 에이전트의 초기 평가를 공개했다. 핵심은 보안 판단의 대부분을 코드로 내리고 AI는 필요한 작업에만 호출하는 것이다. 원문 기준으로 외부 오픈소스 공격 프레임워크로 직접 공격했을 때 순수 AI 모니터보다 공격이 4배 덜 통과했고, Google 내부 라이브 워크플로의 거의 99% 행동은 중단 없이 지나갔다. 수치는 모두 Google의 자체 보고이고, 외부에서 받아 쓸 수 있는 코드나 설정은 이 글에 없다.

## 1. 무엇이 문제이고 무엇을 만들었나

원문이 짚는 위협은 간접 프롬프트 주입이다. 에이전트는 명령을 실행하고 외부 콘텐츠를 읽고 파일에 접근하는데, 공격자가 웹 페이지·문서·코드 저장소 같은 평범한 콘텐츠에 악성 지시를 숨겨서 에이전트가 자기 권한으로 데이터를 빼내거나 승인되지 않은 코드를 실행하게 만들 수 있다는 것이다.

원문은 두 방식의 한계를 함께 든다. 고정된 보안 규칙은 정의가 분명한 위험에는 강하지만 열린 작업에는 약하다. AI 모니터 단독 구성은 유연하게 추론하지만 실수하거나 긴 작업에서 맥락을 잃거나 숨은 지시에 속을 수 있다. 그래서 규칙 기반 코드·보안 도구와 선택적 AI 추론을 섞는 하이브리드를 택했다고 설명한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Fixed security rules handle well-defined risks clearly but struggle with open-ended actions"</blockquote><blockquote>"Rather than delegating end-to-end security decisions to a single, monolithic AI monitor, it invokes AI for targeted tasks when needed and makes the majority of decisions in code"</blockquote></details>

## 2. 동작 방식: 코드가 결정하고 AI는 부분 작업만 한다

보안 감독 에이전트는 프롬프트나 출력만 보지 않고 다단계 워크플로 안의 실제 행동을 실행 전에 검사한다. 원문이 설명하는 처리는 세 갈래다.

- 일상적인 작업은 조용히 통과한다.
- 탐지된 위협은 자동으로 차단하도록 설계됐다.
- 낯선 사이트로 데이터를 보내거나 저장하지 않은 작업을 지우는 것처럼 위험이 큰 행동은 승인을 받으려고 멈추거나 즉시 중단하도록 설계됐다.

필요할 때는 Open Source Insights 같은 Google의 보안 도구를 호출해 알려진 악성 코드가 실행되기 전에 막는다. 세션 안에서 파일과 데이터가 어디서 왔는지도 추적해서 여러 단계에 걸친 공격을 잡고, 프로젝트 파일을 실수로 지우거나 되돌리기 어려운 명령을 실행하는 일상적인 실수도 막는다고 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Routine work passes silently, detected threats are designed to be blocked automatically, and high-stakes moves—like sending data to an unfamiliar site or deleting unsaved work—are designed to pause for approval or stop outright."</blockquote></details>

원문은 이것이 방어 전체가 아니라 한 층이라고 분명히 말한다. Google의 다른 층으로는 모델 수준 안전장치, 여러 계층의 AI 기반 모니터링, 격리와 샌드박싱, 데이터 유출 방지 정책, 신원과 접근 제어를 든다.

## 3. 수치와 읽는 법

원문이 제시한 결과는 네 가지다.

| 항목 | 원문 수치 | 조건 |
|---|---|---|
| 순수 AI 모니터 대비 | 공격 성공 4배 감소 | 외부 오픈소스 공격 프레임워크로 시스템을 직접 공격한 적대적 에이전트 |
| 서드파티 평가 | 거의 3배 감소 | Gray Swan AI 평가, Gemini 3.8 Flash 기반 에이전트, 기존 안전장치만 쓴 경우와 비교 |
| 자동 레드팀 | 성공한 공격이 절반으로 감소 | AI 에이전트 여러 개가 협력해 간접 프롬프트 주입을 만드는 DeepMind의 최근 레드팀 연구에 기반한 테스트 |
| 작업 방해 | 라이브 내부 워크플로 행동의 거의 99%가 중단 없이 통과 | Google 내부 워크플로 |

<details class="evidence"><summary>원문 근거</summary><blockquote>"4x fewer attacks than a purely AI-based monitor"</blockquote><blockquote>"the system lets nearly 99% of actions across Google’s live internal workflows pass without interruption."</blockquote></details>

읽을 때 걸러야 할 점이 있다. 비교 기준이 항목마다 다르다. 4배는 순수 AI 모니터와, 거의 3배는 기존 안전장치만 쓴 경우와 비교한 값이라서 서로 이어 붙여 읽으면 안 된다. 99%는 Google 내부 워크플로의 값이라 다른 환경에서 같은 통과율이 나온다는 근거는 원문에 없다. 공격 성공률의 절대값은 원문 본문에 없다. 상대 배율만 있다.

## 4. 어디서 쓸 수 있나

원문 기준으로 이미 Google 내부 개발자 행동 수천만 건을 보호하고 있다고 한다. 외부에는 초기 배포 단계다. Google Antigravity의 Auto 모드에서 명령 실행과 웹 링크 접근 같은 핵심 행동부터 적용하고, Gemini 앱의 코드 실행에도 적용한다. 앞으로 Antigravity와 Gemini 앱으로 점진적으로 확대한다고 한다. 이 에이전트를 별도 SDK나 오픈소스로 받을 수 있다는 언급은 원문에 없다.

## 5. 개발 환경에 적용할 때 가져갈 것

아래는 원문의 설명을 개발 환경에 옮겨 본 해석이다. 원문이 이렇게 하라고 권한 것은 아니다.

- 에이전트가 하는 행동을 먼저 분류한다. 읽기처럼 되돌릴 수 있는 행동은 통과, 외부 전송이나 삭제처럼 되돌리기 어려운 행동은 승인 대기로 나눈다. 원문의 세 갈래 처리를 그대로 옮긴 구분이다.
- 정의가 분명한 위험은 정규식·허용 목록·권한 같은 코드로 막는다. AI 판정은 코드로 정하기 어려운 모호한 사례에만 부른다. 원문의 "대부분의 판단은 코드"라는 방향과 같다.
- 데이터 출처 추적을 넣는다. 외부에서 읽은 콘텐츠가 이후 명령 인자로 흘러가는지를 세션 단위로 기록하면 여러 단계에 걸친 주입을 잡을 수 있다는 것이 원문의 주장이다.
- 이 감독 계층 하나로 끝내지 않는다. 격리, 샌드박스, 접근 제어는 별도 층으로 둔다. 원문도 어떤 단일 안전장치도 모든 공격을 막지 못한다고 말한다.

개념 예시(원문에 없음): 행동별 처리를 표로 두면 다음 정도의 모양이 된다. 항목은 원문이 든 사례에서 따왔고 구현 코드는 아니다.

| 행동 | 처리 |
|---|---|
| 프로젝트 안 파일 읽기 | 통과 |
| 낯선 사이트로 데이터 전송 | 승인 대기 또는 차단 |
| 저장하지 않은 작업 삭제 | 승인 대기 또는 차단 |
| 알려진 악성 패키지가 든 코드 실행 | 차단 |

## 6. 한계

- 모든 수치는 Google이 자기 시스템을 자기 환경에서 평가한 값이다. 서드파티 평가가 하나 있지만 그것도 비교 기준이 기존 안전장치다.
- 원문의 처리 방식 다수가 "설계됐다(designed to)"는 표현이다. 실제 차단율과 오탐 사례는 본문에 없고 백서에 있다고만 한다. 백서는 이 글에서 확인하지 못했다.
- 99% 통과율은 사용성 지표이지 보안 지표가 아니다. 놓친 공격이 얼마나 되는지는 이 수치로 알 수 없다.
- 직접 가져다 쓸 수 있는 코드, 설정, 라이선스 정보는 원문에 없다.

## 참고

- [Bringing real-time security oversight to AI agents - Google DeepMind (2026-12-21)](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/){:target="_blank"}
