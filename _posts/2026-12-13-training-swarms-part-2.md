---
layout: post
comments: true
title: "에이전트 스웜은 언제 말을 섞어야 이득인가: Hugging Face의 같은 토큰 예산 비교와 노트북 실습"
description: "Hugging Face 블로그의 Agent Swarm 연재 2편을 정리했다. 멀티 에이전트가 주고받는 메시지가 답을 낫게 하는지 보려면 같은 생성 토큰 예산을 쓴 단독 실행·독립 투표와 비교해야 한다는 평가 사다리, 사실만 올리는 게시판 규칙, 그리고 llama.cpp와 4비트 Qwen3-4B 하나로 60문항을 돌려 보는 실습 명령과 결과를 원문 기준으로 옮겼다."
img: training-swarms-part-2_title.webp
date: 2026-12-13 19:20:00 +0900
last_modified_at: 2026-12-13 19:20:00 +0900
tags: [llm, llm-agent, huggingface, multi-agent, swarm, evaluation, llama-cpp, local-llm, qwen]
related: llm-agent
categories: dev
source_url: https://huggingface.co/blog/training-swarms-part-2
source_date: 2026-12-11
---
에이전트 여러 개를 붙여 서로 메시지를 주고받게 하면 결과가 나아지는가, 아니면 토큰만 더 쓰는가. Hugging Face 블로그의 Agent Swarm 연재 2편은 이 질문을 같은 생성 토큰 예산이라는 조건으로 좁혀서 잰다. 글 뒷부분에는 로컬 모델 하나로 노트북에서 같은 비교를 돌려 보는 실습이 붙어 있다. 이 글에서는 비교 기준, 통신 방식별 결과, 실습 명령과 원문이 보고한 수치를 정리한다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 멀티 에이전트 구성을 평가할 때 기준선은 에이전트 하나가 아니라 같은 토큰 예산을 쓴 독립 투표와 pass@n이다. 원문이 인용한 HiddenBench 결과에서 일반 게시판(Blackboard)은 정확도 0.369였고, 자기 근거만 넘기는 fact forwarding은 0.959였다. 저자들의 노트북 실험(4비트 Qwen3-4B, 60문항)에서는 사실만 올리는 게시판을 본 4인 팀이 단서를 나눠 준 조건의 큰 토큰 상한에서 독립 투표보다 10문항을 더 맞혔다. 단서를 모두에게 똑같이 준 조건에서도 팀은 29문항을 맞혀 독립 투표보다 11문항 많았다. 스크립트와 기록된 결과는 공개 버킷에서 로그인 없이 받을 수 있다.

원문은 2026년 12월 11일 Hugging Face 블로그에 올라온 [Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?](https://huggingface.co/blog/training-swarms-part-2){:target="_blank"}이고 글쓴이는 ben burtenshaw, Kashif Rasul이다. 에이전트 스웜을 처음부터 만들어 보는 연재의 2편이며 [1편](https://huggingface.co/blog/training-swarms){:target="_blank"}은 작은 에이전트 넷이 숫자를 하나씩 받아 정렬된 목록을 돌려주도록 학습시키는 내용이었다. 이 글은 원문만 읽고 정리했다. 실습 스크립트를 직접 실행해 보지는 않았다. 아래 수치와 명령은 모두 원문에서 옮긴 것이다.

## 무엇과 비교할 것인가

원문은 1편의 한계부터 짚는다. 1편에서는 어느 에이전트도 숫자 넷을 다 볼 수 없었기 때문에 팀을 견줄 단일 에이전트 기준선이 없었다. 2편은 통신에 토큰을 쓸 가치가 있는지를 두 질문으로 나눈다. 같은 생성 예산에서 공유가 더 나은 답을 내는가, 같은 답 품질에 더 빨리 도달하는가. 노트북 실습은 첫 번째 질문을 다룬다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"At the same generation budget, does sharing lead to better answers? At the same answer quality, does it get us there sooner?"</blockquote></details>

비교 틀은 원문이 인용한 논문 [Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems](https://huggingface.co/papers/2611.32606){:target="_blank"}(원문 표기 He et al.)의 평가 사다리다. 같은 질문에 같은 토큰 예산을 세 가지 방식으로 쓴다. 원문은 질문당 생성 토큰 4,096개를 예로 든다.

| 구성 | 4,096 토큰을 쓰는 방식 |
| --- | --- |
| Serial solo (Solo) | 에이전트 하나가 예산 전체를 쓰고 답을 낸다 |
| Independent vote (maj@4) | 복사본 넷이 각각 최대 1,024 토큰을 쓴다. 작업은 서로 공개하지 않고 가장 많이 나온 최종 답을 고른다. 동률 규칙은 미리 정해 둔다 |
| Communicating Team (Team@4) | 같은 넷이 같은 총예산을 쓴다. 일부를 메시지 작성에 쓰고 다른 에이전트의 메시지를 읽은 뒤 같은 투표 규칙으로 답한다 |

사다리는 단계마다 기준을 올린다. 1단계는 스웜이 독립 시도 하나를 이기는 것, 2단계는 스웜이 쓴 토큰으로 살 수 있는 만큼의 독립 시도가 낸 투표를 이기는 것, 3단계는 같은 비용의 pass@n을 이기는 것이다. pass@n은 n번의 독립 시도 중 하나라도 맞으면 성공으로 치는 지표라서 정답지를 보고 사후에 계산한다. 원문은 스웜 정확도에서 같은 예산의 pass@n을 뺀 값을 margin이라고 부른다.

원문은 Select@4도 기준선으로 소개한다. 별도의 모델 호출이 독립 답 넷을 읽고 하나를 고르는 방식이다. 답이 서로 너무 달라 투표할 수 없을 때 쓸 만한 기준선이라고 적었고 노트북 실험에는 독립 투표를 썼다.

## 통신 방식에 따라 갈린 결과

원문은 논문의 HiddenBench 결과를 가져와 통신 방식을 비교한다. HiddenBench에서는 에이전트 넷이 모두 그럴듯한 오답을 가리키는 단서를 받고 각자 다른 비공개 근거를 가진 채 시작한다. 원문이 든 사례는 대피 장소를 고르는 문제다. 사실에 의견을 붙여 공유하는 방식에서 한 에이전트가 "세 에이전트가 독립적으로 Lunar Base를 골랐다"고 알리자 모든 사실을 가진 에이전트까지 그쪽을 따라가 넷 모두 틀렸다. fact forwarding을 추가한 실행에서는 한 에이전트가 착륙장에 관한 단서를 넘겼고 넷 모두 맞혔다.

아래는 원문이 논문 Table 2라고 밝히고 실은 표다. nB는 원문이 그대로 쓴 열 이름이고 본문 설명에 따르면 그 방식이 쓴 토큰을 독립 시도 횟수로 환산한 값이다.

| 방식 | 정확도 | nB | Margin | 단계 |
| --- | --- | --- | --- | --- |
| Blackboard | 0.369 | 8.6 | −0.331 | 2 |
| Debate, 2 rounds | 0.688 | 8.8 | −0.015 | 2 |
| Debate, 3 rounds + hint | 0.841 | 11.1 | +0.109 | 3 |
| Shared context | 0.881 | 7.9 | +0.190 | 3 |
| Fact forwarding | 0.959 | 6.2 | +0.310 | 3 |
| Shared context + forwarding | 0.972 | 6.0 | +0.328 | 3 |
| Full-information agent, equal budget | 0.942 | | | |

원문은 위 세 줄을 답과 이유를 주고받는 Debate 묶음으로, 그다음 세 줄을 자기가 가진 사실을 넘기는 Evidence 묶음으로 나눈다. 일반 게시판은 독립 투표는 이겼지만 pass@n에는 못 미쳤다. fact forwarding은 에이전트에게 사실이 나뉘어 있다고 알리고 자기 근거를 넘기라고 요청한 방식이다. 일반 게시판(독립 시도 8.6회분)보다 적은 6.2회분의 토큰을 쓰고도, 같은 예산으로 모든 사실을 받은 단일 에이전트(0.942)보다 높았다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"They scored 95.9%, about 31 percentage points above independent pass@n, while spending the equivalent of 6.2 independent attempts. The ordinary board spent 8.6."</blockquote></details>

여기서 나오는 설계가 사실만 올리는 게시판(facts-only blackboard)이다. 규칙을 프롬프트로 부탁하지 않고 소프트웨어로 강제한다. 에이전트는 근거 한 줄을 공유 게시판에 복사할 수 있고 자기 추천을 덧붙이면 호스트가 그 글을 거부한다. 에이전트가 비공개로 틀린 답을 주장하느라 토큰을 쓸 수는 있어도, 그 주장이 나머지 셋의 컨텍스트로 들어가지는 않는다.

## 모두가 같은 정보를 볼 때

정보가 나뉘어 있지 않으면 이야기가 달라진다. 원문에 따르면 모든 에이전트가 같은 정보를 본 여섯 개 벤치마크에서 토론, 공유 게시판, 조정자 에이전트는 Qwen3.5-9B 기준으로 토큰을 맞춘 투표와 같거나 그보다 낮았다.

예외로 든 것이 DocSweep이다. 모든 에이전트가 같은 문서를 열 수 있지만 답에 필요한 사실이 한 에이전트가 제한 안에 읽을 수 있는 양보다 많은 문서에 흩어져 있다. 팀은 문서를 읽을 에이전트별로 나눠 맡기고 결과를 합쳤고 같은 생성 예산의 pass@n을 넘었다. 정보는 같아도 읽을 수 있는 양이 한계인 과제에서는 분담이 효과를 냈다는 뜻이다.

학습 결과도 하나 인용한다. 논문 저자들이 9B 모델을 자기 그룹 대화의 턴으로 학습시켰을 때 한 세대 뒤 단독 에이전트 점수는 그대로였다. 그런데 두 세대가 모두 혼자 풀 수 있는 질문에서, 사실이 나뉜 조건의 학습된 팀은 17.7 퍼센트포인트를 더 얻었다. 원문은 이를 다른 에이전트를 활용하는 능력이 나아진 것으로 읽는다.

속도 쪽 예시는 General Reasoning의 [Avalon-M1 예비 보고](https://www.gr.inc/releases/avalon-m1){:target="_blank"}다. AIME 2026에서 에이전트 하나에게 최대 여덟 명을 고용하는 조직과 같은 출력 토큰만큼 생각하게 했더니 둘 다 96.7%에 도달했다. 일반 Solo 실행은 약 5분에 끝났지만 점수가 낮았고 조직의 토큰 예산을 쓴 Serial solo는 약 32분, 조직은 약 10분이 걸렸다. 원문은 이 가운데 통신이 기여한 몫을 알려면 병렬로 도는 독립 에이전트와도 비교하고 결과를 고르는 시간까지 넣어야 한다고 덧붙인다. 지연은 의존 관계로 이어진 가장 긴 작업 사슬을 기준으로 세고 마지막 선택 단계도 포함한다.

## 노트북에서 돌려 보기

실습은 로컬 모델 하나로 Serial solo, 독립 투표, 단서를 공유한 뒤 투표하는 Team@4를 비교한다. 먼저 uv와 llama.cpp를 설치한다. macOS는 Homebrew를 쓴다.

```bash
brew install uv llama.cpp
```

Linux는 [uv 설치 안내](https://docs.astral.sh/uv/getting-started/installation/){:target="_blank"}와 [llama.cpp 설치 안내](https://github.com/ggml-org/llama.cpp/blob/master/docs/install.md){:target="_blank"}를 따르라고 되어 있다. Windows는 uv 안내를 따르고 llama.cpp는 Winget으로 설치한다. 실습이 `llama-server`를 직접 호출해 로컬 모델을 띄우므로, 새 터미널에서 `uv`와 `llama-server`가 PATH에 잡히는지 확인해야 한다.

```bash
winget install llama.cpp
```

다음으로 Hugging Face CLI를 설치하고 [공개 버킷](https://huggingface.co/buckets/burtenshaw/training-swarms){:target="_blank"}에서 스크립트와 기록된 결과를 받는다. 원문은 로그인 없이 받을 수 있고 macOS, Linux, Windows PowerShell 터미널에서 같은 명령이 동작한다고 적었다.

```bash
uv tool install --upgrade huggingface_hub
hf buckets sync hf://buckets/burtenshaw/training-swarms/part-02 ./swarm-evaluation
cd swarm-evaluation
```

빠른 확인부터 돌린다. 처음 실행할 때 고정된 2.50 GB 모델과 벤치마크를 내려받는다. 스크립트가 로컬 모델 서버를 띄우고 실행이 끝나면 내린다.

```bash
uv run exercise.py --quick
```

이 실행은 개발용 질문 하나를 64 토큰 상한으로 두 번 돌린다. 한 번은 단서를 나눠 주고 한 번은 공유한다. 점수는 `swarm-results/dev/summary.json`, 단서와 답은 `swarm-results/dev/records.jsonl`에 남는다. 에이전트가 무엇을 공유했는지는 아래 스크립트로 본다. 두 경우의 공유 단서, 개별 답, 최종 투표를 출력한다.

```bash
uv run messageboard.py
```

원문이 권하는 읽는 순서는 이렇다. 독립 투표부터 본다. 투표는 틀렸는데 넷 중 하나가 맞혔다면 pass@4는 True다. 그다음 `swarm`과 `hidden_board`를 비교한다. 둘 다 올릴 단서를 고르는 데 토큰을 쓰지만 투표 전에 게시판을 읽는 쪽은 `swarm`뿐이다. 게시판을 읽은 것이 답을 바꿨는지를 여기서 확인한다.

보류해 둔 60문항 전체를 두 예산으로 돌리려면 플래그를 뺀다. 원문 저자들의 64 GB M3 Max에서 초기 다운로드를 빼고 약 40분이 걸렸다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"This took about 40 minutes on our 64 GB M3 Max, excluding the initial download."</blockquote></details>

```bash
uv run exercise.py
```

모델을 띄우지 않고 저장된 응답만 다시 채점할 수도 있다.

```bash
python3 summarize.py results/heldout --output replay.json
```

그림은 `uv run generate_figures.py`로 다시 그리고 PNG 두 장이 `figures/`에 저장된다. 자기 실행 결과를 그리려면 `uv run generate_figures.py --summary swarm-results/heldout/summary.json`을 쓴다.

## 실험 조건

모델은 4비트 [Qwen3-4B-Instruct-2507](https://huggingface.co/unsloth/Qwen3-4B-Instruct-2507-GGUF/tree/a06e946bb6b655725eafa393f4a9745d460374c9){:target="_blank"} 하나다. 에이전트마다 컨텍스트를 따로 둔다. HiddenBench 1~5번 질문은 개발용으로 떼어 두고 나머지 60문항을 짝지은 테스트로 썼다. 모든 구성이 같은 질문에서 같은 순서로 섞인 선택지를 봤고 정답지는 호스트가 채점용으로 보관했다.

조건은 두 축이다. 단서를 나눠 주는 경우(split)와 모두에게 똑같이 주는 경우(shared), 그리고 토큰 상한 64와 128이다. 4인 구성은 상한을 똑같이 나눠 쓴다. split 조건에서 Serial solo는 공유 단서와 한 자리에 배정된 비공개 단서만 봤고 자리는 질문마다 돌아가며 바뀌었다.

통신하는 팀의 규칙은 다음과 같다. 각 에이전트는 자기가 볼 수 있는 단서 하나의 이름을 대거나 넘어가는 데 생성 토큰을 최대 4개 쓴다. 호스트가 그 단서의 원문을 게시판에 복사하고, 중복을 버리고, 그 에이전트의 단서 묶음 밖에 있는 것은 거부한다. 남은 토큰은 생각하고 투표하는 데 쓴다. 동률 규칙은 시드를 고정해 모든 팀에 똑같이 적용했다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"The host copied the original text to the board, dropped duplicates and rejected anything outside that agent’s packet."</blockquote></details>

대조군이 하나 더 있다. hidden-board 대조군은 똑같은 전달 결정을 가져와 그 토큰을 그대로 차감하고 에이전트가 무엇을 보내려 했는지도 기억하게 하되, 전달된 게시판만 숨긴 채 비공개 추론과 투표를 다시 돌린다. 보이는 게시판과 숨긴 게시판을 비교하면 팀원이 메시지를 읽어서 얻은 것이 나오고, 보이는 게시판과 독립 투표를 비교하면 교환 전체가 비용만큼의 값을 했는지가 나온다.

## 결과

원문은 모델 호출 7,200건이 모두 완료됐고 최종 답 3,120건이 모두 유효한 선택지였다고 적었다. 구성별 전체 점수는 차트로 실려 있고 아래는 원문 본문이 글로 밝힌 숫자만 옮긴 것이다(60문항 기준).

단서를 나눠 준 조건:

- 큰 상한에서 보이는 게시판이 독립 투표보다 10문항을 더 맞혔다. 투표가 놓친 15문항을 되찾고 투표가 맞힌 5문항을 잃었다.
- 이득은 16.7 퍼센트포인트이고 짝지은 95% 구간은 +3.3에서 +30.0이다.
- 보이는 게시판은 독립 pass@4와 22문항으로 같았다.

단서를 모두에게 똑같이 준 조건:

- 게시판이 전달한 새 사실은 0건이었다. 그런데도 팀은 두 상한 모두에서 29문항을 맞혔고 독립 투표보다 11문항 많았다.
- 128 토큰 상한에서 모든 단서를 본 Serial solo는 24문항을 맞혔다.
- 독립 투표 대비 이득은 18.3포인트이고 짝지은 95% 구간은 +6.7에서 +30.0이다.
- 게시판을 숨기면 점수가 29에서 17로 떨어졌다.
- 보이는 게시판은 독립 pass@4를 넘었다(29 대 21).

<details class="evidence"><summary>원문 근거</summary><blockquote>"With split evidence, the visible board beat the vote by 10 questions at the larger cap. It recovered 15 that the vote missed and lost five that the vote got right."</blockquote><blockquote>"With shared evidence, every board delivered zero new facts. Yet the team solved 29 questions at either cap, 11 more than the independent vote."</blockquote><blockquote>"Hiding the board reduced the score from 29 to 17."</blockquote></details>

원문의 해석은 이렇다. 단서가 나뉘어 있으면 전달이 에이전트에게 새 정보를 준다. 단서가 공유돼 있으면 전달이 에이전트가 이미 가진 사실로 주의를 되돌린다.

## 읽을 때 감안할 점

이 절은 원문을 읽고 덧붙인 메모다.

- 노트북 실험은 모델 하나, 60문항이다. 원문이 밝힌 95% 구간의 아래쪽 끝이 +3.3과 +6.7이라 효과의 크기는 넓게 열려 있다.
- 실험 내내 모델 가중치는 같았다. 팀이 협업을 학습할 수 있는지는 이 글에서 재지 않았고 원문은 성공한 팀 대화 기록으로 파인튜닝하기 전후의 Team@4를 비교하는 것을 다음 과제로 적었다.
- HiddenBench 표와 DocSweep, 9B 학습 결과는 원문이 논문에서 인용한 것이다. 이 글에서는 논문을 따로 대조하지 않았다.

멀티 에이전트 구성을 운영하고 있다면 원문에서 바로 가져올 수 있는 것은 측정 방식이다. 팀 구성의 점수를 단일 에이전트 한 번과 비교하지 말고, 팀이 쓴 생성 토큰만큼을 단독 실행과 독립 투표에 주고 비교한다. 그리고 메시지 채널에 의견이 아닌 근거만 실리도록 호스트 쪽에서 강제했을 때 결과가 달라지는지 본다. hidden-board 대조군처럼 통신 비용은 그대로 치르고 읽기만 막는 구성을 하나 두면, 이득이 메시지를 읽어서 생긴 것인지 따로 볼 수 있다.

## 참고

- [Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?](https://huggingface.co/blog/training-swarms-part-2){:target="_blank"} (Hugging Face 블로그, 2026-12-11)
- [연재 1편](https://huggingface.co/blog/training-swarms){:target="_blank"}
- [Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems](https://huggingface.co/papers/2611.32606){:target="_blank"}
- [실습 스크립트와 결과가 있는 공개 버킷](https://huggingface.co/buckets/burtenshaw/training-swarms){:target="_blank"}
- [unsloth/Qwen3-4B-Instruct-2507-GGUF](https://huggingface.co/unsloth/Qwen3-4B-Instruct-2507-GGUF/tree/a06e946bb6b655725eafa393f4a9745d460374c9){:target="_blank"}
- [General Reasoning Avalon-M1 예비 보고](https://www.gr.inc/releases/avalon-m1){:target="_blank"}
