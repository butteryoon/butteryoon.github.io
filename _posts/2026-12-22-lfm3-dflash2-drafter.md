---
layout: post
comments: true
title: "LFM3 DFlash2 drafter 공개: 맥과 폰에서 4비트 LFM3 디코딩을 3~4.5배 빠르게 만드는 법과 한계"
description: "Liquid AI가 LFM3-1.7B와 LFM3-VL-2B용 추측 디코딩 draft 모델 LFM3-DFlash2를 Hugging Face에 공개했다. 드래프트 트리가 동작하는 방식, Apple M5 Max와 Galaxy S26 Ultra에서 잰 토큰 처리량, lfm3-metal로 맥에서 돌리는 명령, M4 이하 기기를 위한 DSpark 대안, 그리고 원문 수치를 어디까지 믿어야 하는지 정리했다."
img: lfm3_dflash2_title.webp
date: 2026-12-22 19:20:00 +0900
last_modified_at: 2026-12-22 19:20:00 +0900
tags: [llm, llm-serving, huggingface, liquid-ai, lfm3, speculative-decoding, on-device, apple-silicon, quantization, open-models]
related: llm-serving
categories: dev
source_url: https://huggingface.co/blog/LiquidAI/lfm3-dflash2
source_date: 2026-12-21
---
온디바이스에서 작은 모델을 4비트로 돌리고 있다면, 이번 Liquid AI 발표의 쓸모는 하나다. 같은 모델의 출력을 바꾸지 않고 디코딩 속도만 올리는 draft 모델이 공개됐다. 이 글은 Hugging Face 블로그에 올라온 Liquid AI의 원문 한 편을 읽고, 무엇이 나왔는지, 어디서 받아 어떻게 돌리는지, 수치를 어떻게 읽어야 하는지를 정리한다. 직접 내려받아 실행해 보지는 않았다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** LFM3-1.7B와 LFM3-VL-2B 각각에 대응하는 DFlash2 drafter가 Hugging Face에 올라왔다. 원문 기준으로 Apple M5 Max에서 LFM3-1.7B는 초당 1,353토큰으로 drafter 없을 때보다 3.4배, Galaxy S26 Ultra에서는 초당 178토큰으로 4.5배 빠르다. 맥에서는 `lfm3-metal` 저장소를 받아 `make` 후 `uv run chat.py`로 돌린다. M5 또는 A19 이후 칩이 필요하고, M4처럼 여유 연산이 적은 기기에는 DSpark drafter가 따로 있다. 수치는 Liquid AI가 자체 엔진으로 잰 값이라 다른 런타임에서 같은 배율이 나온다는 근거는 원문에 없다.

## 1. 무엇이 공개됐나

공개된 것은 draft 모델 두 개다. LFM3-1.7B용 `LFM3-1.7B-DFlash2`와 LFM3-VL-2B용 `LFM3-VL-2B-DFlash2`이다. 원문은 이 drafter들을 4비트로 양자화한 LFM3에 맞춰 튜닝했다고 밝힌다. 엣지 기기에서 LFM3를 실제로 돌릴 때 쓰는 형태가 4비트일 가능성이 높기 때문이다. 권장 샘플링 설정으로도 검증했다고 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Today, we release the LFM3-DFlash2 drafter family : LFM3-1.7B-DFlash2 and LFM3-VL-2B-DFlash2 , speculative-decoding draft models for LFM3-1.7B and LFM3-VL-2B ."</blockquote><blockquote>"As a result, you get much faster decoding on laptops and phones, with the same output as the target model alone."</blockquote></details>

각 drafter는 파라미터가 338.8M이고 한 번의 패스로 다음 15토큰을 초안으로 낸다(블록 크기 16). 학습은 LFM3-1.7B와 LFM3-VL-2B의 BF16 버전이 만든 롤아웃으로 했고, 추론 때는 4비트 타깃을 상대로 돈다. 그래서 에폭마다 4비트 모델로 acceptance rate를 재고, 검증 손실 대신 그 값으로 체크포인트를 골랐다고 한다.

타깃이 되는 4비트 가중치는 칩마다 다르다. M5 Max에서는 공개된 LFM3 Q4_0 QAD 체크포인트이고, Galaxy S26 Ultra에서는 Snapdragon NPU용으로 만든 4비트 가중치 형식이다. 원문은 둘 다 BF16 모델과 충분히 가까워서 drafter 하나를 재학습 없이 양쪽에 쓸 수 있다고 적는다.

## 2. 어떻게 빨라지나: 드래프트 트리

추측 디코딩은 작은 draft 모델이 앞으로 나올 토큰 몇 개를 짐작하고, 큰 타깃 모델이 그걸 한 번에 검증해 처음으로 틀린 지점 앞까지만 채택하는 방식이다. 원문 설명에 따르면 DFlash는 토큰을 하나씩이 아니라 한 블록을 한 번의 패스로 초안한다. DFlash2는 여기서 위치마다 후보를 여러 개 두고 작은 selector가 가장 그럴듯한 경로를 고르게 한다.

Liquid AI는 한 걸음 더 나아가 후보를 트리로 만든다. 각 후보는 현재 토큰에서 시작하는 경로 전체의 확률로 점수를 매기고, 트리에는 점수가 높은 후보만 남긴다. drafter가 자신 있으면 트리는 긴 한 줄이 되고, 자신 없으면 여러 갈래로 퍼진다. 타깃 모델은 이 트리 전체를 한 번의 forward pass로 검증하며, 이때 각 노드는 프롬프트와 자기 조상 노드만 본다.

출력이 달라지지 않는다는 주장의 근거도 원문에 있다. 그리디 디코딩에서는 타깃이 직접 골랐을 토큰만 채택한다. 샘플링에서는 수정된 rejection sampling 방식을 써서 타깃 모델 단독일 때와 출력 분포가 같게 유지된다고 한다. drafter는 토큰이 도착하는 속도만 바꾼다는 설명이다.

## 3. 수치: 어떤 조건에서 잰 값인가

원문은 자체 추론 엔진으로 측정했다. Apple silicon용으로 공개한 `lfm3-metal`이며, 배치 크기 1, 4비트 타깃, 권장 샘플링(temperature 0.1, top-k 50, repetition penalty 1.1) 조건이다. M5 Max는 15노드 트리를, Galaxy S26 Ultra는 34노드 트리를 검증한다. 원문은 트리 크기를 칩의 메모리 대비 연산 비율에 맞춰 조정했다고 설명한다. 텍스트는 SpecForge 데이터셋 다섯 개, 비전은 MMSpec 테스트 분할을 쓰고 모든 셋에 같은 가중치를 준다.

| 기기 | 모델 | drafter 있음 (토큰/초) | drafter 없음 (토큰/초) | 배율 |
|---|---|---|---|---|
| Apple M5 Max | LFM3-1.7B | 1,353 | 400 | 3.4x |
| Apple M5 Max | LFM3-VL-2B | 1,283 | 426 | 3.0x |
| Galaxy S26 Ultra | LFM3-1.7B | 178 | 40 | 4.5x |
| Galaxy S26 Ultra | LFM3-VL-2B | 195 | 51 | 3.8x |

<details class="evidence"><summary>원문 근거</summary><blockquote>"Faster on laptops: On an Apple M5 Max, LFM3-1.7B generates 1,353 tokens per second with the recommended sampling, 3.4x faster than without a drafter."</blockquote><blockquote>"Faster on phones: On a Samsung Galaxy S26 Ultra, LFM3-1.7B generates 178 tokens per second, 4.5x faster than without a drafter."</blockquote><blockquote>"The bigger tree pays off: the phone accepts 5.4 tokens per verification pass for text, against 5.1 on the M5 Max."</blockquote></details>

원문은 M5 Max의 모든 텍스트 데이터셋이 초당 1,000토큰을 넘고, 그리디 디코딩에서는 텍스트가 초당 1,596토큰, 비전이 1,389토큰으로 더 빠르다고도 적었다. 폰에서는 모든 forward pass가 NPU에서 돌고, 수치는 달궈진 상태에서 유지되는 속도라고 밝힌다.

## 4. 맥에서 돌리는 법

원문은 drafter를 쓸 만한 조건을 한 줄로 정리한다. 4비트 LFM3-1.7B나 LFM3-VL-2B를, 여유 연산이 있는 최근 엣지 칩에서 돌릴 때다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Reach for the DFlash2 drafters when you run 4-bit LFM3-1.7B or LFM3-VL-2B on a recent edge chip with spare compute."</blockquote><blockquote>"It needs a chip with Metal 4 Neural Accelerators (M5 or A19 and newer)."</blockquote></details>

`lfm3-metal`은 맥과 iPhone에서 DFlash2 트리 검증을 포함해 두 모델을 돌리는 참조 엔진이다. Metal 4 Neural Accelerators가 있는 M5 또는 A19 이후 칩이 필요하다. 맥에서는 원문이 안내하는 아래 순서를 따른다.

```bash
git clone https://github.com/Liquid4All/lfm3-metal.git
cd lfm3-metal
make
uv run chat.py            # LFM3-1.7B
uv run chat.py --vision   # LFM3-VL-2B; /image PATH 로 그림 첨부
```

첫 실행에서는 Q4_0 모델과 DFlash2 drafter를 Hugging Face에서 내려받고, 원문 기준 약 1분이 걸린다. 가중치는 Hugging Face의 LFM3 Drafters 컬렉션에서도 받을 수 있고, 추측 디코딩 가이드는 docs.liquid.ai에 있다고 안내한다.

M5·A19보다 오래된 칩, 예를 들어 M4처럼 여유 연산이 적은 기기를 위해 컬렉션에는 DSpark drafter인 `LFM3-1.7B-DSpark`와 `LFM3-VL-2B-DSpark`도 들어 있다. 원문은 DSpark의 속도 수치를 제시하지 않으므로, M4라면 직접 재 봐야 한다.

## 5. 수치를 읽을 때 주의할 점

- **자체 엔진 기준이다.** 모든 측정은 Liquid AI가 만든 `lfm3-metal`에서 나왔다. llama.cpp나 MLX 같은 다른 런타임에 drafter를 붙였을 때 같은 배율이 나오는지는 원문에 없다.
- **기기와 트리 크기가 같이 바뀐다.** 맥은 15노드, 폰은 34노드 트리로 잰 값이라 두 기기의 배율을 같은 조건의 비교로 읽으면 안 된다. 폰의 배율이 높은 것은 기준선(drafter 없음)이 초당 40토큰으로 낮은 점도 한몫한다.
- **배치 크기 1 기준이다.** 서버에서 여러 요청을 묶어 처리하는 상황의 수치가 아니다.
- **데이터셋이 평균에 섞여 있다.** 텍스트는 다섯 개 세트를 같은 비중으로 섞었다. 내 프롬프트 분포(예: 에이전트 도구 호출 JSON)에서 acceptance rate가 비슷할지는 직접 재 봐야 한다.
- **라이선스와 한국어 성능은 원문에서 확인하지 못했다.** 사용 조건은 Hugging Face의 모델 카드에서 따로 읽어야 하고, 한국어 지원 여부는 이 글이 다루지 못한 범위다.

## 6. 오늘 해볼 것

아래는 원문을 읽고 추린 제안이며 직접 실행해 본 단계는 아니다.

1. 이미 LFM3를 4비트로 쓰고 있고 M5 이후 맥이 있다면 `lfm3-metal`을 받아 `uv run chat.py`로 돌려 본다. drafter가 붙은 상태에서 첫 응답이 나오기까지의 체감 속도를 본다.
2. 같은 프롬프트를 drafter 없이 돌린 값과 나란히 잰다. 비교 기준은 원문의 3.4배가 아니라 내 프롬프트의 초당 토큰 수다.
3. M4 이하 기기라면 DFlash2 대신 DSpark drafter를 먼저 시도한다. 원문이 이 경우를 위해 따로 마련했다고 설명한다.
4. 다른 런타임을 쓰고 있다면 원문 수치를 근거로 도입하지 말고, 해당 런타임이 이 drafter 형식을 지원하는지부터 확인한다.

참고로 DFlash2 draft 모델을 함께 낸 다른 사례로는 [카카오 Kanana-2-o-1.3b 글]({{site.baseurl}}/dev/2026/12/11/kanana-2-o-1-3b.html)이 있다. 그쪽은 vLLM의 `--speculative-config`로 켜는 경로를 다룬다.

## 참고

- [Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters (Liquid AI, Hugging Face Blog)](https://huggingface.co/blog/LiquidAI/lfm3-dflash2){:target="_blank"}
- [lfm3-metal (GitHub, 원문이 안내한 저장소)](https://github.com/Liquid4All/lfm3-metal){:target="_blank"}
