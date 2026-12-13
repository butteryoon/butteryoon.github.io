---
layout: post
comments: true
title: "ANN 인덱스는 recall이 아니라 최종 순위 품질로 맞춘다 — 에이전트·RAG 실무 메모 (12/06~12/13)"
description: "벡터 검색 인덱스를 recall 목표로 맞추면 최종 순위 품질을 양쪽으로 잘못 짚을 수 있다. 이번 주 arXiv에서 고른 여섯 편으로 ANN 설정 기준, 멀티 에이전트의 기권 판정, 실패 원인 분석 기록, 생성 전 근거 정리와 생성 모델 선택, 질문 난이도별 라우팅, 여러 번 생성한 평가의 집계 단위에서 바로 바꿀 것을 정리한다."
img: rag_weekly_20261213_title.webp
date: 2026-12-13 17:25:00 +0900
last_modified_at: 2026-12-13 17:25:00 +0900
tags: [rag, ai agent, llm, vector-search, ann, multi-agent, failure-attribution, evaluation, arxiv, weekly, rag-weekly]
related: rag-weekly
categories: dev
---

Orca Bots이 배치 작업으로 수집한 RAG·AI 에이전트 분야 주간 논문 보고서(arXiv cs.IR/cs.CL/cs.MA/cs.AI/cs.LG, 2026-12-06~12-13)에서 여섯 편을 골랐다. 기준은 지난주와 같다. 읽고 나서 내 파이프라인에서 오늘 바꿀 게 있는가. 세 편은 코드 저장소가 열려 있고 한 편은 저장소 주소만 공개됐고 아직 열리지 않는다.

<!--more-->

> **TL;DR:** ① ANN 인덱스 설정은 recall 목표가 아니라 정확 검색 대비 최종 순위 지표(MRR@10·nDCG@10)로 고르고, 고른 설정은 따로 떼어 둔 질의로 다시 잰다. ② 멀티 에이전트에서 "못 한다"는 응답은 횟수로 세지 말고 누가 기권했는지를 본다. ③ 실패 원인 분석은 첫 판단과 검토 뒤 판단을 둘 다 남긴다. ④ 생성 전에 근거를 주장 단위로 정리하면 답이 나아지지만 약한 생성 모델을 메우지는 못한다. ⑤ 모든 질문을 같은 워크플로로 보내지 말고 난이도로 나누고, 근거는 낱개 관련도가 아니라 묶음으로 본다. ⑥ 과제마다 여러 번 생성해 모델을 비교할 때 통계 단위는 생성이 아니라 과제다.

수집과 서지 대조는 보고서 단계에서 끝났다. 후보 456편 가운데 코드·모델 공개나 수치 근거가 있는 54편이 남았고 그중 20편이 표에 올랐다. 지난주 글과 겹치는 논문은 없다. 아래 여섯 편을 고른 것과 "무엇을 바꿀 것인가"는 arXiv 초록을 직접 읽고 판단했다. 포르투갈어 임베딩, 네팔어 개체명 인식, 선행 제약 경로 탐색, 로봇 축구, 확산 언어 모델, 비전-언어 모델 프루닝, KV 캐시 압축, 주행 월드 모델, 채용 매칭처럼 에이전트·RAG 개발 환경에서 바로 손댈 게 없는 행은 뺐다.

## 1. 받아서 바로 돌려 볼 것

### ANN 인덱스 설정은 최종 순위 품질로 고른다

근사 최근접 이웃(ANN) 인덱스는 보통 recall 목표를 정해 놓고 비교한다. 그런데 애플리케이션이 받는 것은 최종 순위의 품질이다. **Evaluating Vector Search at Fixed Retrieval Quality**는 이 둘이 어긋난다는 데서 출발한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Approximate nearest-neighbour indexes are usually compared at a recall target, although applications see the retrieval quality of the final ranking; on code search, recall misjudged that quality in both directions (exploratory)."</blockquote></details>

그래서 저자들은 기준을 바꿨다. 각 시스템에서 개발용 질의의 정확 검색 MRR@10 또는 nDCG@10을 부트스트랩 하한 기준으로 99% 유지하는 설정 가운데 가장 빠른 것을 고르고 따로 떼어 둔 질의를 돌리기 전에 그 설정을 고정한다. 이 절차는 설정을 고를 뿐이고 새 질의에 대해 보장하는 것은 없다고 초록이 직접 적는다.

비교 대상은 저자들의 sweet-ANN과 라이브러리 여섯 종(FAISS, USearch, hnswlib, ScaNN, DiskANN, Intel SVS)이다. x86과 ARM CPU 다섯 종에서 코어 하나로 질의를 한 번에 하나씩 처리했다. sweet-ANN은 이진 코드로 후보를 찾고(15만 벡터까지는 정확 스캔, 그 위로는 HNSW 탐색) 다시 점수를 매긴다. 사전 등록한 재현 실험은 새로 만든 50만·100만 벡터 세트 둘, 임베딩 모델 하나, 클라우드 CPU 세 종으로 했다. 지연 테스트 여섯 건 모두에서 개발 질의 기준 가장 빠른 라이브러리보다 빨랐다(1.45~2.83배). 다만 더 빠르면서 품질도 뒤지지 않는다는 조건이 함께 성립한 것은 여섯 건 중 세 건이었고 모두 MS MARCO였다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Faster and non-inferior together held in three of six tests, all on MS MARCO; on CQADupStack neither our system nor the selected libraries kept 99% by the held-out bound."</blockquote></details>

CQADupStack에서는 저자들의 시스템도, 선택된 라이브러리들도 떼어 둔 질의 기준으로 99%를 지키지 못했다. 개발 질의에서 고른 설정이 새 질의에서 그대로 통하지 않은 것이다.

**바꿀 것**: 벡터 DB나 ANN 라이브러리의 탐색 파라미터를 "recall 0.95" 같은 목표로 맞춰 왔다면 기준을 바꾼다. 내 질의 세트에서 정확 검색(전수 스캔)의 MRR@10이나 nDCG@10을 먼저 재고 그 값의 일정 비율을 지키는 설정 가운데 가장 빠른 것을 고른다. 설정을 고른 질의와 확인하는 질의는 나눈다. 고른 뒤에는 설정을 고정하고 남겨 둔 질의로 한 번 더 잰다. 초록의 CQADupStack 결과가 이 두 번째 측정이 필요한 이유다. 속도 수치는 단일 코어·단건 질의 조건의 것이니 배치나 다중 스레드 서빙에 그대로 옮기지 않는다. 평가 하네스와 고정한 설정, 측정 기록이 공개돼 있다.

- [arXiv 2612.14076](https://arxiv.org/abs/2612.14076v1){:target="_blank"} · [mrsladoje/sweet-search](https://github.com/mrsladoje/sweet-search){:target="_blank"} (초록 코멘트 기준 `eval/benchmarks/hnsw-rivals/paper`)

### "못 한다"는 응답은 누가 했는지를 본다

멀티 에이전트 시스템에서 한 에이전트가 기권하면 다른 에이전트는 둘 중 하나를 판단해야 한다. 과제 자체가 할 수 없는 것인가, 그 에이전트가 못 하는 것인가. **Can't Be Done or Can't Do?**는 두 오판의 비용을 이렇게 적는다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Blaming the task wrongly gives up an answerable task, and blaming the agent wrongly keeps the MAS asking until someone fabricates an answer."</blockquote></details>

과제 탓으로 잘못 돌리면 답할 수 있는 과제를 포기하고, 에이전트 탓으로 잘못 돌리면 누군가 답을 지어낼 때까지 계속 묻게 된다. 저자들에 따르면 기존 시스템은 에이전트가 스스로 보고한 원인을 믿거나(대부분 과제 탓을 한다) 기권 횟수를 센다. 어느 쪽이든 한 오류를 줄이면 다른 오류가 늘어난다.

이 논문의 **WHOA**는 서로 다른 에이전트가 섞인 시스템에서는 누가 기권했는지가 원인을 드러낸다는 점을 쓴다. 답할 수 있는 과제에서 기권하는 빈도가 에이전트마다 다르기 때문이다. 라벨이 붙은 과제 몇 개로 에이전트별 기권·응답 프로파일을 만들고 배포 단계에서는 기권한 에이전트들의 프로파일로 과제가 답할 수 없는 것일 사후 확률을 계산해 답을 낼지, 기권할지, 더 물을지를 정한다. MuSiQue에서 두 오류를 모두 낮췄고 기준선 여덟 개보다 오류율·정확도·짝 정확도가 좋았다.

**바꿀 것**: 서브에이전트가 "찾을 수 없다", "할 수 없다"를 돌려줄 때 오케스트레이터가 그 사유 문장을 그대로 믿거나 "두 번 실패하면 중단" 식으로 횟수만 세고 있다면, 에이전트(모델·역할)별로 답이 있는 과제에서 얼마나 자주 기권하는지를 먼저 잰다. 정답을 아는 과제 몇 개면 된다. 평소 잘 기권하지 않는 에이전트의 기권과 자주 기권하는 에이전트의 기권을 같은 한 표로 치지 않는다. 같은 모델만 복제해 쓰는 구성에는 이 논리가 그대로 서지 않는다. 초록이 전제하는 것은 에이전트 간 차이다. 평가는 MuSiQue 하나이니 내 과제 유형에서 프로파일이 갈리는지부터 확인한다. 코드와 데이터가 공개돼 있다.

- [arXiv 2612.10746](https://arxiv.org/abs/2612.10746v1){:target="_blank"} · [zgj19stat/whoa](https://github.com/zgj19stat/whoa){:target="_blank"}

### 실패 원인 분석은 첫 판단과 검토 뒤 판단을 둘 다 남긴다

LLM 멀티 에이전트 시스템에서는 오류가 에이전트 사이로 번져서 어느 에이전트의 어느 단계가 결정적이었는지 짚기 어렵다. **Beyond Correctness**는 기존 방식을 둘로 나눈다. LLM이 로그를 직접 분석하면 실행 맥락을 놓칠 수 있고 에이전트가 조사하는 방식은 어떤 증거를 골라 어떻게 읽을지에 대한 실패 유형별 지식이 필요하다. 그 지식을 과거 조사에서 얻으려는 것이 이 논문의 **LEAF**다.

LEAF는 책임 판단과 그 근거가 증거 기반 검토를 거치며 어떻게 바뀌는지에서 재사용할 지침을 뽑는다. 처음 분석과 검토된 분석을 비교하므로 책임 귀속 결론이 바뀌지 않은 경우에도 경험을 얻는다. 얻은 경험은 새 조사에 일반화하기 전에 원래 사례에 다시 대조한다. LLM 두 종으로 TraceElephant와 Who&When에서 평가했고 비교한 방법 가운데 단계 수준 정확 일치와 결합 귀속 정확도가 가장 높았다. 경험 학습 기준선과의 차이는 두 지표에서 1.54~7.27pp였다. 제거 실험에서는 검토된 분석만으로 학습할 때보다 두 분석을 비교할 때 결합 정확도가 높았다.

**바꿀 것**: 에이전트 실패를 LLM에게 분석시키고 사람이나 다른 모델이 검토하는 절차가 있다면, 최종 결론만 저장하지 말고 첫 분석과 검토 뒤 분석을 쌍으로 남긴다. 다음 조사에 넣을 지침은 그 둘의 차이에서 뽑는다. 결론이 같았던 건도 버리지 않는다. 근거가 바뀌었을 수 있다. 뽑은 지침은 프롬프트에 넣기 전에 그 지침이 나온 사례에 다시 적용해 맞는지 본다. 초록의 수치는 두 벤치마크의 것이고 내 시스템의 로그 형식에서 같은 폭이 난다는 근거는 아니다. 코드가 공개돼 있다.

- [arXiv 2612.12514](https://arxiv.org/abs/2612.12514v1){:target="_blank"} · [hu89h/LEAF](https://github.com/hu89h/LEAF){:target="_blank"}

## 2. 코드 없이 파이프라인에서 바로 점검할 것

### 근거를 주장 단위로 정리해도 약한 생성 모델은 메워지지 않는다

TREC RAG 2026은 페르소나가 풍부한 서술형 질의에 웹 문서 전체를 근거로 긴 답을 쓰는 과제다. 검색한 근거를 생성 전에 가공하는 파이프라인이 많고 주장(claim) 추출이 그 예다. **Biolab at TREC 2026 RAG Track**은 그 가공이 약한 생성 모델을 보완할 수 있는지를 묻는다. 검색과 리랭킹은 고정하고 생성 모델 둘(GPT-5.6 Terra, Gemma 4 31B)과 입력 둘(리랭킹된 문서, 거기서 추출한 주장)을 교차해 LLM 심사로 답을 짝 비교했다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"With either generator the answer written from claims is preferred, by a similar margin, but claims do not make up for the weaker generator: GPT-5.6 Terra on documents beats Gemma 4 31B on claims on 116 of 119 narratives."</blockquote></details>

어느 생성 모델이든 주장에서 쓴 답이 비슷한 폭으로 선호됐다. 그러나 문서를 그대로 받은 GPT-5.6 Terra가 주장을 받은 Gemma 4 31B를 119건 중 116건에서 이겼다. 심사 모델에 관한 관찰도 있다. 접전인 비교 두 건 모두에서 제시 순서에 가장 일관된 심사 모델은 없었다. 제출한 런(GPT-5.6 Terra가 주장에서 작성)은 NIST 평가자가 너겟을 작성한 25건에서 평가된 런 가운데 너겟 커버리지가 가장 높았다.

**바꿀 것**: 긴 답을 쓰는 RAG에서 검색 결과 문서를 그대로 프롬프트에 넣고 있다면, 주장 추출 단계를 하나 넣은 버전과 짝 비교를 해 본다. 초록에서는 두 생성 모델 모두에서 이득이 났다. 반대로 "근거를 잘 정리해 주면 작은 모델로 내려도 된다"는 가정으로 비용을 줄이려 했다면 그 가정부터 내 데이터로 검증한다. 이 실험에서는 성립하지 않았다. LLM 심사로 짝 비교를 한다면 두 답의 제시 순서를 바꿔 한 번 더 돌리고 판정이 유지되는지 본다. 접전일수록 심사 모델 하나의 판정에 기대지 않는다. 결과는 TREC 과제 하나와 모델 두 종의 것이다.

- [arXiv 2612.12984](https://arxiv.org/abs/2612.12984v1){:target="_blank"}. 초록은 코드를 [fulaibaowang/trec-rag](https://github.com/fulaibaowang/trec-rag){:target="_blank"}에 공개할 예정이라고 적었고 작성 시점에는 저장소가 열리지 않는다

### 질문을 난이도로 나누고 근거는 묶음으로 본다

**ALEX**는 법률 RAG의 한계를 둘로 짚는다. 하나는 질의와 무관하게 같은 워크플로로 추론해서 추론 깊이가 질문과 맞지 않는다는 것이다. 다른 하나는 검색이 질의-문단 관련도로 상위 k개를 뽑을 뿐 묶음 수준의 정합성을 보지 않는다는 것이다. 서로 맞지 않는 근거가 뒤따르는 추론을 압도하고 잘못 이끈다는 진단이다.

구성은 세 부분이다. 복잡도 분류기가 질문을 세 단계로 나누고 동적 라우팅이 예측된 복잡도에 따라 전용 추론 워크플로로 보낸다. 근거 최적화 모듈은 관련도를 넘어 묶음 수준의 품질을 평가하고 필요한 것을 보충하고 쳐내면서 흩어진 근거를 구조화된 추론 사슬로 바꾼다. 법률 RAG 벤치마크 두 개에서 가장 좋은 기준선보다 정확도가 8.95pp와 5.49pp, 가중 F1이 8.97pp와 7.67pp 높았다.

**바꿀 것**: RAG 파이프라인이 모든 질문에 같은 단계(같은 검색 횟수, 같은 추론 프롬프트)를 태우고 있다면, 질문을 난이도 두세 단계로 나눠 단순한 것은 짧은 경로로, 복잡한 것은 깊은 경로로 보내는 분기를 시험한다. 검색 뒤에는 상위 k개를 그대로 넘기지 말고 묶음 전체를 한 번 본다. 서로 어긋나는 문단이 섞였는지, 추론에 필요한 고리가 빠졌는지를 확인해 빼고 채운다. 수치는 법률 벤치마크 두 개의 것이라 다른 도메인에서 같은 폭을 기대할 근거는 없다. 보고서가 공개 자원으로 적은 GitHub 링크는 초록 코멘트 기준 부록을 포함한 전체 버전이다.

- [arXiv 2612.14550](https://arxiv.org/abs/2612.14550v1){:target="_blank"} · [mossatelier/ALEX-LegalQA](https://github.com/mossatelier/ALEX-LegalQA){:target="_blank"}

### 여러 번 생성한 평가에서 통계 단위는 과제다

LLM을 평가할 때는 같은 과제에 응답을 여러 번 뽑는 일이 많다. **Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth**는 그 표본들을 어떻게 세어야 하는지부터 적는다. 같은 과제에서 나온 생성은 서로 뭉치는 경향이 있으니 독립된 실험 단위로 취급해서는 안 된다. 생성을 늘리면 과제 안의 불확실성이 줄고 과제를 늘리면 과제 사이의 정보가 생긴다.

저자들은 이 폭과 깊이의 교환을 두 모델의 순차 짝 비교에서 다룬다. 과제 수준의 e-process를 쓰고 과제당 생성 횟수는 이미 끝난 과제들로부터 정한다. 발견 단계에서 고른 HumanEval 비교 여섯 건의 평균으로, 데이터 기반 정책은 검증 단계에서 가장 좋았던 고정 깊이와 기각 확률에서 최대 1.1pp, 제한된 결정 비용에서 예산의 1.5pp 이내로 차이 났다.

**바꿀 것**: 프롬프트나 모델 두 개를 비교하면서 과제당 n번씩 생성하고 그 결과 전부를 독립 표본으로 넣어 신뢰 구간이나 유의성을 계산하고 있다면, 먼저 과제 단위로 집계한 뒤 과제 수를 표본 크기로 쓴다. 과제 100개에 다섯 번씩 돌린 평가의 표본은 500이 아니라 100이다. 예산이 정해져 있다면 생성 횟수를 늘릴지 과제를 늘릴지를 따로 정한다. 초록의 결과는 적응형 깊이가 가장 좋은 고정 깊이에 가깝게 따라갔다는 것이지 더 낫다는 것이 아니다. 최적 깊이를 미리 모를 때 쓸 수 있는 방법으로 읽는다. 코드 링크는 초록에 없다.

- [arXiv 2612.17256](https://arxiv.org/abs/2612.17256v1){:target="_blank"}. 초록에 공개 자원 링크는 없다

## 이번 주에 손댈 것

여섯 편 중 세 편은 **재는 단위나 기준이 틀리면 숫자가 멀쩡해 보여도 판단이 어긋난다**는 이야기다. recall로 맞춘 인덱스는 순위 품질을 잘못 짚고, 생성 하나하나를 표본으로 센 평가는 확신을 부풀리고, 기권 횟수만 센 오케스트레이터는 누가 기권했는지를 버린다. 나머지 세 편은 파이프라인 단계를 어디에 넣고 무엇을 남길지에 관한 것이다. 당장 할 수 있는 건 셋이다.

**하나.** 벡터 검색 질의 세트를 둘로 나눠 한쪽에서 정확 검색 대비 MRR@10을 지키는 가장 빠른 설정을 고르고 다른 쪽에서 그 설정이 유지되는지 잰다.

**둘.** 모델 비교 평가의 집계 스크립트를 열어 표본 크기가 생성 수인지 과제 수인지 확인한다.

**셋.** 정답을 아는 과제 몇 개로 서브에이전트별 기권 빈도를 재 둔다.

주장 추출, 난이도 라우팅, 실패 분석 기록은 그 구성을 쓰는 환경에서만 해당한다. 쓰고 있다면 각 절의 "바꿀 것"에서 비교 하나씩만 먼저 걸어 둔다.

## 참고

- [Evaluating Vector Search at Fixed Retrieval Quality: A Cross-Architecture CPU Benchmark of ANN Libraries](https://arxiv.org/abs/2612.14076v1){:target="_blank"}
- [Can't Be Done or Can't Do? Attributing Abstention in Decentralized Heterogeneous Multi-Agent Systems](https://arxiv.org/abs/2612.10746v1){:target="_blank"}
- [Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution](https://arxiv.org/abs/2612.12514v1){:target="_blank"}
- [Biolab at TREC 2026 RAG Track: Evidence Preparation and Generator Choice After Retrieval](https://arxiv.org/abs/2612.12984v1){:target="_blank"}
- [ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization](https://arxiv.org/abs/2612.14550v1){:target="_blank"}
- [Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth](https://arxiv.org/abs/2612.17256v1){:target="_blank"}
