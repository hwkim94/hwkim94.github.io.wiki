# 1. Abstract
- image style transfer를 audio에 변형하여 적용

-----

# 2. Introduction and Related work
- 기존의 audio style transfer과 차이
    - 초기 input을 random noise가 아닌 target content사용
    - style loss만 사용

- 다양한 CNN architecture에 대해서 실험

-----

# 3. Problem setting and Discussion
- style trasnfer
    - random noise부터 시작
    - content image의 구조와 style image의 분포를 학습

- audio를 STFT를 이용하여 spectrogram으로 바꾸면 style transfer와 동일하게 다룰 수 있지만, content만 유지하고 style은 유지하지 않는 문제가 발생
    - audio의 content와 style은 image의 content와 style과 다르기 때문에 같은 것을 적용하면 문제가 됨
    - 또한, audio의 style은 content에 의존적

-----

# 4. Proposed Framework
![style transfer](https://files.slack.com/files-pri/T1J7SCHU7-FAUM8904W/archi.png?pub_secret=fc4b33dde8)

## 4.1 Neural network-based approach
## 4.2 Auditory-based approach

-----

# 5. Experiments
![result](https://files.slack.com/files-pri/T1J7SCHU7-FATQDTK98/result.png?pub_secret=845b051614)

-----

# 6. Conclusion

-----

# 7. Reference
- [https://arxiv.org/abs/1710.11385](https://arxiv.org/abs/1710.11385)
