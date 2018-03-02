# 1. Abstract
기존 RNN Architecture는 previous time step에 대한 의존성 때문에 병렬처리가 불가능하기 때문에 속도가 느렸다. SRU는 연산을 recurrence에 독립적이게 만들어 병렬처리를 통한 학습시간 단축을 가능하게 한다. 연산 속도는 CNN과 비슷하며, LSTM보다는 5~10배정도 빠르다.

-----

# 2. Introduction

-----

# 3. Method
## 3.1 SRU(Simple Recurrent Unit)
## 3.2 Relation to Common Architecture
## 3.3 CUDA-level Optimization

-----

# 4. Related Work

-----

# 5. Experiments
## 5.1 Classification
## 5.2 Question Answering
## 5.3 Language Modeling
## 5.4 Machine Translation
## 5.5 Speech Recognition

-----

# 6. Appendix
## 6.1 Comparison of Model Variants and QRNN(Quasi-RNN)
## 6.2 Additional Speech Recognition Analysis

-----

# 7. Conclusion

-----

# 8. Reference
- [https://arxiv.org/abs/1709.02755](https://arxiv.org/abs/1709.02755)
- Ybigta deepNLP-study