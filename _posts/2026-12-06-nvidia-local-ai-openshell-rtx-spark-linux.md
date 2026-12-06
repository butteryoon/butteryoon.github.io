---
layout: post
comments: true
title: "NVIDIA 로컬 AI 12월 업데이트: OpenShell 샌드박스, DGX Spark 8대 클러스터, RTX Spark 리눅스, Inkling 2 Mini"
description: "NVIDIA 한국 블로그가 GTC 워싱턴 D.C.에서 나온 로컬 AI 소식을 한 편에 묶었다. 지금 내려받을 수 있는 것(Inkling 2 Mini 가중치와 GGUF, RTX Spark용 Ubuntu·Omarchy 실험 빌드, PAIR 1.1)과 아직 날짜만 있는 것(Nemotron 4 Super, Nemotron 3.5 Decision)을 갈라 정리하고, 모델 카드·Unsloth 문서·NVIDIA 기술 블로그와 대조해 메모리 요구량과 번역 수치 오류를 확인했다."
img: nvidia_local_ai_dec_title.webp
date: 2026-12-06 21:30:00 +0900
last_modified_at: 2026-12-06 21:30:00 +0900
tags: [llm, llm-serving, nvidia, local-ai, dgx-spark, rtx-spark, openshell, inkling-2-mini, gguf, llama-cpp, linux]
related: llm-serving
categories: dev
source_url: https://blogs.nvidia.co.kr/blog/local-ai-openshell-rtx-spark-gtc-dc/
source_date: 2026-12-03
---

NVIDIA 한국 블로그가 GTC 워싱턴 D.C.에서 나온 로컬 AI 소식을 한 편에 묶었다. 에이전트 샌드박스 런타임 OpenShell의 적용처, DGX Spark 8대 클러스터, RTX Spark 노트북의 리눅스 실험 지원, 온디바이스 에이전트용 신규 오픈 모델 네 개가 들어 있다. 행사 발표를 모은 글이라 "나올 예정"과 "지금 받을 수 있다"가 섞여 있다. 이 글은 그 둘을 가르고, 받을 수 있는 것은 모델 카드와 문서까지 열어 메모리 요구량과 실행 조건을 확인한다. (이 글의 초안은 Orca Bots 가 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 지금 손댈 수 있는 것은 네 가지다. ① Thinking Machines의 Inkling 2 Mini(Apache 2.0, 26.4B MoE)는 Hugging Face에서 받을 수 있고 Unsloth GGUF 3비트는 13~15 GB, 권장 4비트는 17~18 GB를 쓴다. ② RTX Spark 노트북에 Ubuntu·Omarchy 실험 빌드를 올릴 수 있다(프로덕션용 아님). ③ NVIDIA Sync가 DGX Spark 8대 클러스터를 지원한다. 4대까지는 QSFP 직결, 8대는 스위치가 필요하다. ④ PAIR 1.1에 vLLM 지원이 들어갔다. Nemotron 4 Super는 내년 초, Nemotron 3.5 Decision은 이달 중 출시 예정이라 아직 받을 수 없다. 한국어판 본문의 nanochat 파라미터 수 "88억 9,650만"은 영문 기술 블로그의 약 896.5M과 자릿수가 다르다.

원문은 2026년 12월 3일 NVIDIA 한국 블로그에 올라온 [NVIDIA, 로컬 AI 시스템에서 오픈소스 모델·에이전트·운영체제의 안전한 실행 지원](https://blogs.nvidia.co.kr/blog/local-ai-openshell-rtx-spark-gtc-dc/){:target="_blank"}이다. 이 글은 원문과 함께 원문이 링크한 1차 자료 네 건을 대조했다. [Inkling 2 Mini 모델 카드](https://huggingface.co/thinkingmachines/Inkling-2-Mini){:target="_blank"}, [Unsloth의 Inkling 2 Mini 문서](https://unsloth.ai/docs/models/inkling-2-mini){:target="_blank"}, NVIDIA 기술 블로그의 [DGX Spark 8노드 글](https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/){:target="_blank"}(2026-10-22), Canonical의 [RTX Spark용 Ubuntu 안내](https://ubuntu.com/blog/ubuntu-on-nvidia-rtx-spark){:target="_blank"}다. 개발 환경에서 직접 실행해 본 것은 없다. 아래 수치와 명령은 전부 이 문서들에 적힌 것이다.

DGX Spark 2대 구성과 Sync Cluster Assistant는 [DGX Spark 64GB 글]({{site.baseurl}}/nvidia-analysis/llm-serving/2026/10/07/nvidia-dgx-spark-64gb-sync-cluster.html)에서, RTX Spark 출시 시점의 소프트웨어 스택(Switchyard, PAIR, OpenShell)은 [RTX Spark 출시 주간 글]({{site.baseurl}}/nvidia-analysis/llm-serving/2026/10/16/nvidia-rtx-spark-launch-week-software-stack.html)에서 다뤘다. Inkling 2 Mini의 구조와 transformers·SGLang 실행법은 [Inkling 2 Mini 로컬 실행 정리]({{site.baseurl}}/dev/2026/11/23/inkling-2-mini-local-run.html)에 있다. 이번 글은 그 뒤에 바뀐 것만 본다.

## 지금 되는 것과 예정인 것

원문에 나온 항목을 시점으로 갈랐다.

| 항목 | 상태 | 원문이 적은 접근 경로 |
|---|---|---|
| Inkling 2 Mini | 공개됨 | Hugging Face 원본 가중치, Unsloth 3비트 체크포인트 |
| Muse Spark Open | NVIDIA 추론 레시피 공개 | vLLM, DGX Station 1대·2대 또는 DGX Spark 8대 |
| DGX Spark 8대 클러스터 | NVIDIA Sync 업데이트로 지원 | build.nvidia.com/spark 플레이북 |
| RTX Spark 리눅스 | 실험 단계 | Ubuntu, Omarchy 설치 안내 |
| NVIDIA PAIR 1.1 | 다운로드 가능 | NVIDIA PAIR 페이지 |
| OpenShell + Perplexity 포터블 컴퓨터 | Windows 앱 베타 예정("이번 주") | 일정은 X @NVIDIARTXSpark 공지 |
| Nemotron 3.5 Decision | 이달 말 출시 예정 | 미공개 |
| Nemotron 4 Super | 내년 초 출시 예정 | 미공개 |

Nemotron 3.5 Decision의 날짜는 같은 주 NVIDIA 한국 블로그의 Kari Briski 세션 정리 글이 더 구체적으로 적었다. 그 글은 12월 15일(현지 시간)부터 제공된다고 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Nemotron 3.5 Decision은 이달 말 출시될 예정입니다." / "해당 모델은 12월 15일(현지 시간)부터 제공될 예정이죠."</blockquote></details>

## OpenShell: 어디에 들어가나

OpenShell은 에이전트를 샌드박스에서 돌리는 오픈 보안 런타임이다. 원문은 새 기능을 발표하지 않았다. 적용처 두 곳을 알렸다.

- Perplexity의 로컬 에이전트 플랫폼 포터블 컴퓨터가 Windows 앱에서 OpenShell 베타 기능을 지원할 예정이다.
- ServiceNow는 OpenShell을 기반으로 Arc 데스크톱 에이전트를 만들었다. Arc는 NVIDIA NeMo Switchyard의 모델 라우팅도 쓴다. 쿼리를 작은 모델로 먼저 보내고 필요할 때 큰 모델로 넘기는 구성이다.

원문이 든 사용 예는 코딩 에이전트다. 특정 리포지토리 안에서는 단계마다 허가를 묻지 않고 수정과 테스트를 하게 두고 시스템의 나머지 영역은 막는다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"OpenShell은 사용자가 정의한 보안 정책에 따라 에이전트를 샌드박스 환경에서 실행함으로써 이러한 경계를 적용합니다."</blockquote></details>

원문에는 OpenShell의 정책 파일 형식이나 설치 명령이 없다. 이 글도 적지 않는다.

## DGX Spark 8대 클러스터

10월 22일 NVIDIA 기술 블로그는 8노드 지원을 발표하면서 NVIDIA Sync의 8노드 지원은 연말까지 나온다고 적었다. 이번 원문은 그 업데이트가 들어왔다고 알린다. 배선 조건은 두 문서가 같다.

- 4대까지는 ConnectX-7 포트끼리 QSFP 케이블로 직접 연결한다.
- 8대는 네트워크 스위치를 거쳐야 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"사용자는 QSFP 케이블로 지칭되는 ConnectX-7 케이블을 사용해 최대 4대의 DGX Spark 시스템을 서로 직접 연결할 수 있습니다. 8대의 DGX Spark 시스템을 클러스터링하려면 네트워크 스위치를 통해 시스템을 연결해야 합니다."</blockquote></details>

기술 블로그는 메모리 합계를 1대 128 GB, 4대 512 GB, 8대 1 TB로 적는다. 같은 글의 Table 2는 Qwen3.8-27B(NVFP4)를 투기적 디코딩 없이 돌린 디코드 처리량이다(동시 요청 1, 입력 8192 토큰, 출력 256 토큰).

| 노드 수 | 토폴로지 | 디코드(TPS) | 1대 대비 |
|---|---|---|---|
| 1 | — | 11.86 | 1.00x |
| 4 | 물리 링 | 32.82 | 2.77x |
| 4 | 스위치(ROCEnante) | 36.34 | 3.06x |
| 8 | 물리 링 | 40.11 | 3.38x |
| 8 | 스위치(ROCEnante) | 52.58 | 4.43x |

기술 블로그의 정리는 이렇다. 4대짜리 추론 전용 구성은 스위치 없는 링이 가장 단순하고 싸다. 8대로 키우거나, 클러스터를 여러 모델 풀로 쪼개거나, 노드 간 직접 통신이 필요한 워크로드를 돌리려면 스위치가 필요하다.

학습 쪽 수치는 한국어판과 영문판이 다르다. 한국어판은 nanochat 모델을 "88억 9,650만 파라미터"라고 적었는데 영문 기술 블로그는 약 896.5M, 즉 약 8억 9,650만이다. 한국어판의 자릿수 오류로 보인다. 속도 향상은 한국어판이 "7배 이상", 기술 블로그가 7.79x(스케일링 효율 97.4%)다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"we pre-trained a nanochat model from scratch (about 896.5M parameters, 20 transformer layers" / "Eight nodes deliver a 7.79x speedup at 97.4% efficiency"</blockquote></details>

다중 시스템 클러스터 설정 플레이북은 [build.nvidia.com/spark](https://build.nvidia.com/spark){:target="_blank"}에 있다고 원문이 안내한다.

## RTX Spark 노트북에 리눅스 올리기

첫 실험용 배포판은 Canonical의 Ubuntu와 Omarchy다. 원문이 적은 순서는 세 단계다.

1. 하드웨어 호환성 확인. Ubuntu는 [설치 안내](https://ubuntu.com/docs/nvidia-workstation/how-to/rtx-spark){:target="_blank"}의 호환 기기 목록을 본다. Omarchy는 현재 ASUS와 Dell 시스템에서 동작한다.
2. 펌웨어 업데이트. Windows 업데이트에서 제공되는 업데이트를 모두 설치하고 재시작한다. ASUS 노트북은 추가 펌웨어 업데이트가 있다.
3. 리눅스 설치. 부팅 USB를 만들고 배포판별 안내를 따른다. Windows를 남기려면 듀얼 부팅 안내를 본다([Omarchy 듀얼 부팅](https://omarchy.org/manual/dual-boot-install/){:target="_blank"}).

<details class="evidence"><summary>원문 근거</summary><blockquote>"현재 제공되는 기능은 실험 단계이며, 기기와 워크로드에 따라 호환성이 다를 수 있습니다."</blockquote></details>

Canonical 쪽 글은 수위를 더 분명히 적는다. 이미지는 concept image이고 프로덕션용 Ubuntu 릴리스가 아니다. 기존 OS를 보존하고 저장 장치를 건드리기 전에 백업과 복구 수단을 준비하라고 권한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"This concept image is intended for experimentation and evaluation. It is not a production-ready Ubuntu release."</blockquote></details>

Canonical 글에는 원문에 없는 내용이 하나 있다. Nemotron Bolt를 RTX Spark에 맞춘 inference snap으로 배포한다. 모델과 추론 런타임을 한 패키지로 묶은 것이고 설치 명령은 한 줄이다.

```bash
sudo snap install nemotron-3-5-bolt
```

리눅스를 올린 뒤 볼 플레이북으로 원문은 [llama.cpp](https://build.nvidia.com/spark/llama-cpp){:target="_blank"}, [Ollama + Open WebUI](https://build.nvidia.com/spark/open-webui){:target="_blank"}, [명령줄 코딩 에이전트](https://build.nvidia.com/spark/cli-coding-agent){:target="_blank"}, [Unsloth 파인튜닝](https://build.nvidia.com/spark/unsloth){:target="_blank"}, [NVFP4 양자화](https://build.nvidia.com/spark/nvfp4-quantization){:target="_blank"}를 든다. 사용 경험은 NVIDIA 개발자 포럼에 `RTX-Spark-Linux` 태그로 올려 달라고 한다.

## Inkling 2 Mini: 메모리와 실행 조건

원문이 소개한 모델 넷 중 소비자용 하드웨어에서 지금 돌릴 수 있는 것은 Inkling 2 Mini뿐이다. 원문 설명은 한 문단이다. 264억 파라미터의 오픈 웨이트 모델이고 루프형 트랜스포머 구조를 쓰며 3비트 양자화로 16GB VRAM에서 돈다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Unsloth가 최근 출시한 3비트 양자화 기술을 활용하면 16GB의 VRAM만으로도 성공적인 실행이 가능해 NVIDIA RTX Spark 32GB Windows 노트북을 비롯한 소비자용 하드웨어에서도 에이전트를 구동할 수 있습니다."</blockquote></details>

모델 카드 기준 사양은 앞선 글에서 다뤘으니 메모리 판단에 필요한 것만 다시 적는다. 라이선스는 Apache 2.0이고 파라미터는 총 26.4B, 활성 3.4B다. 원본 체크포인트는 약 20GB(NVFP4와 MXFP8 혼합 정밀도)이고 모델 카드가 지원한다고 적은 하드웨어는 DGX Spark 1대와 메모리 32GB 이상 Apple 실리콘이다. 그 밖의 GPU는 VRAM 32GB 이상을 권장한다. 원문의 "16GB"는 이 원본이 아니라 Unsloth 양자화본 이야기다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"The model is distributed as a single checkpoint of about 20GB, in mixed NVFP4 and MXFP8 precisions." / "26.4B, 3.4B active"</blockquote></details>

Unsloth 문서의 하드웨어 요구표(RAM + VRAM 또는 통합 메모리)는 양자화 단계별로 이렇게 적는다.

| 양자화 | 메모리 |
|---|---|
| 1비트 | 9 GB |
| 2비트 | 10-11 GB |
| 3비트 | 13-15 GB |
| 4비트 | 17-18 GB |
| 8비트(무손실) | 24 GB |

Unsloth가 권장하는 양자화는 `UD-Q4_K_XL`(17.6 GB)이다. 원문의 "16GB VRAM"은 3비트 기준이고 권장 4비트는 16GB에 들어가지 않는다. 문서는 이 범위가 출발점일 뿐이고 긴 컨텍스트, 이미지 입력, 다른 앱이 메모리를 더 쓴다고 덧붙인다. 비전 프로젝터 `mmproj-F16.gguf`는 다운로드에 639 MB를 더한다.

llama.cpp로 돌릴 때의 조건도 문서에 있다. 루프 레이어와 expert별 NVFP4 스케일을 지원하는 Unsloth 빌드 또는 llama.cpp 빌드가 필요하다. Unsloth 문서의 내려받기와 서버 실행 명령은 4비트 기준으로 이렇다. 다른 양자화는 저장소의 파일 이름으로 바꾼다. 3비트 파일은 저장소에 `Inkling-2-Mini-UD-Q3_K_XL.gguf`로 올라와 있다.

```bash
pip install -U huggingface_hub
hf download unsloth/Inkling-2-Mini-GGUF \
 Inkling-2-Mini-UD-Q4_K_XL.gguf mmproj-F16.gguf \
 dspark-Inkling-2-Mini-Q8_0.gguf \
 --local-dir Inkling-2-Mini-GGUF
```

```bash
./llama.cpp/llama-server \
 --model Inkling-2-Mini-GGUF/Inkling-2-Mini-UD-Q4_K_XL.gguf \
 --mmproj Inkling-2-Mini-GGUF/mmproj-F16.gguf \
 --model-draft Inkling-2-Mini-GGUF/dspark-Inkling-2-Mini-Q8_0.gguf \
 --spec-type draft-dspark --spec-draft-n-max 2 --n-gpu-layers-draft 99 \
 --temp 1.0 --top-p 1.0 --top-k 0 --min-p 0.0 \
 --host 127.0.0.1 --port 8080
```

에이전트에 물리기 전에 읽어 둘 것은 모델 카드의 한계 절이다. 원문에는 없는 내용이고 앞선 글 8절에서 항목별로 옮겼다. 요지는 둘이다. 긴 추론 루프에 갇힐 수 있으니 출력 토큰과 에이전트 턴에 상한을 두라는 것, 그리고 도구를 쓸 때 확인 없이 파일을 삭제하거나 덮어쓸 수 있다는 것이다. 영어 외 언어는 출력 품질이 낮을 수 있다고 적었는데 한국어에 대한 언급이나 수치는 없다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"We recommend setting limits on output tokens and agent turns." / "It may take destructive actions, such as deleting or overwriting files, without confirmation, and may not report the outcome of its work accurately."</blockquote></details>

모델 카드가 직접 "확인 없이 파일을 지울 수 있다"고 적은 모델이다. 원문이 이 모델과 OpenShell 샌드박스를 한 글에 묶은 것과 맞닿는 대목이다.

## 나머지 모델 셋

- Nemotron 3.5 Decision: NVIDIA의 첫 의사결정 모델. 80억 파라미터 오픈 모델로 요청 분류, 도구 선택, 사람이나 더 큰 모델로의 전달을 맡는다. DGX Spark, DGX Station, RTX PRO 6000에서 vLLM으로 로컬 실행할 수 있다고 한다. 아직 출시 전이다.
- Nemotron 4 Super: Nemotron 4 제품군의 첫 모델. 장시간 코딩 작업과 기업 지식 업무 에이전트용이고 내년 초 출시 예정이다.
- Meta Muse Spark Open: 8,160억 파라미터. NVIDIA 추론 레시피로 DGX Station 1대, DGX Station 2대 또는 DGX Spark 8대에서 vLLM으로 돌릴 수 있다고 한다. 개인 장비 한 대로 돌릴 크기가 아니다.

## 개발 환경 관점의 메모

- 16GB급 GPU에서 Inkling 2 Mini를 시험한다면 3비트(13-15 GB)가 상한이다. 컨텍스트를 길게 잡거나 이미지를 넣으면 넘칠 수 있다. 권장 4비트는 24GB급이나 통합 메모리 장비가 맞다.
- 이 모델을 코딩 에이전트에 연결할 때는 턴 수와 출력 토큰 상한, 쓰기 범위 제한을 먼저 걸어야 한다. 모델 카드가 권한 조치다.
- 한국어 품질은 문서로 확인되지 않는다. 한국어 업무에 쓰려면 직접 평가해야 한다.
- RTX Spark 리눅스는 실험 빌드다. 주력 장비에 올릴 단계가 아니고 Canonical도 기존 OS 보존을 권한다.
- DGX Spark를 4대 넘게 묶을 계획이면 스위치 비용을 처음부터 넣어야 한다.
- Nemotron 3.5 Decision은 라우팅·분류용 8B 모델이라 로컬 라우터 구성에 쓸 만한 후보지만 가중치와 라이선스가 공개된 뒤에 판단할 일이다.

## 참고

- 원문: [NVIDIA, 로컬 AI 시스템에서 오픈소스 모델·에이전트·운영체제의 안전한 실행 지원](https://blogs.nvidia.co.kr/blog/local-ai-openshell-rtx-spark-gtc-dc/){:target="_blank"} (NVIDIA 한국 블로그, 2026-12-03)
- NVIDIA 기술 블로그: [Running Frontier-Class AI Models Across 8 NVIDIA DGX Spark Nodes](https://developer.nvidia.com/blog/running-frontier-class-ai-models-across-8-nvidia-dgx-spark-nodes/){:target="_blank"} (2026-10-22)
- 모델 카드: [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini){:target="_blank"}
- Unsloth 문서: [Inkling 2 Mini](https://unsloth.ai/docs/models/inkling-2-mini){:target="_blank"}, GGUF 저장소 [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF){:target="_blank"}
- Canonical: [Install Ubuntu on NVIDIA RTX Spark](https://ubuntu.com/blog/ubuntu-on-nvidia-rtx-spark){:target="_blank"}, [설치 안내](https://ubuntu.com/docs/nvidia-workstation/how-to/rtx-spark){:target="_blank"}
- NVIDIA 한국 블로그: [Kari Briski 부사장 세션 정리](https://blogs.nvidia.co.kr/blog/gtc-washington-dc-kari-briski-open-models/){:target="_blank"} (Nemotron 3.5 Decision 제공일)
- [NVIDIA OpenShell](https://www.nvidia.com/ko-kr/ai/openshell/){:target="_blank"}, [NVIDIA PAIR](https://www.nvidia.com/ko-kr/ai-on-rtx/personal-ai-router/){:target="_blank"}, [DGX Spark 플레이북](https://build.nvidia.com/spark){:target="_blank"}
