---
layout: post
comments: true
title: "Claude Opus 5.6·Sonnet 5.6: 가격은 그대로, 설정과 라우팅이 바뀐다"
description: "Anthropic이 12월 21일 낸 Claude Opus 5.6과 Sonnet 5.6에서 개발 환경이 실제로 손볼 것만 골랐다. 모델 ID와 가격, thinking 항상 켜짐, effort별 비용, 분류기가 이전 모델로 돌리는 주제, 데이터 보존 조건을 공식 발표와 Simon Willison의 사용기로 대조했다."
img: claude-5-6-config_title.webp
date: 2026-12-26 19:00:00 +0900
last_modified_at: 2026-12-26 19:00:00 +0900
tags: [llm, llm-model, anthropic, claude, claude-opus-5-6, claude-sonnet-5-6, effort, thinking, 모델라우팅]
related: llm-model
categories: dev
source_url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
source_date: 2026-12-21
---
새 모델이 나오면 벤치마크 표부터 보게 되지만, 이미 모델을 붙여 쓰는 환경에서 먼저 확인할 것은 설정과 라우팅이다. 12월 21일 Anthropic이 Claude Opus 5.6과 Sonnet 5.6을 냈다. 가격은 이전 세대와 같고, 대신 thinking을 끌 수 없게 되었고 일부 주제의 요청은 분류기가 이전 모델로 돌려보낸다. 이 글은 공식 발표문을 기준으로 이 변경이 개발 환경에 주는 영향을 정리하고, Simon Willison의 사용기로 공식 발표에 없는 현장 반응을 덧붙인다. 직접 API를 호출해 본 것은 아니므로, 동작은 모두 원문의 서술이다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 모델 ID는 `claude-opus-5-6`과 `claude-sonnet-5-6`이고 가격은 Opus 5.6이 입력 $4·출력 $20, Sonnet 5.6이 입력 $2·출력 $10(100만 토큰당)으로 이전 세대와 같다. 두 모델 모두 thinking이 항상 켜져 있어서 끄는 요청은 에러가 난다. Sonnet 5.6은 Claude Code 기본 설정에서 비용이 약 10% 늘 수 있고 effort를 Low로 낮추면 비용이 줄어든다. 사전학습 데이터·토크나이저·아키텍처·옵티마이저·스케일링 관련 작업은 Opus 5.6에서 분류기가 Opus 5.5로 돌린다. 벤치마크는 모두 Anthropic 자체 발표 수치다.

## 1. 무엇을 어디서 쓸 수 있나

공식 발표문에 따르면 두 모델은 발표 당일 모든 플랫폼에서 쓸 수 있다. 원문이 직접 든 곳은 Amazon Web Services, Google Cloud, Microsoft Foundry이고, Claude Platform에서는 `claude-opus-5-6`과 `claude-sonnet-5-6`으로 시작할 수 있다. Claude 앱에서는 모든 유료 플랜에서 두 모델을 쓰고, 무료 사용자의 기본 모델은 Sonnet 5.6이다.

| 항목 | Opus 5.6 | Sonnet 5.6 |
|---|---|---|
| 모델 ID | `claude-opus-5-6` | `claude-sonnet-5-6` |
| 입력 (100만 토큰당) | $4 | $2 |
| 출력 (100만 토큰당) | $20 | $10 |

Opus 5.6에는 fast mode도 있다. 원문에 따르면 Google Cloud에서 쓸 수 있고 Claude Platform 쪽은 곧 나온다. 속도는 최대 2.5배이고 가격은 입력 $8, 출력 $40(100만 토큰당)이다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Both models are priced the same as their predecessors: Opus 5.6 costs $4 per million input tokens and $20 per million output tokens; Sonnet 5.6 costs $2 per million input tokens and $10 per million output tokens."</blockquote><blockquote>"Fast mode is available for Opus 5.6 on Google Cloud and is coming soon to the native Claude Platform. It runs at up to 2.5x the speed and costs $8 per million input tokens and $40 per million output tokens."</blockquote></details>

## 2. 코드에서 먼저 볼 것: thinking은 항상 켜져 있다

가장 먼저 부딪힐 변경이다. 원문은 두 모델 모두 thinking이 항상 켜져 있고, 끄는 요청은 에러를 돌려준다고 적었다. 두 모델은 preserved thinking을 쓰고 summarized thinking을 지원한다고도 한다. 지금 Sonnet 5.5를 thinking 없이 쓰고 있다면 원문의 권고는 effort를 Low로 두고 max_tokens를 올리라는 것이다. 지연을 줄이는 프롬프트는 Anthropic 프롬프팅 가이드를 보라고 되어 있는데, 그 가이드는 이번에 읽지 않았다.

그래서 모델 이름만 바꿔 끼우기 전에 thinking을 끄는 호출이 어디에 있는지 찾아야 한다. 해당 파라미터의 정확한 이름과 형식은 원문에 없으므로 API 문서에서 확인한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"For both models, thinking is always on, and requests that turn it off will return an error. If you use Sonnet 5.5 without thinking today, set effort to Low and raise max_tokens"</blockquote></details>

## 3. effort와 비용: Sonnet 5.6은 기본값에서 더 비쌀 수 있다

토큰 단가는 그대로여도 작업당 비용은 달라질 수 있다. 원문은 Sonnet 5.6이 코딩에서 더 철저하게 하려고 컨텍스트에 도구를 더 끌어와서 Claude Code 기본 수준에서 비용이 약 10% 늘어난다고 적었다. 비용이 중요하면 effort를 Low로 낮추라는 것이 원문의 권고다.

원문이 FrontierCode 2.0에서 보여 준 수치는 이렇다.

| 설정 | 점수 | 작업당 비용 |
|---|---|---|
| Sonnet 5.6, Medium | 47% | $0.59 |
| Sonnet 5.6, Low | 42% | $0.48 |
| Sonnet 5.5 (비교 대상) | 15% | $0.37 |

Opus 5.6은 같은 Medium에서 56%로 Opus 5.5의 31%를 앞서면서 롤아웃당 비용은 더 낮다고 한다. 둘 다 Anthropic이 자체로 고른 벤치마크이고, 비용은 Artificial Analysis의 토큰 수에서 Anthropic이 추정한 값이라고 원문이 밝혔다. 이 숫자를 그대로 우리 워크로드에 옮길 수는 없다. 오히려 이 표에서 가져갈 것은 "Low로 내려도 이전 세대 기본 설정보다 낫다고 주장한다"는 점이고, 이것이 맞는지는 자기 평가 세트로 재야 한다.

참고로 원문 표에서 Terminal-Bench 4.1은 Opus 5.6이 73.0%로 Opus 5.5의 69.2%보다 높지만, Sonnet 5.6은 67.9%로 Sonnet 5.5의 68.8%보다 약간 낮게 적혀 있다. 모든 지표에서 오른 것은 아니다.

외부 사례도 하나 있다. 원문의 얼리 테스터 후기 중 한 곳은 백로그 버그를 병렬로 처리할 때 Sonnet 5.6을 medium effort로 기본값으로 쓰겠다고 했고, 코드 수정과 회귀 테스트 혼합 작업에서 medium이 high와 비슷한 양을 처리하면서 더 빨리 끝났고 실행당 출력 토큰이 약 45% 적었다고 적었다. 한 업체의 한 워크로드 결과다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"To be more thorough in its coding work, it pulls more tools into its context and costs around 10% more at default levels in Claude Code. For cost-sensitive use cases, setting Sonnet 5.6’s effort level to Low reduces costs while still producing stronger results than Sonnet 5.5."</blockquote><blockquote>"Sonnet 5.6 scores 47% to Sonnet 5.5’s 15% but at a higher cost ($0.59 vs. $0.37); at Low effort it scores 42% for $0.48."</blockquote></details>

## 4. 분류기가 요청을 이전 모델로 돌린다

이 부분이 운영 환경에서 가장 조심할 대목이다. 원문에 따르면 두 모델은 생물학, 사이버보안, LLM 사전학습, 암호학 영역에 안전장치를 두고, 대부분의 경우 분류기가 해당 요청을 더 이전 모델로 돌린다. 앱에서는 자동으로 일어나고, API에서는 개발자가 켤 수 있다고 한다. API에서 이 라우팅이 어떻게 보이는지, 알림이 어떻게 가는지는 원문에 구체적으로 적혀 있지 않다.

개발 환경과 겹칠 만한 것만 추리면 이렇다.

- **LLM 사전학습 연구(Opus 5.6만)**: 사전학습 데이터, 토크나이저, 아키텍처, 옵티마이저, 스케일링 작업에서 분류기가 발동해 Opus 5.5로 요청을 넘긴다. 원문은 이것이 전체 세션의 0.1% 미만일 것으로 추정한다. 일반 코딩, 전통적 머신러닝 연구, 파인튜닝, 사전학습과 무관한 AI 안전 연구, 표준 ML 가속기용 강화학습·커널 작업은 대상이 아니라고 한다. Sonnet 5.6에는 이 분류기가 없다.
- **암호학·고급 수학**: 암호학, 수론, 복잡도 이론, 양자 알고리즘 연구 대부분과 대수기하·조합론 일부에서 Opus 5.6은 Opus 5.5로, Sonnet 5.6은 Sonnet 5.5로 돌려진다.
- **사이버보안**: 이전 모델과 같은 분류기라 익스플로잇 작성 같은 작업이 막힌다. 방어 목적이면 Cyber Verification Program에 신청할 수 있고, 원문은 Defense Access 단계의 신청을 간소화했으며 오탐을 최소 60% 줄였다고 한다.
- **생물학**: Opus 5.6의 차단 요청은 Opus 5로, Sonnet 5.6의 차단 요청은 Sonnet 5.5로 간다. 원문은 관련 없어 보이는 작업까지 일부 막힐 수 있다고 인정한다.

원문은 Opus 5.5와 Sonnet 5.5가 기존 분류기 상태로 계속 제공되므로 기존 사용자에게 능력 후퇴는 없다고 적었다. 그래서 에이전트 파이프라인에서 쓸 수 있는 대응은 두 가지다. 해당 주제를 다루는 파이프라인은 모델 이름이 바뀌어도 결과 품질이 달라질 수 있다는 전제로 로그에 실제로 응답한 모델을 남기는 것, 그리고 필요하면 그 작업만 5.5에 고정하는 것이다. 후자는 원문이 권하는 방법이 아니라 이 글의 추론이다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"The classifier is not intended to block general coding work, traditional machine learning research, fine-tuning, AI safety research that is unrelated to pretraining, or work on reinforcement learning or kernels for standard ML accelerators."</blockquote><blockquote>"Opus 5.5 and Sonnet 5.5 remain available with their existing classifiers, so there is no regression in capability for existing Claude users."</blockquote></details>

## 5. 데이터 보존과 사용량

기업 환경이면 데이터 보존 조건이 먼저 걸린다. 원문에 따르면 Opus 5.6은 Claude Platform이나 파트너 클라우드를 쓰는 기업 고객에게 Zero Data Retention(ZDR)으로 제공되고, 자체 요금제로 쓰는 Claude Platform 고객에게는 데이터 보존 방식으로 제공된다. 이 경우 데이터는 Anthropic 또는 클라우드 제공자가 30일 보관한 뒤 제한된 경우를 빼고 삭제된다. 계정 팀이 없는 회사는 Verification Portal에서 ZDR을 신청할 수 있다. 법무나 계약 때문에 외부 보관이 막힌 고객을 위해 Anthropic은 Enterprise Frontier Safeguards(EFS)를 만들었다고 한다. 고객이 직접 데이터를 암호화해 보관하고 Anthropic의 자동 시스템이 남용 여부를 감시하는 방식이다. Opus 5.6에는 필수가 아니지만 도입 절차를 시작하라고 권한다.

사용량은 일시적이다. 적격 유료 플랜은 12월 21일부터 1월 3일 오후 4시(PT)까지 최대 2배 사용량이고, 일부 사용자는 12월 24일 오후 11시 59분(PT)까지 쓸 수 있는 무료 사용량 초기화를 한 번 받는다. 조건이 있으니 해당 여부는 계정에서 확인해야 한다.

## 6. Simon Willison의 사용기에서 가져올 것

Simon Willison은 공식 발표 당일 Opus 5.6을 Medium effort로 Claude iPhone 앱에서 돌려 SFO 공항 터미널이 거대 메카로 변하는 애니메이션을 만들었고, Max effort로 50분 동안 "AI 슬롭 영상"을 만들게 했다. 정량 평가가 아니라 시연이므로 이 글에서는 결론으로 쓰지 않는다. 그중 쓸 만한 관찰은 하나다. 소리를 들을 수 없는 Opus 5.6이 소리 파형을 이미지로 렌더링해 비전 입력으로 음량을 가늠하는 모습을 잡았다는 것이다. 도구가 없을 때 모델이 우회로를 찾는다는 사례다.

Willison은 Sonnet 5.6이 무료 기본 모델이 된 점을 근거로 지금 무료로 쓸 수 있는 최전선 모델일 것이라고 적었다. 본인도 아직 Sonnet 5.6을 많이 써 보지 않았다고 밝혔다.

사용 제한에 대한 반응도 적었다. Willison은 사전학습 연구 차단을 "사다리를 걷어차는" 조치로 읽었고 이는 그의 해석이다. 그가 전하기로는 "MIT + NO CLAUDE"라는 뜻의 소스 공개(오픈소스 아님) 라이선스 MITNC-1.0이 돌고 있고 이미 저장소 1만 1천 곳에 나타난 것으로 보인다고 했다("apparently"). 이 숫자와 라이선스는 공식 발표문에도 없고 별도로 확인하지 않았다. 의존성 라이선스를 점검하는 파이프라인이 있다면 새 라이선스 식별자가 등장할 수 있다는 정도로만 읽는다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Anthropic released two new models today, presumably their last releases before Christmas. Claude Sonnet 5.6 and Claude Opus 5.6 are priced the same as their predecessors but appear to be major upgrades in terms of capabilities."</blockquote><blockquote>"At one point I caught Opus 5.6 rendering out the sound as an image so it could use vision input to estimate if the levels were correct!"</blockquote><blockquote>"I haven’t spent much time with Sonnet 5.6 yet, but it’s worth noting that Anthropic have rolled that model out as the free tier for their consumer-facing Claude product."</blockquote></details>

## 7. 오늘 바꿀 수 있는 것

- 모델 이름을 바꾸기 전에 thinking을 끄는 호출을 찾는다. 5.6에서는 에러가 난다.
- Sonnet 5.5를 thinking 없이 쓰던 곳은 effort를 Low로, max_tokens는 올려서 시험한다.
- 작업당 비용은 단가가 아니라 effort별로 잰다. Claude Code 기본값에서 Sonnet 5.6은 원문 기준 약 10% 더 든다.
- 사전학습, 암호학, 사이버보안, 생물학 주제를 다루는 작업은 응답한 모델을 로그로 남기고, 5.5로 돌려진 경우를 따로 센다.
- 기업 환경은 ZDR·EFS 조건을 먼저 확인한다. 자체 요금제 API는 30일 보관이 기본이다.
- 벤치마크는 Anthropic 자체 발표 수치라서, 자기 평가 세트로 5.5와 5.6을 같은 조건에서 비교해 본 뒤 기본 모델을 바꾼다.

## 참고

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 — Anthropic (2026-12-21)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6){:target="_blank"}
- [Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you — Simon Willison (2026-12-21)](https://simonwillison.net/2026/Dec/21/claude-5-6/){:target="_blank"}
