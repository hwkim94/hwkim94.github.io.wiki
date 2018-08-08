# 1. Abstract 
- Attention Mechanism
    - cnn, rnn을 기반의 encoder-decoder model에 attention mechanism을 적용하는 것이 sequence modeling에서 좋은 성능

- Transformer
    - 오직 attention mechanism만 사용하여 model을 구성
    - cnn, rnn을 전혀 사용하지 않음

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

-----

# 4. Model Architecture
## 4.1 Encoder and Decoder Stacks
## 4.2 Attention
### 4.2.1 Scaled Dot-Product Attention
### 4.2.2 Multi-Head Attention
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