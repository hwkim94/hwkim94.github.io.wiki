# 1. Abstract
- 2개의 RNN으로 Encoder-Decoder 라는 arhcitecture를 제시
    - Encoder : sequence of symbol을 fixed-size vector로 만들어줌
    - Decdoer : fixed-size vector를 사용하여 또 다른 sequence of symbol을 만듦
    - source sequence가 주어졌을 때, target sequence를 출력할 조건부 확률를 최대화하는 방향으로 학습

-----

# 2. Introduction
- 그동안 phrase table로 잡아내지 못하던 linguistic regularity를 극복하였다.

-----

# 3. RNN Encoder-Decoder
## 3.1 Preliminary: Recurrent Neural Networks
- $$h_{t}$$=$$f(h_{t-1}, x_{t})$$
    - previous hidden state와 current input을 이용해 current hidden state를 계산
- $$p(x_{t,j} \mid x_{1}, \cdots , x_{t-1})$$ = $$\frac{exp(w_{j} h_{t})}{\sum_{j'=1}^{K} exp(w_{j'} h_{t}) }$$
    - 현재 hidden state에서 원하는 symbol $$j$$ 가 나올 확률을 구함
    - $$w_{j}$$ = weight matrix $$W$$의 $$j$$번째 column
    - $$K$$ = output이 될 수 있는 모든 symbol의 수(word, character 등등)
- $$p(x)$$=$$\prod_{t=1}^{T} p(x_{t} \mid x_{1}, \cdots , x_{t-1})$$
    - 원하는 target sequence가 나올 확률은 해당 구성요소들이 나올 조건부 확률들의 곱으로 표현됨
    - $$p(x)$$를 최대화하는 방향으로 학습
    
## 3.2 RNN Encoder–Decoder
![ed](https://files.slack.com/files-pri/T1J7SCHU7-F9E84Q2UB/ed.png?pub_secret=ecd1ffd870)
- $$p(y_{1}, \cdots , y_{T'} \mid x_{1}, \cdots, x_{T})$$를 예측하는 것
    - 길이가 다른 sequence를 학습

- Encoder
    - $$h_{t}$$=$$f(h_{t-1}, x_{t})$$ 
    - input symbol을 읽으며 hidden state를 update
    - Encoder RNN의 마지막 hidden state는 input sequence의 summary $$c$$가 됨
- Decoder
    - $$h_{t}$$=$$f(h_{t-1}, x_{t}, c)$$
    - summary $$c$$도 같이 input으로 받음

- $$P(y_{t}, \mid , y_{1} \cdots y_{t-1}, c)$$ = $$g(h_{t}, y_{t-1}, c)$$
    - t-th time step에서 추출될 output의 조건부확률을 구해줌

- $$max_{\theta} \frac{1}{N} \sum_{n=1}^{N} log p_{\theta} (y_{n} \mid x_{n}) $$
    - $$\theta$$ = parameters
    - $$(x_{n}, y_{n})$$ = (input seq, output seq) pair of training set
    - conditional log-likelihood를 최대화하는 방향으로 학습
    - decoder의 결과는 미분가능하므로 gradient-based algoritm으로 최적화

## 3.3 Hidden Unit that Adaptively Remembers and Forgets
![hidden](https://files.slack.com/files-pri/T1J7SCHU7-F9EB6QEHY/h1.png?pub_secret=644dd49915)
- LSTM을 응용하여 계산과 구현을 쉽게 만든 새로운 unit
- memory unit이 없으면 성능이 좋지 않음

- reset gate
    - $$r_{j}$$ = $$\sigma ([W_{r} x]_{j} + [U_{r} h_{t-1}]_{j})$$
    - $$\sigma$$ = sigmoid, $$x$$ = input, $$h_{t-1}$$ = previous hidden step
    - $$j$$ = input $$x$$의 $$j$$번째 element를 의미
    - 새로운 input을 고려했을 때, previous hidden state를 얼마나 잊을지를 결정

- update gate
    - $$z_{j}$$ = $$\sigma ([W_{z} x]_{j} + [U_{z} h_{t-1}]_{j})$$
    - 새로운 정보를 previous hidden state에 얼마나 반영하여 current hidden state를 생성할지 결정

- hidden state
    - $$h_{j}^{t}$$ = $$z_{j} h_{j}^{t-1} + (1-z_{j}) \widetilde{h_{j}^{t}}$$
    - $$\widetilde{h_{j}^{t}}$$ = $$\phi ([Wx]_{j} + [U(r \odot h_{t-1})]_{j})$$
    - reset gate를 통해서 previous hidden state를 어느정도 지우고, 그 결과와 update gate를 통해서 current hidden state 생성

-----

# 4. Statistical Machine Translation
## 4.1 Scoring Phrase Pairs with RNN Encoder–Decoder
## 4.2  Related Approaches: Neural Networks in Machine Translation

-----

# 5. Experiments
## 5.1 Data and Baseline System
### 5.1.1 RNN Encoder–Decoder
### 5.1.2 Neural Language Model
## 5.2 Quantitative Analysis
## 5.3 Qualitative Analysis
## 5.4 Word and Phrase Representations

-----

# 6. Conclusion

-----

# 7. Reference
- [https://arxiv.org/abs/1406.1078](https://arxiv.org/abs/1406.1078)
- [https://medium.com/@jongdae.lim/%EA%B8%B0%EA%B3%84-%ED%95%99%EC%8A%B5-machine-learning-%EC%9D%80-%EC%A6%90%EA%B2%81%EB%8B%A4-part-5-83b7a44b797a](https://medium.com/@jongdae.lim/%EA%B8%B0%EA%B3%84-%ED%95%99%EC%8A%B5-machine-learning-%EC%9D%80-%EC%A6%90%EA%B2%81%EB%8B%A4-part-5-83b7a44b797a)
