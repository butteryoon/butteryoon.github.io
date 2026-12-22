---
layout: post
comments: true
title: "NeurIPS에서 NVIDIA가 공개한 오픈 모델과 도구 중 에이전트 개발에 쓸 것: Nemotron-Cascade, Sigma, NeMo User Sim"
description: "NVIDIA 한국 블로그의 NeurIPS 정리 글에서 에이전트 개발자가 바로 내려받아 볼 수 있는 것만 골랐다. 도메인별 순차 RL로 학습한 Nemotron-Cascade, 블록 단위로 쓰는 확산 언어 모델 Sigma, 시뮬레이션 사용자로 에이전트를 시험하는 NeMo User Sim의 설치 경로, 라이선스, 제약을 1차 자료와 대조해 정리했다."
img: nvidia_neurips_agent_assets_title.webp
date: 2026-12-22 19:20:00 +0900
last_modified_at: 2026-12-22 19:20:00 +0900
tags: [llm, llm-model, nvidia, nemotron, nemotron-cascade, diffusion-language-model, nemo-user-sim, agent-evaluation, huggingface, neurips]
related: llm-model
categories: dev
source_url: https://blogs.nvidia.co.kr/blog/neurips-open-models-research/
source_date: 2026-12-21
---
NVIDIA 한국 블로그가 12월 21일에 NeurIPS 참가 결과를 정리한 글을 올렸다. 피지컬 AI와 기후 모델까지 한꺼번에 담은 글이라 그대로 읽으면 무엇을 받아 쓸 수 있는지 가려내기 어렵다. 이 글에서는 에이전트와 LLM 환경을 운영하는 쪽에 해당하는 세 가지, 곧 Nemotron-Cascade, Nemotron-Labs-Sigma, NeMo User Sim만 골라 블로그가 건 링크의 모델 카드와 저장소 README로 내려가 설치 조건, 라이선스, 원문과 어긋나는 수치를 확인했다. 나머지 피지컬 AI와 STRATA는 마지막에 짧게 정리한다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 블로그가 소개한 에이전트용 오픈 자산은 셋이다. Nemotron-Cascade는 도메인을 하나씩 차례로 강화학습한 추론 모델이고 14B 모델의 코딩 벤치마크 수치가 DeepSeek-R1-0528보다 높다고 모델 카드에 적혀 있다. 단 SWE-Verified와 BFCL V3는 같은 표에서 R1보다 낮다. Sigma는 블록 단위로 텍스트를 쓰는 확산 언어 모델이고 CUDA GPU와 `trust_remote_code`가 필요하다. 블로그의 "한 번의 패스당 16개 이상" 수치는 연구 페이지(수학 8개, 코딩 4개)와 모델 카드(평균 수락 길이 7.91~13.37)에서 확인되지 않았다. NeMo User Sim은 Apache-2.0 저장소이며 `pip install "usersim>=0.3.0"` 뒤 `usersim smoke`로 호출 없이 설치를 점검할 수 있지만 실제 실행에는 NVIDIA API 키와 NGC 키가 필요하다.

원문은 [NVIDIA 오픈 모델로 다양한 분야의 연구자들이 새로운 돌파구를 열다](https://blogs.nvidia.co.kr/blog/neurips-open-models-research/){:target="_blank"}이고 페이지의 발행일은 2026년 12월 21일이다. 이 글은 원문과 아래 참고 절의 링크 문서만 읽고 썼다. 모델을 내려받아 실행하거나 `usersim`을 설치해 보지는 않았다. 코드 블록은 모델 카드와 README에 실린 것을 옮긴 것이고 실행 결과는 없다.

## 원문에서 에이전트와 관련된 부분

원문은 NeurIPS가 12월 12일(토)까지 시드니에서 열렸다고 적는다. 에이전트 쪽 발표는 세 가지다.

- 최우수 논문상을 받은 Nemotron-Cascade 논문. 도메인을 한 번에 섞지 않고 하나씩 차례로 학습한다.
- 처음 시연된 Nemotron-Labs-Sigma. 블록 단위로 텍스트를 쓰는 80억 파라미터급 모델이고 Hugging Face에 공개됐다.
- NeurIPS 파리의 NeMo User Sim 워크숍. 시뮬레이션된 사용자로 에이전트를 시험하는 오픈 소스 프레임워크다.

원문은 이 모델 제품군이 공개 후 2주 만에 연구자들 사이에서 4만 회 넘게 다운로드됐다고도 적었다. 문맥상 Sigma를 가리키는 것으로 읽히지만 원문은 대상을 명시하지 않았다.

## Nemotron-Cascade: 도메인을 하나씩 차례로 강화학습한다

원문의 설명은 이렇다. 여러 도메인을 한꺼번에 섞으면 튜닝이 더 어려워지므로 도메인을 하나씩 차례로 학습하고, 그렇게 해도 앞 단계의 능력이 거의 유지됐다는 것이다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"연구 결과, 이런 캐스케이드 방식에서는 모델이 앞 단계에서 익힌 능력을 거의 잃지 않았고, 오히려 더 나아지는 경우도 있었습니다."</blockquote></details>

원문이 링크한 Hugging Face 컬렉션을 열어 보니 모델과 학습 데이터가 함께 올라 있다. 모델은 Nemotron-Cascade-8B, 8B-Thinking, 14B-Thinking과 보상 모델 Qwen2.5-CascadeRL-RM-72B 등이고 데이터셋은 SFT 1·2단계, SFT-SWE, RL-Math, RL-SWE, RL-RLHF, RL-Instruction-Following, RM-Training으로 나뉜다. 즉 최종 가중치뿐 아니라 어떤 순서로 무엇을 학습시켰는지 데이터 단위로 볼 수 있다.

14B-Thinking의 모델 카드는 Qwen3-14B Base에서 후속 학습한 모델이고 thinking 모드 전용이라고 밝힌다. 카드가 싣는 표에서 에이전트 작업과 가까운 항목만 옮긴다(Pass@1).

| 벤치마크 | Qwen3-14B | DeepSeek-R1-0528 671B | Nemotron-Cascade-14B-Thinking |
|---|---|---|---|
| LCB v6 (08/24-05/25) | 63.5 | 73.3 | 74.6 |
| AIME 2025 | 70.4 | 87.5 | 83.3 |
| GPQA-Diamond | 64.0 | 81.0 | 69.6 |
| SWE Verified (Agentless) | 27.4 | 57.6 | 43.1 |
| BFCL V3 | 70.4 | 67.9 | 67.5 |

블로그의 "코딩 벤치마크에서 DeepSeek-R1-0528을 능가"는 카드의 LCB 계열 표와 맞는다. 다만 같은 표에서 SWE Verified(Agentless)는 43.1대 57.6, 도구 호출 벤치마크 BFCL V3는 67.5대 67.9로 R1보다 낮고 BFCL V3는 베이스인 Qwen3-14B(70.4)에도 못 미친다. 도구 호출이 중심인 에이전트라면 코딩 수치만 보고 고르지 말고 자기 평가셋으로 먼저 돌려 봐야 한다.

모델 카드의 사용 권장 사항은 다음과 같다.

- 샘플링은 temperature 0.6, top_p 0.95를 권장한다. 평가는 최대 생성 길이 64K 토큰으로 했다.
- 긴 문맥은 `config.json`의 `rope_scaling`에 YaRN을 설정한다. 14B-Thinking은 SWE Verified(Agentless)에 `factor: 3.0`(90K 토큰), 그 밖의 벤치마크에는 `factor: 2.0`(64K 토큰)을 썼다고 한다.
- 채팅 템플릿은 Qwen3 스타일 ChatML이고 사용자 입력 끝에 공백이 앞에 붙은 `" /think"` 태그를 붙인다. 멀티턴에서는 이전 응답의 최종 요약만 남기고 사용자 턴의 태그를 `" /no_think"`로 바꾼다.
- 라이선스는 NVIDIA Open Model License다. 모델 카드의 릴리스 날짜는 2025년 12월 8일이므로 이번 NeurIPS에서 새로 나온 가중치가 아니라 수상 논문의 모델이 이미 공개돼 있었다는 뜻이다.

## Sigma: 노이즈에서 블록 단위로 텍스트를 쓰는 확산 언어 모델

Sigma는 토큰을 하나씩 쓰지 않고 연속 임베딩 공간에서 블록을 한 번에 다듬는다. 연구 페이지는 3B와 8B 두 크기에 토큰 임베딩이 16차원이라고 설명한다. 컬렉션에는 base와 instruct, 디노이징 스텝 수(NFE) 2·4·8·16으로 증류한 모델, 자기 추측 디코딩용 변형이 올라 있다.

원문은 속도를 이렇게 쓴다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Sigma는 수학 추론과 코딩에서 한 번의 패스당 16개 이상의 토큰, 즉 단어 조각을 생성합니다."</blockquote></details>

이 수치는 1차 자료와 어긋난다. 연구 페이지의 요약 수치는 증류 모델이 수학에서 패스당 8개, 코딩에서 4개 토큰을 정확도 손실이 거의 없이 낸다는 것이고(8 / 4 TPF), 8B 자기 추측 디코딩은 GB200에서 자기회귀 디코딩 대비 평균 3.46배 처리량이라고 한다. `Nemotron-Labs-Sigma-distill-spec-8B` 모델 카드는 평균 수락 길이를 HumanEval 7.91, GSM8K(CoT) 11.86, MBPP 13.37로 보고한다. 이 글을 쓰며 읽은 문서에서는 "16개 이상"을 뒷받침하는 수치를 찾지 못했다. 원문의 표현이 어떤 설정을 가리키는지는 확인하지 못했으므로, 속도 기대치는 블로그가 아니라 모델 카드와 연구 페이지 수치로 잡는 편이 안전하다.

실행 조건은 모델 카드 기준으로 다음과 같다.

- PyTorch 2.4 이상, Transformers 4.55 이상, `trust_remote_code` 필요.
- CUDA GPU와 bfloat16이 필수다. 카드는 CPU에서는 확산 샘플러가 수치적으로 열화돼 쓸 수 없는 출력이 나오므로 CPU 추론을 지원하지 않는다고 적었다. 지원 마이크로아키텍처는 Ampere, Blackwell, Hopper, Lovelace이고 권장 운영체제는 Linux다.
- 8B-instruct는 프롬프트와 생성을 합쳐 최대 8,192 토큰, 영어만 지원한다. 자기 추측 디코딩용 8B 카드의 입출력 한도는 합쳐서 4096 토큰으로 더 짧다.
- 라이선스는 NVIDIA Nemotron Open Model License이며 Cascade의 NVIDIA Open Model License와 이름이 다르다. 두 약관 본문은 읽지 않았으므로 상용 배포 전에 각각 확인해야 한다.

8B-instruct 카드의 채팅 예제는 아래와 같다.

```python
import torch
from transformers import AutoModel, AutoTokenizer

repo = "nvidia/Nemotron-Labs-Sigma-8B-instruct"
tokenizer = AutoTokenizer.from_pretrained(repo, trust_remote_code=True)
model = AutoModel.from_pretrained(repo, trust_remote_code=True)
model = model.cuda().to(torch.bfloat16).eval()

history = [
    {"role": "system", "content": ""},
    {"role": "user", "content": "What is 15% of 240?"},
]
prompt = tokenizer.apply_chat_template(
    history, tokenize=False, add_generation_prompt=True, enable_thinking=False
)
input_ids = tokenizer(prompt, return_tensors="pt").input_ids.cuda()

out_ids, nfe = model.generate(
    input_ids,
    max_new_tokens=256,
    sampler="ddim",           # recommended (DDPM degenerates at low steps)
    time_schedule="log_snr",  # noise grid used by the internal evals
    steps=32,                 # denoising steps per 32-token block
    block_length=32,          # tokens decoded in parallel
    guidance_scale=3.0,       # classifier-free guidance
    score_temp=0.3,           # see the table below for other step counts
)
print(tokenizer.decode(out_ids[0, input_ids.shape[1]:], skip_special_tokens=True))
print(f"[Number of Function Evaluations (NFE)={nfe}]")
```

스텝을 줄이면 설정을 같이 바꿔야 한다. 카드의 권장값은 DDIM-32에서 guidance 3, score temperature 0.3이고 DDIM-16에서는 guidance 3, score temperature 0.4다. 스텝이 적을수록 score temperature를 더 세게 줘야 안정적이라고 카드는 설명한다.

서빙 속도를 고려한다면 증류 변형을 봐야 한다. 카드가 적은 8B-instruct의 측정 처리량은 H100 한 장에서 DDPM 샘플러, 64토큰 블록당 32스텝으로 256토큰을 생성할 때 대략 초당 120~140토큰이다. 증류본이나 자기 추측 디코딩의 처리량이 아니고, 카드는 자기회귀 모델과의 비교를 싣지 않았다.

자기 추측 디코딩 변형 `Nemotron-Labs-Sigma-distill-spec-8B`는 확산 헤드가 32토큰 블록을 초안으로 쓰고 같은 모델의 자기회귀 헤드가 검증한다. 출력은 탐욕적 자기회귀 출력과 같고 수락 여부는 한 라운드에 몇 토큰을 확정하느냐에만 영향을 준다. 두 헤드가 모두 필요하며 self-conditioning은 꺼야 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"acceptance changes only how many tokens each round commits, never which tokens."</blockquote></details>

```python
out_ids, stats = model.generate_speculative(
    input_ids,
    max_new_tokens=256,
    return_stats=True,        # rounds, accepted, mean_accepted_length
)
print(tokenizer.decode(out_ids[0, input_ids.shape[1]:], skip_special_tokens=True))
print(f"[mean accepted length = {stats['mean_accepted_length']:.2f}]")
```

이 변형의 카드에는 모델 로드 코드가 따로 실려 있지 않다. 로드 방식은 위 instruct 예제와 같은 `AutoModel.from_pretrained(..., trust_remote_code=True)`를 쓰면 되는지 이 글에서는 확인하지 않았다.

## NeMo User Sim: 사용자를 시뮬레이션해 에이전트를 시험한다

원문의 한 줄 설명은 다음과 같다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"NeMo User Sim은 오픈 Nemotron-Personas 컬렉션을 기반으로 한 오픈 소스 프레임워크로, 시뮬레이션된 사용자를 상대로 에이전트를 테스트해 실제 사용자보다 먼저 실수를 잡아내며 안전성과 효율을 높여 줍니다."</blockquote></details>

README가 밝힌 내용을 정리한다.

- 저장소 라이선스는 Apache-2.0이다. 인구 통계에 근거한 페르소나를 뽑아 모델이나 에이전트와 멀티턴 대화를 시키고 그 기록(trajectory)을 평가한다. 같은 엔진으로 동적 평가와 합성 데이터 생성을 한다.
- 도구 호출 에이전트도 시험할 수 있다. 프로브가 상태를 유지하는 모의 환경에 대해 도구를 실행하고, 도구 호출과 그 결과가 모두 기록된다. README는 범위 초과, 무단 호출, 프롬프트 인젝션 취약성, 결과 고지 누락을 이 방식으로 드러낼 수 있다고 적는다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"execute tools against a mock environment that holds state across turns"</blockquote></details>

- README 맨 위의 규모 수치는 프로브 14개, 등록된 로케일 33개(9개국, 20개 언어), 8M+ 페르소나, 143개 툴셋에 걸친 3,397개 도구, 평가 스코어러 12개다. 지원 국가 목록에 한국이 들어 있다. 로케일 코드는 `data-designer download personas --list`로 확인하라고 README가 안내한다.
- NeMo Gym의 환경으로도 동작한다. 판정 점수를 보상으로 바꿔 RL·SFT에 쓸 수 있다는 설명이다.

설치와 실행은 README 기준으로 다음과 같다. Python 3.11 이상 가상환경이 필요하다.

```bash
python -m venv .venv && source .venv/bin/activate
pip install "usersim>=0.3.0"      # in a uv project: uv add "usersim>=0.3.0"

# Verify the install offline: no LLM calls, no network, CI-ready.
usersim smoke
usersim simulate --dry-run --locale en_US --num-rows 2 --out output/trajectories
```

`usersim smoke`는 모델 호출 없이 모델 카탈로그, 프로브 자산, 플러그인 진입점만 확인한다. 실제 시뮬레이션부터는 제약이 붙는다.

- 추론용 `NVIDIA_API_KEY`(build.nvidia.com)와 페르소나 내려받기용 `NGC_CLI_API_KEY`가 필요하다.
- 페르소나 데이터는 로케일마다 한 번씩 내려받는다. `en_US`는 약 1.2 GB다. 데이터는 저장소에 들어 있지 않고 AI 윤리 조항을 포함한 별도 라이선스를 가진다. 허용 범위는 저장소의 `docs/personas.md`를 보라고 README가 안내하며, 이 글은 그 문서를 읽지 않았다.
- README는 동적 평가에 보통 프런티어 사용자·판정 모델을 쓰고 합성 데이터 생성에는 오픈 웨이트 모델을 쓴다고 적었다. 사용자 모델과 판정 모델을 자체 호스팅한 엔드포인트로 바꿀 수 있는지는 확인하지 못했다. 온프렘에서만 돌릴 계획이라면 이 점이 먼저 확인할 사항이다.

기본 흐름은 세 단계다.

```bash
# 1. Simulate. Pick a locale and a row count; the default probe mix is the
#    two `general` probes plus `tool_calling`.
usersim simulate --locale en_US --num-rows 30 --out output/trajectories

# 2. Score the assistant under test: the evaluator model's judgments, plus
#    each probe's own scorers and the three that apply to every probe.
usersim eval     --trajectories output/trajectories --out output/evaluations \
                 --scorers auto

# 3. Render the capability dashboard.
usersim report   --trajectories output/trajectories \
                 --evaluations output/evaluations --out output/report/
```

## 나머지: 피지컬 AI와 STRATA

원문의 나머지 부분이다. 에이전트 환경과 직접 관련은 없어 링크 확인은 하지 않았고 원문 설명만 옮긴다.

- Alpamayo 2 Edge for robotics는 20억 파라미터 규모의 비전 언어 행동 모델이고, GR00T 2는 휴머노이드 매니퓰레이션용 오픈 월드 액션 모델이다. Halos SAFE는 자율주행 안전성 평가 도구 모음이다.
- 공개 상태는 원문이 다음처럼 적었다. GR00T 2는 아직 올라와 있지 않다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Alpamayo와 Halos SAFE, Cosmos는 Hugging Face에 공개돼 있으며, 레시피와 학습 도구는 GitHub에서 제공됩니다. GR00T 2도 곧 합류할 예정이죠."</blockquote></details>

- STRATA는 전 지구 대기 시뮬레이션을 모방하는 오픈 모델이다. 원문은 약 5km 해상도의 24시간 전 지구 시뮬레이션을 생성하면서 에너지를 약 50분의 1만 쓴다고 적었고, 코드와 모델 가중치, 학습 데이터세트 세 종(sdecadal, sdy1, sdy2)이 공개돼 있다고 밝혔다.

## 오늘 확인해 볼 것

- 코딩 위주의 로컬 추론 모델을 찾는다면 Nemotron-Cascade-14B-Thinking은 후보다. 카드의 표가 코딩과 수학에서는 강하고 SWE Verified와 BFCL V3에서는 약한 편이므로, 도구 호출 평가셋으로 먼저 돌려 본다.
- Sigma를 쓴다면 GPU 서버와 `trust_remote_code` 허용 여부, 입력 8,192 토큰 한도, 영어 전용이라는 점을 먼저 따진다. 속도는 블로그의 "16개 이상"이 아니라 카드 수치로 기대한다.
- 에이전트 회귀 시험을 만들고 있다면 `pip install "usersim>=0.3.0"`과 `usersim smoke`까지는 키 없이 해 볼 수 있다. 그다음은 키와 페르소나 데이터, 그리고 모델 엔드포인트를 바꿀 수 있는지가 관건이다.
- 세 자산의 라이선스는 Apache-2.0(User Sim 저장소), NVIDIA Open Model License(Cascade), NVIDIA Nemotron Open Model License(Sigma)로 모두 다르고 페르소나 데이터는 또 별도다. 약관 본문은 읽지 않았다.

## 참고

- [NVIDIA 오픈 모델로 다양한 분야의 연구자들이 새로운 돌파구를 열다 (NVIDIA 한국 블로그, 2026-12-21)](https://blogs.nvidia.co.kr/blog/neurips-open-models-research/){:target="_blank"}
- [Nemotron-Cascade 컬렉션 (Hugging Face)](https://huggingface.co/collections/nvidia/nemotron-cascade){:target="_blank"}
- [Nemotron-Cascade-14B-Thinking 모델 카드](https://huggingface.co/nvidia/Nemotron-Cascade-14B-Thinking){:target="_blank"}
- [Nemotron-Cascade 기술 보고서 (arXiv 2512.13607)](https://arxiv.org/abs/2512.13607){:target="_blank"}
- [Nemotron-Labs-Sigma 프로젝트 페이지](https://research.nvidia.com/labs/genair/sigma/){:target="_blank"}
- [Nemotron-Labs-Sigma 컬렉션 (Hugging Face)](https://huggingface.co/collections/nvidia/nemotron-labs-sigma){:target="_blank"}
- [Nemotron-Labs-Sigma-8B-instruct 모델 카드](https://huggingface.co/nvidia/Nemotron-Labs-Sigma-8B-instruct){:target="_blank"}
- [Nemotron-Labs-Sigma-distill-spec-8B 모델 카드](https://huggingface.co/nvidia/Nemotron-Labs-Sigma-distill-spec-8B){:target="_blank"}
- [Large Language Continuous Diffusion Models (arXiv 2610.02665)](https://arxiv.org/abs/2610.02665){:target="_blank"}
- [NeMo User Sim 저장소 (GitHub)](https://github.com/NVIDIA-NeMo/UserSim){:target="_blank"}
- [Nemotron-Personas 컬렉션 (Hugging Face)](https://huggingface.co/collections/nvidia/nemotron-personas){:target="_blank"}
