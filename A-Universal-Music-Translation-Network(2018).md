# 1. Abstract 
- 음악의 musical instruments, genres, style을 바꾸는 model 제시
    - WaveNet Autoencoder 기반

-----

# 2. Introduction
- autoregressive and unsupervised
- 모든 data에 대해서 같은 encoder를 적용
    - 적은 network를 학습하므로 효율적
    - 

- domain confusion network
    - 

- random local pitch modulation을 통한 input audio 왜곡(distort)
    - 

- 왜곡되지 않은 original input을 복구하는 denoising autoencoder처럼 학습
    -
    -

-

-----

# 3. Previous Work
- Domain Transfer
- Audio Synthesis
- Style Transfer

-----

# 4. Method
## 4.1 WaveNet Autoencoder
## 4.2 Audio Input Argumentation
## 4.3 Training and Losses Used
## 4.4 Network during Inference

-----

# 5. Experiments
## 5.1 Training
## 5.2 Evaluation of translation quality
## 5.3 Lineup experiment
## 5.4 Semantic blending
## 5.5 NSynth pitch experiments

-----

# 6. Discussion

-----

# 7. Reference
- [https://arxiv.org/abs/1805.07848](https://arxiv.org/abs/1805.07848)