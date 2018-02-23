# 1. Abstract
- 기존의 NMT 모델들과 attention 모델의 성능비교가 목적 
- attention model
    - **source sentence에 선택적으로 집중, 즉, 관계있는 정보에 집중**
- **global approach : source 전체에서 attention**
- **local approach : source의 일부분에서만 attention**

-----

# 2. Introduction
- standard MT
    - phrase table과 language model을 저장하여 사용
    - 복잡한 decoder
- NMT
    - phrase table과 language model 등 사전지식의 저장이 필요 없는 end-to-end로 학습
    - **따라서, 상대적으로 small memory footprint**
    - 문장의 길이에 상관이 없어서, 긴 문장에도 일반화가능
    - 간단한 decoder

- attention
    - **연관이 높은 것을 찾는 모델이므로 modality(양식)에 상관없이 적용가능**
    - ex) speech와 text의 연결, picture와 text
    - 서로다른 언어로 구성된 문장간의 연관성을 연결시켜 번역작업을 진행 가능

- global attention
    - 모든 source word가 attended됨('참조'됨)
- local attention
    - hard attention과 soft attention의 혼합 
    - global attention보다 연산량이 적음
    - diffentiable
-----

# 3. Neural Machine Translation(NMT)
![nmt](https://files.slack.com/files-pri/T1J7SCHU7-F9DL6EN1Z/nmt.png?pub_secret=e5aa493a0d)


-----

# 4. Attention-based Models
## 4.1 Global Attention
![global](https://files.slack.com/files-pri/T1J7SCHU7-F9DP3CYSW/global.png?pub_secret=851fef9b08)
![score](https://files.slack.com/files-pri/T1J7SCHU7-F9D3W7CV6/global_score.png?pub_secret=6caf084d29)

## 4.2 Local Attention
![local](https://files.slack.com/files-pri/T1J7SCHU7-F9EQNA287/local.png?pub_secret=6f6957e761)
## 4.3 Input-feeding Approach
![input-feeding](https://files.slack.com/files-pri/T1J7SCHU7-F9DP3ECE6/input_feeding.png?pub_secret=d9c200db28)

-----

# 5. Experiments
## 5.1 Training Details
## 5.2 English-German Results
## 5.3 German-English Results

-----

# 6. Analysis
## 6.1 Learning curves
## 6.2 Effects of Translating Long Sentences
## 6.3 Choices of Attentional Architectures
## 6.4 Alignment Quality
## 6.5 Sample Translation

-----

# 7. Conclusion
attention모델이 번역능력에서 우수할 뿐만 아니라과 긴 문장도 다룰 수 있다는 점에서 기존의 모델들보다 뛰어나다.

-----

# 8. Reference
- [http://aclweb.org/anthology/D15-1166](http://aclweb.org/anthology/D15-1166)
- Ybigta deepNLP-study