---
layout: post
comments: true
title: "LINE Plus 유사 텍스트 필터: OpenSearch MinHash 검색, Jaccard 재순위화, k-NN 분류 설정 정리"
description: "LINE Plus가 콘텐츠 모더레이션에 넣은 유사 텍스트 필터를 정리한다. 모델 학습 없이 과거 검수 결과를 재사용하는 구조이고, OpenSearch min_hash 토큰 필터 설정, scripted similarity 우회식, 정확한 Jaccard 재순위화, k-NN 정책 분류, 반복 패턴을 반영한 가중 Jaccard 함수까지 원문에 공개된 설정과 수치를 기준으로 적는다."
img: line-similar-text-filter_title.webp
date: 2026-12-01 18:30:00 +0900
last_modified_at: 2026-12-01 18:30:00 +0900
tags: [llm-safety, line, content-moderation, opensearch, minhash, jaccard, knn, guardrails]
related: llm-safety
categories: dev
source_url: https://techblog.lycorp.co.jp/ko/similar-text-filter-minhash-knn
source_date: 2026-11-30
---

LINE Plus가 콘텐츠 모더레이션 시스템에 넣은 '유사 텍스트 필터'의 구현 기록을 공개했다. 이미 사람이 검수한 텍스트와 거의 같은 텍스트가 다시 들어오면 과거 판정을 그대로 적용해 수동 검수량을 줄이는 컴포넌트다. 모델을 학습하지 않고 OpenSearch의 MinHash 토큰 필터와 Jaccard 유사도 계산, k-NN 투표만으로 구성했고 인덱스 설정과 유사도 함수 코드가 원문에 그대로 실려 있다. 이 글은 원문을 요약한 것이고 개발 환경에서 직접 돌려 보지는 않았다. (이 글의 초안은 Orca Bots 가 작성했고, Claude가 검수 후 발행했다.)

<!--more-->

> **TL;DR:** 구조는 세 단계다. OpenSearch `min_hash` 토큰 필터로 근사 유사도 0.5 이상인 후보를 최대 30개 찾고, 그 후보에 대해 토큰 bigram 집합의 정확한 Jaccard 유사도를 다시 계산해 순위를 매기고, 임계값을 넘는 상위 k개 사례의 유사도를 정책별로 합산해 분류한다. 설정은 bigram shingle, `hash_count` 40, `bucket_count` 1이다. 유사도 0.7 기준 정답셋에서 R@30과 Hit@30이 각각 95%, 99% 이상이었다(데이터셋이 작은 B 국가 제외). 10자 미만 텍스트로 범위를 넓힌 뒤에는 같은 패턴의 반복 횟수를 반영하도록 재순위화 단계의 함수를 가중 Jaccard로 바꿨다.

원문은 2026년 11월 30일 LINE 기술 블로그의 [수동 모니터링을 줄이는 유사 텍스트 필터: MinHash 기반 검색부터 k-NN 분류까지](https://techblog.lycorp.co.jp/ko/similar-text-filter-minhash-knn){:target="_blank"}이고 저자는 LINE Plus ML 엔지니어 박희웅이다.

## 문제와 유사도의 정의

기존에는 완전히 일치하는 문자열에만 같은 모니터링 정책을 적용했다. 이 로직을 표기나 표현이 조금 다른 '거의 중복' 텍스트까지 넓히는 것이 목표였다. 원문은 분류를 요청받은 콘텐츠를 입력 질의 텍스트, 비교 대상인 과거 수동 검수 사례를 레퍼런스 케이스, 그 저장소를 레퍼런스 데이터베이스라고 부른다. 비슷한 사례가 없으면 필터는 판단하지 않고 다음 단계로 넘긴다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"유사 텍스트 필터는 입력 질의 텍스트에 대해 레퍼런스 데이터베이스로부터 비슷한 텍스트를 검색하고, 만약 유사한 것이 발견되면 기존 선례를 기반으로 분류하며, 그렇지 않으면 정책 판단을 보류하고 후속 필터링 컴포넌트 또는 수동 검수자에게 이관하게 됩니다."</blockquote></details>

유사도는 두 문자열이 표면적으로 겹치는 비율로 정의했다. 텍스트를 단어 단위로 토큰화하고 토큰 n-gram 집합 A, B의 Jaccard 지수 J(A,B)=|A∩B|/|A∪B|를 쓴다. 의미는 비슷한데 표현이 전혀 다른 경우는 이 정의에서 유사하지 않은 것으로 본다.

임베딩 벡터 유사도 대신 이 방식을 고른 이유로 원문은 세 가지를 든다.

- 임계값을 정하기 쉽다. 겹치는 단어 비율은 실무자가 도메인 지식으로 타당한 수준을 정할 수 있다.
- 플랫폼에 이미 신경망 기반 분류 모델이 들어가 있어서 임베딩 유사도 방식은 그 모델들과 역할과 처리 범위가 겹칠 수 있다.
- 밀집 벡터 방식은 들어오는 텍스트마다 신경망 인코더를 거쳐야 하지만 단어 집합 유사도는 역색인으로 빠르게 걸러낼 수 있다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"임베딩 유사도는 적용하고자 하는 타깃 도메인 데이터셋에 대해 모델을 튜닝하거나 평가하지 않았을 때 임계값을 정하기 어려운 반면, 표면적으로 일치하는 단어 비율은 개념적으로 이해하기 쉬워 실무자들이 도메인 지식을 바탕으로 타당한 수준을 설정하는 것이 가능합니다."</blockquote></details>

## 1단계: OpenSearch MinHash로 후보 검색

1차 검색에는 OpenSearch의 MinHash 토큰 필터를 썼다. MinHash는 문서를 shingle(연속된 토큰 n-gram) 집합으로 바꾸고 서로 다른 k개의 해시 함수 각각에 대해 최솟값을 뽑아 k차원 시그니처로 문서를 표현한 뒤, 두 시그니처에서 값이 일치하는 비율을 근사 유사도로 쓰는 방법이다.

원문이 공개한 분석(analysis) 설정은 다음과 같다. 주석은 원문의 것이다.

```
{ // analysis
  "filter": {
    "my_shingle_filter": {
      "type": "shingle",
      "min_shingle_size": 2, // exclude unigram shingles
      "max_shingle_size": 2, // exclude from trigram shingles
      "output_unigrams": false
    },
    "my_minhash_filter": {
      "type": "min_hash",
      "hash_count": 40, // the number of minhash values
      "bucket_count": 1,
      "bucketCount": 1, // workaround for bug
      "with_rotation": false // false is default if bucket_count is 1
    }
  },
  "analyzer": {
    "my_analyzer": {
      "char_filter": ["icu_normalizer"],
      "tokenizer": "icu_tokenizer",
      "filter": [
        "my_shingle_filter",
        "my_minhash_filter"
      ]
    }
  }
}
```

설정마다 원문이 붙인 설명을 옮기면 이렇다.

- shingle은 bigram으로 고정했다. `output_unigrams`는 기본값이 true라서 false로 명시해야 unigram이 나오지 않는다. 이렇게 하면 토큰이 하나뿐인 텍스트는 비교 대상에서 빠지고 그런 짧은 텍스트는 기존 완전 매칭 필터가 맡는다. 빈 shingle 셋을 피하고 싶으면 `output_unigrams_if_no_shingles`를 true로 두는 대안이 있다.
- `bucket_count`는 1로 뒀다. [공식 가이드 문서](https://www.elastic.co/docs/reference/text-analysis/analysis-minhash-tokenfilter){:target="_blank"}는 해시 함수 하나에서 버킷화로 여러 해시값을 얻는 방식을 권하지만 문서가 짧아 shingle이 적으면 빈 버킷이 많이 생겨 근사 오차가 커진다는 것이 이유다.
- 버킷이 하나면 시그니처 길이는 `hash_count`가 된다. 40으로 두면 근사 유사도를 2.5% 간격으로 계산할 수 있다.
- 예전 버전 OpenSearch에는 `bucket_count` 파라미터가 동작하지 않는 [버그](https://github.com/opensearch-project/OpenSearch/issues/15183){:target="_blank"}가 있어서 `bucketCount`라는 이름으로도 값을 넘긴다.
- 일본, 태국, 대만 등 다국어 텍스트를 다루려고 [ICU 플러그인](https://docs.opensearch.org/latest/analyzers/language-analyzers/icu/){:target="_blank"}으로 문자 정규화와 토큰화를 한다.

시그니처 배열의 일치율을 점수로 주는 기능은 기본 제공되지 않아서 scripted similarity로 직접 정의했다.

```
{ // similarity
  "default": {"type": "boolean"},
  "overlap": {
    "type": "scripted",
    "script": {
      // a workaround formula to compute the proportion of the same hashes
      "source": "return doc.freq * field.docCount / field.sumTotalTermFreq;"
    }
  }
}
```

원래는 배열의 같은 위치끼리 비교해야 하지만 스크립트로 구현하기 까다롭고 다른 위치의 해시값이 우연히 같을 확률은 매우 낮다고 보고 `doc.freq`를 분자로 썼다. 분모는 `field.sumTotalTermFreq / field.docCount`, 즉 적재된 시그니처 배열 길이의 총합을 문서 수로 나눈 값이다. 빈 shingle이면 길이 0인 배열이 나오는 경우를 고려한 것이고 결과는 `doc.freq` 합계를 k로 나눈 값과 같으면서 k를 하드코딩하지 않아도 된다.

인덱스에는 두 설정을 이렇게 묶는다. `<...>` 자리에는 위의 두 블록이 들어간다.

```
{
  "settings": {
    "index": {"similarity": <similarity settings>},
    "analysis": <analysis settings>
  },
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "my_analyzer",
        "similarity": "overlap"
      }
    }
  }
}
```

## 근사 유사도의 품질과 검색 성능

오프라인 실험에는 공개 오픈챗 메시지 데이터를 썼고 10자 이상인 문자열끼리만 비교했다. 실제 Jaccard 유사도 구간별 평균 절대 오차(MAE)와 결정계수는 그래프로만 제시돼 있어 수치는 옮기지 않는다. 원문이 글로 적은 경향은 두 가지다. 실제 유사도가 높은 구간일수록 오차가 작고 결정계수가 높았고, 텍스트가 짧을수록 오차가 컸다.

검색 성능은 모든 레퍼런스와 질의 쌍의 Jaccard 유사도를 계산해 특정 값 이상을 정답 쌍으로 두고 측정했다. 지표는 상위 K개 재현율(R@K)과 그중 하나라도 맞췄는지를 보는 적중률(Hit@K)이고 재현율은 이상적인 결과가 1이 되도록 정답 개수를 K로 제한했다. 원문은 실험에 쓴 레퍼런스 데이터베이스가 실전보다 작다고 밝혔다.

| 데이터셋 | 국가 | R@10 | R@20 | R@30 | Hit@10 | Hit@20 | Hit@30 |
|---|---|---|---|---|---|---|---|
| sim0.6 | A | 92.4% | 93.1% | 93.7% | 95.7% | 95.9% | 96.1% |
| sim0.6 | B | 96.0% | 96.5% | 96.5% | 97.7% | 98.1% | 98.1% |
| sim0.6 | C | 93.0% | 94.0% | 94.6% | 98.5% | 98.8% | 98.8% |
| sim0.7 | A | 92.7% | 94.4% | 95.8% | 97.9% | 99.1% | 99.3% |
| sim0.7 | B | 93.5% | 93.1% | 93.2% | 96.3% | 98.6% | 98.6% |
| sim0.7 | C | 96.0% | 97.9% | 98.6% | 99.3% | 99.8% | 99.8% |
| sim0.8 | A | 96.8% | 97.7% | 98.4% | 98.0% | 99.7% | 99.7% |
| sim0.8 | B | 90.1% | 93.5% | 95.7% | 91.2% | 96.2% | 98.1% |
| sim0.8 | C | 97.7% | 98.7% | 98.8% | 99.5% | 100.0% | 100.0% |

<details class="evidence"><summary>원문 근거</summary><blockquote>"실험 결과, 상대적으로 데이터셋이 작아 경향성을 도출하기 어려운 B 국가를 제외하면, 유사도 0.7 기준으로 정답셋을 구성했을 때 R@30 및 Hit@30 지표가 각각 95%, 99% 이상으로 높게 나타났습니다."</blockquote></details>

원문은 이 필터의 목적이 수동 모니터링 양을 줄이는 것이라 이 정도면 준수하다고 판단했고 필요하면 시그니처 길이를 늘려 재현율을 더 높일 수 있다고 적었다.

## 2단계: 정확한 Jaccard 유사도로 재순위화

MinHash 검색에는 근사 오차가 있으므로 상위 후보에 한해 정확한 Jaccard 유사도를 다시 계산한다. 검색 쿼리는 근사 유사도 0.5 이상인 후보를 최대 30개 돌려받도록 돼 있다.

```
{
  "query": {"bool": {
    "must": [{"match": {"content": query_text}}],
  }},
  "min_score": 0.5,
  "size": 30,
}
```

재계산 함수는 다음과 같다. 원문 코드를 그대로 옮겼고 페이지에서 텍스트를 추출하면서 사라진 들여쓰기만 다시 넣었다. `_tokenize`의 본문은 원문에도 주석으로만 적혀 있다.

```python
def jaccard_similarity(label1, label2):
    len_union = len(label1.union(label2))
    return len(label1.intersection(label2)) / max(len_union, 1)

def compute_exact_sims(query_text, text_list):
    def _tokenize(text):
        # apply icu tokenizer
        return tokens

    def _get_bigrams(terms):
        # construct bigram in a form of concatenated string
        return [f"{t1}{t2}" for t1, t2 in zip(terms, terms[1:])]

    query_terms = _tokenize(query_text)
    query_bigram_set = set(_get_bigrams(query_terms))
    terms_list = [_tokenize(text) for text in text_list]
    bigram_sets = [set(_get_bigrams(a)) for a in terms_list]
    sims = [jaccard_similarity(query_bigram_set, bs) for bs in bigram_sets]

    return sims
```

재순위화의 효과는 레퍼런스 데이터를 앞 실험보다 25~50배가량 늘린 조건에서 쟀다. 상위 30개 후보를 대상으로 재순위화 전후의 상위 10개 지표 차이다(단위: 퍼센트포인트).

| 데이터셋 | 국가 | R@10 | Hit@10 |
|---|---|---|---|
| sim0.6 | A | +2.83 | +1.31 |
| sim0.6 | B | +2.43 | +0.77 |
| sim0.6 | C | +3.63 | +1.61 |
| sim0.7 | A | +4.44 | +2.09 |
| sim0.7 | B | +4.39 | +2.80 |
| sim0.7 | C | +3.82 | +1.29 |
| sim0.8 | A | +2.50 | +2.51 |
| sim0.8 | B | +8.09 | +6.88 |
| sim0.8 | C | +2.83 | +0.79 |

이 수치에는 원문이 밝힌 단서가 있다. 추가한 텍스트와 테스트 질의 사이의 유사쌍은 정답셋에 넣지 못했기 때문에, 올바르게 동작했는데도 지표가 다소 낮게 측정될 수 있다는 것이다.

## 3단계: k-NN으로 정책 분류

가장 비슷한 사례 하나의 정책을 그대로 따르지 않은 이유는 두 가지다. 기존 사례는 사람이 태깅해서 오류가 있거나 검수 시기와 작업자에 따라 판단이 다를 수 있고, 이 유사도는 모든 bigram을 똑같이 취급해서 정책 판단에 중요한 부분을 구별하지 않는다.

그래서 최소 유사도 임계값을 넘는 사례 중 유사도가 높은 순으로 최대 k개를 고르고 정책별로 유사도를 합산해 합이 가장 큰 정책으로 분류한다. 원문의 가공 예시에서는 임계값을 넘는 두 사례가 같은 클래스였고 점수는 1 + 0.714 = 1.714로 합산됐다. 같은 예시의 둘째 사례에서 근사값(0.775)과 참값(0.714)의 오차는 0.06가량이었다.

5-NN과 1-NN의 분류 정확도 차이(5-NN 정확도에서 1-NN 정확도를 뺀 값, 단위: 퍼센트포인트)는 다음과 같다.

| 데이터셋 | 국가 | 근사 유사도 점수화 | 정확한 유사도 점수화 |
|---|---|---|---|
| sim0.6 | A | +2.9 | +1.3 |
| sim0.6 | B | +1.9 | +0.0 |
| sim0.6 | C | -0.1 | +3.2 |
| sim0.7 | A | +3.0 | +1.6 |
| sim0.7 | B | +2.4 | +0.5 |
| sim0.7 | C | +0.2 | +4.4 |
| sim0.8 | A | +3.0 | +1.3 |
| sim0.8 | B | +2.5 | +0.0 |
| sim0.8 | C | +0.2 | +5.7 |

전반적으로 5-NN이 더 정확했다. 최종 5-NN 정확도는 두 점수화 방식의 차이가 크지 않았고 원문은 반복 실험에서 더 안정적이었던 정확한 Jaccard 유사도를 점수 합산에 쓰기로 했다.

임계값은 처리 비율과 정확도가 상충하므로 서비스와 데이터에 맞춰 고른다. 임계값별 처리 비율 그래프는 정보 공개 규정에 따라 y축 값이 지워져 있어 수치가 없다. 대신 임계값 수준에 대한 경험적 감각이 글로 남아 있다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"경험적으로 유사도 0.5는 얼핏 비슷해 보이는 정도이고, 0.9 이상은 토씨를 제외하면 거의 동일한 수준이었습니다. 0.7~0.8 정도는 대체로 같은 카테고리로 취급해도 무방해 보였습니다."</blockquote></details>

## 운영 중에 바꾼 것: 가중 Jaccard 유사도

릴리스 뒤 적용 범위를 10자 미만의 짧은 텍스트로 넓혔고 글자 수에 따라 유사도 임계값을 다르게 뒀다. 그러자 반복 패턴에서 거짓 양성이 보고됐다. 기본 Jaccard는 shingle의 집합을 비교하므로 같은 shingle이 몇 번 반복되는지를 반영하지 않는다. 같은 이모티콘을 한두 번 쓰는 것과 수십 번 반복하는 도배를 구별하지 못한다는 뜻이다.

근사 유사도 쪽을 고치지 않고 재순위화 단계의 함수만 바꾼 이유도 적혀 있다.

<details class="evidence"><summary>원문 근거</summary><blockquote>"OpenSearch는 반복 횟수를 고려한 MinHash 필터를 기본 제공하지 않으며, 외부 플러그인을 도입하려면 운영 중인 데이터베이스를 재구축해야 했기 때문입니다."</blockquote></details>

일반적인 가중 Jaccard는 두 단어 빈도(TF) 벡터 x, y에 대해 위치별 최솟값의 합을 최댓값의 합으로 나눈 값이다. 원문은 빈도를 그대로 쓰지 않고 변환 함수 f를 적용했다. f(x)는 x가 1 이상이면 log(x)+1, 1 미만이면 x다. 한 번 나온 항목의 가중치는 1로 유지되고 여러 번 나온 항목은 반복 횟수보다 완만하게 가중치가 늘어난다. 예로 든 것은 "like you❤❤❤❤❤"를 기준으로 단어가 바뀐 "want you❤❤❤❤❤"보다 하트가 더 많은 "like you❤❤❤❤❤❤❤❤❤❤"가 더 비슷하게 느껴진다는 점이다.

여기에 반복 횟수 기준을 넘는지에 따라 쌍 자체를 제외하는 조건을 더했다. 두 텍스트 중 하나라도 기준 횟수 이상 반복되는 패턴이 있는데 양쪽에 공통으로 기준 횟수 이상 반복되는 패턴이 없으면 -1을 반환하고 그 사례는 k-NN 분류에서 빠진다. 들여쓰기는 위와 같이 다시 넣었다.

```python
def weighted_jaccard_similarity(counter1, counter2, repeat_threshold, w_func='log'):
    def w_f(x, name=w_func):
        if name == 'log' and x > 1:
            return math.log(x) + 1
        return x

    union_counter = counter1 | counter2
    intersect_counter = counter1 & counter2
    max_union = max(union_counter.values(), default=0)
    max_intersect = max(intersect_counter.values(), default=0)
    if max_union >= repeat_threshold > 1:
        if max_intersect < repeat_threshold:
            return -1

    union_size = sum(w_f(v) for v in union_counter.values())
    intersect_size = sum(w_f(v) for v in intersect_counter.values())
    return intersect_size / max(union_size, 1)
```

기존 `jaccard_similarity`를 이 함수로 바꾸고 `set(_get_bigrams(terms))` 대신 `Counter(_get_bigrams(terms))`를 인수로 넘긴다.

원문의 예시 표는 반복 10회 미만이면 허용, 10회 이상이면 부적합이라고 가정한 것이다. `"♡♥" * 8`은 "♡♥"를 8번 반복한 문자열이다.

| 텍스트 1 | 텍스트 2 | 가중 유사도 | 탐지 결과 |
|---|---|---|---|
| "♡♥" * 8 | "♡♥" * 9 | 0.9600 | TP |
| "♡♥" * 9 | "♡♥" * 10 | -1 | TN |
| "♡♥" * 10 | "♡♥" * 10 | 1 | TP |
| "♡♥" * 10 | "♡♥" * 11 | 0.9701 | TP |

둘째 쌍은 반복 횟수가 한 번 차이지만 허용 기준의 양쪽에 걸쳐 있어서 -1이 나온다. 허용된 사례를 근거로 부적합한 텍스트를 허용하거나 그 반대로 분류하는 일을 막기 위한 것이다. 여기서 TP와 TN은 콘텐츠의 허용 여부가 아니라 두 텍스트를 유사한 쌍으로 볼지를 올바르게 판단했는지를 뜻한다.

## 가져다 쓸 때 볼 점

아래는 원문 내용을 개발 환경에 옮긴다고 가정하고 정리한 것이고 직접 검증한 결과가 아니다.

- 인덱스 설정과 스코어 스크립트는 원문에 통째로 있어서 OpenSearch에 ICU 플러그인만 있으면 구성을 따라 해 볼 수 있다. `bucketCount` 중복 지정은 버그가 있는 버전을 위한 우회이므로 쓰는 버전에서 필요한지 이슈를 확인해야 한다.
- `hash_count` 40, `min_score` 0.5, `size` 30, 그리고 0.7~0.8이라는 임계값 감각은 LINE의 오픈챗 메시지 데이터에서 나온 값이다. 다른 데이터에서는 같은 방식으로 다시 재야 한다.
- 이 필터는 표면 문자열이 겹치는 경우만 잡는다. 표현을 바꾼 텍스트는 원문 구조에서도 후속 필터링 컴포넌트나 수동 검수자에게 넘어간다. LINE Plus가 LLM 서비스 앞단에 두는 가드레일 구성은 [외부 가드레일 다섯 가지의 설계와 할루시네이션 검증 파이프라인]({{site.baseurl}}/dev/2026/11/21/line-external-guardrails.html)에서 따로 정리했다.
- 원문에 공개되지 않은 것도 있다. 운영에서 쓰는 k 값과 임계값, 반복 기준 횟수, 레퍼런스 데이터베이스의 규모, 처리 비율의 실제 수치는 나와 있지 않다.

## 참고

- [수동 모니터링을 줄이는 유사 텍스트 필터: MinHash 기반 검색부터 k-NN 분류까지 (LINE 기술 블로그, 2026-11-30)](https://techblog.lycorp.co.jp/ko/similar-text-filter-minhash-knn){:target="_blank"}
- [MinHash token filter 공식 가이드 문서 (원문이 인용)](https://www.elastic.co/docs/reference/text-analysis/analysis-minhash-tokenfilter){:target="_blank"}
- [OpenSearch 이슈 15183 (원문이 인용한 bucket_count 버그)](https://github.com/opensearch-project/OpenSearch/issues/15183){:target="_blank"}
- [OpenSearch ICU 분석기 문서 (원문이 인용)](https://docs.opensearch.org/latest/analyzers/language-analyzers/icu/){:target="_blank"}
