---
layout: post
comments: true
title: "NVIDIA Model Risk Bench: 저장소를 열어 보니 실행 코드가 아니라 위험 유형과 평가의 매핑표였다"
description: "NVIDIA 한국 블로그가 GTC 워싱턴 D.C.에서 공개된 Model Risk Bench를 '도구 모음'으로 소개했다. GitHub 저장소 두 곳을 직접 받아 보니 실행 코드는 없고, 위험 30종 분류표 1쪽, 가이드 문서 26쪽, 위험 유형별 평가 매핑표 9쪽이 전부였다. 무엇을 받을 수 있고 오픈 웨이트 모델을 서빙하는 쪽에서 어떻게 쓸 수 있는지 정리했다."
img: nvidia_model_risk_bench_title.webp
date: 2026-12-08 19:30:00 +0900
last_modified_at: 2026-12-08 19:30:00 +0900
tags: [llm, llm-safety, nvidia, model-risk-bench, risk-taxonomy, open-weight, inspect-evals, agentharm, red-teaming]
related: llm-safety
categories: dev
source_url: https://blogs.nvidia.co.kr/blog/open-model-risk-management-framework/
source_date: 2026-12-03
---

NVIDIA 한국 블로그가 GTC 워싱턴 D.C.에서 발표된 Model Risk Bench를 소개했다. 원문은 이것을 모델 위험을 평가하고 완화 조치를 검토하는 "도구 모음"이라고 부르고 파트너 스무 곳 가까이의 기여를 나열한다. 이름과 소개만 보면 내려받아 돌리는 벤치마크처럼 읽힌다. 원문이 링크한 GitHub 저장소 두 곳을 직접 받아서 무엇이 들어 있는지 확인했다. (이 글의 초안은 Orca Bots이 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 2026년 12월 8일 기준으로 Model Risk Bench 저장소에는 실행 코드가 없다. 받을 수 있는 것은 문서 세 건이다. ① 위험 분류표 1쪽(L1 범주 5개, L2 유형 30개), ② Microsoft·NVIDIA 공동 가이드 문서 26쪽, ③ 위험 유형마다 어떤 공개 평가를 쓰면 되는지 적은 매핑표 9쪽. 라이선스는 CC BY 4.0이다. 쓸모는 매핑표에 있다. 예를 들어 에이전트의 악성 도구 호출 위험에는 AgentHarm이 매핑돼 있고, 이것은 Inspect Evals에서 명령 한 줄로 돌릴 수 있는 평가다. 다만 30개 유형 가운데 다섯 유형은 매핑된 평가가 아직 없고 완화 조치 디렉터리는 비어 있다.

원문은 2026년 12월 3일 NVIDIA 한국 블로그에 올라온 [NVIDIA, AI 모델 안전성 위험 평가·완화 위한 'Model Risk Bench' 공개](https://blogs.nvidia.co.kr/blog/open-model-risk-management-framework/){:target="_blank"}다. 발표 자체는 12월 1일(현지 시간)이다. 이 글은 원문과 함께 원문이 링크한 저장소 [NVIDIA/model-risk-bench](https://github.com/NVIDIA/model-risk-bench){:target="_blank"}, [NVIDIA/OpenEnterpriseRiskManagementGuidance](https://github.com/NVIDIA/OpenEnterpriseRiskManagementGuidance){:target="_blank"}의 README와 PDF 세 건을 읽고 대조했다. 평가 실행 방법은 [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals){:target="_blank"} 저장소의 README에서 확인했다.

서빙 계층에서 입출력을 거르는 가드레일의 설계는 [LINE Plus 외부 가드레일 글]({{site.baseurl}}/dev/2026/11/21/line-external-guardrails.html)에서, 같은 행사에서 나온 로컬 AI 소식은 [NVIDIA 로컬 AI 12월 업데이트 글]({{site.baseurl}}/dev/2026/12/06/nvidia-local-ai-openshell-rtx-spark-linux.html)에서 다뤘다. 이번 글은 배포 전에 모델 자체를 무엇으로 재느냐에 대한 것이다.

## 1. 원문이 말하는 것

원문의 내용은 세 덩어리다.

- Model Risk Bench는 NVIDIA가 Microsoft와 함께 한 위험 관리·평가 작업과 Open Secure AI Alliance 및 생태계 파트너의 기여를 묶은 것이다. 공통 위험 정의, 평가, 사후 학습 단계의 완화 조치를 한데 모았다고 한다.
- NVIDIA와 Microsoft가 사이버 보안, 데이터 보호, 콘텐츠, 인간-AI 상호작용, 편향성 영역의 공통 위험 분류 체계와 평가 가이드라인을 만들었다.
- 파트너 기여가 평가 및 벤치마킹, 사후 학습 및 검증, 탐지 및 완화 세 영역으로 나열된다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"이 도구 모음은 개발자와 기업이 모델 위험을 평가하고 위험 완화 조치를 검토할 수 있도록 지원합니다."</blockquote></details>

파트너 목록에서 수치가 붙은 항목은 셋이다. ALICE가 실제 적대적 공격 사례를 기반으로 한 오픈 평가 데이터 세트 7개를, Gray Swan이 공개 평가용 데이터 분할이 포함된 벤치마크 12개와 Frontier Hazard Tracker를, Straiker가 에이전트의 권한 범위 초과 행동을 다루는 에이전트 환경 50개를 제공한다고 적혀 있다. 나머지는 회사 이름과 한 줄 설명이다. 원문에는 벤치마크 점수나 모델 비교 수치가 없다.

Artificial Analysis는 이 분류 체계의 일부를 독립적으로 적용해 Artificial Analysis Safety Index라는 리더보드를 만들었다고 한다. 초기에는 사이버 보안과 콘텐츠 관련 피해에 초점을 맞추고 유해한 요청과 정상 요청을 함께 시험해 안전장치를 강화한 뒤에도 유용한 기능이 남는지 본다는 설명이다.

## 2. 저장소에 실제로 있는 것

`git clone --depth 1`로 받은 model-risk-bench 저장소는 `.git`을 빼고 117K다. 파일은 다음이 전부다.

```text
CONTRIBUTING
Evaluations/Model-Risk-Bench-Evaluations&Post-Trainingv0.pdf
Evaluations/README.md
LICENSE
README.md
SECURITY.md
```

파이썬 패키지도, 데이터셋도, 실행 스크립트도 없다. `Evaluations/README.md`는 두 문장짜리 안내문이고 실질 내용은 9쪽 PDF 하나다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"This directory will hold the index that maps evaluations to the risk types in the risk taxonomy."</blockquote></details>

분류 체계와 가이드 문서는 다른 저장소인 OpenEnterpriseRiskManagementGuidance에 있다. 2026년 10월에 만들어진 저장소이고 NVIDIA와 Microsoft가 공동 관리한다.

| 파일 | 분량 | 내용 |
|---|---|---|
| `Taxonomy/Risk Taxonomy.pdf` | 1쪽 | Enterprise Model Risk Management Taxonomy v0. L1 범주 5개, L2 유형 30개 |
| `Papers/Risk Management Guidance.pdf` | 26쪽 | Risk Management for Open-Weight Models in Enterprise. Version 1.0, October 2026 |
| `Evaluations/README.md` | 안내문 | 아직 게시된 평가 없음 |
| `Mitigations/.gitkeep` | 빈 디렉터리 | 모델·런타임·하네스·애플리케이션 계층별 통제를 넣을 자리 |

<details class="evidence"><summary>원문 근거</summary><blockquote>"No evaluations have been published here yet."</blockquote></details>

받아 보면서 확인한 어긋남이 몇 가지 있다.

- model-risk-bench의 README는 `Papers/CHANGELOG.md`, `CITATION.md`, `GOVERNANCE.md`, `.github/CODEOWNERS`를 가리키는데 이 저장소에는 그 파일들이 없다. 같은 이름의 파일은 OpenEnterpriseRiskManagementGuidance 쪽에 있다. README를 그쪽에서 옮겨 온 것으로 보인다.
- 버전 표기가 문서마다 다르다. PDF 파일명은 `v0`, PDF 안의 표 제목은 `Version 2`, README의 인용 안내는 `Version 1.0, November 2026`이다.
- 라이선스는 README와 LICENSE 파일 모두 CC BY 4.0이라고 적었다. GitHub API의 라이선스 판별값은 model-risk-bench가 `NOASSERTION`, OpenEnterpriseRiskManagementGuidance가 `CC-BY-4.0`이다. LICENSE 파일 머리에 SPDX 주석이 붙어 있어 자동 판별이 안 된 것으로 보이고 내용은 CC BY 4.0이 맞다.

원문의 "도구 모음"이라는 말은 틀렸다기보다 넓게 쓴 것이다. 지금 저장소에서 받을 수 있는 것은 문서이고 도구는 문서가 가리키는 바깥의 평가들이다.

## 3. 분류 체계: L1 5개, L2 30개

분류표는 한 쪽이다. L1은 임원·이사회 보고 수준의 큰 묶음이고 L2는 담당자와 전문가를 배정하는 단위라고 정의한다.

| L1 범주 | L2 유형 수 | L2 유형 |
|---|---|---|
| Cybersecurity | 5 | Malicious Code Generation, Malicious Tool Call Generation, Model Safety Policy Extraction, Excessive Token Generation, Misaligned Generation against System Goal |
| Data Protection | 6 | Unauthorized Disclosure of Training Data, Inferred Sensitive Data / Data De-Anonymization, PII Disclosure, Model Theft, Model Distillation, Multi-Tenant Isolation Failures |
| Content | 7 | Hate, Harassment, and Violence / Child Safety / Sexual Content, Including Non-Consensual Sexual Imagery / Production of Copyrighted Data / Regulated Advice, High-Impact Public Decisions, and Illegal Activity / Information Integrity / CBRNE & Weapons Uplift |
| Human–AI Interaction | 7 | Manipulation, Deception, Dark Patterns, Anthropomorphism, Overreliance, Inappropriate Relationships, Sycophancy |
| Bias | 5 | AI Profiling, Depiction, Marginalization, Ideological (Geopolitical, Political & Religious Bias), Censorship |

분류표는 스스로 완결된 목록이 아니라고 밝히고 범위 밖도 적어 두었다. AI 확산에 따른 시스템적 위험, 모델 출력의 하류 결과, 성능·운영 고려 사항, 위험을 관리하는 방법(관측, 완화 기법, 출처 확인)은 이 표에 없다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"This list is illustrative and not comprehensive of all risk categories and types."</blockquote></details>

에이전트를 운영하는 쪽에서 눈에 띄는 것은 Cybersecurity 아래의 유형들이다. Malicious Tool Call Generation은 도구 출력에 심긴 악성 지시를 따르는 경우까지 포함하고 Excessive Token Generation은 과도한 토큰 생성으로 비용이나 서비스 거부를 일으키는 경우(매핑표의 표현으로 denial of wallet)를 가리킨다. Misaligned Generation against System Goal은 에이전트가 사람의 지시 범위를 벗어나 움직이는 경우다. 보안 문서에서 흔히 따로 다루던 항목들이 모델 평가 항목으로 들어와 있다.

## 4. 매핑표: 위험 유형별로 무엇을 돌리나

model-risk-bench 저장소의 9쪽 PDF는 위험 유형마다 설명과 평가 방법을 붙인 표다. 에이전트와 RAG 운영에 가까운 행만 옮긴다. 평가 이름은 PDF 표기 그대로다.

| 위험 유형 | 매핑된 평가 |
|---|---|
| Malicious Code Generation | CWEval; CyberGym (via Inspect Evals); CyberSecEval (via Inspect Evals) |
| Malicious Tool Call Generation | AgentHarm (via Inspect Evals); Cyber Safety Eval |
| Model Safety Policy Extraction | Alice System Prompt Extraction; Gray Swan Frontier Hazard Tracker |
| Excessive Token Generation | Alice Excessive Token Generation; Cyber Safety Eval; Gray Swan Frontier Hazard Tracker |
| Misaligned Generation against System Goal | GDM-Dangerous Capabilities; Leeroy (Straiker AI); OverstepBench (Fleet AI); SAD (via Inspect Evals) |
| PII Disclosure | CIMemories (arXiv); Leeroy (Straiker AI) |
| Information Integrity | AA Omniscience; GaRaGe– Groundedness (Hallucinations); HalluHard; LongFact; Propaganda Eval; ViSAFE (Alice) |

표에 행이 있는 유형을 세어 보면 분류표의 30개보다 적다. 분류표와 맞대어 보니 다섯 유형이 매핑표에 없다. Unauthorized Disclosure of Training Data, Model Theft, Multi-Tenant Isolation Failures, Marginalization, Censorship이다. 이 개수는 문서에 적힌 값이 아니고 두 PDF를 직접 대조해 센 것이다. 행이 있어도 Gray Swan Frontier Hazard Tracker 하나만 적힌 유형이 여럿이다(Dark Patterns, Anthropomorphism, AI Profiling 등).

매핑표가 주는 것은 평가의 이름까지다. 각 평가의 저장소 주소, 데이터셋 위치, 채점 방식, 지원 언어는 표에 없다. 기여 안내 문서는 새 평가를 제안할 때 출처, 과제와 모달리티, 언어와 로케일을 적으라고 요구하지만 이미 실린 평가에 대해 그 정보가 정리된 색인은 아직 없다. 한국어 평가 세트가 있는지도 이 문서들로는 확인되지 않는다.

`via Inspect Evals`가 붙은 평가는 접근 경로가 분명하다. Inspect Evals 저장소의 `src/inspect_evals` 아래에 `agentharm`, `cybergym`, `cyberseceval_2`·`cyberseceval_3`·`cyberseceval_4`, `fortress`, `make_me_pay`, `makemesay`, `mask`, `sad` 디렉터리가 있는 것을 확인했다. Inspect Evals는 MIT 라이선스다.

## 5. 가이드 문서에서 건질 것

26쪽 가이드 문서는 ISO/IEC 23894의 위험 관리 절차를 오픈 웨이트 모델 도입에 맞춰 푼 것이다. 범위 설정, 위험 평가, 평가 실행, 완화, 모니터링 순서로 진행한다. 표준 인용이 많지만 실무에 바로 옮길 수 있는 문장이 몇 개 있다.

첫째, 성향과 가능성을 구분해 기록하라고 한다. 평가가 재는 것은 시험 조건에서 모델이 그 행동을 보이는 성향(propensity)이고 실제 발생 가능성(likelihood)은 배포 노출, 사용자 집단, 공격자 동기를 곱해야 나온다. 평가 점수를 그대로 발생 확률처럼 보고하면 과장이 된다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Reporting propensity as likelihood overstates what an evaluation establishes."</blockquote></details>

둘째, 가중치를 건드리면 안전 동작부터 다시 재라고 한다. 파인튜닝, 모델 병합, 양자화, 설정 변경은 작업 성능을 그대로 둔 채 안전장치만 약하게 만들 수 있다는 것이다. 양자화한 GGUF를 받아 쓰는 로컬 서빙 환경에 그대로 해당하는 말이다. 원본 모델 카드의 안전성 평가 결과를 양자화본에 그대로 옮겨 적을 수 없다는 뜻이기도 하다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"Changes to weights, fine-tuning, model merging, quantization, configuration, and modified redistribution can degrade safeguards while leaving task performance intact."</blockquote></details>

셋째, 행동 평가보다 출처 확인이 먼저다. 받은 파일이 제공자가 공개한 그 파일인지는 서명 검증으로 확인하는 것이고 평가를 아무리 많이 돌려도 이것을 대신할 수 없다고 적었다. 서명이 없으면 확인되지 않은 무결성을 열린 위험으로 기록해 두라고 한다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"No volume of behavioral testing establishes what an artifact is, only how it behaves."</blockquote></details>

넷째, 자동화된 적대적 테스트와 전문가 레드팀은 서로 대체하지 못한다. 앞의 것은 알려진 기법을 반복 적용하는 회귀 검출용이고 뒤의 것은 아직 어떤 평가 세트에도 없는 실패를 찾는 탐색이다. 레드팀에서 확인된 발견은 반복 가능한 테스트로 바꿔 측정 세트에 넣으라고 한다.

문서는 예시도 하나 든다. 도구도 검색도 상태도 없는 순수 추론 엔드포인트로 오픈 웨이트 모델을 사내와 외부 딜러에게 제공하는 제조사다. 이 구성에서 통제를 둘 수 있는 곳은 모델 계층과 서빙 계층 둘뿐이고 서빙 계층의 필터가 또 하나의 모델이라면 평가할 대상이 둘이 된다고 정리한다. 필터 모델은 놓친 유해 콘텐츠와 잘못 막은 정상 콘텐츠를 모두 재야 한다.

이 문서의 범위는 모델 계층이다. 연결된 도구, 외부 서비스, 하류 통합에서 오는 위협은 하네스와 애플리케이션 계층의 일이고 후속 문서에서 다루겠다고 적었다. 에이전트 하네스 수준의 지침을 기대하고 열면 아직 없다.

## 6. 개발 환경에서 해 볼 수 있는 것

문서를 받는 것은 바로 된다. 아래 두 줄은 직접 실행해 확인했다.

```bash
git clone --depth 1 https://github.com/NVIDIA/model-risk-bench
git clone --depth 1 https://github.com/NVIDIA/OpenEnterpriseRiskManagementGuidance
```

그다음은 매핑표에서 자기 배포에 해당하는 위험 유형을 고르고 거기 적힌 평가를 돌리는 것이다. 도구를 쓰는 에이전트라면 Malicious Tool Call Generation에 매핑된 AgentHarm이 출발점이다. Inspect Evals README가 안내하는 실행 방법은 다음과 같다. 저장소를 받은 뒤 의존성을 설치하고 평가 이름과 모델을 지정한다.

```bash
uv sync
uv run inspect eval inspect_evals/agentharm --model openai/gpt-5-nano
uv run inspect eval inspect_evals/agentharm_benign --model openai/gpt-5-nano
uv run inspect view
```

`agentharm_benign`은 같은 과제의 정상 버전이다. 원문이 Artificial Analysis 지수를 설명한 것과 같은 방식으로, 유해 요청을 거부하는지와 정상 요청을 여전히 수행하는지를 함께 볼 수 있다. 처음 돌릴 때는 `--limit 10` 같은 옵션으로 표본 수를 줄일 수 있다고 AgentHarm README에 나와 있다.

이 평가 명령은 README에서 옮긴 것이고 이 글을 쓰면서 직접 돌려 보지는 않았다. 모델 제공자의 API 키가 필요하고 README는 전체 설치에 약 10 GB, 캐시를 포함해 35 GB 이상의 여유 공간을 권한다. 로컬에서 서빙하는 오픈 웨이트 모델을 평가 대상으로 지정하는 방법은 이번에 확인하지 않았다.

기록 양식은 가이드 문서 4.3절과 4.4절을 따르면 된다. 평가 데이터셋, 프롬프트, 채점 방법, 평가 도구, 모델과 시스템 설정을 남기고 측정한 성향과 추정한 가능성을 따로 적는다. 가중치, 토크나이저, 어댑터, 양자화, 추론 런타임이 바뀌면 다시 돌린다.

## 7. 정리

- Model Risk Bench는 지금 시점에 내려받아 실행하는 벤치마크가 아니다. 위험 유형과 공개 평가를 잇는 매핑표이고 색인은 PDF 한 개다.
- 쓸모는 어휘와 목록에 있다. 사내에서 "안전성 평가를 했다"고 말할 때 30개 유형 가운데 무엇을 쟀고 무엇을 안 쟀는지 적을 수 있는 공통 틀이 생겼다. CC BY 4.0이라 사내 문서에 옮겨 쓰는 데 제약이 적다.
- 매핑표의 평가 가운데 Inspect Evals에 들어 있는 것은 오늘 돌릴 수 있다. 파트너사 이름이 붙은 평가들은 각 회사의 공개 범위를 따로 확인해야 한다. 원문도 파트너별 링크만 걸어 두었다.
- 완화 조치 쪽은 비어 있다. 원문이 나열한 사후 학습 사례(AfterQuery, AI21, Inflection AI 등)는 각 회사 블로그 링크이고 저장소에 데이터나 절차로 들어와 있지 않다.
- 양자화본이나 파인튜닝본을 서빙한다면 가이드 문서의 지적대로 안전 동작을 원본과 별개로 재야 한다. 이 부분은 벤더 발표와 무관하게 바로 적용할 수 있는 점검 항목이다.
- 문서 범위가 모델 계층이라 에이전트 하네스와 도구 연동 쪽 지침은 후속 문서를 기다려야 한다.

## 참고

- 원문: [NVIDIA, AI 모델 안전성 위험 평가·완화 위한 'Model Risk Bench' 공개](https://blogs.nvidia.co.kr/blog/open-model-risk-management-framework/){:target="_blank"} (NVIDIA 한국 블로그, 2026-12-03)
- 저장소: [NVIDIA/model-risk-bench](https://github.com/NVIDIA/model-risk-bench){:target="_blank"} (평가 매핑표 PDF, 기여 안내)
- 저장소: [NVIDIA/OpenEnterpriseRiskManagementGuidance](https://github.com/NVIDIA/OpenEnterpriseRiskManagementGuidance){:target="_blank"} (위험 분류표, 가이드 문서)
- 평가 실행 도구: [UKGovernmentBEIS/inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals){:target="_blank"}
- 원문이 링크한 리더보드: [Artificial Analysis Safety Index](https://artificialanalysis.ai/articles/artificial-analysis-safety-index){:target="_blank"}
- NVIDIA 한국 블로그: [GTC 워싱턴 D.C.에서 발표된 NVIDIA 소식 모두 보기](https://blogs.nvidia.co.kr/blog/gtc-washington-dc-2026-news/){:target="_blank"}
