# 1. Abstract
- WaveNet은 raw audio waveform을 generation하는 neural network
    - raw audio : 가공되지않은 형태의 압축안된 오디오를 저장하기 위한 컴퓨터 포맷
    - probabilistic, autoregressive한 모델
    - 즉, audio sample의 확률분포는 바로 이전 순간의 조건부로 결정됨

-----

# 2. Introduction
- PixelCNN 기반의 모델
- 주체가 있는 raw speech signal을 generation
    - 많은 speaker가 있는 대화에서 대화자의 특성을 파악하고, 전환가능
    - speaker가 바뀌면 목소리도 바뀌게 됨

- dilation을 사용한 architecture
    - long-range dependency를 위하여 넓은 receptive field 확보 

- 음악 generation에도 사용됨

-----

# 3. WaveNet
- raw audio waveform을 직접적으로 생성하는 모델
- $$p(x)$$ = $$\prod_{t=1}^{T} p(x_{t} \mid x_{1} , \cdots , x_{t-1})$$
    - waveform $$x$$ = $$(x_1 , \cdots , x_T)$$

- PixelCNN 기반
    - CNN을 통하여 조건부확률 modeling
    - pooling layer 없음
    - input과 output의 차원이 같음
    - log-likelihood 사용

## 3.1 Dilated Causal Convolution
### 3.1.1 Causal Convolution
![causal](https://files.slack.com/files-pri/T1J7SCHU7-FAVEDPQDC/dilation1.png?pub_secret=4b75a2a08f)
- model이 순서를 침범하지 않음, 즉,data의 order를 유지하며 학습
    - masked convolution이므로, time step $$t$$의 output은 $$t$$ 이전의 데이터만 학습가능

- 각 time step의 연산은 병렬적으로 처리됨, 즉, recurrent하지 않은 구조
    - RNN보다 빠름

### 3.1.2 Dilated Causal Convolution
![dilate](https://files.slack.com/files-pri/T1J7SCHU7-FAUHK55S6/dilation2.png?pub_secret=ddf3e45a15)
- causal convolution의 단점
    - 넓은 receptive field를 가지기 위해서는 layer의 수가 많아지거나 filter의 크기가 커져야 함
    - computational cost의 증가

- dilation
    - 바로 인접한 input에 filter를 적용하지 않고, 일정 간격을 건너 뛰며 filter를 적용하는 것
    - 연산량을 늘리지 않고, receptive field를 늘릴 수 있음

## 3.2 Softmax Distribution
- softmax distribution
    - 각 sample에 대해서 조건부확률을 구하기 위하여 사용
    - categorical distribution이 더 flexible하고, 어떠한 가정도 하지않으므로 모델링에 더 쉽기 때문에 연속적인 data에 대해서도 성능이 좋음

- $$\mu$$-law companding transformation
    - $$f(x_t)$$ = $$sign(x_t) \frac{ln(1 + \mu \mid x_t \mid)}{ln(1 + \mu)}$$
    - softmax로만 data를 예측하면 하면 너무 많은 경우의 수가 생기므로, data에 quantization 수행
    - non-linear quantization
    - 256개의 값으로 quantize

## 3.3 Gated Activation Unit
- Pixel CNN에서 제시한 gated activation unit 사용
    - $$z$$ = $$tanh(W_{f,k} \ast x) \odot \sigma (W_{g,k} \ast x)$$
    - $$W_{f}$$ = convolution filter of filter
    - $$W_{g}$$ = convolution filter of gate
    - $$x$$ = data
    - $$\ast$$ = convolution
    - $$\odot$$ = element-wise multiplication

## 3.4 Residual and Skip Connection
![residual](https://files.slack.com/files-pri/T1J7SCHU7-FAUHDGMD0/residual.png?pub_secret=59bcbdbcc6)
- 학습속도를 높이고, 깊은 모델을 학습시키기 위해 skip connection 사용

## 3.5 Conditional WaveNet

## 3.6 Context Stacks

-----

# 4. Experiments
## 4.1 Multi-Speaker Speech Generation

## 4.2 Text-to-Speech
![result](https://files.slack.com/files-pri/T1J7SCHU7-FAUMF0WPP/result1.png?pub_secret=ca9540c028)

## 4.3 Music
![result2](https://files.slack.com/files-pri/T1J7SCHU7-FAVE9Q9AS/result2.png?pub_secret=2ca47f70c9)

## 4.4 Speech Recognition

-----

# 5. Conclusion

-----

# 6. Reference
- [https://arxiv.org/abs/1609.03499](https://arxiv.org/abs/1609.03499)