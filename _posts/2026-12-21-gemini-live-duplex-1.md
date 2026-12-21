---
layout: post
comments: true
title: "Gemini Live 1과 Live Duplex 1 — 음성 에이전트용 모델 ID, 접근 경로, 캐시 할인과 수치"
description: "구글 DeepMind가 발표한 실시간 음성·영상 대화 모델 두 종을 음성 에이전트 운영자 관점에서 정리했다. gemini-live-1과 gemini-live-duplex-1의 역할 차이, Live Interactions API 접근 경로, 캐시 입력 95% 할인, Tau-Bench 3.0 Voice 79.2%에서 88.0%로의 변화, 영어 중심이라는 Duplex의 제약까지."
img: gemini_live_duplex_1_title.webp
date: 2026-12-21 19:20:00 +0900
last_modified_at: 2026-12-21 19:20:00 +0900
tags: [llm, llm-model, deepmind, gemini, gemini-live, voice-agent, realtime, full-duplex, pricing]
related: llm-model
categories: dev
source_url: https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/
source_date: 2026-12-16
---
음성 에이전트를 운영 중이라면 이번 DeepMind 발표에서 따져 볼 것은 두 가지다. 프로덕션용 `gemini-live-1`로 올릴 이유가 있는지, 말하는 중에도 듣고 보는 `gemini-live-duplex-1`을 시험해 볼 가치가 있는지. 이 글은 DeepMind 블로그 원문 한 편을 읽고, 모델 ID와 접근 경로, 가격 관련 사실, 수치를 정리한다. 직접 API를 호출해 보지는 않았다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 두 모델은 역할이 다르다. Gemini Live 1은 다국어 프로덕션 음성 에이전트용이고 Live Duplex 1은 보고 듣고 말하기를 동시에 하는 첫 full-duplex 모델이며 영어에 최적화돼 있다. 둘 다 Google AI Studio에서 쓸 수 있고 Live Interactions API로 만들 수 있다. 두 모델 모두 암묵적 컨텍스트 캐싱이 지원되고 캐시된 입력 토큰은 95% 할인된다. 수치는 대부분 벤더가 고른 벤치마크라서 자기 대화 로그로 다시 재야 한다.

## 1. 두 모델의 역할

원문은 두 모델이 Gemini 4 Live의 기반 위에 있고, Gemini Transcribe 1에서 도입한 새 이름 체계를 따른다고 적는다. 역할은 아래처럼 나뉜다.

| 구분 | Gemini Live 1 | Gemini Live Duplex 1 |
|---|---|---|
| 성격 | 프로덕션급 실시간 대화 모델 | 보고 듣고 말하기를 동시에 하는 full-duplex 모델 |
| 언어 | 70+ 언어 | 주로 영어에 최적화 |
| 음성 | 2000+ voices | 2000+ voices |
| 모델 ID | `gemini-live-1` | `gemini-live-duplex-1` |

<details class="evidence"><summary>원문 근거</summary><blockquote>"Gemini Live 1: The next generation of our production-grade real-time dialogue model to power voice agents at global scale across 70+ languages and 2000+ voices, upgraded with stronger multilingual task completion and smoother narration while thinking and executing multi-step tool calls."</blockquote><blockquote>"Gemini Live Duplex 1: Our first full-duplex model that can see, listen, and talk at the same time — built as a real-time collaborator that actively listens, chimes in, and reacts live to what you show it. Primarily optimized for English, it also supports 2000+ voices."</blockquote></details>

한국어 지원 여부는 원문에서 확인하지 못했다. 원문은 Live 1이 70개 이상의 언어를 지원한다고만 적고, 개별 언어 목록은 이 글에서 읽은 범위에 없다. 한국어 음성 에이전트라면 모델 비교 가이드와 개발자 문서에서 언어 지원을 먼저 확인해야 한다.

## 2. 접근 경로

원문의 Getting started 항목을 그대로 풀면 아래와 같다.

- **Live Duplex 1**: Google AI Studio에서 써 볼 수 있고, Live Interactions API로 WebRTC와 WebSocket 위에 만들 수 있다. 모델 ID는 `gemini-live-duplex-1`이다. 비동기 도구 호출과 Google Search 그라운딩을 지원한다.
- **Live 1**: Google AI Studio와 Gemini API에서 쓸 수 있고, 모델 ID는 `gemini-live-1`이다. 원문은 개발자 문서, 모델 비교 가이드, 가격 페이지로 가는 링크를 둔다.
- **Gemini 앱**: Live 1이 모바일 Gemini 앱의 Gemini Live에 적용되며, 원문은 지금 롤아웃 중이라고 적는다.
- **개발 플랫폼**: Agora, Fishjam, LiveKit, Pipecat, Stream Agents, Vercel이 Gemini Live API를 통합해 실시간 미디어 스트리밍 인프라를 맡아 준다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Try and build with Gemini Live Duplex 1: Pressure-test a rough pitch, debate an idea out loud, or share your screen for live feedback in Google AI Studio, or build over WebRTC and WebSocket via the Live Interactions API (gemini-live-duplex-1) with async tool calling and Google Search grounding."</blockquote><blockquote>"Ship globally with Gemini Live 1: Upgrade production voice agents in Google AI Studio and the Gemini API (gemini-live-1)."</blockquote></details>

원문에는 토큰당 단가가 본문에 적혀 있지 않다. 단가는 원문이 연결한 가격 페이지에서 확인해야 한다.

## 3. 비용: 암묵적 캐싱과 95% 할인

음성 에이전트는 시스템 프롬프트와 앞선 대화가 매 턴 입력으로 다시 들어가기 때문에 입력 비용이 쌓인다. 원문은 두 모델 모두 암묵적 컨텍스트 캐싱을 지원하고 캐시된 입력 토큰에 95% 할인이 적용된다고 밝힌다. 개발자 피드백 중 가장 급했던 것으로 "더 확장 가능한 가격을 위한 캐싱"을 꼽은 대목과 연결된다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Implicit context caching is now supported on both models with a 95% discount on cached input tokens, helping lower costs for long, multi-turn voice agent sessions."</blockquote></details>

원문은 캐시가 적중하는 조건이나 최소 길이를 적지 않았다. 할인을 실제로 받는지는 응답의 사용량 필드나 청구 내역으로 확인하는 수밖에 없다. 이 글에서는 확인하지 않았다.

## 4. 수치와 읽는 법

원문이 내놓은 수치 중 직접 비교가 가능한 것은 두 가지다.

- **Gemini Live 1의 다국어 작업 완료율**: Sierra Tau-Bench 3.0 Voice에서 이전 모델의 79.2%에서 88.0%로 올랐다.
- **Gemini Live Duplex 1의 끼어들기 처리**: Full-Duplex-Bench v1.5의 네 과제(사용자 끼어들기, 듣는 신호, 배경 음성, 옆 대화) 평균이 88.4%이고 원문은 1위라고 적는다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Gemini Live 1 lifts Tau-Bench 3.0 Voice task completion rate to 88.0% (up from 79.2% for our previous model)."</blockquote><blockquote>"Gemini Live Duplex 1 leads Full-Duplex-Bench v1.5 — which measures how models handle interruptions, listening cues, and background chatter—with an 88.4% average."</blockquote></details>

종합 지수도 있다. Artificial Analysis Speech-to-Speech Index에서 Live Duplex 1은 1위, Live 1은 3위다. Hume의 Real World VoiceEQ 리더보드에서는 두 모델 모두 종합 선두라고 한다. 이 지수들의 세부 점수는 원문 텍스트에 적혀 있지 않아 확인하지 못했다. 그래서 순위만 옮기고 점수 차이는 쓰지 않는다.

걸러서 읽을 점이 있다. 벤치마크는 모두 벤더가 고른 것이고 Tau-Bench 3.0 Voice의 79.2%에서 88.0%는 같은 벤더의 이전 모델과 비교한 값이다. LiveAV-Bench는 이번 발표에서 DeepMind가 새로 소개한 벤치마크다. 자기 서비스의 실제 통화 로그, 소음 조건, 사용 언어로 다시 재야 의미가 있다.

## 5. Live 1에서 바뀐 점

원문이 Live 1에서 꼽는 개선은 세 가지다.

- 텍스트 음성 변환 모델에 견줄 만한 음성 품질로, 긴 대화에서도 더 또렷하고 일관된 발화를 유지한다.
- 다단계 함수 호출을 실행하는 동안 "잠시만요, 찾아볼게요" 같은 반복 문구를 줄이고 더 자연스럽게 말을 이어 간다.
- 다국어 작업 완료율이 올랐다. 위 4절의 수치다.

도구 호출이 많은 에이전트라면 두 번째 항목이 체감될 수 있다. 다만 원문은 이를 수치로 보여 주지 않는다.

## 6. Live Duplex 1의 제약과 안전 장치

full-duplex는 사용자가 말하는 중에도 모델이 듣고 맞장구를 치거나 끼어들 수 있다는 뜻이다. 원문은 들어오는 오디오, 라이브 비디오, 모델 자신의 발화를 하나의 연속 스트림으로 엮는다고 설명한다. 그래서 말하는 동안에도 계속 보고 듣는다.

적용 전에 알아 둘 제약이 둘 있다. 하나는 영어 중심 최적화다. 다른 하나는 안전 문제로, 원문은 짧은 맞장구가 해로운 내용에 동의하는 것처럼 보이지 않게 해야 하고 연속 오디오·영상 스트림을 실시간으로 감시해야 하는 새 고려사항이 생긴다고 쓴다. 두 모델의 모든 오디오 스트림에는 사람이 들을 수 없는 SynthID 워터마크가 들어간다. 평가와 안전장치 세부는 모델 카드를 보라고 안내하는데, 이 글은 모델 카드를 읽지 않았다.

## 7. 오늘 해볼 것

아래는 원문을 읽고 추린 제안이며 직접 실행해 본 단계는 아니다.

1. 이미 음성 에이전트가 있다면 모델 ID만 `gemini-live-1`로 바꾼 사본을 만들어 같은 통화 시나리오로 완료율을 비교한다. 비교 기준은 원문의 Tau-Bench 수치가 아니라 자기 로그여야 한다.
2. 요청 로그에서 매 턴 반복되는 입력(시스템 프롬프트, 도구 정의)의 비중을 본다. 캐시 할인이 의미 있는지는 그 비중이 정한다.
3. 끼어들기가 잦은 UX(고객 상담, 면접 연습, 발표 피드백)를 만들고 있다면 AI Studio에서 `gemini-live-duplex-1`로 먼저 말을 걸어 본다. 대상 언어가 영어가 아니라면 결과를 기대하기 전에 언어 지원 문서부터 확인한다.
4. LiveKit이나 Pipecat 같은 기존 미디어 스택을 쓰고 있다면 원문이 이들이 Gemini Live API를 통합한다고 밝혔으므로, 새로 스트리밍 계층을 짜기 전에 해당 통합 문서를 먼저 본다.

## 참고

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1 (Google DeepMind)](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/){:target="_blank"}
