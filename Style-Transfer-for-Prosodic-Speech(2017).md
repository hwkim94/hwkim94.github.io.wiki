# 1. Abstract
- speech의 spectrogram을 활용하여 image처럼 다루어 style transfer
- accent나 emotion등 high-level prosody(음율)를 표현하는 것은 실패

-----

# 2. Introduction
- image의 style transfer는 한 image의 style, texture 등을 다른 image에 적용하는 것
- speech의 style transfer는 한 사람의 voice를 다른 사람의 voice로 바꾸는 것 

-----

# 3. Background
- Image style transfer 응용
- LSTM Auto Encoder

-----

# 4. Dataset
- VCTK corpus
- Short-time Fourier transform을 사용해 audio clip에서 spectrogram 생성

-----

# 5. Method
## 5.1 Autoencoder
![Autoencoder](https://files.slack.com/files-pri/T1J7SCHU7-FASLH0HMF/autoencoder.png?pub_secret=d5e5251f61)
- style transfer는 feature를 추출할 수 있는 pretrained NN이 필요
    - audio에는 labeled된 데이터가 거의 없으므로 spectrogram으로 autoencoder를 학습하여 pretrained NN으로 사용
    - source spectrogram과 recontructed spectrogram의 차이를 줄이도록 학습

- seq2seq기반의 autoencoder와 convolution 기반의 autoencoder 중에서 후자가 더 좋은 성능을 보여줌
 
## 5.2 Style Transfer
![style transfer](https://files.slack.com/files-pri/T1J7SCHU7-FAT0DAM0C/style.png?pub_secret=1aedd0ec5f)
-

-----

# 6. Results and Analysis
## 6.1 Autoencoder
## 6.2 Style Transfer

-----

# 7. Future Work

-----

# 8. Conclusion

-----

# 9. Reference
- [http://web.stanford.edu/class/cs224s/reports/Anthony_Perez.pdf](http://web.stanford.edu/class/cs224s/reports/Anthony_Perez.pdf)

- [https://www.youtube.com/watch?v=RWro8WzTDSM](https://www.youtube.com/watch?v=RWro8WzTDSM)