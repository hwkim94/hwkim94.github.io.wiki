# 1. Abstract 
- Attention Mechanism
    - CNN, RNN을 기반의 encoder-decoder model에 attention mechanism을 적용하는 것이 sequence modeling에서 좋은 성능

- Transformer
    - 오직 attention mechanism만 사용하여 model을 구성
    - CNN, RNN을 전혀 사용하지 않음

-----

# 2. Introduction
- RNN
    - input과 output의 순서 등 position 정보를 잘 반영
    - previous hidden state $$h_{t-1}$$에 의해 $$h_{t}$$가 계산되므로 parallelization을 통해 연산을 하는 것이 불가능
    - 따라서, 학습하는 것에 많은 시간을 요구

- Attention Mechanism
    - 문장의 길이에 상관없이 input과 output의 dependency를 계산

- Transformenr
    - 반복을 피하는 대신 attention mechanism만 사용하여 input과 output의 global dependency를 계산
    - 빠른 학습속도
    - 병렬처리(parallelization) 가능

-----

# 3. Background
- ByteNet
    - sequential한 연산을 줄이고자 등장한 모델
    - CNN을 활욜한 sequential modeling으로 sequential한 연산을 해결
    - 하지만, CNN의 구조상 멀리 떨어져 있는 input과 output의 관계를 잘 설명하지 못함

- Self-Attention
    - 한 문장 내에서 서로 다른 위치의 단어를 연결시키는 것

- Transformer
    - self-attention만 이용하여 modeling

-----

# 4. Model Architecture
![architecture](https://files.slack.com/files-pri/T1J7SCHU7-FC4GQ1PB3/architecture.png?pub_secret=b30e6b2660)
- auto-regressive
    - 자신이 현재까지 예측한 결과 $$(y_1, y_2, \cdots, y_{t-1})$$를 바탕으로 다음 output $$y_t$$을 예측

## 4.1 Encoder and Decoder Stacks
### 4.1.1 Encoder
- 6-stack layer
    - 각각의 layer는 2개의 sub-layer로 동일하게 구성
    - sub-layer에 residual network 적용

- $$encoding vector$$ = $$SL2(SL1(x))$$
    - $$x$$ = input 
    - $$SL1(x)$$ = $$LayerNorm(x+SubLayer1(x))$$
    - $$SL2(x)$$ = $$LayerNorm(x+SubLayer2(x))$$
    - $$SubLayer1$$ = multi-head self-attention mechanism
    - $$SubLayer2$$ = position-wise fully-connected feed-forward network

### 4.1.2 Decoder
- 6-stack layer
    - 각각의 layer는 3개의 sub-layer로 동일하게 구성
    - sub-layer에 residual network 적용
    - masking된 layer를 사용하여 여태까지의 output만으로 예측할 수 있게 함

- $$encoding vector$$ = $$SL2(SL1(SL0(x)))$$
    - $$SL0$$ = $$LayerNorm(x+SubLayer0(x))$$
    - $$SL1$$ = $$LayerNorm(x+SubLayer1(x))$$
    - $$SL2$$ = $$LayerNorm(x+SubLayer2(x))$$
    - $$SubLayer0$$ = masked multi-head self-attention mechanism
    - $$SubLayer1$$ = multi-head self-attention mechanism
    - $$SubLayer2$$ = position-wise fully-connected feed-forward network

## 4.2 Attention
### 4.2.1 Scaled Dot-Product Attention
![Scaled Dot-Product Attention](https://files.slack.com/files-pri/T1J7SCHU7-FC65FCCH5/1.png?pub_secret=6dc8e76459)

### 4.2.2 Multi-Head Attention
![Multi-Head Attention](https://files.slack.com/files-pri/T1J7SCHU7-FC54F249G/2.png?pub_secret=ac5cf33e2d)

### 4.2.3 Applications of Attention in our Model

## 4.3 Position-wise Feed-Forward Networks

## 4.4 Embeddings and Softmax

## 4.5 Positional Encoding

-----

# 5. Why Self-Attention

-----

# 6. Training
## 6.1 Training Data and Batching
## 6.2 Hardware and Schedule
## 6.3 Optimizer
## 6.4 Regularization

-----

# 7. Results
## 7.1 Machine Translation
## 7.2 Model Variations
## 7.3 English Constituency Parsing

-----

# 8. Conclusion

-----

# 9. Reference
- [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)
- Ybigta deepNLP-study