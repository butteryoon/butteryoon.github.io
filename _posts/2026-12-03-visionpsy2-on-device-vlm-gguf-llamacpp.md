---
layout: post
comments: true
title: "1B 미만 온디바이스 VLM VisionPsy2: GGUF 고르는 법과 llama.cpp 실행 설정"
description: "Tether AI Research가 850M·490M 파라미터 비전-언어 모델 VisionPsy2를 Apache 2.0으로 공개했다. safetensors와 GGUF 가중치가 함께 나왔고 llama.cpp와 QVAC SDK에서 돈다. 스마트폰 실측 수치, 양자화 파일별 크기와 점수 손실, llama.cpp에서 빠뜨리면 답이 비는 설정, 490M 모델이 한글 토큰을 잘라 낸 점을 원문과 모델 카드 기준으로 정리한다."
img: visionpsy2-on-device-vlm-gguf_title.webp
date: 2026-12-03 19:00:00 +0900
last_modified_at: 2026-12-03 19:00:00 +0900
tags: [llm, llm-serving, vlm, on-device, gguf, llama-cpp, visionpsy2, qwen, pruning, open-models]
related: llm-serving
categories: dev
source_url: https://huggingface.co/blog/qvac/visionpsy2-blog
source_date: 2026-12-03
---

Tether AI Research가 1B 파라미터 미만의 온디바이스 비전-언어 모델(VLM) VisionPsy2를 공개했다. 모델은 약 850M짜리 VisionPsy2-850M과 그것을 깎아 만든 약 490M짜리 VisionPsy2-490M 두 개다. 이 글에서 볼 것은 세 가지다. 지금 내려받을 수 있는 파일이 무엇이고 어느 양자화를 고르면 되는지, llama.cpp로 돌릴 때 어떤 설정을 빠뜨리면 안 되는지, 그리고 한국어로 쓸 수 있는지다. (이 글의 초안은 Orca Bots 가 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 두 모델 모두 Apache 2.0이고 safetensors와 GGUF 가중치가 공개됐다. 원문은 VisionPsy2-850M이 26개 멀티모달 벤치마크 평균 69.30으로 4B 미만 VLM 가운데 가장 높다고 밝힌다(자체 평가). GGUF 모델 카드가 권하는 조합은 `q4_k_m-imat` 언어 모델 파일과 Q8 mmproj이고 합계는 850M이 약 578 MB, 490M이 약 358 MB다. llama.cpp는 Qwen3.5를 지원하는 빌드가 필요하고 non-thinking 모드로 돌려야 한다. 490M은 어휘에서 한글을 포함한 비라틴 토큰을 잘라 냈고 모델 카드에 Primarily English로 적혀 있다. 한국어 성능 수치는 원문과 모델 카드 어디에도 없다.

원문은 2026년 12월 3일 Hugging Face 블로그에 qvac 조직 이름으로 올라온 [VisionPsy2: Pushing the Sub-1B Frontier for On-Device VLMs](https://huggingface.co/blog/qvac/visionpsy2-blog){:target="_blank"}이다. 이 글은 원문과 함께 모델 카드 세 건([VisionPsy2-850M](https://huggingface.co/qvac/VisionPsy2-850M){:target="_blank"}, [VisionPsy2-850M-GGUF](https://huggingface.co/qvac/VisionPsy2-850M-GGUF){:target="_blank"}, [VisionPsy2-490M-GGUF](https://huggingface.co/qvac/VisionPsy2-490M-GGUF){:target="_blank"})과 [GitHub 저장소](https://github.com/tether-ai-research/qvac-visionpsy2){:target="_blank"}의 README를 읽고 썼다. 모델을 내려받아 돌려 보지는 않았다. 아래 명령과 수치는 모두 원문과 모델 카드, 저장소 README에 적힌 것이고 개발 환경에서 재현한 결과가 아니다. 원문에는 그림이 네 장 있는데 본문 문장과 표에 적힌 수치만 옮겼다.

## 무엇이 공개됐나

원문이 정리한 공개물은 네 가지다.

- VisionPsy2-850M: 품질 중심의 약 850M 모델. Qwen3.5-0.8B 구조를 그대로 두고 후속 학습만 했다.
- VisionPsy2-490M: Qwen3.5-0.8B를 깊이 가지치기, MLP 폭 가지치기, 어휘 축소로 줄인 약 490M 모델.
- GGUF 가중치: llama.cpp와 QVAC SDK용 양자화 빌드. 저장소는 VisionPsy2-850M-GGUF와 VisionPsy2-490M-GGUF다.
- GitHub 저장소 tether-ai-research/qvac-visionpsy2: Transformers, vLLM, llama.cpp, QVAC SDK용 배포 스크립트.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Both models are released under Apache 2.0 with open weights in safetensors and GGUF for research and educational purposes."</blockquote></details>

라이선스는 Apache 2.0인데 원문과 모델 카드의 Intended Use 절은 연구·교육 목적의 공개라고 적는다. 안전이 걸린 의료 진단이나 고위험 법률 자동화에 사람 검증 없이 쓰는 용도는 의도하지 않는다고 Limitations 절에 적혀 있다.

GitHub 저장소는 Apache 2.0으로 공개돼 있고 최상위에 `hf-inference/`, `vllm-inference/`, `llama-cpp-inference/`, `eval/` 디렉터리가 있다. README의 요구 사항 표는 런타임별로 시험한 버전을 적는다. Transformers는 `transformers>=5.9`, vLLM은 `vllm==0.25.1`, llama.cpp는 업스트림 `b11938`, QVAC SDK는 `@qvac/sdk@0.24.0`이다. `llama-cpp-inference/scripts/`의 `build.sh`는 고정한 태그의 llama.cpp를 받아 빌드하고 `download.sh`와 `infer.sh`가 GGUF 내려받기와 추론을 맡는다고 README에 적혀 있다.

두 모델의 사양은 원문 표 기준으로 이렇다.

| 항목 | VisionPsy2-850M | VisionPsy2-490M |
| :---- | :---- | :---- |
| 파라미터 | 약 850M | 약 490M |
| 언어 백본 | Qwen3.5 백본 | Qwen3.5를 깊이·폭 가지치기하고 어휘를 줄인 것 |
| 컨텍스트 길이 | 131,072 토큰 | 131,072 토큰 |

## 벤치마크 수치와 읽는 법

원문은 26개 벤치마크를 네 영역으로 묶어 0~100 척도의 정규화 점수를 낸다.

| 영역 | VisionPsy2-850M | VisionPsy2-490M | Qwen3.5-2B | Qwen3.5-0.8B |
| :---- | :---: | :---: | :---: | :---: |
| 문서 이해·OCR | 77.8 | 68.1 | 77.3 | 70.1 |
| 시각 인지 | 67.5 | 61.5 | 66.3 | 57.8 |
| 추론·지식 | 63.6 | 51.9 | 64.3 | 51.0 |
| 지시 이행·신뢰성 | 73.2 | 67.6 | 70.4 | 62.7 |
| 전체 평균 | 69.30 | 60.98 | 69.25 | 59.70 |

850M은 전체 평균에서 Qwen3.5-2B를 0.05점 앞선다. 영역별로 보면 추론·지식은 Qwen3.5-2B가 더 높다. 490M은 가지치기 전 원본인 Qwen3.5-0.8B보다 전체 평균이 높지만 문서 이해·OCR 영역은 원본(70.1)보다 낮은 68.1이다. 문서 파싱이 목적이면 490M보다 850M을 먼저 봐야 한다는 뜻이다.

이 수치를 받아들일 때 조건이 붙는다. 원문 각주에 따르면 모든 모델을 같은 하네스와 프롬프트로 자체 평가했고 non-thinking 모드였다. 서술형 문항은 Qwen3.6-27B가 채점했다. 제3자가 재현한 결과는 아니다.

## 스마트폰 실측

원문은 Pixel 11 Pro, Galaxy S26+, iPhone 17에서 llama.cpp 런타임으로 측정했다고 적는다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Tests were conducted using standardized llama.cpp runtime engines at two input resolutions, 512x512 and 2048x1024."</blockquote></details>

| 모델 | 파라미터 | TTFT (iPhone 17) | TTFT (Galaxy S26+) | 최대 RSS (512) | 최대 RSS (2048) | 디코드 속도 (Galaxy) |
| :---- | :---: | :---: | :---: | :---: | :---: | :---: |
| VisionPsy2-490M | 0.49B | 0.17 s | 1.86 s | 776 MiB | 998 MiB | 120.5 tok/s |
| VisionPsy2-850M | 0.85B | 0.22 s | 2.08 s | 1,209 MiB | 1,429 MiB | 74.9 tok/s |
| InternVL3.5-1B | 1.06B | 2.03 s | 27.22 s | 1,981 MiB | 1,996 MiB | 41.6 tok/s |
| Qwen3.5-2B | 2.02B | 0.53 s | 5.93 s | 2,685 MiB | 3,001 MiB | 36.5 tok/s |
| Gemma4-E2B-it | 2.30B | 0.47 s | 4.04 s | 4,753 MiB | 5,237 MiB | 21.0 tok/s |

각주가 밝힌 측정 조건은 Galaxy S26+, 모든 모델 llama.cpp Q4_0 GGUF, 512×512 이미지 한 장이다. 응답 시간은 첫 토큰까지의 시간에 출력 128토큰의 디코드 시간을 더한 값이고 메모리는 최대 RSS다. 측정에 쓴 Q4_0은 GGUF 모델 카드에서는 배포용으로 권하지 않는 레거시 포맷이다. 모델 카드는 Q4_0을 모델 간 지연 시간 비교용으로만 남겼다고 적는다.

## 어느 GGUF 파일을 받을까

GGUF 모델 카드는 양자화 단계별로 파일 크기와 BF16 대비 평균 점수 변화를 표로 준다. 양자화 표기는 언어 모델 가중치에만 해당하고 비전 인코더와 프로젝터(mmproj)는 모든 변형이 같은 Q8_0 파일(약 114 MB)을 쓴다. 실행에는 언어 모델 파일과 mmproj 파일이 둘 다 필요하다.

VisionPsy2-850M-GGUF에서 고를 만한 것만 옮기면 이렇다. 합계는 언어 모델과 mmproj를 더한 크기다.

| 파일 | 합계 | BF16 대비 평균 | 모델 카드의 권장 용도 |
| :---- | :---: | :---: | :---- |
| `VisionPsy2-850M-q8_0.gguf` | 926 MB | +0.02 | 최고 품질, 사실상 무손실 |
| `VisionPsy2-850M-q5_k_m-imat.gguf` | 692 MB | −0.07 | 5비트 권장 |
| `VisionPsy2-850M-q4_k_m-imat.gguf` | 578 MB | −0.36 | 대부분의 사용자에게 권장 |
| `VisionPsy2-850M-q4_0.gguf` | 615 MB | −1.50 | 레거시, 지연 시간 비교용 |

850M에서는 IQ4_XS와 IQ4_NL이 Q4_K_M-imat보다 파일이 크고 평균도 낮아서 모델 카드가 권하지 않는다. 490M은 사정이 조금 다르다. 권장 조합은 `VisionPsy2-490M-q4_k_m-imat.gguf`와 `mmproj-VisionPsy2-490M-q8.gguf`로 합계 약 358 MB이고 BF16 대비 −0.41이다. 약 63 MB를 더 쓸 수 있으면 `VisionPsy2-490M-q5_k_m-imat.gguf`(합계 약 421 MB)가 +0.03으로 손실이 없다고 적혀 있다. 두 모델 모두 imatrix 없는 Q5_K_M보다 `-imat` 빌드를 고르라는 것이 모델 카드의 권고다.

## llama.cpp로 돌릴 때의 설정

아래는 VisionPsy2-850M-GGUF 모델 카드의 Usage 절을 그대로 옮긴 것이다. 내려받기부터 한다.

```bash
hf download qvac/VisionPsy2-850M-GGUF \
  VisionPsy2-850M-q4_k_m-imat.gguf \
  mmproj-VisionPsy2-850M-q8.gguf \
  --local-dir VisionPsy2-850M-GGUF
```

이미지 한 장을 CLI로 물어보는 명령이다. CPU만 쓸 때는 `-ngl 0`으로 바꾸라고 적혀 있다.

```bash
llama-mtmd-cli \
  -m VisionPsy2-850M-GGUF/VisionPsy2-850M-q4_k_m-imat.gguf \
  --mmproj VisionPsy2-850M-GGUF/mmproj-VisionPsy2-850M-q8.gguf \
  --image image.jpg \
  -p "Describe this image." \
  -n 256 -c 131072 --temp 0 --jinja -ngl 99 \
  --image-min-tokens 64 --image-max-tokens 16384
```

OpenAI 호환 서버로 띄우는 명령이다.

```bash
llama-server \
  -m VisionPsy2-850M-GGUF/VisionPsy2-850M-q4_k_m-imat.gguf \
  --mmproj VisionPsy2-850M-GGUF/mmproj-VisionPsy2-850M-q8.gguf \
  -c 131072 -ngl 99 --jinja \
  --image-min-tokens 64 --image-max-tokens 16384 \
  --chat-template-kwargs '{"enable_thinking":false}' \
  --port 8080
```

모델 카드가 짚는 주의점은 세 가지다.

- llama.cpp는 Qwen3.5를 지원하는 빌드여야 한다. 저장소 README가 적은 시험 버전은 업스트림 `b11938`이다. 모델 카드는 llama.cpp 아키텍처 이름을 언어 모델 `qwen35`, mmproj `qwen3vl_merger`로 적는다.
- `llama-mtmd-cli`에는 `--jinja`를 줘야 한다. 주지 않으면 GGUF에 들어 있는 채팅 템플릿 대신 범용 템플릿으로 떨어진다.
- `llama-server`에는 `--chat-template-kwargs '{"enable_thinking":false}'`를 줘야 한다. 주지 않으면 답이 `reasoning_content`로 들어가고 `content`가 빈다. 에이전트가 OpenAI 호환 엔드포인트의 `content`만 읽는 구성이면 빈 응답으로 보인다.

생성 설정의 기본 권장은 temperature 0의 greedy이고 모델 카드의 벤치마크 수치도 이 설정으로 쟀다. QVAC SDK로 돌릴 때는 SDK 기본값이 평가 설정과 달라서 맞춰 줘야 한다고 모델 카드가 적는다. 예를 들어 컨텍스트 크기의 SDK 기본값은 1024이고 thinking은 SDK 기본값이 켜짐이라 `reasoning_budget: 0`으로 꺼야 한다. 모델 카드는 @qvac/sdk 0.24.0에서 시험했다고 밝힌다.

Transformers로 쓸 때는 원문의 빠른 시작 코드가 `AutoModelForImageTextToText`와 `AutoProcessor`를 쓰고 `apply_chat_template`에 `enable_thinking=False`를 넘긴다. 850M 모델 카드는 사용자 메시지에서 이미지를 텍스트보다 앞에 두라고 덧붙인다.

## 에이전트에 붙여 볼 자리

이 절은 원문에 없는 내용이고 직접 실행해 확인한 단계가 아니다. 위 `llama-server` 명령은 OpenAI 호환 엔드포인트를 연다고 모델 카드에 적혀 있으므로, 에이전트 쪽에서는 스크린샷이나 문서 이미지를 로컬 엔드포인트로 보내 텍스트로 바꿔 받는 도구로 묶는 구성을 생각할 수 있다. 실제로 붙이기 전에 확인할 것은 두 가지다. Qwen3.5를 지원하는 llama.cpp 빌드가 준비됐는지, 그리고 응답의 `content`가 비지 않는지다. 뒤쪽은 위에서 본 `enable_thinking` 설정과 바로 이어진다. 개발 환경에서 돌려 본 결과가 생기면 별도 글로 적는다.

## 490M은 어떻게 줄였나, 그리고 한국어

VisionPsy2-490M은 처음부터 학습한 모델이 아니라 Qwen3.5-0.8B를 세 단계로 압축한 뒤 증류로 복구한 모델이다.

- 깊이 가지치기: 원문이 2-Sign Test라고 부르는 기준으로 지워도 되는 층을 고른다. 한 층의 갱신이 직전 층의 갱신을 되돌리는지, 잔차 스트림에 쌓인 정보를 상쇄하는지를 코사인 부호로 본다. 보정은 2,000개 샘플에 대한 순전파 한 번으로 끝나고 그래디언트 계산이 없다. 24L → 20L → 18L → 16L로 단계마다 복구하며 줄였다.
- 폭 가지치기: 피드포워드 MLP의 중간 차원만 줄이고 어텐션은 건드리지 않았다. 원문은 MLP 블록이 디코더 파라미터의 약 53%를 차지한다고 적는다.
- 어휘 축소: 토큰을 유니코드 문자 체계로 분류해 비라틴 토큰을 지우고 임베딩 행렬을 다시 만들었다.

한국어 사용자에게 중요한 것은 세 번째다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"We retain all special/added tokens, byte fragments, numerical digits, punctuation, whitespace, emoji, ASCII English, and Latin-extended tokens, while pruning pure non-Latin tokens (CJK, Arabic, Cyrillic, Devanagari, Hangul, etc.) not needed for our targeted edge VLM deployment."</blockquote></details>

<details class="evidence"><summary>원문 근거</summary><blockquote>"This surgery safely shrinks the model from 594M down to 490M parameters with no measurable degradation on English visual reasoning benchmarks."</blockquote></details>

지워진 목록에 Hangul이 명시돼 있다. 성능 저하가 없다는 문장도 영어 벤치마크에 한정한 것이다. 490M GGUF 모델 카드는 어휘 크기를 원본 248,320에서 144,256으로 적고 언어를 Primarily English로 적는다.

<details class="evidence"><summary>원문 근거 (VisionPsy2-490M-GGUF 모델 카드)</summary><blockquote>"Primarily English; other languages are not officially supported yet."</blockquote></details>

850M은 다르다. 850M GGUF 모델 카드는 언어 항목을 "Multilingual (full Qwen3.5 vocabulary, including non-Latin scripts)"로 적는다. 다만 한국어 벤치마크 수치는 원문에도 모델 카드에도 없다. 정리하면 한글 문서나 한국어 질의를 다룰 계획이면 490M은 후보에서 빼고 850M을 직접 시험해 봐야 한다. 850M이 한국어를 어느 정도 하는지는 공개된 자료로는 알 수 없다.

## 정리

- 받을 파일: 850M은 `VisionPsy2-850M-q4_k_m-imat.gguf`와 `mmproj-VisionPsy2-850M-q8.gguf`(합계 약 578 MB). 여유가 있으면 Q8_0(합계 926 MB)이 사실상 무손실이다.
- 빠뜨리면 안 되는 설정: Qwen3.5 지원 llama.cpp 빌드(저장소 기준 `b11938`), CLI의 `--jinja`, 서버의 `enable_thinking` 끄기.
- 수치의 성격: 벤치마크와 스마트폰 측정 모두 공개 주체의 자체 평가다. 스마트폰 측정은 Q4_0 기준이라 권장 빌드인 Q4_K_M-imat의 지연 시간은 표에 없다.
- 한국어: 490M은 한글 토큰을 잘라 냈다. 850M은 Qwen3.5 전체 어휘를 유지하지만 한국어 성능 수치가 없다.
- 용도: 라이선스는 Apache 2.0이고 공개 목적은 연구·교육으로 적혀 있다.

## 참고

- 원문: [VisionPsy2: Pushing the Sub-1B Frontier for On-Device VLMs](https://huggingface.co/blog/qvac/visionpsy2-blog){:target="_blank"} (Hugging Face 블로그, qvac, 2026-12-03)
- 모델 카드: [qvac/VisionPsy2-850M](https://huggingface.co/qvac/VisionPsy2-850M){:target="_blank"}
- 모델 카드: [qvac/VisionPsy2-850M-GGUF](https://huggingface.co/qvac/VisionPsy2-850M-GGUF){:target="_blank"}
- 모델 카드: [qvac/VisionPsy2-490M-GGUF](https://huggingface.co/qvac/VisionPsy2-490M-GGUF){:target="_blank"}
- 저장소: [tether-ai-research/qvac-visionpsy2](https://github.com/tether-ai-research/qvac-visionpsy2){:target="_blank"}
- 기반 모델: [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B){:target="_blank"}
- [llama.cpp](https://github.com/ggml-org/llama.cpp){:target="_blank"}
