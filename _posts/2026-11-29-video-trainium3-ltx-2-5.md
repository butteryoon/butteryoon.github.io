---
layout: post
comments: true
title: "LTX-2.5를 Trainium3에 올린 5일: 10초 영상 5분 20초에서 22초까지, 줄어든 시간은 대부분 호스트였다"
description: "Hugging Face가 AWS Trainium3(trn3.48xlarge)에서 diffusers로 LTX-2.5 영상 생성을 돌린 기록을 정리한다. 샷을 프레임으로 잇는 film JSON 구조, 모델을 NeuronCore에 올리려고 쓴 우회책, 단계별 시간 단축 수치, 공개된 코드와 남은 한계를 원문 기준으로 적는다."
img: video_trainium3_title.webp
date: 2026-11-29 23:00:00 +0900
last_modified_at: 2026-11-29 23:00:00 +0900
tags: [llm-serving, huggingface, diffusers, ltx-2.5, aws-trainium, video-generation, inference-optimization]
related: llm-serving
categories: dev
source_url: https://huggingface.co/blog/video-trainium3
source_date: 2026-11-27
---

Hugging Face 블로그에 AWS Trainium3에서 영상 생성 모델 LTX-2.5를 돌린 기록이 올라왔다. 한 달 동안 쓸 수 있었던 장비의 마지막 5일에 한 실험이고 소리가 붙은 10초 영상 한 편을 만드는 시간이 첫 시도 약 5분 20초에서 22~23초로 줄었다. Trainium3를 쓸 일이 없는 사람에게도 남는 내용이 둘 있다. 하나는 샷을 프레임 단위로 이어 붙여 짧은 영화를 만드는 방식이고 다른 하나는 가속기보다 호스트 쪽에서 더 많은 시간이 빠졌다는 측정 결과다. 이 글은 원문을 요약한 것이고 개발 환경에서 직접 돌려 보지는 않았다. (이 글의 초안은 Orca Bots 가 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 장비는 trn3.48xlarge(64 NeuronCore)다. LTX-2.5의 트랜스포머는 NeuronCore 하나에 들어가지 않아서 처음부터 돌지 않았고 4코어로 쪼갠 첫 시도는 960×544 10초 영상에 약 5분 20초가 걸렸다. 그중 NeuronCore가 실제로 계산한 시간은 약 45초였다. 5일 뒤에는 32코어로 2048×1024 영상을 22~23초에 만들었다. 가중치를 4갈래(텐서 병렬), 영상 토큰을 8갈래(시퀀스 병렬)로 나눈 구성이다. 호스트 시간은 약 280초에서 약 8초로, NeuronCore 시간은 45초에서 15초로 줄었다. 영화는 샷 목록 JSON으로 적고 `from`/`to` 키로 샷끼리 프레임을 넘겨 피사체를 유지한다. 코드는 dacorvo/video-generation 저장소에 있다.

원문은 2026년 11월 27일 Hugging Face 블로그의 [Taking Trainium3 to the Track: Generating Videos with LTX-2.5](https://huggingface.co/blog/video-trainium3){:target="_blank"}이다. 저자는 David Corvoysier, Jingya Huang, Sayak Paul로 적혀 있다.

## 실험의 범위

저자는 AWS와의 파트너십으로 Trainium3 장비(trn3.48xlarge, 64 NeuronCore)를 한 달 쓸 수 있었고 그 기간 대부분은 Hugging Face 모델을 이 장비에서 시험하는 데 썼다고 적었다. 영상 생성은 남은 5일에 한 일이다. 모델은 영상과 소리를 함께 만드는 Lightricks의 [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5-Diffusers){:target="_blank"}다.

목표는 둘이었다. 첫째는 [diffusers](https://github.com/huggingface/diffusers){:target="_blank"}로 예제 수준의 클립이 아니라 대본에서 출발한 짧은 영화를 만들 수 있는지 보는 것이고 둘째는 성능이다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"By the end, once the models were loaded, a 10-second clip with sound took 22 to 23 s to generate, on half of the machine."</blockquote></details>

비교 기준은 조심해서 읽어야 한다. 원문은 CUDA 쪽에서 비교할 만한 실측값을 찾지 못했다고 적는다. 있는 것은 LTX가 밝힌 값 하나로, B200 GPU 네 장에서 720p 10초 클립에 6.8초라는 주장인데 측정 방법이 공개되지 않았다. 그래서 저자는 CUDA를 제쳐 두고 LTX의 온라인 API와 비교했다. LTX가 밝힌 API 수치는 1080p 10초 클립에 23.7초다. 원문의 22~23초는 2048×1024 해상도에서 모델을 올려 둔 상태로, 장비의 절반을 써서 잰 값이다. 저자는 이 값이 API 수치와 맞먹고 1초쯤 앞선다고 적었다. 다만 한쪽은 LTX가 밝힌 값이고 해상도와 측정 조건도 서로 달라서 같은 조건의 벤치마크로 볼 수는 없다.

## 영화는 샷 목록 JSON이다

입력은 film 파일이다. 샷마다 이름과 프롬프트가 있는 JSON 목록으로, 스토리보드와 비슷하다. 원문은 LTX-2.5가 긴 프롬프트에서 결과가 더 좋다고 적고 프롬프트마다 스타일, 피사체, 움직임, 카메라, 빛, 소리를 한 문단으로 썼다. 아래는 원문이 프롬프트를 줄여서 실은 물범 영화 파일이다.

```json
[
 {"name": "dream", "prompt": "Style: cinematic, realistic, shallow depth of field. A plump seal ... is fast asleep on warm golden sand under palm trees ...",
 "seed": 3},
 {"name": "nap", "prompt": "Style: cinematic, realistic, wide-angle lens. ... a plump grey seal is fast asleep on a small ice floe ...",
 "seed": 1, "to": {"shot": "iceberg", "frames": 9}},
 {"name": "iceberg", "prompt": "Style: cinematic, realistic, wide-angle lens. ... the whole iceberg slowly rolls over ... and washes over the seal. ..."},
 {"name": "shake", "prompt": "Style: cinematic, realistic, wide-angle lens. ... It slowly shakes its head and body ... and flops down on its belly on the floe, ...",
 "from": {"shot": "iceberg", "frames": 25}}
]
```

`seed`는 여러 테이크 중 고른 것을 고정하는 값이다. 샷을 잇는 키는 둘이다.

- `from`: 앞선 샷의 마지막 프레임에서 시작한다. 마지막 프레임 하나에서 시작하면 컷을 넘어 피사체의 모습이 유지되고, 마지막 25프레임(1초)에서 시작하면 움직임까지 이어진다.
- `to`: 뒤에 올 샷의 첫 프레임에서 끝나도록 만들어 그 샷으로 이어지게 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"This chaining is the point, since prompts alone do not keep a subject from one shot to the next"</blockquote></details>

만드는 순서도 원문에 있다. 앞 샷을 차례로 이어 가는 방식(straight ahead)과, 핵심 샷을 먼저 만들고 앞뒤 샷을 거기에 맞추는 방식(pose to pose)이다. 물범 영화는 뒤쪽 방식으로 만들었다. 빙산이 뒤집히며 물범에게 물이 쏟아지는 `iceberg`가 핵심 샷이라 먼저 만들었고 `nap`은 `iceberg`의 첫 9프레임에서 끝나고 `shake`는 `iceberg`의 마지막 25프레임에서 시작한다. `dream`은 따로 만들어 컷으로 붙였다.

diffusers 쪽에서는 파이프라인 셋이 LTX-2.5의 모델을 함께 쓴다.

- `LTX2Pipeline`: 프롬프트만으로 샷을 만든다.
- `LTX2ConditionPipeline`: 다른 샷의 프레임에서 시작하거나 끝나는 샷을 만든다.
- `LTX2LatentUpsamplePipeline`: 잠재 표현을 2배로 키운다.

앞의 두 파이프라인은 모델 카드의 2단계 증류 레시피를 따른다. 8스텝을 돌린 뒤 세 번째 파이프라인으로 업스케일하고 마지막 3스텝을 더 돈다. 원문에 따르면 생성은 전부 diffusers 파이프라인이 하고 영화를 다루는 부분은 그 위에 얹은 약 160줄의 파이썬이다. film 파일을 읽고, 키프레임이 필요한 샷보다 먼저 만들어지도록 샷 순서를 정하고, 넘겨줄 프레임을 잘라 낸 다음 트리밍, 자막, 소리 크기 맞추기, 조립을 한다. 코드는 [dacorvo/video-generation](https://github.com/dacorvo/video-generation){:target="_blank"}에 있고 완성한 영화와 JSON 파일은 같은 이름의 [Hugging Face 버킷](https://huggingface.co/buckets/dacorvo/video-generation/tree/entertainment){:target="_blank"}에 있다.

## 첫 시도와 5일 뒤

<details class="evidence"><summary>원문 근거</summary><blockquote>"Out of the box, the model does not run on the NeuronCores: the transformer does not fit on one, and diffusers has no plan to split it."</blockquote></details>

처음 돌아간 구성은 모델 카드의 파이프라인에 패치 몇 개를 붙이고 트랜스포머를 4코어에 나눈 것이다. 목표 해상도는 이 구성으로 닿지 않았다.

| 소리 포함 10초 클립 | NeuronCore 수 | 전체 시간 | NeuronCore에서 쓴 시간 | 첫 시도 대비 |
|---|---|---|---|---|
| 첫 시도, 960×544 | 4 | 5분 20초 | 45초 | 1× |
| 최적화 후, 2048×1024(픽셀 약 4배) | 32 | 22~23초 | 15초 | 14× |

원문은 여기까지 가는 작업을 셋으로 나눈다. 모델을 NeuronCore에서 돌게 하는 일(텐서 병렬), 더 많은 코어에 나누는 일(시퀀스 병렬), 호스트가 코어 속도를 따라가게 하는 일이다. 최종 구성은 TP-4 × SP-8이다. 가중치를 4갈래로 나눠 층마다 한 띠씩 코어에 싣고 영상 토큰을 8갈래로 나눠 클립의 한 구간씩 맡긴다. 4 × 8로 클립 하나에 32코어가 붙는다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"The biggest end-to-end savings came from the host: the low-hanging fruit, since that is obviously where the waste was."</blockquote></details>

## 돌아가게 만든 우회책

원문 표를 옮긴다.

| 문제 | 우회책 | 결과 |
|---|---|---|
| 트랜스포머가 NeuronCore 하나에 들어가지 않고 diffusers에 텐서 병렬 계획이 없다 | 병렬 계획과, 한 랭크의 헤드만 계산하는 어텐션 프로세서를 직접 작성 | 트랜스포머가 4코어에서 돈다 |
| 텍스트 인코더가 트랜스포머와 같은 NeuronCore에 들어가지 않아 CPU에서 도는데, diffusers의 LTX-2 파이프라인은 텍스트 인코더 입력을 NeuronCore에 둔다 | 파이프라인을 호스트에 고정하고 트랜스포머의 입력만 코어로 보냈다가 출력을 되돌린다 | 트랜스포머만 코어에 둔 채 파이프라인이 돈다 |
| 그래프 하나로 컴파일하면 특정 크기에서 NaN이 나왔고, 캐시에 그래프가 다 있어도 프로세스마다 다시 트레이싱했다 | `compile_repeated_blocks`로 블록 하나만 컴파일 | 출력이 유한값이 되고 트레이싱이 388초에서 18초로 줄었다 |
| torch-neuronx가 bf16 GELU를 상수까지 전부 bf16으로 계산한다([#1049](https://github.com/aws-neuron/torch-neuronx/issues/1049){:target="_blank"}) | GELU를 fp32로 계산 | fp32 대비 트랜스포머 오차 0.297 → 0.158(CPU bf16은 0.160) |
| 2048×1024에서 4갈래로 나눈 트랜스포머의 블록 그래프가 로드되지 않는다 | 영상 토큰을 다시 8갈래로 나눈다(시퀀스 병렬). diffusers의 `set_attn_processor` 훅에 커스텀 어텐션 프로세서 둘을 건다 | 2단계가 4 × 8 = 32코어에서 스텝당 3.0초로 돈다 |
| 프레임에서 시작하는 샷은 영상 토큰마다 타임스텝이 있어 블록 그래프가 로드되지 않는다 | 타임스텝 두 개만 임베딩하고 토큰마다 하나를 고른다 | 프레임에서 시작하는 샷이 프롬프트 샷과 비슷한 시간에 끝난다 |

## 빠르게 만든 우회책

| 문제 | 우회책 | 효과 |
|---|---|---|
| 랭크(NeuronCore당 프로세스 하나)마다 파이프라인 전체를 돌려서 모든 랭크가 한 소켓의 CPU에서 프롬프트를 인코딩했다 | 파이프라인은 랭크 0에서만 돌리고 나머지 랭크에는 호출 인자만 보낸다 | 프롬프트 인코딩 약 205초 → 7.5초 |
| torch-neuronx 할당기가 메모리 세그먼트 대부분을 쓰지 않고 남긴다([#1052](https://github.com/aws-neuron/torch-neuronx/issues/1052){:target="_blank"}) | 파라미터를 최대 1 GiB 버퍼로 묶는다 | 코어당 메모리 22.96 GiB → 10.2 GiB |
| 시퀀스 길이가 128토큰의 배수가 아니면 어텐션이 일반 연산으로 돈다 | 1024×512(프레임당 512토큰)로 생성하고 `NEURON_LOGICAL_NC_CONFIG=2`를 쓴다 | 트랜스포머 스텝 4.3초 → 3.0초 |
| 영상 디코딩이 CPU에서 느리고 CPU 코어를 늘려도 나아지지 않는다 | NeuronCore에서 프레임 단위로 나눠 디코딩하고 공유 메모리로 랭크 0에 넘긴다 | 2048×1024 디코딩 357초 → 1.6초 |
| 스트라이드 슬라이스를 장치로 복사하면 장치에서 느린 복사로 채워진다([#1050](https://github.com/aws-neuron/torch-neuronx/issues/1050){:target="_blank"}) | 복사 전에 `.contiguous()` | 16코어 기준 스텝 5.6초 → 1.0초 |
| CPU 단계(텍스트 인코더, 업샘플러, 보코더)는 랭크 0만 돌리는데 모든 랭크가 노드 전체 크기의 torch 스레드 풀을 받아 31개 랭크가 랭크 0을 굶긴다 | 랭크 0의 스레드를 다른 랭크가 쓰지 않는 CPU에 고정하고 나머지 랭크의 스레드 수를 제 몫으로 제한한다 | 프롬프트 인코딩 7.4초 → 3.3초, 1단계 스텝 0.9초 → 0.6초 |
| 파이프라인이 프롬프트를 1024토큰으로 패딩하고 CPU의 텍스트 인코더가 패딩까지 인코딩한다 | 프롬프트의 실제 토큰만 인코딩한다 | 프롬프트 인코딩 3.4초 → 1.4초 |

이 표에서 가속기와 상관없는 항목이 눈에 띈다. 프로세스마다 같은 프롬프트를 인코딩한 것, 스레드 풀이 서로를 굶긴 것, 패딩까지 인코딩한 것은 프로세스를 여러 개 띄우는 추론 구성이면 어디서든 생길 수 있는 낭비다. 원문 집계로 호스트 시간은 약 280초에서 약 8초(약 35배)로, NeuronCore 시간은 45초에서 15초(3배)로 줄었다. 뒤쪽은 픽셀이 4배로 늘고 첫 시도에서는 로드조차 되지 않던 2단계가 더해진 상태의 값이다.

원인을 끝내 밝히지 못한 문제도 셋 적혀 있다. 그래프 하나로 컴파일한 트랜스포머가 특정 크기에서 NaN을 낸 것, 키프레임에서 끝나는 첫 샷이 새 프로세스마다 느렸던 것, 잠재 업샘플러가 트랜스포머 옆에 로드되지 않아 CPU에 남은 것이다.

업스트림 반영은 진행 중이다. [diffusers#15420](https://github.com/huggingface/diffusers/pull/15420){:target="_blank"}은 LTX-2 파이프라인을 고쳐 위의 두 번째 우회책을 없애는 PR이고 [diffusers#14725](https://github.com/huggingface/diffusers/pull/14725){:target="_blank"}는 텐서 병렬과 컨텍스트 병렬을 `ParallelConfig` 하나로 묶는 PR이다. 원문 작성 시점에 둘 다 열려 있다고 적혀 있다.

## 원문이 정리한 교훈

- **한 클립이 장비를 쓰게 하는 것은 시퀀스 병렬이다.** 텐서 병렬은 메모리 때문에 강제되고 어텐션 헤드 32개가 상한이다. 시퀀스를 더 많은 코어에 나눈 덕분에 64개 중 32개 NeuronCore를 클립 하나에 쓸 수 있었고 코어당 그래프가 로드될 만큼 작아져 2048×1024가 가능해졌다.
- **Trainium에서는 그래프 크기를 먼저 계획한다.** 텐서 모양이 어텐션의 빠른 커널 사용 여부를 정하고 너무 큰 그래프는 로드에 실패한다.
- **CPU와 먼저 대조한다.** 모델을 나누는 방식마다 장치에 올리기 전에 CPU에서 확인했고 GELU 문제도 CPU와 비교하다 찾았다.
- **트레이싱되는 코드를 건드리지 않는다.** 저자가 쓴 빌드에서는 torch-neuronx의 캐시 키에 트레이싱된 연산의 파일과 줄 번호가 들어가서 코드를 고치면 그래프당 최대 30분의 재컴파일이 걸릴 수 있었다. 이 문제는 [aws-neuron/torch-neuronx#1027](https://github.com/aws-neuron/torch-neuronx/issues/1027){:target="_blank"}로 보고됐고 지금은 닫혔다고 한다.
- **영화에는 프롬프트 이상이 필요하다.** 프롬프트만으로는 인물이나 배경이 샷 사이에 유지되지 않는다. 샷 하나는 한 장소에 머물러야 한다. 여우 영화의 초기 버전에서 한 샷 안에 숲에서 호수로 옮기게 했더니 모델이 다른 여우로 크로스 디졸브를 만들었다.
- **샷마다 테이크를 여러 개 만든다.** 같은 프롬프트로 염소 뿔이 4번 중 3번 이상하게 나왔다. 저자는 새 샷마다 4테이크를 만들어 하나를 골랐다.

## 서비스로 쓸 때의 조건과 한계

<details class="evidence"><summary>원문 근거</summary><blockquote>"A service would keep its processes up, as they take about 3 minutes to load the models, and 80 s for their first clip."</blockquote></details>

22~23초는 모델을 올려 둔 뒤의 값이다. 프로세스를 새로 띄우면 모델 로드에 약 3분, 첫 클립에 80초가 든다. 같은 코드와 film 파일로 다시 돌리면 바이트 단위로 같은 영화가 나온다고 원문은 적는다. 샷은 스토리보드 프레임이나 캐릭터 시트 같은 이미지에서 시작할 수도 있는데, 저자는 이 방식을 영화에 써 보지는 않았다고 밝혔다.

원문이 초안 용도에 머문다고 본 이유는 셋이다.

- 모델이 세부를 여전히 틀려서 새 샷마다 테이크가 여러 개 필요하다.
- 샷마다 소리를 따로 만든다. 배경 음량은 맞추지만 소리가 샷 사이에 이어지지 않는다.
- 샷 하나의 길이는 모델 한계인 최대 20초다.

글 끝에는 같은 코드로 실제 카메라 영상의 첫 1초에서 뒤를 이어 만들게 한 실험이 있다. 휴머노이드 로봇의 머리 카메라 영상(NVIDIA의 [GR1-100](https://huggingface.co/datasets/nvidia/PhysicalAI-Robotics-GR00T-GR1){:target="_blank"} 클립)과 눈보라 속 차량 전방 카메라 영상(Boreas)이 대상이다. 프레임 하나만으로는 움직임의 속도를 알 수 없어 부족했다고 한다. 다만 이 영상은 프롬프트를 따를 뿐 로봇이나 차량의 제어 명령을 따르지 않는다. 학습에 쓰려면 행동에 조건을 건 생성이 필요하고 그 용도로는 LTX-2.5의 [사전학습 체크포인트](https://huggingface.co/Lightricks/LTX-2.5-Pre-Trained){:target="_blank"}를 자기 로봇의 프레임과 행동으로 파인튜닝해야 한다고 원문은 적는다.

## 지금 가져갈 수 있는 것

이 실험의 장비는 저자가 AWS와의 파트너십으로 한 달 동안 접근 권한을 받은 것이고 원문에 가격이나 일반 이용 조건은 없다. 수치를 그대로 재현하려면 같은 인스턴스가 있어야 한다. 장비 없이 가져갈 수 있는 것은 다음과 같다.

- film JSON과 `from`/`to` 체이닝은 diffusers 파이프라인 위에 얹은 코드라서 저장소에서 구조를 그대로 볼 수 있다. 다른 하드웨어에서 그대로 도는지는 원문에 없다. 저장소의 병렬 처리 코드는 NeuronCore를 전제로 쓴 것이다.
- 다중 프로세스 추론을 운영한다면 호스트 쪽 세 가지를 먼저 잴 만하다. 프로세스마다 같은 전처리를 반복하는지, 프로세스들이 스레드 풀을 나눠 쓰며 서로 굶기는지, 패딩된 입력을 통째로 인코딩하는지다. 원문에서 가장 큰 단축은 이 부류에서 나왔다.
- Trainium을 쓰고 있다면 표에 걸린 torch-neuronx 이슈 번호가 바로 확인할 목록이다.

## 참고

- [Taking Trainium3 to the Track: Generating Videos with LTX-2.5 (Hugging Face Blog)](https://huggingface.co/blog/video-trainium3){:target="_blank"}
- [dacorvo/video-generation (GitHub)](https://github.com/dacorvo/video-generation){:target="_blank"}
- [Lightricks/LTX-2.5-Diffusers (Hugging Face)](https://huggingface.co/Lightricks/LTX-2.5-Diffusers){:target="_blank"}
- [Lightricks/LTX-2.5-Pre-Trained (Hugging Face)](https://huggingface.co/Lightricks/LTX-2.5-Pre-Trained){:target="_blank"}
- [Amazon EC2 Trn3 인스턴스 (AWS)](https://aws.amazon.com/ec2/instance-types/trn3/){:target="_blank"}
