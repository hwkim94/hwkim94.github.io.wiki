# 1. Abstract
- Depthwise separable convolution 사용
    - [Xeption](https://hwkim94.github.io/deeplearning/cnn/inception/xception/paperreview/2018/03/25/Xception1.html)으로 부터 영향을 받음
    - parameter와 연산의 수를 줄이지만, 설명력은 높여줌
- convolution의 window를 증가시키고, [byteNet](https://hwkim94.github.io/deeplearning/bytenet/paperreview/2018/03/05/byteNet1.html)의 dilation을 모델에서 삭제

-----

# 2. Introduction
- auto-regressive convolution model
    - RNN과 같이 순차적으로 처리하지 않아도, 넓은 범위의 time을 고려할 수가 있음
    - 하지만, convolution을 위한 parameter증가와 연산량의 증가가 문제가 됨
    - 이를 해결하기 위하여 Depthwise separable convolution 사용

-----

# 3. Contribution
## 3.1 Separable convolutions and grouped convolutions
## 3.2 Super-separable convolutions
## 3.3 Filter dilation and convolution window size

-----

# 4. SliceNet Architecture
## 4.1 Convolutional modules
## 4.3 Attention modules
## 4.4 Autoregressive structure

-----

# 5. Related Work
- Xeption
- byteNet
- waveNet
- mobileNet

-----

# 6. Experiments

-----

# 7. Conclusion
- dilation은 굳이 필요하지 않은 기법이다. 
    - depthwise separable convolution을 통해서 더 넓은 window를 가진 convolution을 사용하면 된다.
- 모든 regular convolution이 depthwise separable convolution으로 대체되길 기대한다.
-----

# 8. Reference
- [https://arxiv.org/abs/1706.03059](https://arxiv.org/abs/1706.03059)
- Ybigta deepNLP-study