---
layout: post
comments: true
title: "에이전트를 늘릴수록 한 명만 아는 사실이 묻힌다 — 에이전트·RAG 실무 메모 (12/13~12/20)"
description: "에이전트 수를 늘리면 공유된 사실만 반복되어 정답이 묻힐 수 있다. 이번 주 arXiv에서 고른 여섯 편으로 멀티 에이전트 메시지 중복, 시각 문서 검색 인덱스 압축, 소형 모델의 도구 학습, 웹 페치 도구 평가, LLM 심사의 순위 안정성, 에이전트 서빙의 캐시 붕괴에서 바로 바꿀 것을 정리한다."
img: rag_weekly_20261220_title.webp
date: 2026-12-20 23:20:00 +0900
last_modified_at: 2026-12-20 23:20:00 +0900
tags: [rag, ai agent, llm, multi-agent, late-interaction, tool-use, web-fetch, llm-judge, prefix-cache, arxiv, weekly, rag-weekly]
related: rag-weekly
categories: dev
---

Orca Bots이 배치 작업으로 수집한 RAG·AI 에이전트 분야 주간 논문 보고서(arXiv cs.IR/cs.CL/cs.MA/cs.AI/cs.LG, 2026-12-13~12-20)에서 여섯 편을 골랐다. 기준은 지난주와 같다. 읽고 나서 내 파이프라인에서 오늘 바꿀 게 있는가. 다섯 편은 코드나 데이터 저장소가 열려 있고 한 편은 공개 자원이 없다.

<!--more-->

> **TL;DR:** ① 멀티 에이전트는 모두가 가진 사실을 반복해서 전달하다 한 명만 아는 사실을 놓친다. 누가 무엇을 가졌는지 보이게 하고 없는 것만 전달한다. ② 시각 문서 검색(late-interaction) 인덱스는 체크포인트가 투영 헤드를 갖는지에 따라 압축 여유가 다르다. 압축한 인덱스는 내 코퍼스에서 따로 확인한다. ③ 소형 모델이 새 도구를 쓰도록 하려면 노트·예시 검색이 통하는 모델인지부터 잰다. ④ 웹 페치 도구는 요청 성공이 아니라 과제에 맞는 내용이 왔는지로 평가한다. ⑤ LLM 심사에게 전체 순위를 맡길 때는 어조만 바꾼 입력으로 순위 안정성을 본다. ⑥ 에이전트 서빙은 동시 세션 수에 상한을 둬서 prefix 캐시 붕괴를 막는다.

수집과 서지 대조는 보고서 단계에서 끝났다. 후보 469편 가운데 코드·모델 공개나 수치 근거가 있는 61편이 남았고 그중 20편이 표에 올랐다. 지난주 글과 겹치는 논문은 없다. 아래 여섯 편을 고른 것과 "무엇을 바꿀 것인가"는 arXiv 초록을 직접 읽고 판단했다. 양자 영감 중복 제어, 로직 수식 증류, RTL 생성, 미분 가능 시뮬레이터, 추천 모델처럼 에이전트·RAG 개발 환경에서 바로 손댈 게 없는 행은 뺐다.

## 1. 받아서 바로 돌려 볼 것

### 에이전트를 늘릴수록 공유된 사실만 반복된다

정답에 유리한 사실은 여러 에이전트에 흩어져 있고 모두가 공유한 사실은 다른 방향을 가리킬 때가 있다. **More Agents, More Echo**는 이 경우 멀티 에이전트 시스템이 공유된 사실을 따르고 에이전트를 더할수록 나빠진다고 보고한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse."</blockquote></details>

저자들은 원인을 시스템이 스스로 만드는 에코로 본다. 에이전트가 메시지를 받는 쪽이 이미 가진 내용에 쓰기 때문에, 에이전트가 하나 늘 때마다 공유된 사실이 한 번씩 더 반복되어 비중이 커진다. 해법은 누가 무엇을 가졌는지 보이는 뒷채널이다. 각 에이전트가 자기 사실의 8바이트 지문을 뿌리고, 받는 쪽 가운데 누군가가 갖지 못한 것만 중계한다. 학습이 필요 없고 텍스트든 잠재 표현이든 어떤 프로토콜에도 붙는다. 모델 네 종에서 Gemma의 정확도가 30.0%에서 93.8%로, Qwen3.6-Plus는 20.7%에서 96.6%로 올랐고 토큰은 덜 썼다. Gemma 에이전트 17개에서는 기본 구성이 10.2%까지 떨어질 때 91% 위를 유지했다.

**바꿀 것**: 멀티 에이전트 구성에서 에이전트를 늘리면 정확도가 오를 것이라 보고 있다면, 평가 세트에 정답 근거가 한 에이전트에만 있는 과제를 넣고 에이전트 수를 바꿔 가며 돌린다. 에이전트끼리 서로 가진 것을 확인하지 않고 자기 지식을 전부 방송하는 구조라면 이 함정에 걸릴 수 있다. 메시지를 보내기 전에 "받는 쪽이 이미 가진 것인가"를 확인하는 단계를 하나 넣는 것이 출발점이다. 수치는 초록의 실험 설정(근거를 일부러 흩어 놓은 과제)의 것이고 일반 과제에서 같은 폭이 난다는 뜻은 아니다. 코드와 데이터가 공개돼 있다.

- [arXiv 2612.24280](https://arxiv.org/abs/2612.24280v1){:target="_blank"} · [EonHao/AgentEcho](https://github.com/EonHao/AgentEcho){:target="_blank"}

### 시각 문서 검색 인덱스는 투영 헤드가 있는지부터 본다

late-interaction 방식의 시각 문서 검색기는 이미지 패치마다 벡터를 하나씩 저장해서 인덱스가 크다. **Already Compressed**는 체크포인트마다 사후 압축을 견디는 정도가 크게 다르다는 데서 출발한다. 원인은 마지막 투영 헤드다. 헤드가 있는 체크포인트는 은닉 상태를 짧은 벡터로 줄여 저장하므로 인덱스가 이미 압축된 상태로 오고 추가 압축 여유가 거의 없다. 헤드가 없는 체크포인트는 은닉 상태를 그대로 저장한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"binarizing the index to one bit per dimension, an eighth of its int8 size, costs head-less checkpoints at most 0.0043 nDCG@10 and projected ones 0.007 to 0.048."</blockquote></details>

체크포인트 열한 개와 코퍼스 세 개에서 차원당 1비트로 이진화하면(int8의 8분의 1) 헤드가 없는 쪽은 nDCG@10이 최대 0.0043, 헤드가 있는 쪽은 0.007~0.048 떨어졌다. 저자들은 비열등성 검정(전체 344건 보정)에서 손실이 0.01 nDCG@10 미만일 때만 압축을 인증했다. ViDoRe에서 8배 축소는 헤드 없는 체크포인트 전부에서 인증됐고 헤드 있는 쪽에서 인증된 최대 축소는 2.7~6.3배였다. 헤드 없는 ColEmbed는 이진화 전에 PCA로 1,024방향만 남기면 nDCG@10 변화 없이 인덱스가 32배 작아졌다.

**바꿀 것**: 시각 문서 검색 인덱스의 저장 비용이 문제라면 쓰는 체크포인트가 마지막에 선형 투영 헤드를 갖는지 가중치에서 먼저 확인한다. 초록에 따르면 헤드 유무는 가중치만 봐도 알 수 있고 압축 여유를 예측한다. 헤드가 없다면 이진화부터 시도하고 있다면 압축 폭을 보수적으로 잡는다. 어느 쪽이든 고른 압축률은 내 코퍼스에서 원본 대비 손실이 허용 마진 안인지 다시 잰다. 초록도 선택한 압축은 대상 코퍼스에서 인증해야 한다고 적는다. 코드와 질의별 점수가 공개돼 있다.

- [arXiv 2612.28349](https://arxiv.org/abs/2612.28349v1){:target="_blank"} · [michalprusek/Compression](https://github.com/michalprusek/Compression){:target="_blank"}

### 소형 모델의 현장 학습은 모델이 이미 풀 수 있는지에 달렸다

기기 안에서 도는 소형 모델은 낯선 도구를 만나도 데이터를 밖으로 보내 재학습하기 어렵다. **How Much Can Small Language Models Learn on the Job?**는 0.8B~1.7B 모델 여섯 종이 자기 노트, 검색한 예시, LoRA 파인튜닝으로 도구 사용을 얼마나 배우는지 쟀다. 과제는 Berkeley Function Calling Leaderboard(BFCL)의 도구로 만든 1,200개 멀티턴 도구 사용 과제이고 질문은 BFCL의 것이 아니다.

결과는 셋이다. 첫째, 학습은 모델이 그 멀티턴 과제를 이미 풀 수 있느냐에 달렸다. 풀지 못하던 세 모델은 노트와 예시에서 거의 배우지 못했고 파인튜닝에서만 배웠다. 둘째, 많이 배운 것은 파인튜닝뿐이고 그 이득(연습과 비슷한 새 과제에서 최대 56점)은 벤치마크에서 크게 줄었다. 전문가 답으로 파인튜닝하면 맞는 도구가 없을 때도 도구를 부르도록 배웠고, 추론 모델 하나는 다른 능력을 잃었다. 셋째, 아직 성공하지 못하는 모델에는 답을 보여 줘야 하고, 이미 풀 수 있는 모델은 자기 성공 사례에서도 BFCL 멀티턴 질문에서 못지않게 얻었다. 초록의 결론은 현장 학습이 실재하지만 대체로 국소적이라 보류한 과제에서 범주별로 판단해야 한다는 것이다.

**바꿀 것**: 소형 모델에 새 도구를 붙이면서 "실패 사례를 노트로 쌓거나 예시를 검색해 주면 나아지겠지"를 전제로 했다면, 그 모델이 해당 멀티턴 과제를 풀 수 있는 수준인지부터 잰다. 못 푸는 모델에는 이 방식이 통하지 않을 수 있다. 파인튜닝을 한다면 평가 세트에 "맞는 도구가 없는 질문"을 넣어 무리하게 도구를 부르지 않는지 보고, 기존 능력이 빠지지 않았는지도 같은 세트로 재확인한다. 개선 폭은 연습 과제가 아니라 보류한 과제에서 범주별로 읽는다. 과제와 코드, 질문별 결과가 공개돼 있다.

- [arXiv 2612.28037](https://arxiv.org/abs/2612.28037v1){:target="_blank"} · [kratai-desci/research (learning-potential)](https://github.com/kratai-desci/research/tree/learning-potential){:target="_blank"}

### 웹 페치 도구는 요청 성공이 아니라 내용 수용으로 평가한다

에이전트가 웹을 읽을 때 브라우저와 페치 도구는 핵심 인프라다. **LexBench-Web-Fetch**는 HTTP 요청이 성공해도 쓸 수 있는 내용이 왔다는 보장은 없다는 점을 짚는다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Experiments with five browser-based web-fetching configurations reveal substantial discrepancies between request success and task-compliant content delivery, as well as considerable performance variations across task categories."</blockquote></details>

벤치마크 v5.0.0은 정적·동적·인기·접근 제한 페이지, 문서, 임베디드 미디어, 미디어 파일 직접 링크 등 여덟 범주의 532개 과제로 이뤄진다. 상태 코드나 텍스트 유사도 대신 과제별 수용 계약으로 전달된 텍스트, 구조화 레코드, 리소스 링크, 파일을 프로그램으로 검증하고 평가 범위는 본문(main)과 전체(full) 둘이다. 평가 틀 Webstone은 효과·지연·비용 지표를 함께 낸다.

**바꿀 것**: 에이전트의 웹 페치 단계를 "200이 오면 성공"으로 처리하고 있다면, 과제별로 받아야 할 것(본문 텍스트, 표 레코드, 첨부 파일 링크 등)을 계약으로 적어 두고 받은 결과가 그것을 만족하는지 코드로 검사하는 단계를 넣는다. 도구를 바꾸거나 설정을 비교할 때는 범주별로 따로 본다. 초록에서 범주마다 성능 차이가 컸다. 데이터셋과 평가 프레임워크는 아래 링크에 있다. 평가한 설정은 다섯 개이고 수치는 초록에 나오지 않으니 비교 결과는 리더보드에서 확인한다.

- [arXiv 2612.28703](https://arxiv.org/abs/2612.28703v1){:target="_blank"} · [lexmount/webstone](https://github.com/lexmount/webstone){:target="_blank"} · [Lexmount/LexBench-Web-Fetch (HF)](https://huggingface.co/datasets/Lexmount/LexBench-Web-Fetch){:target="_blank"}

### 심사 모델에 순위를 맡길 때는 어조를 바꿔 안정성을 본다

**When Tone Matters**는 같은 뜻을 어조만 바꿔 쓴 입력에서 LLM 평가자가 일관된지를 봤다. 후보 프로필을 중립·공손·단정 세 어조로 쓰고 순위를 매기게 한 통제 실험이다. LLM은 좋은 후보를 가려내는 데는 믿을 만했지만 전체 순위는 크게 흔들렸다.

프롬프트로 평가자의 행동을 통제하는 전략도 시험했다. 약한 통제는 시험한 모든 모델에서 순위 일관성을 높였고 강한 통제는 오히려 성능을 자주 떨어뜨렸다. 통제가 먹히는 정도는 모델마다 달랐고 어떤 통제 조건에서도 기본 순위 제약을 못 지킨 모델도 있었다.

**바꿀 것**: LLM에게 후보나 답변 목록의 전체 순위를 매기게 하고 있다면, 같은 내용을 어조만 바꿔 다시 넣어 순위가 얼마나 바뀌는지 한 번 재 둔다. 상위 몇 개를 고르는 용도와 전체 순서에 의미를 두는 용도는 신뢰도가 다를 수 있다. 일관성을 높이려고 규칙을 길게 박아 넣기 전에 약한 지시부터 시험하고, 지시를 강하게 할 때는 순위 일관성이 오히려 떨어지지 않는지 함께 본다. 이 결과는 채용형 후보 순위 과제의 것이니 내 평가 과제에서도 같은 양상인지 확인이 필요하다. 핵심 프롬프트와 스크립트가 공개돼 있다.

- [arXiv 2612.29021](https://arxiv.org/abs/2612.29021v1){:target="_blank"} · [lianhirou/LLM-Based-Evaluation-under-Semantic-Invariance](https://github.com/lianhirou/LLM-Based-Evaluation-under-Semantic-Invariance){:target="_blank"}

## 2. 코드 없이 서빙 설정에서 바로 점검할 것

### 동시 세션 수에 상한을 두지 않으면 캐시가 한 번에 무너진다

멀티턴 에이전트는 턴마다 커지는 컨텍스트를 다시 보내고 GPU prefix 캐시에 기대 중복 prefill을 건너뛴다. **Prefix-Cache Thrashing**은 이 캐시가 어떤 부하에서 무너지는지 따졌다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Above an engine's cache-disabled (all-miss) throughput, steady-state service requires high KV-cache hit rates."</blockquote></details>

SGLang과 vLLM의 FCFS 스케줄링에서 캐시를 끈 상태의 처리량을 넘는 부하가 걸린 채 1분 동안 세션 200개가 몰리자 캐시가 거의 적중하지 않는 상태가 끝까지 이어졌다(7B/8B 초기 실행 30/30). 적중이 사라진 곳에서 세션 지연 중앙값은 최소 20.8~35.4배, 캐시 없이 처리한 prefill 토큰은 9.5~25.9배가 됐다. 같은 200세션을 10분이나 30분에 나눠 넣어도 처리량이 무너졌다. 동시 세션 수를 제한하면 무손실 대기열이나 제거로 붕괴를 막았다(30/30). 레플리카 네 개에서는 부하 기반 우회 라우팅이 400세션 폭주를 네 대 전부로 번지게 해서 지연 중앙값이 13.7배 커졌고, 레플리카별 상한을 두면 클러스터 전체에서 적중을 유지했다.

**바꿀 것**: 에이전트용 추론 서버를 "캐시가 잘 맞으니 처리량이 넉넉하다"는 가정으로 용량 산정했다면, 캐시를 끈 상태(all-miss)의 처리량을 따로 재서 그것을 안정 한계로 본다. 초록의 모델에 따르면 안정 임계는 적중 비용과 무관하게 이 값과 같다. 서빙 앞단에 동시 세션 수 상한(대기열 또는 제거)을 두고 레플리카가 여럿이면 라우터가 한가한 쪽으로 우회시키기보다 레플리카별 상한을 지키게 한다. 수치는 7B/8B와 32B(TP4) 모델, A100·A40 환경의 것이다. 공개 자원은 없다. 부록을 포함해 191쪽이라 읽을 때는 본문 8쪽부터 본다.

- [arXiv 2612.29390](https://arxiv.org/abs/2612.29390v1){:target="_blank"}. 초록에 공개 자원 링크는 없다

## 이번 주에 손댈 것

여섯 편 중 넷은 **"성공했다"는 신호가 실제 성공이 아닐 수 있다**는 이야기다. 에이전트가 많아져도 같은 사실만 오가고, 요청이 성공해도 내용이 틀리고, 캐시가 평소에 맞아도 부하가 몰리면 한꺼번에 깨지고, 심사 모델은 좋은 후보를 골라내면서도 전체 순위는 흔들린다. 당장 할 수 있는 건 셋이다.

**하나.** 웹 페치 단계의 성공 판정을 상태 코드에서 "필요한 본문·링크·파일이 왔는가" 검사로 바꾼다.

**둘.** 에이전트 추론 서버의 동시 세션 상한을 확인하고 캐시를 끈 상태의 처리량을 한 번 재 둔다.

**셋.** LLM 심사로 순위를 매기는 평가가 있다면 같은 입력을 어조만 바꿔 한 번 더 돌려 순위가 얼마나 바뀌는지 본다.

멀티 에이전트 메시지 중복, 시각 문서 인덱스 압축, 소형 모델의 도구 학습은 그 구성을 쓰는 환경에서만 해당한다. 쓰고 있다면 각 절의 "바꿀 것"에서 비교 하나씩만 먼저 걸어 둔다.

## 참고

- [More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows](https://arxiv.org/abs/2612.24280v1){:target="_blank"}
- [Already Compressed: A Study of Projection Heads and Index Compression in Visual Late-Interaction Retrieval](https://arxiv.org/abs/2612.28349v1){:target="_blank"}
- [How Much Can Small Language Models Learn on the Job? Measuring the Learning Potential of Notes, Retrieval and LoRA for Tool Use](https://arxiv.org/abs/2612.28037v1){:target="_blank"}
- [LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools](https://arxiv.org/abs/2612.28703v1){:target="_blank"}
- [When Tone Matters: On the Fairness of LLM-Based Evaluation under Semantic Invariance](https://arxiv.org/abs/2612.29021v1){:target="_blank"}
- [Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving](https://arxiv.org/abs/2612.29390v1){:target="_blank"}
