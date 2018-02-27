# 1. Abstract
- word-char CNN은 Perplexity가 낮을 뿐만 아니라, parameter의 수도 적다는 장점이 있다.
- character information은 word의 구조적 유사성을 알려주기 때문에 OOV(out-of-vocabulary)를 다룰 때에도 유리하다.
- word embedding과 char embedding을 concatenate로 합치는 방식  

-----

# 2. Introduction
- 기존 NN based Language Model의 단점
    - 학습을 시키는데는 많은 양의 데이터가 필요하기 때문에, infrequent word에 대해서는 성능이 좋지 않다.
    - 단어의 구조를 살펴볼 수 없다.
- subword information을 반영하는 것이 중요하다.
    - word/char embedding을 concatenate
    - subword의 구조뿐만 아니라, 순서도 같이 vector로 표현됨
- word embedding 차원을 제한하고, 그 부분을 char embedding으로 대신하여 parameter수를 줄임

-----

# 3. Related Work
- RNN-LM
- NMT
- BLSTM
- charCNN

-----

# 4. Character-Word LSTM language model

## 4.1 Order of the characters
## 4.2 Weight Sharing
## 4.3 Number of parameters

-----

# 5. Experiments
## 5.1 Setup
## 5.2 Baseline models
## 5.3 English
## 5.4 Dutch
## 5.5 Random CW models
## 5.6 Sharing weights
## 5.7 Dealing with out-of-vocabulary words

-----

# 6. Conclusion and Future work

-----

# 7. Reference
- [https://arxiv.org/abs/1704.02813](https://arxiv.org/abs/1704.02813)
- [https://godongyoung.github.io/%EB%94%A5%EB%9F%AC%EB%8B%9D/2018/01/24/Character-Word-LSTM-Language-Models-%EB%85%BC%EB%AC%B8-%EB%A6%AC%EB%B7%B0.html](https://godongyoung.github.io/%EB%94%A5%EB%9F%AC%EB%8B%9D/2018/01/24/Character-Word-LSTM-Language-Models-%EB%85%BC%EB%AC%B8-%EB%A6%AC%EB%B7%B0.html)
- Ybigta deepNLP-study