---
layout: post
comments: true
title: "말뭉치 절반도 안 읽은 에이전트는 빠뜨렸다고 말하지 않는다 — 에이전트·RAG 실무 메모 (11/29~12/06)"
description: "전수 검색 벤치마크에서 가장 좋은 에이전트의 F1은 64.4%였고, 말뭉치의 절반도 검토하지 않은 경우에도 결과가 불완전할 수 있다고 밝히는 일이 드물었다. 이번 주 arXiv에서 고른 여섯 편으로 전수 검색 점검, 행동 전 체크리스트와 근거 신선도, 취소된 샌드박스의 자원 회수, 실행 계획 단계의 도구 오염 탐지, 발화를 결정하는 부품의 블라인드 테스트, 표 채우기 RAG의 검색 방식에서 바로 바꿀 것을 정리한다."
img: rag_weekly_20261206_title.webp
date: 2026-12-06 18:00:00 +0900
last_modified_at: 2026-12-06 18:00:00 +0900
tags: [rag, ai agent, llm, agentic-search, tool-poisoning, sandbox, evaluation, guardrails, arxiv, weekly, rag-weekly]
related: rag-weekly
categories: dev
---

Orca Bots 가 배치 작업으로 수집한 RAG·AI 에이전트 분야 주간 논문 보고서(arXiv cs.IR/cs.CL/cs.MA/cs.AI/cs.LG, 2026-11-29~12-06)에서 여섯 편을 골랐다. 기준은 지난주와 같다. 읽고 나서 내 파이프라인에서 오늘 바꿀 게 있는가. 네 편은 초록이나 코멘트에 코드·데이터 링크가 있고 작성 시점에 모두 열린다.

<!--more-->

> **TL;DR:** ① 에이전트에게 "전부 찾아 달라"고 시키는 작업은 검토한 문서 범위를 결과와 함께 기록하게 한다. ② 행동 전 체크리스트는 모델 크기별로 따로 검증한다. 작은 모델에서는 위험한 행동이 오히려 늘었다. 근거가 언제 확인된 것인지 보는 항목은 뺄 수 없다. ③ 샌드박스 생성을 취소했을 때 컨테이너가 실제로 사라졌는지 확인한다. ④ 계획과 실행을 나눈 에이전트라면 실행 전에 계획의 도구 목록을 사용자 의도와 대조한다. ⑤ 모델이 무엇을 말해도 되는지 정하는 부품은 규칙을 보지 않은 쪽이 쓴 테스트 세트로 잰다. ⑥ 웹에서 표를 채우는 RAG는 셀마다 검색하지 말고 근거가 모자란 곳만 추가로 검색한다.

수집과 서지 대조는 보고서 단계에서 끝났다. 후보 484편 가운데 코드·모델 공개나 수치 근거가 있는 65편이 남았고 그중 20편이 표에 올랐다. 지난주 글과 겹치는 논문은 없다. 아래 여섯 편을 고른 것과 "무엇을 바꿀 것인가"는 arXiv 초록을 직접 읽고 판단했다. 멀티모달 임베딩 학습, 교차 모달 벡터 인덱스, 어텐션 커널, 추측 디코딩 스케줄링, 추천 시스템 증강, 논문 작성 에이전트, 특정 질환 지식 그래프처럼 에이전트·RAG 개발 환경에서 바로 손댈 게 없는 행은 뺐다.

## 1. 받아서 바로 돌려 볼 것

### "전부 찾아 달라"는 작업에서는 검토 범위를 같이 받는다

에이전트 검색 평가는 대개 답 하나를 찾는 과제로 이뤄진다. **MExAS**는 다른 문제를 잰다. 큰 말뭉치에서 관련된 답을 빠짐없이 찾는 전수 검색이다. 판례나 치료 선택지를 하나만 놓쳐도 결과가 달라지는 법률·의료 같은 영역에서 중요한 설정이라고 저자들은 적는다. 벤치마크는 사실 검증, 프로그래밍, 법률, 의료의 말뭉치 10개에 대한 전수 검색 과제로 이뤄졌고 Codex와 Claude Code 하네스로 만든 검색 에이전트를 평가했다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Our results show that all agents struggle on exhaustive search tasks, with the top performing Opus 5.5 reaching just 64.4% F1. Importantly, our analysis reveals misleading behavior, as Codex agents rarely acknowledge that their results may be incomplete even when reviewing less than 50% of the corpus."</blockquote></details>

점수보다 뒤 문장이 실무에 더 가깝다. 에이전트가 말뭉치의 절반도 보지 않았는데 결과가 불완전할 수 있다는 말을 거의 하지 않았다. 사용자는 받은 목록이 전부인지 일부인지 알 수 없다.

**바꿀 것**: 코딩 에이전트 하네스에 "이 저장소에서 X를 쓰는 곳을 전부 찾아라", "이 문서 묶음에서 해당 조항을 모두 뽑아라" 같은 일을 시키고 있다면 결과만 받지 말고 검토한 파일·문서 수와 전체 수를 함께 보고하게 한다. 에이전트의 자기 보고에 기대지 말고 하네스의 도구 호출 로그에서 실제로 연 문서를 세어 대조하는 편이 낫다. 전수가 필요한 작업은 에이전트 탐색 대신 전체를 순회하는 스크립트로 바꿀 수 있는지 먼저 본다. 초록의 수치는 이 벤치마크의 것이니 내 말뭉치에서 정답 목록을 아는 질의 몇 개로 재현율을 직접 잰다. 코드와 데이터가 공개돼 있다.

- [arXiv 2611.41869](https://arxiv.org/abs/2611.41869v1){:target="_blank"} · [CogComp/MExAS](https://huggingface.co/datasets/CogComp/MExAS){:target="_blank"}

### 행동 전 체크리스트는 모델 크기별로 따로 검증한다

도구를 쓰는 에이전트는 행동하기 전에 넷 중 하나를 골라야 한다. 바로 실행할지, 먼저 확인할지, 사용자에게 되물을지, 그만둘지다. 전에 확인한 근거가 더는 유효하지 않을 수 있으면 판단이 더 어려워지고 에이전트는 타임스탬프나 이벤트 로그로 유효성을 따져야 한다. **Risk-Aware Decision-Making in LLM Agents**는 이 결정을 모의 도구 사용 도메인 다섯 개의 통제된 테스트 세트 두 개로 잰다. 비교한 방식은 직접 프롬프트, 신중하라는 프롬프트, 자기 검토, 항상 확인, "체크리스트와 규칙" 다섯 가지다. 모델은 오픈 웨이트 다섯 종이다(Qwen2.5 3B·7B·14B·32B-AWQ, Mistral-Nemo 12B).

체크리스트의 효과는 모델마다 달랐다. 직접 프롬프트와 비교해 3B와 7B에서는 위험한 행동이 유의하게 늘었고 Nemo에서는 줄었다. 14B와 32B는 원하는 방향으로 움직였지만 복합 벤치마크에서는 통계적으로 결론을 낼 수 없었다. 32B는 복합 벤치마크에서 짝 정확도 95.1%를 냈고 에피소드당 모델 호출은 평균 1.22회였다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Removing the "evidence freshness" component from the checklist results in an 18.1 percentage-point drop in this model's paired accuracy, and the confidence interval for this difference does not include zero. Nevertheless, the outcome accuracy of the 32B model in single-factor stale-evidence scenarios is only 58.3%."</blockquote></details>

저자는 한계도 적었다. 정답 라벨을 저자 혼자 정했고 독립 검증을 받지 않았다. 방법은 개발 도메인의 오류 분석을 거친 뒤 수정됐다.

**바꿀 것**: 에이전트 프롬프트에 "실행 전에 다음을 확인하라" 식의 체크리스트를 넣었다면 그 체크리스트를 쓰는 모델마다 넣기 전과 후의 위험 행동 수를 따로 센다. 큰 모델에서 다듬은 체크리스트를 작은 모델 서브에이전트에 그대로 내려보내지 않는다. 체크리스트에 근거가 언제 확인된 것인지 보는 항목이 없다면 넣는다. 도구 결과에 타임스탬프가 없으면 하네스가 붙여 준다. 다만 그 항목이 있어도 낡은 근거 하나만 걸린 시나리오의 정확도는 58.3%였으니, 되돌릴 수 없는 동작 앞에서는 프롬프트에 맡기지 말고 하네스에서 재확인 호출을 강제한다.

- [arXiv 2612.05236](https://arxiv.org/abs/2612.05236v1){:target="_blank"} · [Hamed-Razavi/risk-aware-llm-agents](https://github.com/Hamed-Razavi/risk-aware-llm-agents){:target="_blank"}

### 취소한 샌드박스가 실제로 사라졌는지 확인한다

소프트웨어 에이전트 평가는 실행 환경에 기대고 있다. 작업 상태가 보존되고, 중단되면 자원이 풀리고, 비용이 해석 가능한 형태로 드러나야 한다. **Cancellation Is Not Reclamation**은 실행 구성 요소 15개와 측정 사례 8개를 연산 단위의 계약 기록으로 비교하고 OpenSandbox Docker에서 통제 실험을 했다. 본 실험은 18회다. 정상 삭제와 ID를 아는 상태의 삭제 12회는 모두 SDK 삭제 호출이 나갔고 반환 직후 첫 확인에서 컨테이너가 없었다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"All six creates cancelled after backend acceptance but before ID delivery retained containers beyond 30 seconds."</blockquote></details>

백엔드가 생성 요청을 받아들였지만 ID가 호출자에게 전달되기 전에 취소된 여섯 건은 모두 컨테이너가 30초 넘게 남았다. 수명이 정해진 대상은 만료로 회수됐고 수동 수명 대상은 관찰 뒤 관리자 권한으로 지웠다. 기본 수명을 따로 재 보니 만료 회수는 600초 근처에서 일어났다. 저자들은 더 빠른 확보가 더 큰 예약 용량과 함께 올 수 있다는 점, 롤아웃 구간의 속도 향상과 전체 주기의 속도 향상이 다르다는 점도 짚는다. 이 발견들을 평가 타당성·작업 성공·수명 주기 이벤트·자원 계정으로 잇는 여섯 항목 체크리스트를 냈다.

**바꿀 것**: 에이전트 작업을 샌드박스 컨테이너에서 돌리고 타임아웃이나 사용자 중단으로 취소하는 경로가 있다면, 취소 뒤에 컨테이너 목록을 조회해 남은 것이 있는지 확인하는 단계를 넣는다. 생성 호출이 ID를 돌려주기 전에 취소되면 호출 쪽에는 지울 ID가 없다는 것이 요점이다. 생성 요청에 내 쪽에서 만든 라벨을 달아 두면 ID 없이도 찾아 지울 수 있다. 샌드박스에는 수명을 반드시 정해 두고 수동 수명은 쓰지 않는다. 병렬 평가를 돌린다면 취소된 실행이 남긴 컨테이너가 다음 실행의 용량과 비용 집계에 섞이지 않는지도 본다. 실험은 OpenSandbox Docker 한 구성의 결과이니 내가 쓰는 런타임에서 같은 취소 시점을 직접 재현해 본다.

- [arXiv 2612.04803](https://arxiv.org/abs/2612.04803v1){:target="_blank"} · [LIUYOU2015/execution-contract-artifact](https://github.com/LIUYOU2015/execution-contract-artifact){:target="_blank"}

### 실행 전에 계획의 도구 목록을 사용자 의도와 대조한다

도구 오염 공격은 에이전트가 도구·작업 실행 계획을 세우는 단계를 노린다. **PvP**의 저자들은 기존 방어가 이 단계에서 모자란 이유를 셋으로 든다. 정규식 같은 단순 필터는 맥락을 놓치고, 에이전트 격리 패턴은 계획을 만들 때 메타데이터를 믿고, 공격 탐지 방법은 모델 가중치에 접근해야 한다. 이 논문은 계획과 단계별 실행을 분리하는 Plan-then-Execute 패턴 위에서 계획 자체를 이상 탐지 대상으로 삼는다. 먼저 문장 임베딩과 k-NN 클러스터링으로 사용자 의도를 정하고, 그 의도를 기준으로 도구 이름의 의미, 도구 관련성, 일관성, 도구 빈도 같은 특징을 계산한다. 데이터셋은 기존 벤치마크에 MITRE ATLAS 프레임워크 기반 공격을 접붙여 만들었다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"After testing multiple candidate detectors, our selected approach achieves 91.7% True Positive Rate (TPR) at 5.1% False Positive Rate (FPR) with robust generalisation even to new prompts."</blockquote></details>

**바꿀 것**: 에이전트가 계획을 먼저 내고 실행하는 구조라면 그 사이에 검사 지점을 둘 수 있다. 계획에 든 도구 가운데 사용자 요청과 관련이 낮은 것, 같은 종류의 요청에서 평소 쓰이지 않던 것을 표시한다. 이 검사는 모델 가중치 없이 임베딩만으로 돌아가므로 API 모델을 쓰는 환경에도 붙일 수 있다. 오탐률 5.1%는 계획 스무 건에 한 건꼴로 정상 계획을 막는다는 뜻이니 차단보다 사람 확인으로 넘기는 쪽에 먼저 쓴다. 계획 없이 한 단계씩 도구를 부르는 에이전트에는 그대로 적용되지 않는다. MCP 서버를 여럿 붙여 쓰는 환경이라면 공개된 저장소의 데이터로 내 도구 목록에서 탐지가 되는지 확인한다.

- [arXiv 2612.05593](https://arxiv.org/abs/2612.05593v1){:target="_blank"} · [imperador/anomaly-detection-agentic-ai](https://github.com/imperador/anomaly-detection-agentic-ai){:target="_blank"}

## 2. 코드는 없지만 파이프라인에서 바로 점검할 것

### 무엇을 말해도 되는지 정하는 부품은 규칙을 모르는 쪽이 쓴 테스트로 잰다

LLM 애플리케이션이 무엇을 말해도 되는지 정하는 부품은 보통의 소프트웨어이고 테스트가 필요하다. 그런데 올바른 동작이 의미로 정의되니 입력을 나열한 명세가 없다. **Testing a Safety-Critical Matching Component of an LLM-Based Simulated Patient**는 그런 부품 하나를 테스트한 사례 연구다. 대상은 음성 모의 정신과 환자 Rapport의 매처로, 학생의 질문이 환자의 기억 중 어느 것에 관한 것인지 정한다. 자살 생각·계획·수단에 관한 질문을 놓치면 환자가 밝혀야 할 것을 부인하게 된다. 시뮬레이터 평가 중 기록된 버그 8건 가운데 4건이 매칭 결함이었고 중대 등급 3건이 모두 여기 들었다. 그때마다 키워드와 한 가지 표현에 대한 회귀 테스트를 추가해 고쳤다.

저자들은 테스트 오라클을 코드가 아니라 명세에서 만들었다. 매칭 규칙을 본 적 없는 작성자가 각 기억의 의미만 보고 의사 질문 512개를 썼고 체크섬으로 튜닝용과 테스트용을 반씩 나눴다. 테스트 쪽에서 키워드 태그는 위험 질문의 35.1%를 찾았다. 배포돼 있던 태그와 문장 인코더(3,300만 파라미터)의 혼합은 72.7%를 찾으면서 위험과 무관한 질문의 15.2%를 잘못 매칭했다. 작은 인코더 다섯 종과 BM25는 임계값과 무관한 지표에서 비슷했다(위험 질문 AUROC 0.86~0.91). 병목은 인코더 선택이 아니라 임계값이었다. 환자 목소리를 맡은 40억 파라미터 모델을 제로샷으로 쓰면 위험 질문의 94.8%를 찾았고 오매칭은 4.8%, 질문당 중앙값 416ms였다. 혼합 방식으로 먼저 거르면 재현율 93.5%를 유지하면서 질문의 63%만 모델로 보냈다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"On two further test sets written by other local models, the deployed rules found 58.9% and 47.5% of risk questions and the zero-shot model 87.7% and 91.5%: the first writer's test set flattered the component."</blockquote></details>

**바꿀 것**: 가드레일, 의도 분류기, 라우터처럼 모델의 발화나 경로를 정하는 부품이 있다면 그 테스트 세트를 누가 썼는지 확인한다. 규칙을 만든 사람이나 규칙을 본 모델이 쓴 테스트는 규칙이 이미 아는 표현을 다시 묻는다. 규칙을 보지 않은 작성자에게 의미 명세만 주고 테스트 입력을 쓰게 하고 임계값을 맞추는 데 쓴 절반과 재는 절반을 섞지 않는다. 작성자를 하나 더 바꿔 다시 쟀을 때 수치가 얼마나 떨어지는지도 본다. 버그가 날 때마다 키워드를 추가하는 식으로 고쳐 왔다면 그 부품의 재현율이 실제보다 높게 보이고 있을 가능성이 크다. 임베딩 모델을 바꾸기 전에 임계값부터 본다. 초록은 테스트 세트와 결과가 공개돼 있다고 적었지만 링크는 초록에 없다.

- [arXiv 2612.05991](https://arxiv.org/abs/2612.05991v1){:target="_blank"}. 초록에 공개 자원 링크는 없다

### 표를 채우는 RAG는 근거가 모자란 곳만 더 검색한다

개체를 속성으로 설명하는 표는 정보를 모으고 비교하는 흔한 형식이다. 채울 값은 형식·최신성·신뢰도가 제각각인 웹 페이지에 흩어져 있다. **Web-to-Table**은 이 작업에서 검색을 어떻게 짜는 것이 좋은지 세 파이프라인으로 비교한다. 개체 매칭, 근거만으로 하는 추출, 결정적 데이터 융합은 세 파이프라인이 공유하고 검색 전략만 다르다. 값 단위 파이프라인은 셀마다 한 번, 레코드 단위는 개체마다 한 번 검색한다. 적응형은 근거가 모자란 곳에 한해 언어 모델이 쓴 질의로 추가 검색을 한다.

벤치마크 W2T-Bench는 제품·도시·운동선수에 대한 셀 1,200개이고 다중 홉 속성을 포함하며 참조 출처는 검색에서 제외했다. 적응형이 세 차례 반복에서 모든 데이터셋의 정확도 1위였다. 셀 정확도는 적응형 89.9%, 나머지 둘은 85.1%와 70.4%였다. 적응형은 값 단위 파이프라인보다 검색을 41% 덜 했고 비용은 약 26% 낮았다. 채운 셀의 정밀도는 세 파이프라인 모두 약 95%였다. 차이는 얼마나 많은 셀을 채웠느냐에서 났다.

**바꿀 것**: 여러 개체의 속성을 웹이나 문서에서 모아 표로 만드는 파이프라인(경쟁 제품 비교, 사양 수집 등)이 셀마다 검색을 한 번씩 하고 있다면, 개체 단위로 한 번 검색한 뒤 비어 있는 셀만 추가 검색하는 구조와 비교한다. 평가할 때는 채운 셀의 정밀도와 채운 셀의 비율을 따로 기록한다. 초록대로라면 파이프라인 사이의 차이는 뒤쪽에서 난다. 값마다 근거 링크를 붙이고 근거가 없으면 비워 두는 추출 규칙은 세 파이프라인 공통이었으니 그대로 가져갈 만하다.

- [arXiv 2612.03623](https://arxiv.org/abs/2612.03623v1){:target="_blank"}. 초록에 공개 자원 링크는 없다

## 이번 주에 손댈 것

여섯 편 중 네 편은 **에이전트나 부품이 스스로 말해 주지 않는 것**을 다룬다. 검색 에이전트는 안 본 범위를 말하지 않고, 취소된 생성 호출은 남은 컨테이너를 알려 주지 않고, 규칙을 아는 쪽이 쓴 테스트는 규칙의 빈 곳을 묻지 않고, 오염된 도구는 계획 안에서 정상 도구처럼 보인다. 나머지 두 편은 넣어 둔 장치가 어디서 통하는지에 관한 것이다. 체크리스트는 모델 크기에 따라 반대로 작동했고 검색 횟수는 줄여도 정확도가 올랐다. 당장 할 수 있는 건 셋이다.

**하나.** "전부 찾아라" 류 작업 하나를 골라 에이전트가 실제로 연 문서 수를 도구 호출 로그에서 세고 전체 수와 비교한다.

**둘.** 샌드박스 생성 직후 취소하는 테스트를 한 번 돌리고 30초 뒤 컨테이너 목록을 본다.

**셋.** 가드레일이나 라우터의 테스트 세트를 규칙을 보지 않은 작성자가 새로 쓴 것으로 다시 잰다.

체크리스트 검증, 계획 단계 탐지, 표 채우기 검색은 그 구성을 쓰는 환경에서만 해당한다. 쓰고 있다면 각 절의 "바꿀 것"에서 측정 하나씩만 먼저 걸어 둔다.

## 참고

- [MExAS: Measuring Exhaustive Agentic Search](https://arxiv.org/abs/2611.41869v1){:target="_blank"}
- [Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness](https://arxiv.org/abs/2612.05236v1){:target="_blank"}
- [Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation](https://arxiv.org/abs/2612.04803v1){:target="_blank"}
- [PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI](https://arxiv.org/abs/2612.05593v1){:target="_blank"}
- [Testing a Safety-Critical Matching Component of an LLM-Based Simulated Patient: Blind Test Sets, Overfitted Cut-offs and a Cascade](https://arxiv.org/abs/2612.05991v1){:target="_blank"}
- [Web-to-Table: A Comparison of RAG Pipelines for Web-based Table Completion](https://arxiv.org/abs/2612.03623v1){:target="_blank"}
