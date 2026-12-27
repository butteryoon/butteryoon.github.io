---
layout: post
comments: true
title: "리랭커를 Q4로 줄이기 전에 재 볼 것 — 에이전트·RAG 실무 메모 (12/20~12/27)"
description: "임베더·리랭커를 4비트로 양자화해도 된다는 통념이 모델에 따라 깨진다. 이번 주 arXiv에서 고른 네 편으로 검색 모델 양자화 점검, 멀티홉 리랭킹 입력과 비용, 에이전트 메모리의 범위 조건 질의, 벡터 검색 평가 도구에서 바로 바꿀 것을 정리한다."
img: rag_weekly_20261227_title.webp
date: 2026-12-27 22:30:00 +0900
last_modified_at: 2026-12-27 22:30:00 +0900
tags: [rag, ai agent, llm, reranker, quantization, agent-memory, multi-hop, vector-search, arxiv, weekly, rag-weekly]
related: rag-weekly
categories: dev
---

Orca Bots이 배치 작업으로 수집한 RAG·AI 에이전트 분야 주간 논문 보고서(arXiv cs.IR/cs.CL/cs.MA/cs.AI/cs.LG, 2026-12-20~12-27)에서 네 편을 골랐다. 기준은 지난주와 같다. 읽고 나서 내 파이프라인에서 오늘 바꿀 게 있는가. 세 편은 코드가 열려 있고 한 편은 보고서에 링크가 없다.

<!--more-->

> **TL;DR:** ① 임베더·리랭커를 Q4_K_M으로 내리기 전에, 16비트 결과와 상위 10건이 얼마나 겹치는지부터 잰다. 모델마다 버티는 양자화 수준이 다르다. ② 멀티홉 검색에서는 리랭커에 원 질문만 주지 말고 에이전트의 현재 쿼리도 같이 준다. 얕은 필터로 후보를 거르면 리랭킹 시간이 줄어든다. ③ 에이전트 메모리에서 "~한 것을 전부" 묻는 질문이 있다면 기존 검색 위에 범위 조건 검색 모듈을 붙여 볼 수 있다. ④ 벡터 검색 성능을 비교할 때는 밀집·희소·필터 검색을 함께 갖춘 벤치마크 도구를 쓴다.

수집과 서지 대조는 보고서 단계에서 끝났다. 후보 482편 가운데 코드·모델 공개나 수치 근거가 있는 74편이 남았고 그중 20편이 표에 올랐다. 지난주 글과 겹치는 논문은 없다. 아래 네 편을 고른 것과 "무엇을 바꿀 것인가"는 arXiv 초록을 직접 읽고 판단했다. 고체 전해질 데이터베이스, 인프라 관리 강화학습, 약물 상호작용·전자의무기록 평가처럼 특정 도메인의 이야기이거나 초록만으로 바꿀 점이 정해지지 않는 행은 뺐다.

## 1. 받아서 바로 돌려 볼 것

### 임베더·리랭커 양자화는 모델마다 버티는 수준이 다르다

검색 파이프라인에서 LLM 리랭커와 임베더가 생성 모델 옆에서 돌면서, 생성 모델처럼 4비트로 양자화하는 경우가 늘었다. **Quantize, Repair, Check**는 이런 모델 열여섯 종이 16비트 결과와 nDCG@10 ±0.01 안에 머무르면서 어디까지 양자화될 수 있는지를 쟀다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"The common Q4_K_M already costs both Qwen3 rerankers 0.013, which shallow benchmarks miss."</blockquote></details>

모델에 따라 허용되는 수준이 Q8_0에서 Q3_K_M까지 갈렸고, 파일 크기는 중앙값 기준 61% 줄었다. 흔히 쓰는 Q4_K_M도 Qwen3 리랭커 두 종에서는 0.013의 손실을 냈는데, 얕게 판정된 벤치마크로는 이 손실이 보이지 않는다. 손실이 허용 범위를 넘을 때는 llama.cpp의 importance matrix(imatrix)가 도움이 된다. MS MARCO 텍스트로 계산한 imatrix는 별도 비용 없이 Q3_K_M 손실의 최대 9할을 없앴고, 작은 저랭크 어댑터를 더하면 열두 모델이 Q3_K_M을 버텼다(열여섯 모델 전체의 중앙값 절감은 66%). 관련성 판정이 없을 때는 양자화 모델의 상위 10건이 자기 16비트 결과와 얼마나 겹치는지가 실패 여부를 예측했다(AUC 0.93).

**바꿀 것**: 리랭커나 임베더를 Q4_K_M으로 내려 놓았다면, 내 질의 샘플에서 16비트 결과와 양자화 결과의 상위 10건 겹침을 먼저 잰다. 관련성 판정을 새로 만들지 않아도 되는 점검이다. 손실이 보이면 양자화 수준을 올리기 전에 imatrix를 적용해 본다. 초록은 새 컬렉션에서는 겹침 임계값을 판정된 질의 수와 목록 깊이에 맞춰야 한다고 적는다. 코드가 공개돼 있다.

- [arXiv 2612.39298](https://arxiv.org/abs/2612.39298v1){:target="_blank"} · [wendli01/p2026-retrieval-quant](https://github.com/wendli01/p2026-retrieval-quant){:target="_blank"}

### 멀티홉 검색의 리랭커에는 현재 쿼리도 같이 준다

에이전트형 RAG는 검색, 리랭킹, 검색 계획을 서로 다른 모델에 맡기는 경우가 많다. **MAG**는 이 단계들이 입력과 계산 깊이만 달리하면서 가중치 하나를 공유할 수 있는지 묻는다. 멀티홉 검색에서는 에이전트의 현재 쿼리가 원 질문과 문서를 잇는 엔티티를 이름으로 불러 주는 경우가 많다는 관찰에서 출발한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"On identical candidate sets from later hops in MuSiQue, a 12-layer reranker given both the question and the query outperforms a 32-layer reranker given the question alone (54.0% vs. 50.0% recall@10 on previously uncited evidence)."</blockquote></details>

MuSiQue의 후반 홉에서 같은 후보 집합을 놓고 보면, 질문과 현재 쿼리를 함께 받은 12층 리랭커가 질문만 받은 32층 리랭커보다 낫다(미인용 근거의 recall@10이 54.0% 대 50.0%). 그 엔티티를 가리면 12층의 점수는 43.5%로 떨어진다. 얕은 필터로 100개 후보 중 20개만 전체 깊이로 다시 채점하면 최종 recall은 비슷하게 유지하면서 리랭킹 시간이 26% 줄었다. 4B 모델 하나의 앞 4층은 검색, 12층은 필터링, 32층 전체는 재채점과 계획에 쓰는 MAG 구성은 MuSiQue에서 최종 recall@10 94.85%를 냈다. 작업별 어댑터를 따로 학습하면 테스트 recall이 0.7%p 오르지만 어댑터를 합쳐 추론할 때 최대 GPU 메모리가 13.7GB에서 20.9GB로 늘어난다.

**바꿀 것**: 멀티홉 에이전트의 리랭커에 원 질문만 넘기고 있다면, 에이전트의 현재 쿼리를 입력에 함께 넣고 후반 홉에서 recall이 어떻게 달라지는지 본다. 리랭킹 비용이 문제라면 얕은 필터를 앞에 두고 상위 후보 일부만 전체 깊이로 채점하는 구성을 비교한다. 초록의 수치는 MuSiQue 한 데이터셋의 것이다. 모델과 코드가 공개돼 있다.

- [arXiv 2612.37124](https://arxiv.org/abs/2612.37124v1){:target="_blank"} · [DeepLethe/MAG-4B](https://huggingface.co/DeepLethe/MAG-4B){:target="_blank"} · [deeplethe/mag](https://github.com/deeplethe/mag){:target="_blank"}

### 메모리 검색에서 "전부"를 묻는 질문은 따로 다룬다

오래 도는 에이전트는 외부 메모리에 의존한다. **RepeatMem**이 겨냥하는 것은 범위가 정해진 질문이다. 질의가 정한 범위 안의 증거를 하나라도 빠뜨리면 정답이 바뀌는 경우를 초록은 scope-complete queries라고 부른다. 기존 방식에는 비용과 커버리지의 맞교환이 있다. 전체를 훑는 검색은 후보 누락이 없지만 대화 기록 전체를 매번 스캔해야 하고, 단계별로 거르는 검색은 싸지만 관련 증거를 되돌릴 수 없게 버릴 수 있다. 반복 검색은 가져온 맥락에 빠졌다는 단서가 없으면 누락을 알아채지 못한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"At inference time, RepeatMem generates a Boolean selection program based on the given query, derives scope conditions, expands candidates from constituent posting lists, and ranks them using logical distance and key specificity."</blockquote></details>

RepeatMem은 세션이 들어올 때 질의와 무관한 키-세션 접근 경로를 미리 만들어 둔다. 추론 때는 질의로 불리언 선택 프로그램을 생성해 범위 조건을 뽑고, 해당 포스팅 리스트에서 후보를 넓혀 논리적 거리와 키 특이성으로 순위를 매긴다. 이 범위 인식 순위는 에이전트 메모리의 기본 검색 결과와 합친다. 세 가지 장기 메모리 벤치마크와 세 가지 에이전트 메모리 시스템에서 검색 정확도, 증거 커버리지, 최종 답변 품질이 꾸준히 올랐고, 전체 스캔 검색보다 훨씬 효율적이었다고 초록은 보고한다.

**바꿀 것**: 에이전트 메모리를 쓰는 서비스라면 사용자 로그에서 "지난달에 한 모든 X", "A와 B를 둘 다 언급한 회의" 같은 범위 질문을 골라 메모리 검색이 몇 건을 빠뜨리는지 먼저 센다. 누락이 보이면 기존 검색을 바꾸지 않고 붙이는 모듈이므로 기본 검색 결과와 합치는 구성을 시험하기 쉽다. 초록에 구체적 수치는 없다. 효과 폭은 직접 돌려서 확인해야 한다. 코드가 공개돼 있다.

- [arXiv 2612.34253](https://arxiv.org/abs/2612.34253v1){:target="_blank"} · [asmath472/RepeatMem](https://github.com/asmath472/RepeatMem){:target="_blank"}

## 2. 보고서에 자원 링크가 없는 것

### 벡터 검색 평가는 밀집 검색 하나로 끝내지 않는다

**Supernova**는 벡터 데이터베이스 벤치마크가 현대 검색 워크로드의 규모와 복잡도를 따라가지 못한다는 문제를 다룬다. 많은 벤치마크에 필터, 희소, 멀티 벡터 검색과 페이로드·메타데이터, 재현율 평가용 정답이 빠져 있다는 것이다. 저자들은 분산 임베딩 생성과 확장 가능한 최근접 이웃 검색을 위한 오픈소스 툴킷을 내놓았고 벤치마크 세 종을 공개했다. 그중 Qdrant-FineWeb-10B는 밀집·희소 벡터 각 100억 개와 FineWeb 텍스트·메타데이터를 담은 50TiB 이상 규모다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"we compute exact ground truth for 120,000 dense, sparse, and filtered queries over Q-FineWeb-10B in 41.6 minutes using 20 EC2 instances for only $32.41."</blockquote></details>

밀집·희소·멀티 벡터·필터 검색 전반에서 기존 기준선과 같거나 나았고, FAISS와 cuVS의 밀집 검색보다 각각 최대 2.17배, 3.65배 빨랐다. 정확한 정답 계산도 EC2 20대로 41.6분, 32.41달러에 끝났다.

**바꿀 것**: 벡터 DB를 고르거나 설정을 바꾸는 근거가 밀집 검색 recall 하나라면, 실제 서비스가 쓰는 필터·희소 검색을 포함한 질의 묶음으로 같은 비교를 다시 한다. 정답 계산 비용이 41.6분, 32.41달러로 나온 만큼 내 코퍼스에서 정확한 정답을 직접 만들어 보는 것도 현실적인 선택지다. 다만 보고서의 공개 자원 칸이 비어 있어 툴킷과 벤치마크 위치는 확인하지 못했다. 논문 본문에서 찾아야 한다.

- [arXiv 2612.37646](https://arxiv.org/abs/2612.37646v1){:target="_blank"}. 보고서에 공개 자원 링크는 없다

## 이번 주에 손댈 것

네 편 가운데 셋은 **"기본값으로 쓰던 검색 구성이 내 환경에서도 괜찮은지 재 보라"**는 이야기다. 4비트 양자화, 원 질문만 넘기는 리랭커 입력, 밀집 검색 하나로 하는 비교가 모두 그렇다. 당장 할 수 있는 건 둘이다.

**하나.** 양자화해 둔 임베더·리랭커가 있다면 내 질의 샘플에서 16비트 결과와 상위 10건의 겹침을 재 본다.

**둘.** 멀티홉 에이전트의 리랭커 입력에 현재 쿼리를 추가했을 때 후반 홉 recall이 달라지는지 비교한다.

에이전트 메모리의 범위 질의는 해당 질문이 로그에 실제로 있을 때만 의미가 있다. 있다면 누락 건수부터 센다.

## 참고

- [Quantize, Repair, Check: How Far LLM Embedders and Rerankers Can Go Below 16 Bits](https://arxiv.org/abs/2612.39298v1){:target="_blank"}
- [MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters](https://arxiv.org/abs/2612.37124v1){:target="_blank"}
- [RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory](https://arxiv.org/abs/2612.34253v1){:target="_blank"}
- [Supernova: Scaling Vector Search Evaluation to 10 Billion Vectors](https://arxiv.org/abs/2612.37646v1){:target="_blank"}
