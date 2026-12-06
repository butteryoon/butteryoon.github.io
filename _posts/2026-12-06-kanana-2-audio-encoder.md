---
layout: post
comments: true
title: "카카오 Kanana-2-audio-encoder 공개: 청크 크기 하나로 스트리밍과 긴 녹음을 오가는 오디오 인코더"
description: "카카오가 자체 오디오 인코더 Kanana-2-audio-encoder의 Medium Plus와 Tiny 가중치를 Kanana Open 라이선스로 공개했다. 80ms부터 30초까지 추론 시 청크 크기를 바꿔 지연과 정확도를 고르는 구조, 공개 모델과의 한국어 CER 비교, transformers로 특징을 뽑는 방법과 공개본의 한계를 원문과 모델 카드 기준으로 정리했다."
img: kanana2_audio_encoder_title.webp
date: 2026-12-06 21:00:00 +0900
last_modified_at: 2026-12-06 21:00:00 +0900
tags: [llm, llm-model, kakao, kanana, audio-encoder, asr, streaming, open-models]
related: llm-model
categories: dev
source_url: https://tech.kakao.com/posts/851
source_date: 2026-12-04
---

카카오가 옴니 언어모델 Kanana-o의 음성 입력을 맡는 자체 오디오 인코더 Kanana-2-audio-encoder의 개발기를 내고 다섯 가지 라인업 가운데 Medium Plus와 Tiny 두 모델의 가중치를 Hugging Face에 공개했다. 이 인코더는 추론할 때 청크 크기 값 하나를 바꿔 80ms 단위 스트리밍과 30초 단위 처리를 같은 가중치로 오간다. 이 글에서는 그 구조가 어떻게 가능한지, 청크 크기에 따라 오류율이 얼마나 달라지는지, 공개된 가중치로 지금 할 수 있는 일과 할 수 없는 일이 무엇인지를 본다. (이 글의 초안은 Orca Bots 가 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 공개된 것은 `kakaocorp/kanana-2-audio-encoder-mediumplus`(598.7M)와 `kakaocorp/kanana-2-audio-encoder-tiny`(121.6M)이고 원문은 상업적 활용이 가능한 Kanana Open 라이선스라고 밝힌다. 추론 시 `attention_chunk_size`로 청크를 80ms(값 1)에서 30초(값 375)까지 바꾼다. 원문 평가에서 Medium Plus의 한국어 평균 CER은 80ms 청크에서 6.52%였고, 비교한 공개 모델은 지원하는 어느 청크 조건에서도 이보다 높았다. 다만 공개본은 특징 추출 전용이라 텍스트를 내는 모듈이 없다. 내려받아 바로 음성 인식기로 쓸 수는 없고 자기 언어모델에 붙이는 인코더로 써야 한다.

원문은 2026년 12월 4일 카카오 테크 블로그에 올라온 [실시간 대화부터 긴 녹음 처리까지 지원하는 Kanana-2-audio-encoder 개발기](https://tech.kakao.com/posts/851){:target="_blank"}이고 글쓴이는 카카오 Multimodal Model Training팀의 Jessie(이지혜)다. 이 글은 원문과 함께 모델 카드 두 건([mediumplus](https://huggingface.co/kakaocorp/kanana-2-audio-encoder-mediumplus){:target="_blank"}, [tiny](https://huggingface.co/kakaocorp/kanana-2-audio-encoder-tiny){:target="_blank"})을 읽고 정리했다. 모델을 직접 실행해 보지는 않았다. 아래 수치는 모두 원문과 모델 카드가 보고한 값이다.

## 공개된 것

| 항목 | Medium Plus | Tiny |
| --- | --- | --- |
| Hugging Face ID | `kakaocorp/kanana-2-audio-encoder-mediumplus` | `kakaocorp/kanana-2-audio-encoder-tiny` |
| 파라미터 수(모델 카드) | 598.7M | 121.6M |
| 출력 특징 차원(모델 카드) | 960 | 512 |
| 입력 | 16 kHz mono 오디오 | 16 kHz mono 오디오 |
| 라이선스 | Kanana Open 라이선스 | Kanana Open 라이선스 |

원문은 두 모델의 크기를 599M, 122M으로 적고 모델 카드는 598.7M, 121.6M으로 적는다. 라인업은 Large(약 9억), Medium Plus(약 6억), Medium(약 4억), Small(약 2억), Tiny(약 1억) 다섯 가지인데 가중치가 나온 것은 Medium Plus와 Tiny뿐이다. 라이선스 전문은 각 저장소의 `LICENSE` 파일에 있으니 서비스에 넣기 전에 직접 읽어야 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Kanana-2-audio-encoder-mediumplus(599M)와 Kanana-2-audio-encoder-tiny(122M)의 가중치를 공개합니다. 두 모델은 상업적 활용이 가능한 Kanana Open 라이선스로 제공됩니다."</blockquote></details>

## 청크 크기가 지연과 정확도를 정한다

이 인코더의 어텐션 기본 규칙은 block-causal이다. 음성을 청크 단위로 나누고 각 오디오 토큰은 자기가 속한 청크 내부와 이전 청크까지만 본다. 미래 청크는 보지 못한다. 청크 안에서는 양방향 문맥을 쓰므로 청크를 키우면 한 번에 보는 문맥이 넓어지지만 그 길이만큼 음성이 쌓일 때까지 기다려야 한다. 원문은 30초 청크를 써도 전체 음성을 한 번에 양방향으로 보는 것은 아니라고 짚는다.

청크의 최소 단위는 프론트엔드 구조에서 나온다. 10ms 간격의 log-mel 특징이 stride-2 convolution 레이어 세 개를 거치며 시간축에서 8배 압축되고 그 결과 오디오 토큰 간격이 약 80ms가 된다. 80ms 청크는 오디오 토큰 하나다. convolution은 과거와 현재 입력만 참조하는 causal 구성이고, 위치 임베딩은 학습 가능한 1차원 임베딩을 시간 위치에 절대적으로 매핑해 뒤에 들어올 음성 길이에 영향을 받지 않게 했다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Kanana-2-audio-encoder는 다양한 음성 서비스에 효과적으로 대응할 수 있도록, 하나의 모델에서 청크의 크기를 조절해 스트리밍(streaming)과 논스트리밍(non-streaming) 환경을 모두 지원하도록 설계했습니다."</blockquote></details>

block-causal만으로는 긴 음성의 비용이 해결되지 않는다. 과거 청크를 어디까지 볼지 제한이 없어서 음성이 길어질수록 뒤쪽 토큰이 참조할 과거 토큰이 계속 늘기 때문이다. 원문은 Kanana-2 LLM의 슬라이딩 윈도우 어텐션(SWA)을 가져와 일부 레이어의 참조 범위를 로컬 윈도우로 제한하고 나머지 full attention 레이어가 더 넓은 과거 문맥을 맡게 했다. 여기에 그룹화 쿼리 어텐션(GQA)으로 key·value projection과 캐시 저장 비용을 줄였다.

효과는 긴 음성에서 드러난다. 원문에 따르면 80ms 청크로 10분 길이 음성을 처리할 때 SWA + GQA 구조는 full attention + MHA 대비 처리 시간을 47.5%, 최대 메모리 사용량을 21.9% 줄였다. 두 구조 모두 FlexAttention을 적용해 잰 값이고, 짧은 음성에서는 차이가 크지 않다고 한다. 길이별 곡선은 원문 그림 4에 차트로만 제시돼 있다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"특히 80ms 청크 크기 기준으로 10분 길이의 음성을 처리했을 때, SWA + GQA 구조는 full attention + MHA 대비 처리 시간 47.5%, 최대 메모리 사용량(peak memory) 21.9% 를 절감했습니다."</blockquote></details>

## 학습: LLM 가중치에서 출발해 청크 크기를 섞는다

학습은 Kanana-2-vision-encoder에 썼던 GenLIP의 생성 기반 학습을 오디오로 옮긴 방식이다. 오디오와 대응 텍스트를 단일 트랜스포머에 함께 넣고 다음 텍스트 토큰을 예측한다. 트랜스포머는 무작위 초기화가 아니라 Kanana-2 LLM의 사전 학습 가중치로 초기화한다. 비전 인코더 쪽 이야기는 [카카오 Kanana-2-vision-encoder 개발기]({{site.baseurl}}/kakao-tech/llm-model/vision/2026/10/22/kanana2-vision-encoder.html)에서 다뤘다.

여러 청크 크기를 한 모델이 지원하게 만든 방법은 단순하다. 매 학습 microbatch마다 80ms~30초 범위의 청크 크기 중 하나를 무작위로 골라 적용했다. 원문은 이를 하이브리드 학습이라고 부른다. 데이터는 총 100만 시간 분량이고 두 단계로 나눴다. 먼저 1분 이내의 짧은 음성으로 음성과 텍스트의 정렬을 학습하고 그다음 최대 10분까지 길이를 늘렸다. 두 단계 모두 전체 파라미터를 학습했다.

경량화는 구조적 프루닝과 지식 증류로 했다. 약 9억 파라미터의 Large를 teacher로 두고, 제거할 레이어는 청크 크기 조건별로 teacher와 student 후보의 다음 토큰 확률 분포 차이(forward KL 발산)를 재서 동일 가중치로 평균해 골랐다. 특정 청크 크기에만 맞춰 레이어가 잘려 나가는 것을 막기 위해서다. 증류 단계에서도 microbatch마다 청크 크기를 무작위로 골라 teacher와 student에 똑같이 적용하고 full-vocabulary KL 발산 손실로 학습했다.

## 청크 크기별 오류율

아래는 원문 표 2에서 가중치가 공개된 두 모델만 옮긴 것이다. 영어는 WER, 한국어는 CER이고 낮을수록 좋다. 평가 데이터셋 이름은 원문에 나와 있지 않다.

| 모델 | 청크 크기 | 영어 clean | 영어 noisy | 한국어 clean | 한국어 noisy |
| --- | --- | --- | --- | --- | --- |
| Medium Plus (0.6B) | 30s | 1.48 | 3.48 | 5.95 | 6.27 |
| Medium Plus (0.6B) | 1s | 1.53 | 3.75 | 6.07 | 6.46 |
| Medium Plus (0.6B) | 80ms | 1.62 | 4.33 | 6.22 | 6.81 |
| Tiny (0.1B) | 30s | 1.94 | 5.04 | 6.77 | 7.24 |
| Tiny (0.1B) | 1s | 2.04 | 5.59 | 6.99 | 7.41 |
| Tiny (0.1B) | 80ms | 2.31 | 6.51 | 7.39 | 7.99 |

청크를 키우면 오류율이 내려간다. Medium Plus 기준으로 청크를 80ms에서 30초로 늘리면 한국어 CER이 clean/noisy에서 상대적으로 약 4.3%, 7.8% 낮아지고 일반 영어 WER은 약 8.7%, 19.8% 낮아진다고 원문은 적는다. 긴 영어 음성에서는 폭이 더 크다. 30초 청크의 WER이 clean 1.585%, noisy 3.919%로 80ms 대비 상대 오류율이 약 32.7%, 23.6% 줄었다.

한국어 쪽 차이는 작다. Medium Plus의 한국어 clean CER은 80ms에서 6.22, 30초에서 5.95다. 실시간 응답이 필요해 80ms 청크를 써도 한국어 인식 정확도에서 내주는 것이 많지 않다는 뜻이고, 잡음이 있는 영어 입력이라면 청크를 키우는 쪽의 이득이 더 크다.

섞어서 학습하면 최소 청크 성능이 깎이지 않느냐는 의문에 대해 원문은 80ms 고정 청크로만 학습한 스트리밍 전용 모델과 비교했다. 둘 다 80ms 청크로 평가했을 때 한국어 clean CER은 스트리밍 전용 6.25%, 하이브리드 6.22%였고 noisy는 6.67%, 6.81%였다. 일반 영어 clean WER은 둘 다 1.62%, noisy는 4.16%, 4.33%였다. 긴 영어 음성에서는 하이브리드가 오히려 낮았다(clean 2.80% 대 2.36%, noisy 5.20% 대 5.13%).

## 공개 모델과의 비교

원문은 스트리밍과 한국어를 지원하는 공개 음성인식 모델을 골라 비교했고 Whisper는 스트리밍을 지원하지 않지만 기준 모델로 넣었다. 비교 기준은 전체 모델이 아니라 인코더 파라미터 수다. 아래는 원문 표 4의 한국어 CER이고 clean과 noisy의 산술평균이다. `–`는 그 모델이 해당 청크 조건의 결과가 없다는 뜻이다.

| 모델 | 인코더 파라미터 수 | 80ms | 1s | 8s | 30s |
| --- | --- | --- | --- | --- | --- |
| Whisper-large-v3 | 0.6B | – | – | – | 11.77 |
| Nemotron-3.5-ASR-Streaming-0.6B | 0.6B | 20.56 | 15.29 | – | – |
| Voxtral-Mini-4B-Realtime-2602 | 0.9B | 34.41 | 19.37 | – | – |
| Kanana-2-audio-encoder-large | 0.9B | 6.48 | 6.29 | – | 6.24 |
| Kanana-2-audio-encoder-mediumplus | 0.6B | 6.52 | 6.27 | – | 6.11 |
| Qwen3-ASR-1.7B | 0.3B | – | 11.40 | 9.65 | – |
| Qwen3-ASR-0.6B | 0.2B | – | 14.91 | 12.08 | – |
| Whisper-medium | 0.3B | – | – | – | 14.97 |
| Kanana-2-audio-encoder-small | 0.2B | 6.88 | 6.49 | – | 6.33 |
| Kanana-2-audio-encoder-tiny | 0.1B | 7.69 | 7.20 | – | 7.01 |

영어 평균 WER(원문 표 3)에서는 차이가 훨씬 작다. 80ms 청크에서 Medium Plus가 2.98%, Nemotron-3.5-ASR-Streaming-0.6B가 5.95%, Voxtral-Mini-4B-Realtime-2602가 7.21%다. 30초 조건에서는 Whisper-large-v3가 2.74, Medium Plus가 2.48이다. 작은 그룹에서는 Qwen3-ASR-1.7B가 1초 청크에서 2.92로 Kanana-2-audio-encoder-small의 3.03보다 낮다. 영어만 쓴다면 이 인코더를 고를 이유가 한국어만큼 뚜렷하지는 않다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"80ms 청크에서도 Kanana-2-audio-encoder-mediumplus와 Kanana-2-audio-encoder-small의 평균 CER는 각각 6.52%, 6.88%로, 각 그룹의 공개 모델들이 더 큰 청크를 사용한 조건보다 낮았습니다."</blockquote></details>

이 표를 읽을 때 감안할 것이 있다. 원문은 타사 모델 수치를 각 모델의 공식 자료에 보고된 결과로 우선 채우고 공식 자료에 없는 한국어 벤치마크와 특정 청크 조건은 직접 측정했다고 밝힌다. 한국어 수치 대부분이 카카오가 직접 잰 값일 가능성이 높고 평가 데이터가 공개되지 않았으므로, 도입을 검토한다면 자기 도메인의 음성으로 다시 재야 한다. 원문은 정성 비교로 '산방산', '연개소문', '유안타증권' 같은 고유명사가 들어간 발화의 전사 결과도 실었는데, 80ms 청크의 Medium Plus만 세 발화의 고유명사를 모두 맞게 적었다.

## 공개 가중치로 특징 뽑기

모델 카드가 안내하는 설치와 사용법은 다음과 같다. 사용자 정의 코드가 저장소에 들어 있어 `trust_remote_code=True`가 필요하다.

```bash
pip install torch "transformers>=5.5,<6" librosa
```

```python
import librosa
import torch
from transformers import AutoFeatureExtractor, AutoModel

model_id = "kakaocorp/kanana-2-audio-encoder-mediumplus"
processor = AutoFeatureExtractor.from_pretrained(model_id)
model = AutoModel.from_pretrained(
    model_id, trust_remote_code=True, dtype=torch.bfloat16,
).cuda().eval()

audio, _ = librosa.load("example.wav", sr=16000, mono=True)
if not 1280 <= len(audio) <= 300 * 16000:
    raise ValueError("This example accepts 80 ms to 5 min clips.")
inputs = processor(
    audio, sampling_rate=16000, padding="longest",
    pad_to_multiple_of=len(audio), truncation=False,
    return_attention_mask=False, return_tensors="pt",
).input_features.to("cuda")

with torch.inference_mode():
    # Non-streaming: 30-second attention chunks.
    features = model(
        inputs,
        attention_chunk_size=375,
    ).last_hidden_state

    # Streaming mode: 80-ms attention chunks.
    streaming_features = model(
        inputs,
        attention_chunk_size=1,
    ).last_hidden_state

print(features.shape)  # (batch, num_audio_tokens, 960)
```

`attention_chunk_size`는 인코더 출력 토큰 수로 센다. 토큰 하나가 mel 프레임 8개, 약 80ms이므로 값 1이 80ms 청크이고 375가 30초 청크다. 그 사이 값을 넣어 지연과 정확도의 균형을 고르면 된다. Tiny를 쓰려면 `model_id`만 바꾸면 되고 출력 차원은 512가 된다. 예제는 80ms에서 5분까지의 클립을 받도록 길이를 검사한다. 원문은 학습 때 최대 10분까지 다뤘다고 하지만 모델 카드 예제의 상한은 5분이다.

예제 코드는 `.cuda()`와 `bfloat16`을 전제로 한다. CPU 실행 가능 여부와 속도는 모델 카드에 나와 있지 않다.

## 공개본으로 할 수 없는 것

가장 먼저 확인할 제약은 이 공개본이 음성 인식기가 아니라는 점이다. 모델 카드는 특징 추출 전용이며 텍스트나 오디오를 생성하는 모듈이 들어 있지 않다고 명시한다. 인코더의 바탕이 된 Kanana-2-0.9B LLM도 현재 공개되지 않았다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Kanana-2-audio-encoder is a feature-extraction-only model and does not include a text or audio generation module."</blockquote></details>

따라서 위 코드가 돌려주는 것은 오디오 토큰마다 960차원(Tiny는 512차원) 벡터의 열이다. 이것을 글자로 바꾸려면 원문 그림 1의 구조대로 프로젝터를 거쳐 언어모델에 넣어야 하고, 그 프로젝터와 언어모델은 사용자가 준비해 학습해야 한다. 위 표들의 WER·CER을 공개 가중치만으로 재현하는 절차는 원문과 모델 카드 어디에도 나와 있지 않다.

정리하면 이 공개의 쓸모는 다음과 같이 갈린다.

- 음성 입력을 받는 LLM을 직접 만들고 있고 한국어가 주 대상이라면, 인코더 후보로 올려 볼 근거가 있다. 스트리밍용과 배치용 인코더를 따로 두지 않고 `attention_chunk_size`만 바꿔 쓸 수 있다는 점이 운영에서 이점이다.
- 받아서 바로 전사에 쓸 모델이 필요하다면 이 공개본은 해당하지 않는다. Whisper나 Qwen3-ASR처럼 디코더까지 포함된 모델을 써야 한다.
- 온디바이스처럼 자원이 제한된 환경을 본다면 Tiny가 대상이다. 원문 표에서 Tiny의 한국어 평균 CER은 80ms 청크에서 7.69로, 인코더가 더 큰 Whisper-medium의 30초 조건 14.97보다 낮다.

## 참고

- 원문: [실시간 대화부터 긴 녹음 처리까지 지원하는 Kanana-2-audio-encoder 개발기](https://tech.kakao.com/posts/851){:target="_blank"} (카카오 테크, jessie.e, 2026-12-04)
- 모델 카드: [kakaocorp/kanana-2-audio-encoder-mediumplus](https://huggingface.co/kakaocorp/kanana-2-audio-encoder-mediumplus){:target="_blank"}
- 모델 카드: [kakaocorp/kanana-2-audio-encoder-tiny](https://huggingface.co/kakaocorp/kanana-2-audio-encoder-tiny){:target="_blank"}
- 컬렉션: [Kanana-2-audio-encoder - Hugging Face](https://huggingface.co/collections/kakaocorp/kanana-2-audio-encoder){:target="_blank"}
- 관련 원문: [글로벌 최고 수준의 자체 비전 인코더, Kanana-2-vision-encoder 개발기](https://tech.kakao.com/posts/840){:target="_blank"} (카카오 테크)
