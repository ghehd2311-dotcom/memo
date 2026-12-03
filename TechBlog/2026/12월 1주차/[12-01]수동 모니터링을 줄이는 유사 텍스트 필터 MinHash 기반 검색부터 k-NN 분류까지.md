
    # 수동 모니터링을 줄이는 유사 텍스트 필터: MinHash 기반 검색부터 k-NN 분류까지

    링크:
    https://techblog.lycorp.co.jp/ko/similar-text-filter-minhash-knn

    ## AI 요약

    제공해주신 데이터(텍스트 인코딩 오류가 일부 포함된 **코드 신뢰(Duplicate/Similar Text Detection)** 관련 기술 문서)를 바탕으로 규칙에 맞춰 요약한 내용입니다.

---

## # 중복/유사 텍스트 필터링 시스템 개요

LLM 및 다양한 AI/ML 모델 개발에서 핵심적인 **중복 텍스트 제거**와 **유사 문서 판별**을 위한 **'사 유사 텍스트 필터'** 구현 방법을 다룹니다. 기존의 단순 매칭 방식의 한계를 극복하기 위해, OpenSearch와 **MinHash**, 그리고 **k-NN 분류** 기법을 결합하여 대규모 코퍼스를 효율적으로 처리하는 파이프라인을 구축합니다.

## ## 주요 구현 기술 및 구성 요소

* **MinHash 및 Shingling**: 문서를 토크나이저와 ICU 정규화기를 거쳐 **n-gram(bigram)** 형태로 분할(`shingle`)한 뒤, **MinHash** 알고리즘을 적용하여 문서 간의 **Jaccard 유사도**를 빠르고 정확하게 근사합니다.
* **OpenSearch 분석기(Analyzer) 설정**:
  
  ```json
  {
    "filter": {
      "my_shingle_filter": {
        "type": "shingle",
        "min_shingle_size": 2,
        "max_shingle_size": 2,
        "output_unigrams": false
      },
      "my_minhash_filter": {
        "type": "min_hash",
        "hash_count": 40,
        "bucket_count": 1
      }
    }
  }
  ```

* **Overlap 유사도 스크립트**: MinHash 시그니처 배열의 일치 비율을 계산하기 위해 OpenSearch의 `scripted` 유사도(similarity) 기능을 활용합니다.
  
  ```json
  "overlap": {
    "type": "scripted",
    "script": {
      "source": "return doc.freq * field.docCount / field.sumTotalTermFreq;"
    }
  }
  ```

## ## k-NN 분류 및 반복 횟수(Repeat) 대응

* **k-NN 기반 판별**: 단순 근사 유사도 임계값만으로는 짧은 반복 문장의 오탐지가 발생할 수 있으므로, **k-Nearest Neighbors (k-NN)** 기법을 도입하여 주변 유사 문서들의 분포를 참고해 최종 분류 정확도를 높입니다.
* **가중치(Weighted) Jaccard 유사도**: 텍스트 내 특정 단어나 문구가 과도하게 반복되는 현상을 제어하기 위해, **TF(Term Frequency)**와 로그 기반 가중치 함수(`log` 펑션)를 적용한 **가중 Jaccard 유사도**를 도입합니다.
  
  ```python
  def weighted_jaccard_similarity(counter1, counter2, repeat_threshold, w_func='log'):
      # 반복 횟수 임계값에 따른 필터링 및 가중치 계산 로직 수행
      ...
  ```

## ## 결론

**MinHash**와 **k-NN 분류**, 그리고 **반복 횟수를 고려한 가중치 Jaccard 유사도**를 결합한 사 유사 텍스트 필터링 컴포넌트는 대규모 언어 모델 학습 데이터의 품질을 높이는 데 크게 기여합니다. 이를 통해 리소스를 절감하고 의미 기반의 정밀한 중복 제거 파이프라인을 구축할 수 있습니다.
    