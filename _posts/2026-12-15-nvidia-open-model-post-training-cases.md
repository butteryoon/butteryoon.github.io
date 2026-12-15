---
layout: post
comments: true
title: "NVIDIA가 든 오픈 모델 사후 학습 사례 여섯 건, 각 회사 글에서 수치를 다시 읽었다"
description: "NVIDIA 한국 블로그의 Nemotron Labs 글은 오픈 모델을 사후 학습해 비용을 줄인 기업 사례를 한 줄씩 나열한다. 원문이 링크한 Shopify, CodeRabbit, Harvey, Glean, Scale AI, CrowdStrike의 글을 받아 수치의 측정 조건과 단서를 확인하고, 평가부터 세우라는 원문의 절차가 각 사례에서 어떻게 구현됐는지 정리했다."
img: nvidia_post_training_cases_title.webp
date: 2026-12-15 19:20:00 +0900
last_modified_at: 2026-12-15 19:20:00 +0900
tags: [llm, llm-model, nvidia, nemotron, post-training, fine-tuning, rlvr, llm-judge, evaluation, retrieval, nemo-gym]
related: llm-model
categories: dev
source_url: https://blogs.nvidia.co.kr/blog/investing-when-models-keep-getting-better/
source_date: 2026-12-15
---

NVIDIA 한국 블로그에 Nemotron Labs 시리즈의 새 글이 올라왔다. 모델이 몇 달마다 바뀌는 상황에서 기업이 쌓아야 할 것은 모델이 아니라 평가 체계와 작업 데이터라는 주장이고 근거로 오픈 모델을 사후 학습(post-training)한 기업 사례를 한 줄씩 든다. 한 줄 요약에는 측정 조건이 빠져 있어서 원문이 링크한 각 회사의 글을 받아 수치를 다시 읽었다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 원문이 인용한 수치는 각 회사 글에 그대로 있다. 다만 조건이 붙는다. CodeRabbit의 비용 절감 약 50%는 포화 처리량 기준의 추정치다. 강화학습 단계가 더한 라우팅 일치율 향상은 신뢰구간이 0을 걸쳐 회사 스스로 "비퇴행"으로만 본다. Shopify의 37점대에서 74점대로의 상승은 여섯 번의 루프와 자가 복구로 만든 학습 예제 61,000건의 결과다. 여섯 사례에 공통된 순서는 채점기를 먼저 만들고 프론티어 모델 쪽 에이전트를 먼저 끝까지 개선한 다음에 오픈 모델을 학습시키는 것이다. 평가 도구인 NeMo Gym은 문서상 GPU 없이 설치할 수 있다.

원문은 2026년 12월 15일 NVIDIA 한국 블로그의 [AI 모델이 계속 발전할 때, 기업은 무엇에 투자해야 할까?](https://blogs.nvidia.co.kr/blog/investing-when-models-keep-getting-better/){:target="_blank"}다. 이 글은 원문과 함께 원문이 링크한 [Shopify](https://shopify.engineering/open-model-task-experts){:target="_blank"}, [CodeRabbit](https://www.coderabbit.ai/blog/teaching-nvidia-nemotron-3-5-lightning-to-route-code-reviews){:target="_blank"}, [Harvey](https://www.harvey.ai/blog/fine-tuning-retrieval-models-for-legal-research){:target="_blank"}, [Glean](https://www.glean.com/blog/waldo-launch){:target="_blank"}, [Scale AI](https://scale.com/blog/scale-partners-with-nvidia){:target="_blank"}, [CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-safemind-best-offense-builds-best-defense/){:target="_blank"}의 글, 그리고 [NeMo Gym 문서](https://docs.nvidia.com/nemo/gym/about){:target="_blank"}를 읽고 대조했다. 수치는 모두 각 회사가 자기 글에서 밝힌 것이고 제3자가 재현한 값이 아니다.

강화학습만으로 오픈 모델을 후처리한 다른 사례는 [DaisyRose-27B 글]({{site.baseurl}}/dev/2026/11/21/daisyrose-27b-rl-post-training.html)에서, 배포 전에 모델 위험을 무엇으로 재는지는 [Model Risk Bench 글]({{site.baseurl}}/dev/2026/12/08/nvidia-model-risk-bench-taxonomy.html)에서 다뤘다.

## 1. 원문이 말하는 것

원문의 주장은 세 가지다.

- 엔터프라이즈 에이전트는 이미 여러 모델로 이뤄진 시스템이다. 까다로운 추론은 프론티어 모델이, 자주 반복되고 명확하게 정의된 작업은 그 작업에 맞게 조정한 오픈 모델이 맡는다.
- 모델을 특화하는 첫걸음은 모델이 맡을 일을 정의하고 그 일을 얼마나 잘하는지 잴 방법을 마련하는 것이다. 사후 학습은 그 뒤의 선택지다.
- 특화는 한 번으로 끝나지 않는다. 한 번만 튜닝한 모델은 업무가 바뀌면서 원래 목적에서 멀어진다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"먼저 자주 발생하거나 그만한 노력을 들일 만큼 중요한 작업부터 시작하세요. 성공의 기준을 정의하고 현재 방식의 성과를 측정한 다음, 모델이 사용하는 지침과 정보, 도구를 개선합니다. 그래도 모델이 같은 실수를 반복한다면 사후 학습이 도움이 되는지 테스트해 보면 됩니다."</blockquote></details>

이 인용에서 눈여겨볼 것은 순서다. 사후 학습은 마지막에 온다. 지침, 정보, 도구를 먼저 고치고 그래도 같은 실수가 반복될 때 시험해 보라는 것이다.

원문은 꾸준히 성과를 내는 기업의 공통 관행으로 평가, 관측성, 리뷰 프로세스, 배포 후 모니터링을 든다. 평가는 실제 업무로 구성한 기준선이고 관측성은 에이전트의 단계별 작업과 도구 호출, 결과, 비용, 사람의 수정 내용을 실패 지점을 찾을 수 있을 만큼 기록하는 것이다. 리뷰 프로세스는 검증된 실패 사례를 지침, 도구, 평가, 학습 데이터로 바꾸는 일이고 배포 후 모니터링은 품질과 지연 시간, 토큰 사용량, 성공한 작업당 비용을 추적하는 일이다.

## 2. 사례 수치를 각 회사 글과 대조

원문의 한 줄 요약과 각 회사 글의 내용을 나란히 놓았다.

| 사례 | NVIDIA 원문의 요약 | 회사 글에서 확인한 조건 |
|---|---|---|
| Glean | 지연 시간 약 50%, 토큰 사용량 25% 감소 | 기반 모델은 Nemotron 3 Nano. 검색 계획만 맡는 모델을 프론티어 모델 앞단에 둔 구성에서 잰 값. "no quality regression"이라고 적음 |
| Scale AI·Skydance | 같은 정확도, 응답 5배, 추론 비용 약 40분의 1 | 모델은 Nemotron 3.5 Super VL. 프로덕션 워크플로의 실제 티켓으로 시험 |
| CodeRabbit·Baseten | 실험 3시간 미만, 비용 100달러 미만 | 고정 평가 1,000건에서 라우팅 일치율 75.8%에서 80.7%. 비용 약 50% 절감은 추정치 |
| Trajectory·Harvey | 관련 판례를 30% 넘게 더 인용 | 임베딩 모델과 리랭커를 둘 다 파인튜닝. Recall@32K 토큰 48.0%에서 54.1% |
| Shopify | 약 37점에서 74점 이상, 추론 비용 90% 감소 | 여섯 번의 루프, 복구한 예제 61,000건. 프론티어 모델은 73점 |
| CrowdStrike | Ultra가 조율, 사후 학습한 Super가 탐지 규칙 작성 | 지도 미세조정 뒤 강화학습. 공격을 잡으면 보상, 정상 데이터에서 오탐이면 벌점 |

원문의 수치와 회사 글의 수치가 어긋나는 곳은 찾지 못했다. 차이는 생략된 단서에 있다. 아래에서 네 건을 자세히 본다.

## 3. Shopify: 채점기부터 만들고 프론티어 에이전트를 먼저 개선한다

Shopify 글이 가장 구체적이다. 대상은 Sidekick의 GraphQL 서브에이전트다. 이 서브에이전트는 스키마를 읽고 문서를 검색하고 쿼리를 쓰고 실행하는데, 쓰는 토큰 하나에 읽는 토큰이 약 40개라 프론티어 모델 API 비용이 크다고 한다. 여기에 Nemotron 3.5 Lightning을 사후 학습해 넣었다.

Shopify가 적은 단계는 다음과 같다.

- 품질 정의: 제품 전문가가 채점 루브릭을 만든다. GraphQL의 경우 완결성, 실행, 응답 품질을 본다. 전문가 두 명이 같은 대화에 얼마나 일치하게 점수를 주는지가 기준이 되고 LLM 채점기를 사람 라벨과 그만큼 일치할 때까지 조정한다.
- 프론티어 에이전트 개선: 오픈 모델을 들이기 전에 프론티어 모델 버전의 에이전트를 끝까지 개선한다. 프롬프트, 도구 설명, 제어 흐름을 한 번에 하나씩 바꾸고 채점기 점수가 오를 때만 남긴다. 이렇게 개선한 에이전트가 오픈 모델이 넘어야 할 기준이 된다.
- 오픈 모델 선택: 실제 서브에이전트 안에서 같은 도구와 채점기로 시험한다.
- 추론 최적화: 학습 전에 서빙 속도부터 잰다. 프로덕션에 쓰기에 느린 모델은 학습시킬 가치가 없다는 이유다.
- 실패를 학습 데이터로: 매일 밤 프로덕션 대화 표본을 채점하고 만점이 아닌 것은 자가 복구로 보낸다. 비평 역할의 프론티어 모델이 답이 아니라 힌트를 쓰고 모의 판매자가 같은 상점에서 요청을 다시 실행한다. 통과하면 힌트를 지우고 익명화해 학습 세트에 넣는다. 최대 세 번 시도한다.
- 사후 학습 후 새 체크포인트를 같은 채점기로 다시 잰다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Before an open model enters the picture, we push the frontier-model version of the agent as far as it will go."</blockquote></details>

<details class="evidence"><summary>원문 근거</summary><blockquote>"Out of the box, Nemotron 3.5 Lightning scored 37.7 on our GraphQL judge; the frontier model scored 73. The first loop took it to 61.5, and after six loops and 61,000 healed examples, the post-trained model scored 74.5."</blockquote></details>

자가 복구는 86번의 야간 실행에서 시도한 실패의 69%를 고쳤고 나머지는 사람이 교정했다고 한다. 사람이 교정한 것은 채점기를 보정하는 정답 세트에 들어간다. 속도는 프로덕션 트래픽을 재생한 부하 시험에서 중앙값 0.87초 대 프론티어 모델 API 6.50초로 적혀 있다.

읽는 쪽에서 가져갈 것은 학습 기법이 아니라 선행 조건이다. 사람 라벨과 맞춰 둔 채점기, 그리고 프롬프트와 도구 쪽을 이미 다 고친 기준선이 있어야 37.7과 74.5라는 숫자가 의미를 갖는다. 채점기 없이 학습부터 하면 좋아졌는지 알 수단이 없다.

## 4. CodeRabbit: 작은 실험의 실제 크기와 한계

원문은 "3시간도 안 되는 실험과 100달러 미만의 비용"만 옮겼다. CodeRabbit 글에는 실험의 크기와 한계가 함께 적혀 있다.

- 작업: 코드 리뷰의 라우팅 결정. 코드 변경에 복잡도 태그를 붙이면 채점기가 리뷰 설정으로 바꾼다. 물량이 가장 많은 모델 작업 가운데 하나라 골랐다고 한다.
- 데이터: 공개 저장소에서 39,566건으로 시작해 저장소 단위로 나눠 학습과 평가의 누출을 막았다. 걸러낸 뒤 학습 세트는 9,996건, 고정 평가 세트는 1,000건이다. 정답 라우팅은 더 강한 모델이 만들었다(지식 증류).
- 1단계: 지도 미세조정. rank-8 LoRA 어댑터를 한 에폭 학습했고 학습률 세 가지를 시험했다.
- 2단계: GRPO를 쓴 검증 가능 보상 강화학습(RLVR). 고른 프롬프트 910개로 학습하고 25스텝마다 평가해 검증 점수가 멈추면 중단했다.

| 후보 | 출력 일치도(Cohen's kappa) | 라우팅 정확 일치율 |
|---|---|---|
| 기준 모델 | 0.429 | 75.8% |
| Nemotron 3.5 Lightning + SFT | 0.461 | 80.4% |
| Nemotron 3.5 Lightning + SFT + RLVR | 0.544 | 80.7% |

<details class="evidence"><summary>원문 근거</summary><blockquote>"The paired confidence interval for the route delta crossed zero, so we treat that route result as non-regression rather than a statistically decisive improvement."</blockquote></details>

라우팅 일치율의 향상은 거의 전부 지도 미세조정에서 나왔다. 강화학습 단계가 더한 0.3%포인트는 회사 스스로 통계적으로 확정된 개선이 아니라고 적었고 강화학습의 효과는 kappa 쪽에서 더 분명하다고 본다.

비용 수치에도 조건이 있다. 같은 평가 작업 1,000건에 대해 OpenAI 공개 가격으로 2.34달러, A100 한 장의 분당 요금과 측정한 최대 처리량으로 1.16달러를 계산해 50.4% 절감이라고 했다. 제목이 "Peak serving economics"인 대로 GPU가 포화 상태로 돌 때의 값이다. 트래픽이 그보다 적으면 자체 서빙 쪽 단가는 올라간다. 지속 부하와 프로덕션 트래픽 점검은 다음 단계로 남겨 두었다고도 적혀 있다.

서빙은 vLLM으로 80 GiB A100 한 장에서 했고 동시 요청 8개에서 초당 출력 토큰 314.82개를 쟀다고 한다.

## 5. Harvey: 생성 모델이 아니라 리트리버를 고친 사례

여섯 건 가운데 생성 모델 대신 검색 모델을 고친 것은 이것뿐이다. Harvey는 Trajectory, NVIDIA와 함께 Nemotron 3.5 Embed 8B와 Nemotron 3.5 Rerank 8B를 합성 리서치 질문으로 파인튜닝했다.

- 학습 질문: Nemotron 3 Ultra가 판례 파일을 읽어 가며 1,000개를 만들고 검수했다. 라벨을 뺀 질문 10개를 문체 예시로 주었고 이 10개는 평가 세트에서 뺐다.
- 임베딩 모델: rank-16 LoRA. 질문의 근거 판례를 무작위 음성 8건보다 높게 점수 매기는 대조 손실을 썼다.
- 리랭커: 전체 파라미터를 미세조정했다. 근거 판례를 하드 네거티브 2건, 무작위 음성 6건과 비교한다.
- 청킹: 판결문을 1,000토큰 단위로 나누고 250토큰씩 겹쳤다.

검색 품질은 Recall@32K 토큰 기준으로 OpenAI text-embedding-3-large 단독이 36.3%, Nemotron 기본 조합이 48.0%, 임베딩만 파인튜닝하면 51.7%, 둘 다 파인튜닝하면 54.1%다. NDCG@10은 0.317에서 0.360으로 올랐다. 재현율 향상은 대부분 임베딩 모델에서, 순위 향상은 대부분 리랭커에서 나왔다고 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"An agent using the fine-tuned models cites more than 30% more of the relevant cases than the baseline at every token budget tested."</blockquote></details>

원문의 "30% 넘게"는 검색 지표가 아니라 에이전트 답변의 인용을 잰 값이다. 같은 에이전트에 검색 도구 하나를 주고 뒤의 검색 모델만 바꿔서, 답변이 라벨된 판례를 얼마나 인용하는지를 판례명 정확 일치로 셌다. LLM 채점기나 유사 일치는 쓰지 않았다고 한다. 검색 모델 평가를 검색 지표에서 끝내지 않고 에이전트 결과물까지 이어서 잰 것이 이 글의 쓸모 있는 부분이다.

Harvey는 NVIDIA가 GitHub에 공개한 Nemotron 임베딩 레시피(합성 데이터 생성, 하드 네거티브 마이닝, 파인튜닝, 평가)에서 출발했다고 적었다. 그 레시피 저장소는 이번에 받아 보지 않았다.

## 6. Glean: 작은 모델을 어디에 두느냐

Glean의 수치는 모델 학습보다 배치 위치에서 나온다. Waldo는 Nemotron 3 Nano를 검색 계획용으로 사후 학습한 모델이고, 프론티어 모델이 서브에이전트로 부르는 것이 아니라 맨 앞단에서 먼저 실행된다. 서브에이전트 구성에서는 검색 한 번짜리 질의에도 추론이 세 번 직렬로 필요한데, 앞단에 두면 프론티어 모델 호출이 한 번으로 끝나는 경우가 생긴다는 설명이다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Integrated into our harness, that translates into ~50% lower latency and ~25% fewer tokens with no quality regression."</blockquote></details>

학습은 DPO로 시작해 강화학습으로 이어진다. 보상은 프로덕션 시스템이 최종 답변에서 실제로 인용한 문서를 Waldo의 검색이 찾아냈는지를 recall과 F1로 잰다. Glean은 학습에 고객 데이터나 문서 내용을 쓰지 않고 도구 사용 패턴만 쓴다고 밝혔다. LoRA 미세조정에는 Thinking Machine Labs의 Tinker API를 썼다고 적혀 있어, 학습 도구까지 NVIDIA 것을 쓴 사례는 아니다.

## 7. 개발 환경에서 시작한다면

원문은 평가와 사후 학습을 반복 가능한 인프라로 만드는 도구로 NeMo Gym과 NeMo RL을 든다. NeMo Gym 문서는 이렇게 소개한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"NeMo Gym is an open-source library for evaluating and improving AI agents: run agents on tasks, score every attempt, and use the results to optimize the agent or train the model."</blockquote></details>

문서의 사전 요구 사항 페이지에 따르면 최소 사양은 x86_64 또는 ARM64 CPU와 RAM 8 GB이고 GPU는 로컬 추론이나 강화학습 훈련에만 필요하다. 운영체제는 Linux, macOS, Windows(WSL2)를 지원한다. 기본 퀵스타트는 OpenAI API 키를 쓰고 다른 백엔드나 로컬 모델로 바꾸는 방법은 모델 설정 문서에 따로 있다. 에이전트 하네스로는 Claude Code, Codex, Hermes, OpenClaw 등이 내장돼 있다고 한다. 이 글을 쓰면서 NeMo Gym을 직접 설치하거나 돌려 보지는 않았다.

여섯 사례에서 공통으로 읽히는 순서를 아래에 옮긴다. 도구와 무관하게 적용할 수 있는 부분이다.

- 물량이 많고 정의가 분명한 작업 하나를 고른다. CodeRabbit은 라우팅, Shopify는 GraphQL 서브에이전트, Glean은 검색 계획을 골랐다. 사용자와 대화하고 무엇을 부를지 정하는 일은 프론티어 모델에 남겼다.
- 고정 평가 세트와 채점 방법을 먼저 만든다. 학습 데이터와 평가 데이터는 출처 단위로 나눈다.
- 현재 모델의 프롬프트와 도구를 먼저 고쳐 기준선을 올린다.
- 서빙 속도를 학습 전에 잰다.
- 지도 미세조정부터 한다. CodeRabbit의 경우 라우팅 일치율 향상은 이 단계에서 나왔다.
- 비용 비교는 포화 처리량 기준인지 실제 트래픽 기준인지 구분해 적는다.

## 8. 정리

- 원문의 수치는 각 회사 글과 일치한다. 생략된 것은 측정 조건이다. 벤더 글의 한 줄 요약을 근거로 쓸 때는 링크된 글까지 읽어야 한다.
- 사후 학습이 효과를 낸 작업은 모두 좁고 반복적인 작업이다. 범용 추론을 오픈 모델로 대체했다는 사례는 없다.
- 비용 절감 폭은 사례마다 크게 다르다. 약 50%(CodeRabbit, 포화 기준 추정), 약 90%(Shopify), 약 40분의 1(Skydance)이 한 글에 섞여 있고 기준 모델과 측정 방법이 서로 다르므로 나란히 비교할 수 없다.
- Shopify와 CrowdStrike의 사례는 일회성 튜닝이 아니라 루프다. 루프를 돌리려면 프로덕션 대화를 채점하고 실패를 골라내는 관측 체계가 먼저 있어야 한다.
- 법률 검색처럼 도메인 말뭉치가 있는 RAG라면 Harvey의 구성이 참고가 된다. 임베딩은 LoRA, 리랭커는 전체 미세조정, 평가는 검색 지표와 에이전트 인용률 두 층이다. 다만 대상은 영미 판례이고 한국어 말뭉치에 대한 결과는 어느 글에도 없다.
- 여섯 건 모두 NVIDIA와 협업한 회사가 자기 글에서 밝힌 수치다. 실패한 시도나 효과가 없었던 작업은 이 글들에 나오지 않는다.

## 참고

- 원문: [AI 모델이 계속 발전할 때, 기업은 무엇에 투자해야 할까?](https://blogs.nvidia.co.kr/blog/investing-when-models-keep-getting-better/){:target="_blank"} (NVIDIA 한국 블로그, 2026-12-15)
- Shopify: [How Shopify turns open models into task experts](https://shopify.engineering/open-model-task-experts){:target="_blank"}
- CodeRabbit: [Teaching NVIDIA Nemotron 3.5 Lightning to route code reviews](https://www.coderabbit.ai/blog/teaching-nvidia-nemotron-3-5-lightning-to-route-code-reviews){:target="_blank"}
- Harvey: [Fine-Tuning Retrieval Models for Legal Research](https://www.harvey.ai/blog/fine-tuning-retrieval-models-for-legal-research){:target="_blank"}
- Glean: [Glean Waldo](https://www.glean.com/blog/waldo-launch){:target="_blank"}
- Scale AI: [Scale Collaborates With NVIDIA to Bring Nemotron to Enterprises](https://scale.com/blog/scale-partners-with-nvidia){:target="_blank"}
- CrowdStrike: [SafeMind](https://www.crowdstrike.com/en-us/blog/crowdstrike-safemind-best-offense-builds-best-defense/){:target="_blank"}
- 문서: [NeMo Gym](https://docs.nvidia.com/nemo/gym/about){:target="_blank"}, [NeMo RL](https://docs.nvidia.com/nemo/rl/latest/index.html){:target="_blank"}
