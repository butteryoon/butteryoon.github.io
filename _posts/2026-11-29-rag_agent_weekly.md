---
layout: post
comments: true
title: "검증기가 환각이라 한 주장, 절반만 진짜였다 — 에이전트·RAG 실무 메모 (11/22~11/29)"
description: "주장 단위 검증 파이프라인이 반박한 주장 가운데 실제 환각은 44.7~50.6%였고, 최종 오류의 35%는 수정 단계가 만들었다. 이번 주 arXiv에서 고른 여섯 편으로 검증기 감사, 쉬운 하위 작업의 소형 모델 위임, 다중 에이전트 라우팅 진단, 공유 메모리 오염, 실행 중 컨텍스트 제거, 에이전트 검색 재정렬에서 바로 바꿀 것을 정리한다."
img: rag_weekly_20261129_title.webp
date: 2026-11-29 18:00:00 +0900
last_modified_at: 2026-11-29 18:00:00 +0900
tags: [rag, ai agent, llm, verification, hallucination, multi-agent, agent-memory, context-management, reranking, arxiv, weekly, rag-weekly]
related: rag-weekly
categories: dev
---

Orca Bots 가 배치 작업으로 수집한 RAG·AI 에이전트 분야 주간 논문 보고서(arXiv cs.IR/cs.CL/cs.MA/cs.AI/cs.LG, 2026-11-22~11-29)에서 여섯 편을 골랐다. 기준은 지난주와 같다. 읽고 나서 내 파이프라인에서 오늘 바꿀 게 있는가. 네 편은 초록이나 코멘트에 코드 링크가 있고 작성 시점에 저장소가 모두 열린다. 기간 직전 등록분이 한 편 섞여 있다.

<!--more-->

> **TL;DR:** ① 검증기가 반박한 주장을 사람이 표본으로 다시 본다. 수정 루프가 새로 만든 오류는 따로 센다. ② 코드 조사, 테스트 실행, 말뭉치 검색 같은 하위 작업은 작은 모델 서브에이전트에 넘기고 지휘는 큰 모델에 남긴다. ③ 다중 에이전트 실패를 추론 실패와 전달 실패로 나눠 재고, 성공한 실행도 최소 호출 수와 비교한다. ④ 공유 메모리에서 "성공한 협업 기록"이라는 사실을 신뢰 신호로 쓰지 않는다. ⑤ 에이전트 트레이스에서 뒤의 도구 실행이 무효로 만든 앞선 출력이 얼마나 되는지 센다. ⑥ 에이전트 검색의 재정렬에는 서브쿼리와 함께 원래 질문도 넣는다.

수집과 서지 대조는 보고서 단계에서 끝났다. 후보 428편 가운데 코드·모델 공개나 수치 근거가 있는 61편이 남았고 그중 19편이 표에 올랐다. 아래 여섯 편을 고른 것과 "무엇을 바꿀 것인가"는 arXiv 초록을 직접 읽고 판단했다. 혼합 정밀도 양자화, 희소 어텐션 모델의 추측 디코딩, 디스크 벡터 검색 구조, 시각·언어 내비게이션, 보컬 편곡, ESG 주석, 지역화한 의료 벤치마크, 교육 추천 평가처럼 에이전트·RAG 개발 환경에서 바로 손댈 게 없는 행은 뺐다.

## 1. 받아서 바로 돌려 볼 것

### 검증기가 반박한 주장을 사람이 다시 본다

답변을 주장 단위로 쪼개 검색한 근거와 대조하고 틀렸다고 나온 주장을 고쳐 쓰게 하는 검증·수정 파이프라인은 환각 대책의 표준이 됐다. 그런데 평가에서는 검증기의 판정을 정답으로 취급하는 경우가 대부분이다. **Mitigating Hallucinations in Medical Question Answering on ESC Cardiology Guidelines**는 이 가정을 주장 하나하나에 대해 사람 판정과 대조해 잰다.

재료는 최근 ESC 심장학 가이드라인 네 건에 대한 질문 160개(환자 사례 100개, 사실 질문 60개)와 손으로 검증한 가이드라인 레코드 627건이다. 5단계 파이프라인을 검색 구성 네 가지로 세 번씩 돌렸다. 1차에서 반박된 주장 606건을 전부 수작업으로 감사했다. 독립 심판이 판정 906건을 다시 봤고 전문가가 통과된 주장 100건을 블라인드로 검토했다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Only 44.7-50.6% of flagged claims were true hallucinations. Correction loops converged in 85.2-95.1% of cases, yet 35% of genuine final errors were introduced by correction."</blockquote></details>

한 번 돌렸을 때 실제 환각을 잡아내는 재현율은 35.6~41.2%였고 세 번 돌린 결과를 합치면 71~80%가 됐다. 검증기끼리의 일치도는 중간 수준이었다(kappa 0.505). 통과된 주장 가운데 놓친 오류는 3.2%로 추정됐고(95% CI 0.7~6.7%) 최종 답변의 실제 오류율은 1.7%였다. 저자들의 결론은 주장 단위 검증이 환각 내용을 10배 수준으로 줄이지만 한계를 정하는 것은 생성이 아니라 검증기의 신뢰도이고 그 신뢰도는 가정할 것이 아니라 재야 한다는 것이다.

**바꿀 것**: 검증·수정 파이프라인을 돌리고 있다면 검증기가 반박한 주장을 표본으로 뽑아 사람이 다시 판정하고 그중 실제 오류의 비율을 구한다. 수정 루프가 수렴했다는 것을 품질 신호로 쓰지 않는다. 최종 답변에 남은 오류 가운데 원래 답에 없다가 수정 단계에서 생긴 것을 따로 센다. 검증을 한 번만 돌리고 있다면 여러 번 돌려 결과를 합쳤을 때 잡히는 양이 얼마나 느는지 본다. 수치는 심장학 가이드라인 질의 160건에서 나온 것이니 비율 자체를 가져오지 말고 측정 절차를 가져온다. 데이터셋과 코드가 공개돼 있다.

- [arXiv 2611.34427](https://arxiv.org/abs/2611.34427v1){:target="_blank"} · [ilkinmasimov/esc-hallucination-qa](https://github.com/ilkinmasimov/esc-hallucination-qa){:target="_blank"}

### 쉬운 하위 작업은 작은 모델에 넘기고 지휘는 큰 모델에 남긴다

프런티어 모델로 만든 에이전트가 비싼 이유를 저자들은 둘로 적는다. 단계마다 컨텍스트 전체를 다시 읽고 하위 작업을 난이도와 상관없이 전부 직접 수행한다. **Delegent**는 Claude Code 위에 만든 에이전트 하네스다. 프런티어 모델이 모든 작업을 계속 지휘하면서 코드 조사, 테스트 실행, 말뭉치 검색 같은 범위가 좁은 하위 작업만 소형 언어 모델(SLM) 서브에이전트에 넘긴다. 캐스케이드나 모델 라우터가 보통 작업 전체를 어느 모델이 맡을지 고르는 것과 다른 점이다. 라우터도 모델도 학습하지 않으므로 어느 쪽 모델이든 자유롭게 바꿀 수 있다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"With the help of a 27B FP8 SLM, Delegent reduces the frontier cost of long-horizon coding by 67% and of agentic search by 59%, with no loss in task performance, and even a 2B SLM that fits on a laptop reduces the coding cost by 66%."</blockquote></details>

절감 폭은 프런티어 모델이 직접 했을 잔일이 많을수록 커졌다. 주된 코딩 작업은 프런티어 모델에 남긴다는 짧은 지시문 하나가 절감의 대부분을 만들었고 2B 모델을 붙였을 때 작업을 놓치지 않게 한 것도 이 지시문이었다.

**바꿀 것**: Claude Code처럼 서브에이전트를 지원하는 하네스를 쓴다면 조사·테스트 실행·검색을 맡는 서브에이전트의 모델을 작은 모델로 바꿔 보고 메인 모델의 토큰 비용과 작업 성공률을 같이 잰다. 서브에이전트 지시문에는 주된 구현은 메인 모델이 한다는 경계를 명시한다. 초록의 절감 수치는 프런티어 모델 쪽 비용이고 소형 모델은 이미 가진 하드웨어에서 돈다는 전제다. 소형 모델을 API로 쓴다면 그 비용을 더해 다시 계산한다. 작업 전체를 싼 모델로 보내는 라우터를 쓰고 있다면 이 방식과 성공률을 비교해 볼 만하다.

- [arXiv 2611.33098](https://arxiv.org/abs/2611.33098v1){:target="_blank"} · [castorini/delegent](https://github.com/castorini/delegent){:target="_blank"}

### 다중 에이전트 실패를 추론 실패와 전달 실패로 나눈다

다중 에이전트 시스템의 평가는 대개 통신을 열린 과제와 한데 묶어 잰다. 그래서 실패했을 때 원인이 추론인지, 잘못된 도구 호출인지, 사라진 메시지인지, 잊힌 요청인지 가려내기 어렵다. **CypherMAS**는 통신과 라우팅만 떼어 낸 합성 벤치마크다. 체인·스타·이분·링 모양의 고정된 그래프에서 에이전트들이 암호화된 메시지를 맞는 복호기를 가진 먼 동료에게 전달한다. 최적 경로를 알고 있으므로 불필요한 LLM 호출을 셀 수 있고 라우팅 실패를 추적하기 쉽다.

4B부터 753B까지 오픈 웨이트 모델 11종을 돌린 결과는 세 가지다. 작은 모델은 라우팅과 도구 사용에서 실패한다. 27B를 넘는 밀집 모델은 그래프의 지름이 커질수록 성능이 떨어진다. 성공한 실행도 최소 LLM 호출 수보다 많이 호출한다.

**바꿀 것**: 다중 에이전트 파이프라인이 실패했을 때 최종 답만 채점하지 말고 메시지가 받아야 할 에이전트에 도착했는지와 도구 호출 형식이 맞았는지를 따로 기록한다. 에이전트 사이의 홉 수가 긴 구성이라면 홉 수별로 성공률을 나눠 본다. 성공한 실행에 대해서도 그 작업에 필요한 최소 호출 수를 정해 두고 실제 호출 수와 비교한다. 초과분이 그대로 비용이다. 오픈 웨이트 모델로 에이전트를 짤 계획이라면 과제를 붙이기 전에 공개된 벤치마크로 전달 능력부터 확인할 수 있다.

- [arXiv 2611.33242](https://arxiv.org/abs/2611.33242v1){:target="_blank"} · [Andoree/CypherMAS](https://github.com/Andoree/CypherMAS){:target="_blank"}

### "성공한 협업 기록"을 신뢰 신호로 쓰지 않는다

요즘 다중 에이전트 시스템은 성공한 협업 기록을 공유 메모리에 저장해 다음 작업에 다시 쓴다. **MIMPA**는 이 메모리가 내부자 공격의 통로가 된다는 것을 보인다. 공격하는 에이전트는 메모리에 직접 접근하지 않고 일반 참여 권한만 쓴다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"During an earlier task, the malicious agent embeds a target-specific payload while helping the team answer correctly, allowing the payload to be retained in a successful collaboration record."</blockquote></details>

이 기록이 나중에 표적 작업에서 검색되면 정상 에이전트들을 지정된 오답으로 끌고 갈 수 있다. 현재 협업에 잘못된 정보를 직접 넣는 기존 내부자 공격과 달리, 공유 메모리에 들어간 정보는 팀의 성공 경험으로 보여 더 큰 신뢰와 영향력을 얻는다는 것이 저자들의 설명이다. 벤치마크 세 개와 LLM 두 종에서 기존 내부자 공격을 크게 앞섰고 계층형 메모리 관리에서도 통했다. 감사(auditing)는 일부만 막았다.

**바꿀 것**: 여러 에이전트가 함께 쓰는 메모리에 "작업이 성공했으면 기록을 저장한다"는 규칙이 있다면, 그 규칙이 답이 맞았는지만 보고 기록 안의 나머지 내용은 검사하지 않는다는 점을 확인한다. 검색된 과거 기록을 현재 작업의 근거로 쓸 때 성공 기록이라는 이유로 가중하는지도 본다. 메모리 감사를 이미 돌리고 있어도 그것만으로 충분하다고 보지 않는다. 방어책은 초록에 없다. 공개된 코드로 내 메모리 구성에서 공격이 재현되는지 확인하는 데까지가 이 논문으로 할 수 있는 일이다.

- [arXiv 2611.31307](https://arxiv.org/abs/2611.31307v1){:target="_blank"} · [ahnji0520/MIMPA-code](https://github.com/ahnji0520/MIMPA-code){:target="_blank"}

## 2. 코드는 없지만 파이프라인에서 바로 점검할 것

### 뒤의 도구 실행이 무효로 만든 앞선 출력을 센다

에이전트는 불어나는 실행 이력을 요청마다 다시 보낸다. 자체 서빙에서는 이것이 GPU가 공유하는 KV 캐시 수요로 쌓이고 저자들은 공유 KV 용량이 에이전트 서빙 처리량을 제한한다는 것을 보인다. 컨텍스트를 줄이는 기존 방법은 캐시 상태를 보지 못하고 런타임의 KV 관리자는 도구 실행 정보를 보지 못한다는 것이 **Contexture**의 출발점이다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Tracing tokens to their originating tool operations reveals that later operations supersede earlier outputs and associated turns, identifying 64% of recorded final-history tokens as removal candidates."</blockquote></details>

Contexture는 하네스가 가진 전체 대화 이력과 모델이 실제로 받는 실행 컨텍스트를 분리한다. 하네스 로직도 모델 실행도 바꾸지 않는다. 무엇을 뺄지는 도구 실행의 대체 관계가 정하고 언제 뺄지는 런타임 상태가 정한다. 빼면 캐시해 둔 계산을 잃기 때문이다. 모델 호출이나 학습은 추가로 들지 않는다. 모델 둘, 하네스 둘, 벤치마크 둘에서 SLO를 지킨 처리량이 제거 없음·하네스 컴팩션·AgentDiet·Continuum 중 가장 좋은 것보다 20~73% 높았다. 실제 에이전트 실험에서 정확도는 부하 없이 제거도 하지 않은 경우보다 평균 1.4%p 높았고 최악의 경우 3.7점 낮았다. 관측 마스킹은 3~28점을 잃었다.

**바꿀 것**: 코드가 공개되지 않아 받아 쓸 수는 없다. 가져갈 것은 측정이다. 에이전트 세션 트레이스 몇 개를 골라 토큰을 그것을 만든 도구 호출에 대응시키고 같은 대상을 다시 읽거나 다시 실행해 앞선 출력이 낡은 것이 된 토큰의 비율을 센다. 이 비율이 높으면 오래된 관측을 통째로 가리는 방식보다 대체된 출력만 빼는 방식을 먼저 검토한다. 이력 앞부분을 건드리면 프리픽스 캐시가 깨지므로, 제거로 줄어드는 토큰과 다시 채워야 하는 캐시를 함께 계산한다.

- [arXiv 2611.26980](https://arxiv.org/abs/2611.26980v1){:target="_blank"}. 초록에 공개 자원 링크는 없다

### 재정렬에는 서브쿼리와 함께 원래 질문도 넣는다

심층 검색 에이전트는 검색과 추론을 되풀이하고 가져온 근거의 관련도가 뒤 단계 성능을 좌우한다. 재정렬기는 검색 품질을 올리지만 탐색 과정 내내 부르면 지연과 비용이 크게 는다. **SOARS**는 학습 없이 쓰는 프레임워크로, 빠르게 보정된 관련도를 추정하는 "System One" 모델을 쓴다. 검색 단계마다 긴 문서에서 질의와 관련된 구절을 고르는 일과 후보 재정렬을 한 번의 호출로 하고 이때 원래 질문과 에이전트가 만든 서브쿼리를 함께 고려한다.

LLM 여섯 종으로 BrowseComp-Plus와 WebShaper에서 평가했고 답변 정확도와 근거 재현율이 오르면서 검색 호출 수, 전체 지연, 추론 비용이 줄었다. BrowseComp-Plus에서 GPT-5.4 Mini의 정확도는 73.9%에서 84.7%로 올랐고 검색 호출은 23회에서 14회로 줄었다. System One 모델이 구체적으로 어떤 모델인지는 초록에 없다.

**바꿀 것**: 에이전트가 만든 서브쿼리만으로 검색 결과를 재정렬하고 있다면 원래 질문을 함께 넣은 경우와 비교한다. 긴 문서에서 구절을 뽑는 호출과 재정렬 호출이 따로 있다면 하나로 합칠 수 있는지 본다. 재정렬을 평가할 때는 정확도와 함께 답에 이르기까지의 검색 호출 수를 기록한다. 초록대로라면 재정렬이 호출 한 번의 비용을 더하고도 전체 호출 수를 줄여 비용을 낮출 수 있다.

- [arXiv 2611.32917](https://arxiv.org/abs/2611.32917v1){:target="_blank"}. 초록에 공개 자원 링크는 없다

## 이번 주에 손댈 것

여섯 편 중 세 편은 **믿고 맡겨 둔 부품을 재 보라**는 얘기다. 검증기의 반박은 절반쯤만 맞았고, 에이전트 사이의 메시지 전달은 모델이 커도 경로가 길면 흔들리고, 성공 기록이라는 딱지는 내용을 보증하지 않는다. 나머지 세 편은 비용이다. 큰 모델이 하던 잔일, 이미 무효가 된 도구 출력, 줄일 수 있는 검색 호출이다. 당장 할 수 있는 건 셋이다.

**하나.** 검증기가 반박한 주장 수십 건을 뽑아 사람이 다시 판정한다. 실제 오류 비율과, 수정 단계가 새로 만든 오류를 센다.

**둘.** 서브에이전트 가운데 조사·테스트·검색만 하는 것을 골라 작은 모델로 바꾸고 메인 모델 비용과 성공률을 전후로 비교한다.

**셋.** 에이전트 트레이스에서 나중 도구 실행이 대체한 앞선 출력의 토큰 비율을 센다.

라우팅 진단, 공유 메모리 오염, 재정렬 입력은 그 구성을 쓰는 환경에서만 해당한다. 쓰고 있다면 각 절의 "바꿀 것"에서 측정 하나씩만 먼저 걸어 둔다.

## 참고

- [Mitigating Hallucinations in Medical Question Answering on ESC Cardiology Guidelines: Evaluation and Retrieval Optimization](https://arxiv.org/abs/2611.34427v1){:target="_blank"}
- [Delegent: A Multi-Agent Harness That Reduces Cost without Sacrificing Performance](https://arxiv.org/abs/2611.33098v1){:target="_blank"}
- [CypherMAS: Benchmarking Routing Reliability in LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2611.33242v1){:target="_blank"}
- [When Successful Collaboration Becomes an Attack Surface: Insider Memory Poisoning in Multi-Agent Systems](https://arxiv.org/abs/2611.31307v1){:target="_blank"}
- [Contexture: Runtime Context Eviction for High-Throughput Agent Serving](https://arxiv.org/abs/2611.26980v1){:target="_blank"}
- [SOARS: System One Assisted Reranking for Agentic Search](https://arxiv.org/abs/2611.32917v1){:target="_blank"}
