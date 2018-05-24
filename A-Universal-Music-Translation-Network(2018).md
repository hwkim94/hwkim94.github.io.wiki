# 1. Abstract 
- 음악의 musical instruments, genres, style을 바꾸는 model 제시
    - WaveNet Autoencoder 기반

-----

# 2. Introduction
- autoregressive and unsupervised
    - previous time step $$t$$의 결과를 이용하여 다음 time step $$t+1$$의 결과를 예측

- single universal encoder
    - 모든 data에 대해서 같은 encoder를 적용
    - 적은 network를 학습하므로 효율적
    - autoencoder 기반이므로 학습시에 다른 domain을 같이 처리하지 않지만, 하나의 encoder로 모든 data를 학습하므로 다른 domain으로 convert 가능

- domain confusion network
    - encoder가 input signal(donain)을 memorizing하지 못하게 하기 위한 방법
    - single encoder architecture에서는 domain-specific information이 encoding되지 않도록 처리해야 함

- random local pitch modulation을 통한 input audio 왜곡(distort)
    - encoder가 input signal을 memorizing하지 못하게 하기 위한 방법
    - encoding은 input signal을 기억하고 그것에 따라서 하는 것이 아니라, data 그 자체의 정보를 그때그때 encoding해야 함

- 왜곡되지 않은 original input을 복구하는 denoising autoencoder처럼 학습
    - distorted signal은 원래 input set(domain)에 없는 것이므로, network는 매번 새로운 input(out-of-domain)을 원하는 domain으로 바꾸는 것을 학습하게 됨 
    - input signal을 계속 사용할 수 없으므로, 즉, memorizing이 불가능하므로 encoding이 높은 수준으로 학습됨
    - 따라서, encoder는 domain에 없는 새로운 input signal을 잘 encoding 가능

-----

# 3. Previous Work
- Domain Transfer
- Audio Synthesis
- Style Transfer

-----

# 4. Method
![architecture](https://files.slack.com/files-pri/T1J7SCHU7-FAURMPBUZ/arcitecture.png?pub_secret=fca380d562)
- 각 악기(domain)마다 autoencoder 학습
    - encoder는 공유 

- input data는 randomly augmented(증음) 
    - encoder가 domain을 memorizing할 수 없게 하여 high-level semantic features을 추출하기 위하여 사용

- domain confusion network
    - encoding 결과가 domain-specific하지 않게 만드기 위하여 사용

- softmax-based reconstruction loss

## 4.1 WaveNet Autoencoder
![autoencoder](https://files.slack.com/files-pri/T1J7SCHU7-FAV21J741/autoencoder.png?pub_secret=5581fcb0a0)
- WaveNet Autoencoder
    - WaveNet like Dilated convolution Encoder
    - WaveNet Decoder

### 4.1.1 Encoder
- any sequence에 적용 가능한 dilated convolutional network 
- 3 blocks of 10 residual-layers
    - residual의 1x1 convolution & -> residual summation -> ReLU 순서로 residual layer 구성
    - 3 blocks 후에 다시 한번 1x1 convolution
    - averave pooling
- ×12.5 down sampling

### 4.1.2 Domain Confusion Layer
- 

### 4.1.3 Decoder
- 4 blocks of 10 residual-layers
- autoregressive
- 학습할 때는 이전 스텝의 결과물이 아니라 원래 sample을 feed

## 4.2 Audio Input Augmentation(증음)
- Augmentation
    - pitch를 국소적으로(locally) 변화시키는 방법 사용
    - generalization과 higher-level information을 유지하기 위한 방법


## 4.3 Training and Losses Used
- Autoencoder loss = $$\sum_{j} \sum_{s^j} E_r L(D^j(E(O(s^j, r))), s^j) - \lambda L(C(E(O(s^j, r))), j)$$
    - $$s^j$$ = sample from domain $$j$$
    - $$O(s, r)$$ = ramdom augmentation procedure to sample $$s$$ with random seed $$r$$
    - $$E$$ = shared domain
    - $$D^j$$ = WaveNet decoder for domain $$j$$
    - $$C$$ = domain classification network 
    - $$L$$ = cross entropy loss

- domain confusion network C loss = $$\sum_{j} \sum_{s^j} E_r L(C(E(O(s^j, r))), j)$$

## 4.4 Network during Inference
- result output = $$s^j$$ = $$D^j E(s)$$
    - sample $$s$$를 domain $$j$$의 autoencoder에 적용

-----

# 5. Experiments
## 5.1 Training
## 5.2 Evaluation of translation quality
![result1](https://files.slack.com/files-pri/T1J7SCHU7-FAVC7TR50/result1.png?pub_secret=4a1115a508)

## 5.3 Lineup experiment
![result2](https://files.slack.com/files-pri/T1J7SCHU7-FAV5K5ALU/result2.png?pub_secret=f6a1eb0fcd)

## 5.4 Semantic blending

## 5.5 NSynth pitch experiments
![result3](https://files.slack.com/files-pri/T1J7SCHU7-FAV5K651S/result3.png?pub_secret=32e74972a1)

-----

# 6. Discussion

-----

# 7. Reference
- [https://arxiv.org/abs/1805.07848](https://arxiv.org/abs/1805.07848)
- [https://arxiv.org/abs/1704.01279](https://arxiv.org/abs/1704.01279)
- [https://arxiv.org/abs/1505.07818](https://arxiv.org/abs/1505.07818)
- [https://www.youtube.com/watch?v=vdxCqNWTpUs](https://www.youtube.com/watch?v=vdxCqNWTpUs)