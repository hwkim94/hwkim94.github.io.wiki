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
- NMT는 $$x_{1}, \cdots , x_{n}$$로부터 $$y_{1}, \cdots , y_{m}$$로 바꿀 조건부확률 $$p(y \mid x)$$ = $$\prod_{i=1}^{m} p(y_{i} \mid y_{<i}, s)$$을 모델링한다. 
    - **i-th time step에 y_{i}를 만들어낼 확률을 최대화하도록 학습**
    - $$p(y_{i} \mid y_{<i}, s)$$ = $$softmax(g(h_{i}))$$
    - $$h_{i}$$ = $$f(h_{i-1}, s)$$
    - $$g$$ = hidden state를 vocabulary vector로 바꿔주는 function, $$f$$ = RNN, LSTM, GRU 등등 cell funtion
    - $$h$$ = hidden state, $$s$$ = source sentence의 정보가 압축된 것
- Encoder : source sentence로 부터 정보를 압축하여 $$s$$ 만들어냄
- Decoder : $$s$$와 previous state를 통하여 target을 generate
- 보통 NMT에서는 $$s$$를 decoder가 시작할 때만 한 번 사용
    - 이것을 계속 사용해주는 것이 attention model 

-----

# 4. Attention-based Models
- attention mechanism
    - soruce sentence로 부터 i-th time step의 target $$y_{i}$$를 예측하는데 필요한 문맥 정보만 추출
    - 즉, 각 time step마다 source-side context vector $$c_{i}$$를 만드는 것
    - $$\widetilde{h}$$ = $$tanh(W_{c}[c_{t};h_{t}])$$
    - $$p(y_{i} \mid y_{<i}, s)$$ = $$softmax(W_{s} \widetilde{h})$$ 를 학습


## 4.1 Global Attention
![global](https://files.slack.com/files-pri/T1J7SCHU7-F9DP3CYSW/global.png?pub_secret=851fef9b08)
- Global attention model 
    - 모든 source sentence 의 hidden state를 고려하여 align vector를 만듦

- global align vector
    - 해당 target에 필요한 soruce sentence의 부분들을 encoding한 것
    - 각 time step마다 t-th time step $$a_{t}$$를 만듦
    - $$a_{t}(s)$$ = $$align(h_{t}, \overline{h_{s}})$$ = $$\frac{exp(score(h_{t}, \overline{h_{s}}))}{\sum_{s`}^{n} exp(score(h_{t}, \overline{h_{s`}}))}$$
    - $$a_{t}(s)$$는 t-th time step에
    - $$score = \left\{\begin{matrix}
{h_{t}^{T}}{\overline{h_{s}}} & dot \\ 
{h_{t}^{T}}W_{a}{\overline{h_{s}}} & genral \\ 
W_{a}[h_{t};\overline{h_{s}}] & concat
\end{matrix}\right. $$
    - $$\overline{h_{s}}$$ = source hidden state, $$h_{t}$$ = current target hidden state
    - 즉, 현재 target과 각각의 source sentence의 word를 비교하여 관련있는 것들을 찾아내는 과정

- context vector
    - $$c_{t}$$ = $$\sum_{t=1}^{n} {a_{t} \overline{h_{t}}}$$
    - 각 source word의 hidden state와 align vector를 곱해서 가중합을 구해주므로, 관련도가 높은 source만 추출됨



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