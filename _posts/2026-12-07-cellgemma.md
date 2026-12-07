---
layout: post
comments: true
title: "CellGemma 공개: Gemma 4 E4B를 세포 반응 예측 전용으로 고친 Apache 2.0 모델"
description: "Google DeepMind가 약물·유전자 교란에 대한 세포 반응을 예측하는 CellGemma를 Apache 2.0으로 공개했다. Gemma 4 E4B에 유전자 전용 토큰 약 2만 개를 더하고 평균 반응과의 차이만 예측하게 만든 구조, bfloat16 기준 약 18GB VRAM이라는 실행 조건, 고정 프롬프트 형식과 디코더 선택 같은 사용 제약을 원문과 모델 카드 기준으로 정리했다."
img: cellgemma_title.webp
date: 2026-12-07 19:00:00 +0900
last_modified_at: 2026-12-07 19:00:00 +0900
tags: [llm, llm-science, deepmind, gemma, cellgemma, open-models, single-cell, domain-finetuning]
related: llm-science
categories: dev
source_url: https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/
source_date: 2026-12-01
---

Google DeepMind가 후보 치료제에 인간 세포가 어떻게 반응하는지 예측하는 공개 모델 CellGemma를 내놓았다. 범용 소형 언어모델인 Gemma 4 E4B를 바탕으로 만들었고, 가중치는 Apache 2.0 라이선스로 Hugging Face에 올라와 있다. 생물학 모델이지만 이 글은 다른 쪽을 본다. 대화용 소형 모델을 대화를 하지 않는 도메인 전용 예측기로 바꿀 때 어떤 설계를 택했는지, 그리고 내려받아 돌리려면 무엇이 필요하고 무엇을 지켜야 하는지다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 공개된 것은 `google/cellgemma-e4b` 하나이고 라이선스는 Apache 2.0이다. 모델 카드 기준 유효 파라미터는 4.5B, 컨텍스트는 16K 토큰이다. 추론 문서는 bfloat16 전체 정밀도로 약 18GB VRAM이 든다고 적고, 16GB급 GPU에서는 4비트 로딩을 안내하지만 그 정확도는 검증하지 않았다고 밝힌다. 설계의 핵심은 세 가지다. 유전자 이름마다 전용 토큰을 주고, 전체 반응이 아니라 데이터셋 평균 반응과의 차이만 예측하고, 순위 목록으로 나온 출력을 데이터셋별 소형 MLP 디코더가 연속값으로 되돌린다. 대화형 모델이 아니고 학습 때 쓴 프롬프트 형식을 그대로 지켜야 한다. 연구용이며 임상 용도는 금지다.

원문은 Google DeepMind 블로그의 [CellGemma: Predicting cell responses to help accelerate cancer research](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/){:target="_blank"}이고 페이지의 발행 시각은 2026년 12월 1일이다. 글쓴이는 Google DeepMind의 Shekoofeh Azizi와 Joelle Barral이다. 이 글은 원문과 함께 [Hugging Face 모델 카드](https://huggingface.co/google/cellgemma-e4b){:target="_blank"}, [Gemma 문서의 추론 안내](https://gemma.ai/models/cellgemma/inference/){:target="_blank"}를 읽고 정리했다. 모델을 직접 실행해 보지는 않았다. 아래 수치와 코드는 모두 이 세 문서가 적은 것이다.

## 공개된 것

| 항목 | 값 | 출처 |
| --- | --- | --- |
| Hugging Face ID | `google/cellgemma-e4b` | 모델 카드 |
| 라이선스 | Apache 2.0 | 원문, 모델 카드 |
| 기반 구조 | Gemma 4 E4B (Dense) | 모델 카드 |
| 전체 파라미터 | 8B (임베딩 포함) | 모델 카드 |
| 유효 파라미터 | 4.5B | 모델 카드 |
| 레이어 수 | 42 | 모델 카드 |
| 컨텍스트 길이 | 16K 토큰 | 모델 카드 |
| 어휘 크기 | 282K | 모델 카드 |
| 입출력 | 텍스트 입력, 순위가 매겨진 유전자 목록 출력 | 모델 카드 |

저장소에는 모델 가중치 외에 데이터셋별 디코더(`decoders/<dataset>/`), 예제용 대조군 세포(`controls_sample.json`), 유전자 설명 문장(`kg_sentences.json`)이 함께 들어 있다. 원문은 Hugging Face Space, Google Colab, Google AI Studio에서도 써 볼 수 있다고 안내한다.

원문이 내세우는 것은 크기다. 클라우드 클러스터 없이 워크스테이션 GPU 한 장에서 대규모 가상 스크리닝을 돌릴 수 있다는 것이다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"CellGemma’s small footprint means biological scientists around the world can run large-scale virtual screens quickly, privately and affordably, directly on a single modern workstation GPU."</blockquote></details>

## 범용 모델을 도메인 예측기로 바꾼 세 가지 선택

원문은 CellGemma가 작년의 27B 모델의 6분의 1 크기이면서 단순 통계 평균보다 거의 50% 더 많은 생물학적 신호를 잡는다고 적고, 그 이유로 설계 선택 세 가지를 든다. 생물학을 몰라도 도메인 파인튜닝을 하는 사람이라면 참고할 만한 내용이다.

### 유전자마다 토큰 하나

일반 토크나이저는 낯선 유전자 이름을 여러 조각으로 쪼갠다. CellGemma는 기반 토크나이저에 인간 단백질 코딩 유전자 기호를 추가해 유전자 하나가 토큰 하나가 되게 했다. 원문은 이 수를 '거의 20,000개', 모델 카드는 20K라고 적는다. 유전자의 정체가 유지되고 같은 컨텍스트에 더 긴 유전자 열을 담을 수 있다. 세포 하나는 발현량이 높은 순서로 유전자를 늘어놓은 문장으로 표현한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Standard language models split unfamiliar gene names into smaller pieces called tokens. Instead, we gave CellGemma nearly 20,000 dedicated tokens so each human gene is treated as a single whole unit."</blockquote></details>

### 전체가 아니라 평균과의 차이만 예측

세포에 교란을 가하면 반응의 상당 부분은 어떤 처리를 하든 비슷하게 나타난다. CellGemma는 처리 후 발현 전체를 예측하지 않고, 데이터셋 전체의 평균 이동(mean shift)에서 벗어나는 부분만 예측한다. 입력에 평균 예측을 함께 넣어 주고 모델은 그 잔차만 낸다. 출력은 평균 대비 올라가는 유전자를 `+GENE`, 내려가는 유전자를 `-GENE` 형식으로 순위대로 나열한 목록이다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Rather than predicting the full response, CellGemma predicts the residual from a mean-shift baseline."</blockquote></details>

### 순위 목록을 연속값으로 되돌리는 2단계 구조

언어모델은 유전자 순위 목록까지만 낸다. 이것을 연속적인 발현량과 로그 폴드 변화(LFC) 벡터로 바꾸는 일은 `ExpressionDecoder`라는 데이터셋별 소형 MLP가 맡는다. 모델 카드에 따르면 CellGemma 체크포인트 하나가 모든 데이터셋과 교란 유형을 처리하고, 디코더만 데이터셋마다 다르다. 저장소에 들어 있는 디코더는 다음과 같다.

- 저분자 약물: `tahoe, l1000, emeraldbay, sciplex`
- CRISPR 유전자 교란: `nadig/replogle, vcc, norman`
- 사이토카인·임상: `parse, dong, tisch`

수치 회귀를 언어모델에 직접 시키지 않고 이산 출력과 작은 회귀 모델로 나눈 구조다. 새 측정 방식에 맞출 때 큰 모델을 다시 학습하지 않고 디코더만 다시 학습하면 된다.

## 실행 조건

추론 문서는 필요한 메모리를 구체적으로 적는다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Running CellGemma in full bfloat16 takes roughly 18 GB of VRAM."</blockquote></details>

16GB T4 같은 더 작은 GPU에서는 `bitsandbytes`를 설치하고 `BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_compute_dtype=torch.bfloat16)`로 4비트 로딩을 하라고 안내한다. 다만 조건이 붙어 있다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Note that 4-bit quantization is intended for lightweight demos—its accuracy has not been formally benchmarked."</blockquote></details>

모델 카드의 벤치마크 수치를 재현하려면 4비트가 아니라 bfloat16으로 돌려야 한다는 뜻으로 읽힌다. 의존성 설치와 모델 로딩은 모델 카드에 다음과 같이 나와 있다.

```bash
pip install -U transformers torch accelerate safetensors huggingface_hub
```

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL_ID = "google/cellgemma-e4b"
tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
model = AutoModelForCausalLM.from_pretrained(
    MODEL_ID, device_map="auto", dtype=torch.bfloat16
).eval()
```

위 코드는 모델 카드 예제에서 로딩 부분만 옮긴 것이다. 디코더 클래스 정의와 프롬프트 조립, 발현량 재구성까지 포함한 전체 예제는 모델 카드와 추론 문서에 있다.

## 지켜야 하는 사용 규칙

CellGemma는 대화형 모델이 아니다. 모델 카드는 프롬프트 엔지니어링으로 대화형으로 만들 수도 없다고 적는다. 학습 때 쓴 형식에서 벗어나면 예측이 나빠질 수 있다는 경고가 붙어 있다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"CellGemma was trained on a fixed prompt template, and changing it can degrade predictions."</blockquote></details>

모델 카드의 권장 사항을 추리면 다음과 같다.

- 샘플링은 평가 설정과 같게 한다: `do_sample=True`, `temperature=0.7`, `max_new_tokens=8192`.
- 프롬프트는 Gemma 4의 턴 형식 `<bos><|turn>user\n{prompt}<turn|>\n<|turn>model\n`으로 감싸고, `<bos>`가 두 번 붙지 않도록 `add_special_tokens=False`로 토크나이즈한다.
- 구역 순서와 라벨을 그대로 둔다: 서문 → 교란 설명 → `Source:` → `Mean Global prediction:` → `Target:`. 서문은 예제에 있는 문장을 한 글자도 바꾸지 않는다.
- 시스템 프롬프트, `<|think|>` 토큰, 자유 형식 질문을 넣지 않는다. 사고 모드를 지원하지 않는다.
- `Source:`에는 발현량이 0보다 큰 유전자 상위 1,000개를 높은 순으로 적는다. 유전자 기호는 대문자 HGNC 기호를 쓴다.
- 약물은 `Drug name:`, `Drug SMILES:`, `Concentration:`(단위 명시, 예: `0.5 uM`)으로, 유전자 교란은 `Gene knockdown:` 뒤에 `kg_sentences.json`의 설명 문장을 붙여 적는다. 유전자 기호만 적지 않는다.
- 출력에서 `+`, `-`로 시작하는 토큰만 파싱하고 데이터셋 유전자 목록에 없는 토큰은 버린다. 앞에 나온 유전자일수록 잔차 변화가 크다는 뜻이므로 순서를 유지해 디코더에 넘긴다.

추론 문서의 빠른 시작 예제는 `MAX_NEW_TOKENS`를 50으로 두고 있다. 예제가 빨리 끝나도록 한 값이고, 모델 카드 벤치마크와 같은 전체 예측을 얻으려면 8192로 올리라고 문서가 따로 적는다. 예제를 그대로 복사해 쓰면 잘린 목록을 받게 된다.

디코더는 자기 측정 방식과 세포 맥락에 맞는 것을 골라야 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Decoders don't transfer across assays with different normalization or sequencing technology (for example, bulk L1000 vs. single-cell)."</blockquote></details>

새 측정 방식에는 소량의 대응 데이터로 디코더를 다시 학습하라는 것이 모델 카드의 안내다.

## 벤치마크

모델 카드는 10개 교란 벤치마크의 32개 홀드아웃 분할에서 CellGemma와 평균 이동 기준선을 비교한다. 지표는 Pearson Δ다. 원문은 연구에서 비교한 모델 가운데 CellGemma만 32개 평가 전부에서 모집단 평균을 넘었다고 적는다. 아래는 모델 카드 표에서 일부 행을 그대로 옮긴 것이다.

| 데이터셋 | 분할 | CellGemma | 평균 이동 기준선 |
| --- | --- | --- | --- |
| Tahoe | Unseen Perturbation | 0.56 ± 0.02 | 0.26 ± 0.02 |
| Tahoe | Unseen Cell Line | 0.73 ± 0.01 | 0.59 ± 0.02 |
| EmeraldBay | Unseen Perturbation | 0.25 ± 0.01 | 0.05 ± 0.01 |
| L1000 | Unseen Cell Line | 0.15 ± 0.01 | 0.13 ± 0.01 |
| Dong | Unseen Cell Type | 0.53 ± 0.06 | 0.50 ± 0.06 |
| VCC | Unseen Perturbation | 0.16 ± 0.02 | 0.11 ± 0.01 |
| Norman | One Gene Seen | 0.49 ± 0.02 | 0.46 ± 0.02 |
| TISCH | Cross-Study | 0.28 ± 0.02 | 0.05 ± 0.01 |

표에서 읽을 수 있는 것은 두 가지다. 기준선을 넘는다는 주장은 옮긴 행에서 모두 성립한다. 그러나 차이의 크기는 분할마다 크게 다르다. Tahoe나 TISCH처럼 기준선과 뚜렷하게 벌어지는 분할이 있고, L1000의 Unseen Cell Line이나 Dong의 Unseen Cell Type처럼 표기된 오차 범위 안에서 기준선과 겹치는 분할도 있다. '모든 평가에서 기준선을 넘었다'는 문장과 '모든 평가에서 크게 앞섰다'는 다른 말이다. 다른 모델과의 비교 수치는 모델 카드에 없고 원문이 링크한 프리프린트에 있는데, 이 글에서는 프리프린트를 확인하지 않았다.

## 원문이 보고한 실험실 검증

원문은 예측이 실제 세포에서 맞는지 학계 협력 기관과 함께 확인했다고 적는다. 과제는 표면 항원이 적거나 없는 종양 세포를 같은 항원을 겨냥하는 CAR T 세포에 반응하게 만들 수 있는가였다. 대상 항원은 GPNMB다. CellGemma로 인간 유전자 거의 20,000개에 대한 전장 유전체 스크린과 약물 15,000개에 대한 화학 스크린에 걸쳐 백만 건이 넘는 가상 시뮬레이션을 돌려 GPNMB 발현을 높일 후보 약물의 우선순위를 매겼고, 그 후보를 GPNMB가 낮거나 검출되지 않는 갑상선암 세포주에서 시험했다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Several of the prioritized drugs successfully increased GPNMB protein expression on the tumor cells."</blockquote></details>

원문에 따르면 이 약물로 종양 세포를 미리 처리한 뒤 GPNMB CAR T 세포와 함께 배양하자 종양 세포가 제거됐고, CAR T 세포만으로는 그렇지 못했다. 원문은 이를 실험실 수준의 개념 증명이라고 부른다. 어떤 약물이었는지, 후보 가운데 몇 개가 효과를 냈는지는 원문 본문에 나오지 않는다.

## 할 수 없는 것

모델 카드의 제한 사항은 분명하다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"CellGemma is intended strictly for research purposes and must not be used for clinical diagnosis, patient care, or medical decision-making."</blockquote></details>

- 임상 진단, 환자 진료, 의료 의사결정에 쓸 수 없다. 연구용이다.
- 예측은 고처리량 실험 스크린에서 배운 통계적 패턴이다. 모델 카드는 모든 가설과 후보 표적을 실험실에서 따로 검증하라고 적는다.
- 연속 발현값 재구성은 대조군 프로파일과 데이터셋에 맞는 디코더에 기댄다. 정규화가 다른 새 측정 방식에는 디코더 재학습이 필요하다.
- 일반 언어모델과 달리 대화 정렬이나 지시 따르기 안전 튜닝을 거치지 않았다. 출력이 유전자 기호뿐이라 대화형 안전 위험은 직접 드러나지 않지만, 예측을 해석하고 적용하는 단계의 안전장치는 쓰는 쪽 책임이라고 모델 카드는 적는다.

## 정리

세포 생물학을 하지 않는 사람에게 CellGemma가 주는 것은 소형 공개 모델을 도메인 전용으로 고친 구체적인 사례다. 어휘를 도메인 단위로 늘리고, 흔한 부분은 기준선에 맡기고 차이만 예측하게 하고, 연속값은 작은 디코더로 분리했다. 그 대가로 프롬프트 형식이 고정되고 대화 기능이 사라졌다. 생물학 쪽 독자라면 Apache 2.0 가중치와 약 18GB VRAM이라는 조건으로 지금 로컬에서 돌려 볼 수 있지만, 자기 데이터에 쓰려면 전처리 규칙과 디코더 선택을 모델 카드대로 맞추는 일이 먼저다.

## 참고

- 원문: [CellGemma: Predicting cell responses to help accelerate cancer research](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/){:target="_blank"} (Google DeepMind, Shekoofeh Azizi·Joelle Barral, 2026-12-01)
- 모델 카드: [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b){:target="_blank"} (Hugging Face)
- 모델 카드(Gemma 문서): [CellGemma model card](https://gemma.ai/models/cellgemma/model-card/){:target="_blank"}
- 추론 안내: [Predict cellular perturbations with CellGemma](https://gemma.ai/models/cellgemma/inference/){:target="_blank"} (Gemma 문서)
- 프리프린트: [Predicting Transcriptional Responses to Diverse Perturbations with CellGemma](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf){:target="_blank"} (원문이 링크함. 이 글에서는 확인하지 않음)
- 데모: [CellGemma Hugging Face Space](https://huggingface.co/spaces/google/cellgemma){:target="_blank"}
