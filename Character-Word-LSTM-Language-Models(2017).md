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
- word embedding 차원을 줄이고, 그 부분을 char embedding으로 대신하여 전체적인 dimension은 유지하는 방식으로 parameter수를 줄임

-----

# 3. Related Work
- RNN-LM
- NMT
- BLSTM
- charCNN

-----

# 4. Character-Word LSTM language model
![model](https://files.slack.com/files-pri/T1J7SCHU7-F9GULD7CP/model.png?pub_secret=425d280297)
- one-hot encoded word과 one-hot encoded char를 각각 embedding시켜 concatenate
- $$e_{t}^{T}$$ = $$[(W_{w} \times w_{t})^{T};(W_{c}^{1} \times c_{t}^{1})^{T}; \mid ; (W_{c}^{n} \times c_{t}^{n})^{T} ]$$ 
    - one-hot encoded word과 one-hot encoded char를 각각 embedding시켜 concatenate
    - character도 다른 matrix로 각각 embedding시키므로 character의 순서, 위치의 중요성도 같이 학습 가능

- 모든 character를 넣어주는 것이 아니라, n개의 character만 사용
    - word의 character가 n개보다 많으면 앞의 n개만 사용하고, 부족하면 zero-padding
    - OOV word를 잘 대처할 수 있도록 설계

## 4.1 Order of the characters
- character가 추가되는 순서를 forward, backward, both로 모두 시도해봄
- 언어마다 단어에서 중요한 부분의 위치가 다르므로, 언어마다 character를 넣어주는 방향을 다르게 해야함
    - English, Dutch의 경우 suffix(접미사)가 중요한 역할을 하므로, character를 backward로 넣어주는 것이 성능이 더 좋음

## 4.2 Weight Sharing
- Baseline
    - $$e_{t}^{T}$$ = $$[(W_{w} \times w_{t})^{T};(W_{c}^{1} \times c_{t}^{1})^{T}; \mid ; (W_{c}^{n} \times c_{t}^{n})^{T} ]$$ 
    - character마다 다른 matrix로 embedding하는 방식, 
    - 같은 character라도 위치에 따라서 사용되는 방식이 다를 것이므로, 각각 embedding해야함
    - ex) 영어에서 's'가 마지막으로 사용되면 '복수'의 의미를 가지게 됨

- Weight Sharing
    - $$e_{t}^{T}$$ = $$[(W_{w} \times w_{t})^{T};(W_{c} \times c_{t}^{1})^{T}; \mid ; (W_{c} \times c_{t}^{n})^{T} ]$$ 
    - 각 character를 같은 matrix로 embedding하는 방식, 즉, weight sharing

## 4.3 Number of parameters
- word LSTM
    - #parameter = $$V \times E$$
    - $$V$$ = vocabulary size, $$E$$ = word embedding size

- char-word LSTM
    - #parameter = $$V \times (E - n \times E_{c}) + n \times ( C \times E_{c})$$
    - $$C$$ = character size, $$E_{c}$$ = character embedding size, $$n$$ = 사용되는 character의 수
    - #word-vocabulary $$V$$가 #char-vocabulary $$C$$보다 훨씬 많으므로 parameter가 많이 감소함

- weight sharing char-word LSTM
    - #parameter = $$V \times (E - n \times E_{c}) + C \times E_{c}$$ 

-----

# 5. Experiments
## 5.1 Setup
- small model : 2-layer with 200 hidden unit
- large model : 2-layer with 650 hidden unit
- embedding layer size는 hidden layer size와 같은
- data set
    - English : PTB
    - Dutch : CGD
    - data set의 크기를 비슷하게하여 두 언어에 대해서 성능비교
    - 대/소문자 구별하는 것과 하지 않는 것에 대하여 성능비교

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