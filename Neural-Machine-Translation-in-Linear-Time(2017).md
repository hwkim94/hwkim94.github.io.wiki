# 1. Abstract
- 1-D CNN
- Encoder위에 Decoder가 오려져있는 형태 
    - Encoder의 각 time step의 hidden layer가 바로 Decoder에 반영됨
    - 따라서, Encoder에서 fixed sized representation으로 만들지 않아도 됨
    - 즉, input sequence의 길이에 따라서 representation의 길이가 달라지므로 resolution을 보존할 수 있음
- Dynamic Unfolding을 사용하여 input과 target의 길이가 다른 sequence를 다룸
- Dilation을 사용하여 receptive field를 넓힘 
- linear time내에 처리되며, memorization이 필요 없음

-----

# 2. Introduction
- 이전 NLP모델들은 input sequence가 길어지면 시간이 super linear하게 증가한다는 단점이 있다.
- Mechanism
    - Encoder위에 Decoder를 쌓는 방식
    - Dynamic Unfolding
    - 1-D convolution
    - Dilation
    - masked CNN
- 연산들이 병렬적으로 처리됨
- 모든 input token 과 output token의 distance가 fixed depth이므로 token들이 거리가 짧으며 독립적


-----

# 3. Neural Translation Model
## 3.1 Desiderata

-----

# 4. ByteNet
## 4.1 Encoder-Decoder Stacking
![model](https://files.slack.com/files-pri/T1J7SCHU7-F9HGM2E56/model.png?pub_secret=02aa10b9fe)
## 4.2 Dynamic Unfolding
![dynamic](https://files.slack.com/files-pri/T1J7SCHU7-F9J9Z8ZDK/du.png?pub_secret=672271f4fc)
## 4.3 Input Embedding Tensor
## 4.4 Masked One-dimensional Convolutions
## 4.5 Dilation
## 4.6 Residual Blocks
![residual](https://files.slack.com/files-pri/T1J7SCHU7-F9J9Z98A1/res.png?pub_secret=8f47f54f49)

-----

# 5. Model Comparison
## 5.1 Recurrent ByteNets
![recurrent](https://files.slack.com/files-pri/T1J7SCHU7-F9HGM2LGY/rnn.png?pub_secret=a169c04994)

## 5.2 Comparison of Properties

-----

# 6. Character Prediction

-----

# 7. Character-Level Machine Translation

-----

# 8. Conclusion
byteNet은 linear한 시간내에 연산을 할 수 있으며, memorization이 필요없게 만들었으며, sequence내 token들의 signal propagation path를 짧게 만들었다.

-----

# 9. Reference
- [https://arxiv.org/abs/1610.10099](https://arxiv.org/abs/1610.10099)
- [https://kakalabblog.wordpress.com/2017/07/11/bytenet-neural-machine-translation-in-linear-time/](https://kakalabblog.wordpress.com/2017/07/11/bytenet-neural-machine-translation-in-linear-time/)
- Ybigta deepNLP-study