---
layout: post
comments: true
title: "표를 텍스트로 풀지 않고 LLM에 넣는다: NVIDIA Kumo-Labs TLP의 구조와 실행 방법"
description: "NVIDIA가 표 형식 데이터를 새 입력 모달리티로 다루는 분류 모델 Kumo-Labs TLP를 허깅페이스에 공개했다. 표 파운데이션 모델이 읽은 결과를 프로젝터로 LLM 임베딩 공간에 넣는 구조, 설치와 실행 코드, 라이선스 구성, 원문이 밝힌 평가 결과와 제약을 정리했다."
img: nvidia-kumo-labs-tlp_title.webp
date: 2026-12-16 19:20:00 +0900
last_modified_at: 2026-12-16 19:20:00 +0900
tags: [llm, llm-model, nvidia, huggingface, tabular, tabular-foundation-model, kumo-labs-tlp, nemotron, in-context-learning]
related: llm-model
categories: dev
source_url: https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model
source_date: 2026-12-15
---
LLM에 표를 넣으려면 행을 텍스트로 풀어 써야 하고 표가 커지면 컨텍스트 창이 먼저 바닥난다. NVIDIA가 허깅페이스 블로그에 공개한 Kumo-Labs Tabular Language Prediction(TLP)은 표를 텍스트로 풀지 않고 별도의 입력 모달리티로 다룬다. 표 파운데이션 모델(TFM)이 행을 읽고 그 결과를 토큰 몇 개로 바꿔 LLM에 넘긴다. 가중치와 코드가 공개돼 있어 `pip install` 한 줄로 받아 돌릴 수 있다. 이 글에서는 구조, 실행 방법, 라이선스, 원문이 밝힌 평가 결과와 제약을 정리한다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** Kumo-Labs TLP는 NVIDIA Kumo Tabular(TFM)와 Nemotron 3 Nano(LLM)를 프로젝터로 이은 분류 전용 모델이다. 표는 TFM이 읽고 LLM 프롬프트에는 표 설명·컬럼 설명·질의 행의 값·클래스 목록만 텍스트로 들어간다. 그래서 프롬프트 길이가 행 수와 무관하다. 라벨이 붙은 행이 적을 때 텍스트 설명이 예시 부족을 메워 TFM 단독보다 AUROC가 최대 22% 높았다고 원문은 적었다. 설치는 `pip install structured-data-models`이고 Python 3.11, PyTorch 2.7 이상이 필요하다. 분류만 지원하고 대상 클래스는 최대 10개이며 표와 컬럼의 텍스트 설명을 반드시 줘야 한다.

원문은 허깅페이스 블로그의 [NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model){:target="_blank"}이고 페이지에 표시된 발행일은 2026년 12월 15일이다. 글쓴이는 Vid Kocijan을 포함해 페이지에 nvidia 소속으로 표시된 8명이다. 설치 방법과 라이선스 구성은 [모델 카드](https://huggingface.co/nvidia/Kumo-Labs-Tabular-Language-Predictor){:target="_blank"}와 [structured-data-models 저장소](https://github.com/NVIDIA/structured-data-models){:target="_blank"}의 README에서 확인했다. 이 글은 이 세 문서만 읽고 정리했다. 모델을 직접 내려받아 실행해 보지는 않았다. 아래 수치는 모두 원문에서 옮긴 것이다.

## 무엇을 풀려는 모델인가

원문이 짚는 문제는 두 가지다.

- LLM은 큰 표를 다루기 어렵다. 행을 텍스트로 바꾸는 과정에서 구조가 흐려지고 컨텍스트 창이 빠르게 찬다. 분석 라이브러리를 호출하는 에이전트 방식은 효과가 있을 수 있지만 배치 예측으로는 잘 확장되지 않는다고 원문은 적었다.
- TFM은 과제마다 처음부터 학습하고 피처를 만드는 수고를 줄여 주지만 표 바깥의 지식을 받을 통로가 없다. 원문은 TFM이 의미가 제거된 데이터로 학습된다고 설명한다.

원문이 든 예는 사기 탐지다. 새 가맹점의 라벨 붙은 결제 4건을 보는 분석가는 각 필드가 무엇을 기록하는지, 어떤 패턴이 사기 신호인지, 은행이 지난주에 어떤 규칙을 바꿨는지를 함께 안다. 이런 지식은 표 안에 없고 텍스트로 전달된다. TLP는 이 텍스트를 프롬프트로 받고 표는 TFM으로 읽는다.

## 구조: 표를 토큰 몇 개로 바꿔 LLM에 넣는다

원문은 LLaVA 같은 비전-언어 모델에서 착안했다고 밝힌다. 이미지 대신 표가 새 입력 모달리티다.

1. TFM이 라벨 붙은 행(컨텍스트 행)과 질의 행을 함께 읽는다. 공개된 모델은 TFM으로 NVIDIA Kumo Tabular를, LLM으로 NVIDIA Nemotron 3 Nano를 쓴다.
2. 학습된 작은 프로젝터가 질의에 대한 TFM의 표현을 LLM의 토큰 임베딩 공간으로 옮긴다. 결과는 토큰 몇 개다.
3. 프롬프트의 나머지는 일반 텍스트다. 표 설명, 각 컬럼의 이름과 설명, 질의 행의 값, 그리고 답안 글자 하나씩에 대응시킨 클래스 목록이 들어간다.
4. LLM은 글자 하나로 답하고 그 글자들에 대한 확률이 TLP의 클래스 확률이 된다.

핵심은 2번이다. TFM이 행을 몇 개 읽든 LLM 컨텍스트에서 차지하는 자리가 같다. 원문의 시간 측정에 쓰인 71,000행 표는 텍스트로 풀면 21 million 토큰이 넘고, 이는 Nemotron 3 Nano의 262K 토큰 컨텍스트 창의 약 80배, 글 작성 시점 프런티어 LLM 컨텍스트 창의 20배라고 원문은 적었다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"These tokens take up the same portion of the LLM's context regardless of how many rows the TFM reads."</blockquote><blockquote>"The LLM answers with a single letter, and its probabilities over those letters become TLP's class probabilities."</blockquote></details>

## 학습: 합성 데이터만 썼다

TLP는 합성 데이터로만 사전학습됐다. LLM은 표의 통계 분석이 필요한 데이터로 학습되지 않고 TFM은 의미가 제거된 데이터로 학습되므로, 둘을 맞추는 정렬용 합성 코퍼스를 따로 만들었다는 설명이다.

- 데이터는 Kumo Tabular의 학습 데이터와 마찬가지로 구조적 인과 모델(SCM)에서 뽑는다. 다만 스키마를 LLM이 쓰게 해서 상관관계가 세상 지식을 반영하도록 했고 원문은 이를 무작위 SCM(RandomSCM)과 구분해 WorldSCM이라고 부른다.
- 생성한 학습용 표마다 LLM으로 설명문을 만들어 붙였다. LLM에 SCM이나 더 큰 데이터 샘플을 보여 주거나, 학습 데이터와 테스트 데이터 사이에 라벨 기준 변화를 일부러 넣어서 설명문에 표만으로는 알 수 없는 정보가 담기게 했다.
- TFM과 LLM은 LoRA로 미세조정하고 프로젝터는 전체를 학습한다. 표 설명 뒤에 4개, 각 컬럼 뒤에 4개씩 들어가는 소프트 프롬프트 토큰도 함께 학습하며 이 토큰은 표들 사이에 공유된다.
- 100만 건이 넘는 생성 예시로 10,000 스텝을 학습했다. 원문은 이 데이터를 코드와 함께 곧 공개하겠다고 밝혔다. 글 작성 시점에 공개된 것은 아니다.

원문은 이 코퍼스가 행에서 나온 증거와 주어진 텍스트를 어떻게 저울질할지, 텍스트가 데이터의 패턴을 뒤집어야 하는 경우까지 가르치기 위한 것이라고 설명한다.

## 설치와 실행

모델 카드와 저장소 README 기준이다. `structured-data-models` 패키지는 Python 3.11, PyTorch 2.7 이상에서 쓸 수 있다.

```bash
pip install structured-data-models
```

<details class="evidence"><summary>원문 근거</summary><blockquote>"The `structured-data-models` package is available from Python 3.11 and PyTorch 2.7 onwards."</blockquote></details>

라이브러리는 처음 쓸 때 허브에서 가중치를 내려받고 전처리와 프롬프트 구성, 추론을 맡는다. 저장소 README는 CUDA 워크로드라면 데이터프레임 연산을 GPU에 두기 위해 `cudf`를 함께 설치하기를 권한다.

아래는 모델 카드에 실린 iris 데이터셋 예제를 그대로 옮긴 것이다. 원문 블로그의 코드는 `df`와 `device` 준비 부분이 빠진 축약본이다.

```python
import torch
from sklearn.datasets import load_iris

import sdm

iris = load_iris(as_frame=True)
df = iris.frame.sample(frac=1, random_state=0)
df["target"] = iris.target_names[df["target"]]
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

table = sdm.TableTensor.from_pandas(
    df=df,
    stypes=sdm.infer_stypes(df, overrides={"target": "categorical"}),
    device=device,
)
model = sdm.models.kumo.KumoLabsTLP(device=device)

probs = model(
    x_context=table[:15].drop_columns("target"),
    y_context=table[:15, "target"],
    x_query=table[15:47].drop_columns("target"),
    description="Flower measurements of iris plants",
    column_descriptions={
        "sepal length (cm)": "Length of the sepal in centimeters",
        "sepal width (cm)": "Width of the sepal in centimeters",
        "petal length (cm)": "Length of the petal in centimeters",
        "petal width (cm)": "Width of the petal in centimeters",
        "target": "Iris species",
    },
)

print(probs)
```

읽는 법은 이렇다. `x_context`와 `y_context`가 라벨 붙은 예시 행과 그 라벨이고 `x_query`가 예측할 행이다. `description`은 표 설명, `column_descriptions`는 컬럼별 설명이다. 모델 카드는 표와 모든 컬럼을 설명하라고 적었고 뒤에서 보듯 이 설명이 없으면 성능이 나오지 않는다는 것이 원문의 제약 사항이다.

예제는 `torch.cuda.is_available()`이 거짓이면 CPU로 떨어지게 써 있다. 다만 필요한 GPU 메모리나 CPU에서의 실행 시간은 세 문서 어디에도 나와 있지 않다. 허깅페이스 모델 목록에는 크기가 4B로 표시된다.

## 라이선스: 구성 요소마다 다르다

블로그는 OpenMDW-1.1 라이선스로 상업적 이용이 가능하다고 한 줄로 적었지만 모델 카드를 보면 구성 요소별로 나뉜다.

| 대상 | 라이선스 | 출처 |
|---|---|---|
| 인코더·프로젝터·프롬프트 가중치(`tabular.safetensors`) | OpenMDW 1.1 | 모델 카드 |
| 언어 모델(`lm/`)과 토크나이저(`tokenizer/`) | NVIDIA Nemotron Open Model License | 모델 카드 |
| `structured-data-models`의 NVIDIA 작성 소스 코드 | Apache License 2.0 | 저장소 README |

언어 모델과 토크나이저는 NVIDIA Nemotron 3 Nano 4B를 미세조정한 것이라 그쪽 라이선스를 따른다는 설명이다. 저장소에는 TabICLv2 유래 코드(BSD 3-Clause) 같은 제3자 코드도 들어 있으니 `THIRD_PARTY_LICENSES.md`를 함께 봐야 한다. 사내 서비스에 넣을 계획이면 OpenMDW 1.1만 확인해서는 부족하고 [NVIDIA Nemotron Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-nemotron-open-model-license/){:target="_blank"} 조건까지 읽어야 한다. 블로그는 이 모델을 연구용 모델(research model)이라고 부른다.

## 평가 결과

평가는 TabArena, BeyondArena, STRABLE 벤치마크에서 고른 31개 데이터셋으로 했다. 최대 8개 클래스 분류이고 컨텍스트 행은 최대 8192개까지다. 비교 대상은 TLP를 이루는 TFM과 LLM 각각이다. 표마다 벤치마크의 공개 자료에 근거한 텍스트 설명을 에이전트로 만들었고 프롬프트는 실험에 포함하지 않은 검증 분할에서 예측 오차가 최소가 되도록 다듬었다고 원문은 밝혔다.

결과는 그래프 세 장으로 제시됐고 개별 측정값은 표로 나와 있지 않다. 아래는 원문 본문이 문장으로 적은 내용만 옮긴 것이다.

- **컨텍스트 행이 적을 때(이진 분류, AUROC)**: TLP가 TFM과 LLM을 모두 앞선다. TFM이 TLP의 2행 성능에 맞추려면 컨텍스트 행 64~256개가 필요했다. 컨텍스트가 적은 구간에서 TLP의 AUROC는 TFM 대비 최대 22%, LLM 대비 12% 높았다.
- **컨텍스트 행이 많을 때**: LLM은 컨텍스트가 바닥나 TFM보다 훨씬 낮은 성능으로 떨어진다. TLP는 TFM보다 앞서거나 오차 범위 안에 머물고 행 수가 늘수록 차이가 줄어든다. 원문은 컨텍스트가 클 때는 벤치마크 데이터의 통계적 패턴이 프롬프트의 내용을 이미 담고 있기 때문일 것이라고 추정했다.
- **다중 분류(음의 로그 우도)**: 비슷한 양상이지만 LLM은 모든 컨텍스트 크기에서 TFM보다 낮다. TLP는 둘 모두에 유의미하게 앞서고 TFM과의 차이는 컨텍스트가 커질수록 좁혀진다.
- **추론 시간**: TLP의 프롬프트 길이는 행 수에 따라 늘지 않으므로 행이 적은 구간에서는 실행 시간이 거의 일정하고 행이 많아지면 TFM의 실행 시간에 가까워진다. TFM의 실행 시간은 TLP의 하한이다. LLM이 아직 돌아가는 가장 큰 컨텍스트 크기에서 TLP가 15배 빠른 추론을 보였다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"In general, at low context sizes, TLP improves on AUROC vs. the TFM by up to 22%, and on the LLM by 12%."</blockquote><blockquote>"At the largest context size where the LLM still runs, Kumo-Labs TLP demonstrates 15x faster inference."</blockquote></details>

읽을 때 감안할 점이 둘 있다. 비교 대상이 TLP 자신의 구성 요소 둘뿐이고 다른 TFM이나 다른 LLM과의 비교는 원문에 없다. 그리고 프롬프트를 검증 분할에서 오차가 최소가 되도록 다듬었으므로, 대충 쓴 설명으로 같은 이득이 나온다는 근거는 아니다. 이 두 가지는 원문의 평가 설정에서 내가 읽어 낸 해석이다.

## 제약

원문이 직접 밝힌 제약이다.

- 분류 과제만 학습했다. 대상 클래스는 최대 10개다. 회귀는 지원하지 않는다는 뜻이다.
- 표와 컬럼의 텍스트 설명을 반드시 줘야 예측 과제에서 성능이 나온다.
- 학습과 주요 실험에서 컨텍스트 행에는 각 클래스의 예시가 최소 1개씩 들어 있었다. 본 적 없는 클래스를 예측하는 경우는 논문의 사례 연구로만 다뤘다.
- 표에 붙는 텍스트는 바탕 LLM의 컨텍스트 한도를 그대로 따른다. Nemotron 3 Nano의 경우 262k 토큰이다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Kumo-Labs TLP is trained for classification tasks only, on up to 10 target classes."</blockquote></details>

## 개발 환경에서 써 볼 만한 자리

여기부터는 원문 내용이 아니라 내 판단이다.

에이전트가 표를 다루는 흔한 방식은 둘이다. 행을 프롬프트에 붙여 넣거나, pandas 같은 분석 도구를 호출하게 하는 것이다. 앞의 것은 표가 커지면 컨텍스트가 넘치고 뒤의 것은 원문 지적대로 배치 예측으로 잘 확장되지 않는다. TLP는 그 사이에 놓을 수 있는 분류 전용 도구다. 라벨이 몇 건뿐인 새 분류 과제에 업무 규칙을 텍스트로 얹어 확률을 받아 보는 용도라면 시도해 볼 만하다.

반대로 맞지 않는 경우도 분명하다. 회귀나 클래스가 10개를 넘는 과제는 대상이 아니다. 라벨 붙은 행이 충분히 많으면 원문 결과에서도 TFM 단독과 차이가 줄어들므로, 같은 라이브러리의 `KumoTabular`만 쓰는 편이 가볍다. 컬럼 설명을 쓸 사람이 없는 표라면 이 모델의 전제가 성립하지 않는다.

온프렘에서 쓰려면 먼저 확인할 것은 세 가지다. 가중치를 처음 쓸 때 허브에서 내려받으므로 폐쇄망이면 미리 받아 둘 방법을 저장소 문서에서 찾아야 한다. 필요한 GPU 메모리는 문서에 없으니 직접 재야 한다. 라이선스는 위 표대로 구성 요소별로 확인한다.

## 참고

- [NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs (Hugging Face Blog, 2026-12-15)](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model){:target="_blank"}
- [nvidia/Kumo-Labs-Tabular-Language-Predictor 모델 카드](https://huggingface.co/nvidia/Kumo-Labs-Tabular-Language-Predictor){:target="_blank"}
- [NVIDIA/structured-data-models 저장소](https://github.com/NVIDIA/structured-data-models){:target="_blank"}
- [Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning (arXiv 2612.11190)](https://arxiv.org/abs/2612.11190){:target="_blank"} — 모델 카드가 가리키는 논문. 이 글을 쓰면서 읽지는 않았다.
- [nvidia/Kumo-Tabular](https://huggingface.co/nvidia/Kumo-Tabular){:target="_blank"}
- [nvidia/NVIDIA-Nemotron-3-Nano-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-4B-BF16){:target="_blank"}
