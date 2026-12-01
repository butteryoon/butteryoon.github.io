---
layout: post
comments: true
title: "오픈 모델을 고를 때 볼 숫자: Hugging Face State of Open Source 2026년 가을판 정리"
description: "Hugging Face가 낸 State of Open Source 2026년 가을판에서 에이전트 환경을 운영하는 사람이 모델·하네스·라이선스를 고를 때 쓸 수 있는 대목만 추린다. 오픈 모델과 프런티어의 점수·가격 차이, 격차가 남은 과학 과제, MCP와 에이전트 클라이언트 비중, 맞춤 라이선스의 서비스 제공 예외, Community Evals와 Harness Leaderboard를 원문 기준으로 적는다."
img: hf-state-of-os-fall-2026_title.webp
date: 2026-12-01 19:00:00 +0900
last_modified_at: 2026-12-01 19:00:00 +0900
tags: [llm, llm-eval, huggingface, open-models, benchmark, license, coding-agents, mcp, harness]
related: llm-eval
categories: dev
source_url: https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026
source_date: 2026-11-30
---

Hugging Face가 State of Open Source 2026년 가을판을 냈다. 허브 통계와 생태계 동향을 묶은 정기 보고서라 대부분은 "얼마나 늘었다"는 이야기다. 그 사이에 오픈 모델을 직접 골라 에이전트에 붙이는 사람이 쓸 수 있는 숫자가 섞여 있다. 같은 하네스로 잰 과제 해결률과 과제당 비용, 격차가 아직 큰 영역, 대형 모델 라이선스에 붙는 예외 조항, 점수의 근거를 따라갈 수 있는 평가 저장소다. 이 글은 그 대목만 추린다. (이 글의 초안은 Orca Bots 가 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 원문은 오픈 모델이 프런티어를 몇 달 차이로 따라가고 비용은 대략 10분의 1이라고 요약한다. 같은 mini-swe-agent 하네스로 잰 DeepSWE 9월 리더보드에서 GLM-5.3과 Kimi K3는 과제의 69%를 풀었고 Fable 5는 70%, 선두는 74%다. 과제당 평균 비용은 GLM-5.3이 $3.99, Fable 5가 $13.41이다. 과학 연구 과제는 사정이 다르다. Terminal-Bench-Science에서 가중치가 공개된 모델 중 최고가 13%, GPT-6 Astra가 63%다. 대형 모델의 맞춤 라이선스에는 model-as-a-service 예외가 흔하다. 점수를 볼 때는 개발사가 서로 다른 하네스로 잰 값인지 먼저 확인하고 근거 기록이 공개된 Community Evals와 Harness Leaderboard를 쓴다.

원문은 2026년 11월 30일 Hugging Face 블로그에 올라온 [State of Open Source on Hugging Face: Fall 2026](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026){:target="_blank"}이다. 저자는 Ian Reynolds, Avijit Ghosh, Brigitte Tousignant, Adina Yakefu, Irene Solaiman으로 적혀 있다. 원문은 Summer 2026, Spring 2026, 2025년 분석에 이어지는 글이라고 밝힌다.

원문에는 그림이 여러 장 있는데 이 글은 본문 문장에 적힌 수치만 옮겼다. 그림으로만 제시된 값은 읽지 않았고 인용하지 않았다.

## 프런티어와의 거리: 점수와 가격

원문의 요약 문장은 이렇다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Open models overall now trail the proprietary frontier by only a few months at roughly a tenth of the cost."</blockquote></details>

근거로 든 수치는 출처가 서로 다르므로 나눠서 봐야 한다.

- AI World의 Composite Leaderboard 기준으로, 선두 오픈 릴리스는 비슷한 점수에 도달한 비공개 모델보다 벤치마크에 따라 대략 2~5개월 늦다.
- Design Arena의 단일 턴 HTML 웹 디자인 평가에서 GLM-5.2가 Claude Fable 5를 앞섰다. 원문이 적은 출력 토큰 가격은 100만 토큰당 $4.40 대 $50이다.
- Moonshot이 공개한 Kimi K3 평가에서 이 모델은 GPQA Diamond 93.5%로 GPT-5.5와 같고 GPT-5.6 Sol의 94.1%에 가깝다. Terminal-Bench 2.1에서는 88.3%이고 Claude Fable 5가 88.0%, GPT-5.6 Sol이 88.8%다.
- DeepSWE 9월 리더보드에서 GLM-5.3과 Kimi K3는 둘 다 과제의 69%를 풀었다. Fable 5는 70%, 선두는 74%다.

세 번째와 네 번째는 성격이 다르다. Terminal-Bench 2.1 수치에 대해 원문이 직접 단서를 달았다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"although these developer-reported terminal results use different harnesses"</blockquote></details>

개발사가 각자 다른 하네스로 재서 보고한 값이라는 뜻이다. 반면 DeepSWE는 모델 전체에 같은 mini-swe-agent 하네스를 쓴다고 원문이 적었다. 모델을 비교할 때 기준으로 삼을 만한 것은 뒤쪽이다. 과제당 비용도 이 리더보드에서 나온다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"GLM-5.3 averages $3.99 per task against Fable 5’s $13.41, roughly 70% less for a one-percentage-point difference in completion rate."</blockquote></details>

토큰 단가가 아니라 과제 하나를 끝내는 데 든 평균 비용이라는 점이 실무에서 쓸모가 있다. 에이전트는 모델마다 쓰는 턴 수와 토큰 수가 달라서 단가만으로는 실제 비용을 알 수 없다.

## 격차가 남은 곳: 과학 연구 과제

원문은 따라잡는 속도가 고르지 않다고 적는다. 10월에 나온 Artificial Analysis의 Intelligence Index v5는 Terminal-Bench-Science와 CritPt 물리 벤치마크의 더 어려운 부분집합을 넣었고 이 둘이 지수의 4분의 1을 차지한다. 출시 시점에 가중치가 공개된 모델 중 가장 강한 DeepSeek V4.1 Flash 1017과 GLM-5.3은 종합 32점, Claude Opus 5.5는 58점이었다.

Terminal-Bench-Science는 에이전트를 70개 과학 연구 워크플로로 시험한다. 여기서 차이가 더 크다. 가중치를 내려받을 수 있는 모델 중에서는 DeepSeek V4.1 Flash 1017이 13%로 가장 높았고 GPT-6 Astra는 63%였다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"most tested open models scored below 10%."</blockquote></details>

원문은 이 격차가 좁혀질 것으로 본다고 덧붙이면서 BioMysteryBench에서 Kimi K3.1이 80.6%, Claude Opus 5.5가 89.3%라는 수치를 든다. 좁혀질 것이라는 대목은 원문의 전망이고 측정값이 아니다. 코딩 에이전트 과제에서 통하는 "오픈 모델로 바꿔도 된다"는 판단을 과학 연구 워크플로에 그대로 옮기면 안 된다는 것까지가 현재 수치로 말할 수 있는 범위다.

## 에이전트·하네스·MCP 쪽 숫자

에이전트 운영과 직접 닿는 통계는 세 가지다.

첫째, 오픈 하네스다. 원문은 가장 인기 있는 오픈 하네스 가운데 OpenClaw, Hermes, opencode가 GitHub 스타가 가장 많다고 적는다. OpenRouter 자료를 인용해 DeepSeek과 GLM의 최신 모델이 비슷한 트래픽을 받고 둘을 합쳐 요청의 5분의 1에 이르며 상위 모델 가운데 오픈 모델이 하네스를 거치는 전체 요청의 3분의 1을 차지한다고 한다.

둘째, Spaces에 올라오는 앱의 종류다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"agents, tools, and Model Context Protocol (MCP) infrastructure accounted for approximately 20% of classifiable new Spaces in January–September 2026, up from 3% in 2024."</blockquote></details>

데이터·문서·검색 애플리케이션이 16%, 개발 도구·학습·평가가 15%로 뒤를 잇는다. 작은 모델의 비중도 적혀 있다. Spaces의 약 44%가 파라미터 10억 개 미만 모델의 응용을 보여 준다.

셋째, 에이전트가 허브의 사용자가 됐다는 점이다. 원문 분석으로는 9월에 새로 생긴 저장소(모델, 데이터셋, Spaces, 스토리지 버킷) 약 7개 중 1개가 에이전트로 표시된 클라이언트에서 만들어졌다. 이런 클라이언트로 만든 Spaces는 4월 약 3,000개에서 9월 6,500개로 늘었다. 원문은 이 작업 흐름이 Hugging Face MCP 서버와 Skills에 기대고 있다고 설명한다. 에이전트가 커뮤니티 자원을 찾아 쓰고, 모델을 학습·평가하고, 애플리케이션을 만들게 하는 통로라는 것이다.

## 라이선스: 대형 모델의 서비스 제공 예외

원문의 라이선스 절은 짧지만 온프렘으로 오픈 모델을 서빙하려는 쪽에는 가장 먼저 확인할 내용이다. 원문에 따르면 라이선스는 두 갈래로 나뉘고 있다. 20B~40B 파라미터의 작은 모델은 MIT, Apache 2.0 같은 표준 허용 라이선스가 많고, 큰 모델 특히 1T 파라미터를 넘는 모델은 맞춤 라이선스가 많다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"A popular carve-out for custom licenses among models such as Kimi-K3, Mistral Large 4, and GLM-5.3 is model-as-a-service."</blockquote></details>

원문은 이 예외 조항의 구체적인 문구까지는 다루지 않는다. 가중치를 내려받아 사내에서 쓰는 것과 그 모델을 외부에 서비스로 제공하는 것이 라이선스에서 다르게 취급될 수 있다는 신호로 읽고 실제 조건은 각 모델 카드의 라이선스 전문에서 확인해야 한다.

서구권 오픈 모델로는 Thinking Machines의 Inkling-2-Mini가 13일 만에 좋아요 6,921개를 받아 허브에서 가장 빠른 서구권 데뷔를 기록했다고 적혀 있다. 이 모델의 로컬 실행은 [Inkling 2 Mini 로컬 실행 정리]({{site.baseurl}}/dev/2026/11/23/inkling-2-mini-local-run.html)에서 따로 다뤘다. 누적 다운로드에서는 NVIDIA의 Nemotron 3.5 Lightning이 2.44M으로 앞서고 Apache 라이선스인 Meta의 Muse-Glimmer-30B가 1.25M으로 뒤따른다.

## 평가: 점수의 근거를 따라갈 수 있는 곳

모델 선택에 쓸 평가 자료가 허브에 쌓이는 속도도 숫자로 나온다. Community Evals는 2월에 벤치마크 4개로 시작했고 11월 초에는 리더보드 항목이 1,200개를 넘었다. 11월 20일 기준 허브의 공식 벤치마크는 63개다. 원문은 모델 개발사와 독립 평가자가 같은 모델에 대해 각자 결과를 제출할 수 있고 읽는 쪽이 점수를 비교하면서 근거까지 따라갈 수 있다는 점을 강조한다.

에이전트 실행 기록도 공개가 늘고 있다. 4월에 트레이스 뷰어가 도입된 뒤 에이전트 트레이스로 태그된 공개 데이터셋이 850개를 넘었다. 하네스를 고르는 데 직접 쓸 수 있는 것은 Harness Leaderboard다. 원문은 이 리더보드가 같은 모델이 코딩 에이전트 도구에 따라 어떻게 다른 성능을 내는지 보여 준다고 소개한다.

평가 비용에 관한 수치도 있다. Holistic Agent Leaderboard는 모델 9개와 벤치마크 9개에 걸친 에이전트 실행 21,730건에 약 $40,000를 썼다고 보고했다. 11월에는 Harness Leaderboard의 공개 기록을 써서 헤드라인 점수를 점검한 독립 검토가 있었고 28,849건의 시행에 든 추론 비용을 약 $4,746으로 보고했다. 원문의 논지는 기록이 공개돼 있으면 실험 전체를 다시 돌리지 않고도 결과를 확인할 수 있다는 것이다. 자체 평가를 돌릴 예산이 없는 팀이 가져갈 부분이다.

## 한국 관련 대목

원문은 소버린 AI 절에서 한국을 예로 든다. 한국의 AI 국가대표 경쟁이 LG AI, Upstage, SKT 같은 개발사에서 경쟁력 있는 오픈 모델을 여럿 냈고 참가 개발사 전체의 한국 소버린 모델 누적 다운로드가 3,000만 건을 넘는다고 적는다. 파생 모델의 기반으로는 Mistral 7B-Instruct-v0.3이 큰 차이로 가장 많이 쓰이고 한국 모델(LGAI, Upstage)과 스위스 모델(Swiss-AI)이 뒤를 잇는다고 한다.

이 절에는 한국어 성능이나 한국어 벤치마크 수치가 없다. 다운로드 수와 파생 모델 수만 있으므로 한국어 작업에 어느 모델이 맞는지는 이 보고서로 판단할 수 없다.

## 그 밖의 대목

- 학습 하드웨어: 허브 상위 모델의 약 절반이 여전히 학습 하드웨어를 공개하지 않는다. NVIDIA는 상위 모델 전체의 41.6%를 차지한다(직전 40.8%).
- 사이버 방어: 원문은 2026년 10월 말 기준 오픈 모델 3개가 AAII Cyber Index의 'most attractive' 사분면에 든다고 적고, 작은 파인튜닝 모델·분류기·프롬프트 인젝션 가드를 모은 허브 컬렉션을 정책팀이 관리한다고 소개한다.
- 허브 규모: 원문 표기로 공개 모델은 "over three million", 데이터셋은 "one million", Spaces는 "one and half million"이다.

## 지금 환경에서 바꿀 수 있는 것

원문에서 바로 행동으로 옮길 수 있는 것은 네 가지다.

1. 코딩 에이전트의 모델을 고를 때 토큰 단가 대신 같은 하네스로 잰 과제 해결률과 과제당 비용을 본다. 원문 수치로는 해결률 1%포인트 차이에 과제당 비용이 약 70% 낮은 조합이 있다.
2. 개발사가 발표한 점수는 어떤 하네스로 잰 것인지부터 확인한다. 원문도 Terminal-Bench 2.1 수치에 이 단서를 달았다.
3. 대형 오픈 모델을 외부 서비스에 쓰려면 모델 카드의 라이선스에서 model-as-a-service 예외를 먼저 읽는다.
4. 과학 연구 워크플로처럼 격차가 큰 영역은 오픈 모델로 옮기기 전에 해당 과제로 직접 재 본다.

## 읽을 때 주의할 점

이 보고서는 Hugging Face가 자기 플랫폼의 통계로 쓴 글이다. 오픈 생태계의 성장을 보여 주려는 목적이 분명하므로 수치는 맞더라도 고른 수치라는 점을 감안해야 한다. 벤치마크 수치는 원문이 직접 잰 것이 아니라 Moonshot, DeepSWE, Artificial Analysis, Design Arena 등 외부 출처를 옮긴 것이고 이 글은 그 외부 출처를 따로 대조하지 않았다. 가격과 점수는 원문이 적은 시점의 값이다.

## 참고

- [State of Open Source on Hugging Face: Fall 2026 (Hugging Face Blog, 2026-11-30)](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026){:target="_blank"}
