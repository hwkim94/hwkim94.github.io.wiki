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
## 3.1 Dilated Causal Convolution
## 3.2 Softmax Distribution
## 3.3 Gated Activation Unit
## 3.4 Residual and Skip Connection
## 3.5 Conditional WaveNet
## 3.6 Context Stacks

-----

# 4. Experiments
## 4.1 Multi-Speaker Speech Generation
## 4.2 Text-to-Speech
## 4.3 Music
## 4.4 Speech Recognition

-----

# 5. Conclusion

-----

# 6. Reference
- [https://arxiv.org/abs/1609.03499](https://arxiv.org/abs/1609.03499)