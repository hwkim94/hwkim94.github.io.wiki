# 1. Abstract
**발화자의 정보나 스타일과 같은 특성을 반영하는 대화 모델, 뿐만 아니라 두 대화자의 특성을 공유할 수도 있음**

-----

# 2. Introduction
![problem](https://files.slack.com/files-pri/T1J7SCHU7-F9HJRQ4F8/problem.png?pub_secret=1931f7f57e)
- 비슷한 질문에 대답이 일관적이지 않은 문제를 해결하기 위한 모델
- *persona*를 대화에 참가하는 사람 혹은 기계의 특성으로 정의
    - 배경 지식, 개인 정보, 대화 방식 등 identity로 구성되어 있다고 볼 수 있음
- Seq2Seq 기반의 2개의 모델 제시
    - Speaker Model
    - Speaker - Adressee Model

-----

# 3. Related Work
- SMT
- LSTM
- Seq2Seq

-----

# 4. [Seq2Seq](https://hwkim94.github.io/deeplearning/rnn/lstm/seq2seq/nlp/paperreview/2018/02/25/seq2seq2.html)
- $$p(Y \mid X)$$ = $$\prod_{t=1}^{n_{y}} p(y_{t} \mid x_{1}, \cdots , x_{t}, y_{1}, \cdots , y_{t-1})$$

-----

# 5. Personalized Response Generation
## 5.1 Notation
- $$M$$ = $$(m_{1}, \cdots , m_{I})$$ = message
- $$R$$ = $$(r_{1}, \cdots , r_{J}, EOS)$$ = response
- $$V$$ = vocabulary size
- $$K$$ = embedding size
## 5.2 Speaker Model
## 5.3 Speaker-Addressee Model
## 5.4 Decoding and Reranking

-----

# 6. Dataset
## 6.1 Twitter Persona Dataset
## 6.2 Twitter Sordoni Dataset
## 6.3 Television Series Transcripts

-----

# 7. Experiments
## 7.1 Evaluation
## 7.2 Baseline
## 7.3 Results
## 7.4 Qualitative Analysis
### 7.4.1 Diverse Responses by Different Speakers
### 7.4.2 Human Evaluation

-----

# 8. Conclusion

-----

# 9. Reference
- [https://arxiv.org/abs/1603.06155](https://arxiv.org/abs/1603.06155)
- Ybigta deepNLP-study