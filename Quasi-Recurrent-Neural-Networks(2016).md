# 1. Abstract
**RNN은 sequential data를 처리하는 것에서 강력하지만, 각 time step에서 previous hidden state를 사용하여 current hidden state를 연산해야하므로 병렬처리가 되지않기 때문에 데이터를 처리하는 것에 시간이 오래걸린다는 단점이 있다. QRNN은 convolution과 pooling을 통해 sequential data를 병렬처리하며 처리시간을 단축했다.**

-----

# 2. Introduction
QRNN은 CNN과 RNN의 장점을 섞어놓은 Architecture이다. CNN처럼 time step과 mini-batch를 통한 병렬처리가 가능하고, RNN처럼 각 element의 순서에 의존한다.

-----

# 3. Model
## 3.1 Architecture
![model](https://files.slack.com/files-pri/T1J7SCHU7-F9GPA11MX/model.png?pub_secret=b489acf16b)
- QRNN의 layer는 convolution, pooling layer의 subcomponent로 구성
    - convolution layer에서는 masked convolution을 사용하여 previous input을 반영하여 current information 형성
    - pooling layer에서는 hidden state를 만들어 previous hidden state가 current hidden state에 영향을 미치도록 함
    - 이때, masked convolution을 사용하였으므로 previous information만 current information에 영향을 미치게 됨 

- input
    - $$X \in R^{T \times n}$$ = $$(x_{1}, x_{2}, \cdots , x_{T})$$
    - $$X \in R^{T \times n}$$ = $$(x_{1}, x_{2}, \cdots , x_{T})$$ 
    - $$n$$-dimensional vector $$T$$개로 구성된 sequence

- masked convolution
    - $$z_{t}$$ = $$tanh(W_{z}^{1}x_{t-k+1} + W_{z}^{2}x_{t-k+2} + \cdots + W_{z}^{k}x_{t})$$
    - $$f_{t}$$ = $$\sigma (W_{f}^{1}x_{t-k+1} + W_{f}^{2}x_{t-k+2} + \cdots + W_{f}^{k}x_{t})$$
    - $$o_{t}$$ = $$\sigma (W_{o}^{1}x_{t-k+1} + W_{o}^{2}x_{t-k+2} + \cdots + W_{o}^{k}x_{t})$$
    - $$Z \in R^{T \times m}$$ = $$tanh(W_{z} \ast X)$$ 
    - $$F$$ = $$\sigma (W_{f} \ast X)$$ 
    - $$O$$ = $$\sigma (W_{o} \ast X)$$ 
    - $$\ast$$ = masked pooling
    - $$W_{z}, W_{f}, W_{o} \in R^{k \times n \times m}$$ .
    - $$m$$개의 $$k$$-width filter
    - 미래의 token을 예측해야하므로 미래의 정보에 의존해서는 안됨 
    - 따라서, t-th time step에서는 t-th element이전만 볼 수 있게 해야함
    - 만약 filter width = $$k$$라면, $$x_{t-k+1}, \cdots , x_{t}$$까지만 convolution하는 것

- f-pooling 
    - $$h_{t}$$ = $$f_{t} \odot h_{t-1} + (1- f_{t}) \odot z_{t}$$

- fo-pooling
    - $$c_{t}$$ = $$f_{t} \odot c_{t-1} + (1- f_{t}) \odot z_{t}$$
    - $$h_{t}$$ = $$o_{t} \odot c_{t}$$

- ifo-pooling
    - $$c_{t}$$ = $$f_{t} \odot c_{t-1} + i_{t} \odot z_{t}$$
    - $$h_{t}$$ = $$o_{t} \odot c_{t}$$


## 3.2 Variants
### 3.2.1 Regularization
### 3.2.2 Densely-Connected Layer
### 3.3.3 Encoder-Decoder Model 
![model2](https://files.slack.com/files-pri/T1J7SCHU7-F9H9F3QFN/model2.png?pub_secret=aa348b6c08)

-----

# 4. Experiment
## 4.1 Sentiment Classification
![result1](https://files.slack.com/files-pri/T1J7SCHU7-F9H854HS7/result1.png?pub_secret=5087573514)
- 성능은 비슷했지만, 속도가 3배 이상 빨랐음

## 4.2 Language Modeling
![result2](https://files.slack.com/files-pri/T1J7SCHU7-F9H854XA7/result2.png?pub_secret=a40f8db85e)
- 더 적은 parameter로 비슷한 성능을 낼 수 있다.
- zoneout이 있으면 overfitting을 방지해준다.

## 4.3 Character-level Neural Machine Translation
![result3](https://files.slack.com/files-pri/T1J7SCHU7-F9JCLD6T1/result3.png?pub_secret=7a731263cb)
- 같은 조건의 LSTM보다 성능이 좋다.

-----

# 5. Related Work
- T-RNN, T-LSTM, T-GRU
- ByteNet
- CNN

-----

# 6. Conclusion
QRNN은 문맥 이해와 병렬 처리 2가지 장점을 모두 가졌으며, LSTM과 견줄정도로 성능이 좋다.

-----

# 7. Reference
- [https://arxiv.org/abs/1611.01576](https://arxiv.org/abs/1611.01576)
- Ybigta deepNLP-study