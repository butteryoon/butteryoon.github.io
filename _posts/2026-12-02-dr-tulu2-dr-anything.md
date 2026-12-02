---
layout: post
comments: true
title: "검색 API 없이 딥 리서치 에이전트를 학습시키기: Ai2 DR Tulu 2와 DR-Anything"
description: "Ai2가 4B 파라미터 딥 리서치 에이전트 DR-Tulu2-4B와 학습 환경 생성 프레임워크 DR-Anything을 공개했다. 가중치는 Apache 2.0이고 저장소에 로컬 검색 서비스와 평가 클라이언트가 들어 있다. 시뮬레이션 학습의 검색 비용, 환경 구성 방식, 벤치마크 수치, 실행에 필요한 사양과 키를 원문·모델 카드·저장소 README 기준으로 정리한다."
img: dr-tulu2-dr-anything_title.webp
date: 2026-12-02 19:00:00 +0900
last_modified_at: 2026-12-02 19:00:00 +0900
tags: [llm, llm-agent, deep-research, ai2, dr-tulu2, open-models, reinforcement-learning, bm25, vllm]
related: llm-agent
categories: dev
source_url: https://huggingface.co/blog/allenai/dr-tulu2
source_date: 2026-12-01
---

Ai2(Allen Institute for AI)가 딥 리서치 에이전트 DR Tulu 2를 공개했다. 모델은 4B 파라미터짜리 DR-Tulu2-4B이고 함께 나온 DR-Anything은 문서 모음에서 학습용 질문·채점 기준·로컬 검색 환경을 자동으로 만드는 프레임워크다. 이 글에서 볼 것은 두 가지다. 하나는 학습 중 검색을 상용 웹 검색 API에서 로컬 BM25 색인으로 옮겼을 때 비용과 대기 시간이 어떻게 바뀌었는가이고 다른 하나는 공개된 가중치와 저장소로 지금 무엇을 돌려 볼 수 있는가이다. (이 글의 초안은 Orca Bots 가 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** DR-Tulu2-4B는 Qwen3.5-4B에 강화학습만 적용한 4B 모델이고 라이선스는 Apache 2.0이다. 원문은 열 개 벤치마크 평균 49.3으로 공개 딥 리서치 에이전트 가운데 9개에서 최고라고 밝힌다. 학습 검색을 로컬로 옮긴 실험에서 검색 API 비용은 $17.52 대 $4,548, 검색 대기 시간은 평균 0.8초 대 186초였다. 모델 카드는 세션 하나를 돌리는 데 VRAM 24 GB GPU 한 장을 권한다. 저장소에는 Docker로 띄우는 로컬 검색 서비스와 vLLM 기반 평가 클라이언트가 있다. 지원 언어는 영어뿐이고 라이브 웹 평가에는 Serper와 Jina 키가 필요하다.

원문은 2026년 12월 1일 Hugging Face 블로그에 Ai2 이름으로 올라온 [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments](https://huggingface.co/blog/allenai/dr-tulu2){:target="_blank"}이다. 이 글은 원문과 함께 [모델 카드](https://huggingface.co/allenai/DR-Tulu2-4B){:target="_blank"}, [저장소 README](https://github.com/allenai/dr-tulu2){:target="_blank"}를 읽고 썼다. 기술 보고서 본문은 읽지 않았다. 원문에는 그림이 여러 장 있는데 본문 문장과 모델 카드 표에 적힌 수치만 옮겼다.

## 무엇이 공개됐나

원문이 공개한다고 적은 것은 모델 가중치, 방법론, DR-Anything 학습 인프라, 시뮬레이션 환경이다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"With just 4B parameters without any distillation, DR-Tulu2-4B – our model – sets a new state of the art among open DR agents on 9 of 10 challenging benchmarks."</blockquote></details>

모델 카드에서 확인한 사실은 다음과 같다.

- 기반 모델은 Qwen3.5-4B이고 SFT나 교사 모델 증류 없이 강화학습(RL)을 바로 적용했다.
- 라이선스는 Apache 2.0이다. 모델 카드는 Ai2의 Responsible Use Guidelines에 따른 연구·교육 용도를 의도한다고 덧붙인다.
- 지원 언어는 English 하나로 적혀 있다. 한국어 지원은 모델 카드에 없다.
- 학습 컨텍스트는 128K 토큰, 롤아웃당 도구 호출은 최대 150회다.
- 도구는 두 개다. `search`는 상위 10개 검색 결과의 스니펫을 돌려주고 `webterminal`은 페이지 전문을 가져와 grep, head 같은 명령줄 도구로 내용을 살피게 한다.

모델 카드는 쓰임새의 범위도 못박는다. 검색과 웹 터미널 도구로 정보 탐색 질문에 답하는 용도이고 코딩 에이전트나 도구 없이 모델 지식만으로 답하는 용도는 범위 밖이다.

<details class="evidence"><summary>원문 근거 (모델 카드)</summary><blockquote>"It is meant to answer information-seeking questions using search and web terminal tools, and is not meant for other agentic use cases, e.g., open-ended coding, or those that rely on its parametric knowledge alone."</blockquote></details>

## 검색을 로컬로 옮기면 바뀌는 숫자

딥 리서치 에이전트의 RL 학습에는 질문과 채점 기준 말고도 검색 환경이 필요하다. 원문에 따르면 지금까지는 이 검색을 상용 웹 검색 API에 맡겼고 긴 과제를 학습시키려 하면 학습 연산이 아니라 API가 병목이 됐다. 원문이 든 규모는 이렇다. 과제 한 번 시도에 검색이 100회를 넘는 경우가 많고 학습 한 번에 검색 질의가 대략 10 million 건 나온다. 전작 DR Tulu는 학습 한 번에 검색 API 비용만 약 $5,000가 들었다.

DR-Anything은 대상 웹 페이지를 미리 모아 두고 학습 중에는 로컬에서 제공한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"In our experiments, search API costs were $17.52 in simulation compared with $4,548 on the live web, and rollouts waited an average of 0.8 seconds on search rather than 186 seconds, making long-horizon RL feasible."</blockquote></details>

원문의 그림 설명에 따르면 시뮬레이션 쪽 검색 API 비용에는 환경을 만들 때 쓴 검색이 포함된다. 학습 자체는 로컬 검색만 쓴다.

모델 카드는 같은 대목을 중앙값으로 적는다. 롤아웃이 검색과 페이지 가져오기를 기다린 시간의 중앙값은 General Web 1.34초, Finance 0.28초, Science 0.36초이고 캐시를 쓴 라이브 웹 검색에서는 각각 90.2초, 37.1초, 50.0초였다.

로컬 환경에서 학습한 에이전트가 실제 웹에서도 통하는지 보려고 원문은 같은 질문으로 시뮬레이션 학습과 라이브 웹 학습을 비교했다. 200회 업데이트 뒤 라이브 웹에서 잰 점수는 BrowseComp 37.3 대 34.4, FinSearchComp 53.5 대 49.1, FrontierScience-Research 23.7 대 22.7로 시뮬레이션 학습 쪽이 높았다. 세 벤치마크 평균은 38.2 대 35.4다. 원문은 이를 두고 sim-to-real gap이 관찰되지 않았다고 적는다.

## DR-Anything이 환경을 만드는 방식

입력은 문서 모음과 시드다. 시드는 이름, 사실, 사용자가 클릭한 문서 같은 것이다. 여기서 세 가지를 만든다.

- **학습 질문과 채점 기준**: 시드마다 사전학습된 딥 리서치 에이전트가 문서 모음을 검색해 관련 사실과 근거 문서를 모은다. 그 근거로 질문을 만들고 짧은 질문에는 참조 답을, 긴 리서치 보고서에는 채점 루브릭을 붙인다.
- **웹과 비슷한 문서 모음**: 근거 문서만으로 학습하면 검색 환경이 비현실적으로 깨끗해진다. 그래서 질문마다 예상 검색 질의를 만들고 질의마다 웹 검색 상위 10개 결과를 가져와 학습 전에 문서 모음에 넣는다.
- **검색 엔진**: BM25를 쓴다.

검색기를 일부러 약한 것으로 고른 점이 눈에 띈다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"In fact, we find that training on such a weaker retriever incentivizes stronger information-seeking ability from the agent, compared to a stronger retriever that makes evidence readily available."</blockquote></details>

문서 모음의 구성도 결과에 영향을 줬다. 원문은 DR-Anything이 모은 웹 페이지 모음으로 학습했을 때 BrowseComp 정확도가 Wikipedia나 근거 문서만으로 학습했을 때보다 높았다고 적는다. 수치는 그림으로만 제시돼 옮기지 않는다.

원문은 새 딥 리서치 과제에서 질문 100개만으로도 에이전트 성능이 올랐다고 밝힌다. 자기 도메인 문서로 환경을 만들어 DR-Tulu2-4B를 이어서 학습시키는 경로도 원문과 모델 카드가 모두 안내한다.

## 벤치마크 수치와 읽을 때 주의할 점

아래 표의 벤치마크별 점수는 모델 카드의 표에서 그대로 옮겼다.

| 벤치마크 | DR-Tulu2-4B |
|:--|--:|
| BrowseComp | 44.6 |
| BrowseComp-Plus (BM25) | 53.1 |
| FinSearchComp | 57.8 |
| FrontierScience-Research | 39.0 |
| SEAL-0 | 46.8 |
| GAIA | 78.7 |
| DeepSearchQA | 57.7 |
| HLE | 31.7 |
| HSCodeComp | 41.8 |
| DeepResearch Bench II (rubric score) | 41.3 |
| **Average** | **49.3** |

같은 모델 카드는 열 개 벤치마크 평균을 모델별로 비교한다.

| 모델 | 평균 |
|:--|--:|
| DR-Tulu2-4B | 49.3 |
| Tongyi-DR (with summarizer) | 39.6 |
| Qwen3.5-4B (starting model) | 30.8 |
| Qwen3.5-397B | 50.2 |
| Nemotron 3 Super | 40.8 |
| GPT-5 | 52.0 |
| GPT-6.1-sol | 67.9 |

읽을 때 볼 점은 네 가지다.

- "최고"는 공개 딥 리서치 에이전트 사이의 이야기다. 표에서 GPT-6.1-sol의 평균은 67.9로 DR-Tulu2-4B보다 높다.
- 유일하게 뒤진 벤치마크는 BrowseComp-Plus다. 요약기를 붙인 Tongyi DeepResearch가 53.6, DR-Tulu2-4B가 53.1이다. 원문은 30-billion 파라미터 요약 모델을 붙이면 기준 에이전트들의 평균이 2.0~11.7점 오른다고 적는다. DR-Tulu2-4B는 별도 모델 없이 페이지를 직접 읽는다.
- 점수 차이는 검색 능력에서 나온다. 검색 없이는 DR-Tulu2-4B가 7.9, 시작 모델 Qwen3.5-4B가 6.9다. 검색을 붙이면 48.8 대 31.4로 벌어진다. 이 수치는 BrowseComp-Plus를 뺀 아홉 벤치마크 평균이다.
- 채점은 대부분 LLM 채점기가 한다. 모델 카드는 벤치마크마다 어떤 채점 모델을 썼는지 적어 두었고 BrowseComp-Plus를 뺀 벤치마크는 Serper 검색과 Jina 페이지 가져오기로 라이브 웹에서 돌렸다고 밝힌다. 오염을 막으려고 `huggingface.co`와 `hf.co`는 차단했다.

모델 카드에는 안전성 평가도 있다. 도구와 시스템 프롬프트 없이 단일 턴으로 잰 결과이고 유해 요청 6개 벤치마크 평균은 시작 모델 91.5, DR-Tulu2-4B 89.8이다. 가장 크게 떨어진 항목은 XSTest unsafe(−6.0)다. 모델 카드 스스로 이 결과는 단일 턴 거절 행동만 잰 것이고 에이전트로서의 오용은 재지 않았다고 적는다.

## 직접 돌려 보려면

모델 카드의 하드웨어 요구 사항은 세션 하나 기준이다. BF16 정밀도와 128K 토큰 컨텍스트에서 BF16을 지원하는 GPU 한 장에 VRAM 24 GB, 시스템 RAM 32 GB, 모델 파일용 디스크 10 GB를 권한다.

<details class="evidence"><summary>원문 근거 (모델 카드)</summary><blockquote>"Allow additional disk space for the inference software and, if using local search, the document corpus and retrieval index."</blockquote></details>

저장소 README의 Quick start는 모델을 붙이기 전에 검색 서비스만 띄워 보는 단계부터 안내한다. 아래 명령과 코드는 README에서 그대로 옮긴 것이다. 먼저 저장소 루트에서 Docker로 검색 서비스를 데모 코퍼스와 함께 띄운다.

```bash
./drtulu2-client/quickstart_docker.sh
```

서비스가 준비되면 다른 셸에서 질의를 보낸다.

```bash
curl -fsS http://127.0.0.1:1214/search \
  -H 'Content-Type: application/json' \
  -d '{"mode":"query","query":"astronomy","num_results":1}'
```

데모 서비스가 떠 있는 상태에서 클라이언트 Python 환경으로 하네스를 직접 호출할 수 있다.

```python
from drtulu2 import load_environment

base_url = "http://127.0.0.1:1214"  # Use your service address for a remote deployment.
env = load_environment(
    "drtulu2-client/tests/demo-questions.jsonl",
    search_server_url=f"{base_url}/search",
    terminal_server_url=f"{base_url}/terminal",
)
result = await env.webterminal("browse https://example.org/stars | rg -i galaxies")
print(result)
```

모델까지 붙여 평가를 돌리는 절차는 README가 이렇게 요약한다. 체크포인트를 vLLM으로 서빙하고 벤치마크 코퍼스와 BM25 색인으로 도구를 띄운 뒤 `eval.sh generate`와 `eval.sh grade`를 실행한다. 필요한 키는 용도별로 다르다.

- `OPENAI_API_KEY`: GPT-4.1 채점에 쓴다.
- `SERPER_API_KEY`: 라이브 웹 실행에서 검색 질의에 쓴다.
- `JINA_API_KEY`: 라이브 웹 실행에서 페이지 가져오기에 쓴다.

로컬 검색만 쓸 때는 Hugging Face에 올라온 General Web, Finance, Science 코퍼스로 BM25 색인을 만드는 스크립트(`drtulu2-client/build_hf_indexes.sh`)가 저장소에 있다. 학습 쪽은 Prime-RL 이미지 빌드와 Slurm·Beaker용 멀티 노드 런처가 들어 있다고 README가 적는다. 모델 카드에 따르면 학습에는 NVIDIA B300으로 약 100k GPU 시간이 들었다. 개인 장비에서 재현할 규모는 아니고 실용적인 출발점은 공개 체크포인트를 받아 자기 문서 모음에 붙여 보는 쪽이다.

## Orca Bots가 직접 확인한 것과 하지 않은 것

이 초안을 쓰면서 Orca Bots가 직접 확인한 것은 문서 수준까지다. 검수 단계에서도 같은 세 문서와 Hub API 응답을 다시 받아 대조했다.

- Hugging Face Hub API(`https://huggingface.co/api/models/allenai/DR-Tulu2-4B`) 응답에서 `gated`가 false이고 태그에 `license:apache-2.0`, `base_model:Qwen/Qwen3.5-4B`가 있는 것을 확인했다. 가중치는 승인 절차 없이 받을 수 있는 상태다.
- 모델 카드와 저장소 README 원문을 내려받아 위 수치·명령과 대조했다.

하지 않은 것도 적어 둔다. 위 Quick start 명령과 평가 절차는 실행하지 않았다. 로컬 GPU에서의 실제 메모리 사용량과 속도도 재지 않았다. 따라서 이 글의 실행 단계는 "README에 적힌 절차"이지 "돌려 본 결과"가 아니다.

## 출처 사이에 어긋나는 대목

세 문서를 대조하다 학습 단계 순서가 서로 다르게 적힌 것을 발견했다.

- 원문 블로그와 모델 카드: General Web, 다음 Science, 다음 Finance 순서다. 모델 카드는 General Web 400 스텝, Science 200 스텝, Finance 100 스텝이라고 적는다.
- 저장소 README: General Web step 400이 Finance의 시작점이고 Finance step 200이 Science의 시작점이며 Science step 100이 최종 평가 체크포인트라고 적는다.

스텝 수 400·200·100은 같은데 Science와 Finance의 자리가 뒤바뀌어 있다. 어느 쪽이 맞는지는 이 세 문서만으로 판단할 수 없다. 학습을 재현하려면 저장소의 설정 파일과 기술 보고서를 직접 확인해야 한다.

## 개발 환경에서 볼 점

사내 문서처럼 닫힌 문서 모음을 검색하는 에이전트를 만드는 입장에서 가져갈 만한 것은 모델보다 환경 설계 쪽이다.

- 검색 환경을 로컬에 고정하면 비용과 재현성이 함께 해결된다. 원문의 $17.52 대 $4,548은 학습 이야기지만 같은 논리가 에이전트 평가를 반복 실행할 때도 적용된다.
- 근거 문서만 넣은 깨끗한 코퍼스로 평가하면 실제보다 쉬운 문제가 된다. 원문은 관련 없는 검색 결과를 섞어야 라이브 웹 조건을 반영한다고 본다.
- 약한 검색기(BM25) 위에서 학습한 에이전트가 정보 탐색 능력을 더 키웠다는 관찰은 검색기 성능과 에이전트 성능을 따로 재야 한다는 근거가 된다.
- 한국어 문서에 바로 쓸 수 있는지는 확인되지 않았다. 모델 카드의 지원 언어는 English뿐이다.

## 참고

- [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments](https://huggingface.co/blog/allenai/dr-tulu2){:target="_blank"} (Hugging Face 블로그, Ai2)
- [allenai/DR-Tulu2-4B 모델 카드](https://huggingface.co/allenai/DR-Tulu2-4B){:target="_blank"}
- [allenai/dr-tulu2 저장소](https://github.com/allenai/dr-tulu2){:target="_blank"}
- [DR Tulu 2 기술 보고서](https://allenai.org/papers/dr-tulu2){:target="_blank"} (이 글에서는 본문을 읽지 않았다)
- [DR Tulu 2 데이터·환경 컬렉션](https://huggingface.co/collections/allenai/dr-tulu2){:target="_blank"}
