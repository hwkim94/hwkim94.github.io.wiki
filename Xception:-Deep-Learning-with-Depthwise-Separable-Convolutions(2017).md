# 1. Abstract
- Inception은 regular convolution과 depthwise separable convolution은 중간 단계
- Xception vs depthwise separable convolution
    - depthwise separable convolution : depthwise convolution -> pointwise convolution
    - **Xception : pointwise convolution -> nonlinear operation -> depthwise convolution**
    - depthwise convolution : filter의 depth = 1, 즉, spatial방향으로만 convolution
    - pointwise convolution : filter의 width&height = 1, 즉, channel방향으로만 convolution
    - 따라서, depthwise convolution은 공간 방향의 정보를 취합하는 것이고, pointwise convolution은 깊이 방향의 정보를 취합하는 것

-----
# 2. Introduction
## 2.1 The Inception hypothesis
- 기존의 convolution의 filter는 3D 공간에 존재
    - width, height로 구성되는 2개의 spatial dimension과 depth를 의미하는 channel dimension
    - 따라서, cross-channel correlation과 spatial correlation을 동시에 연산
- Inception에서는 cross-channel correlation과 spatial correlation을 분리
    - 먼저 1x1 convolution을 통해 depth차원을 줄여준 후에 3D형태의 filter로 연산

 
## 2.2 The continuum between convolutions and separable convolutions
![xception](https://files.slack.com/files-pri/T1J7SCHU7-F9WHTNRJA/inception.png?pub_secret=9faa8bf185)
- xception module은 위와 같이 inception module을 변형하여 만들어짐
    - 기존의 inception 모듈을 간단하게 변형
    - Figure2를 보면 1x1 convolution이 각각 연산되는데, 이것을 모두 통합
    - Figure3처럼 깊이에 따라서, 다른 convolution을 적용
    - Figure3의 1x1 convolution의 결과물의 그림은 가로 방향이 depth를 의미
    - 더 많은 convolution을 적용해주기 위하여 각 convolution의 filter depth를 줄여줌

- 결국, Xception module은 depthwise separable convolution은 유사
    - 차이점 : depthwise convolution & pointwise convolution의 순서와 nonlinear operation의 존재유무
    - **Xception의 경우 각 convolution이 담당하는 depth가 줄어들었기 때문에 depthwise convolution에 가까워졌을 뿐만 아니라, 덕분에 처음에 수행되는 1x1 convolution의 역할이 더 구분됨. 즉, Inception보다 cross-channel correlation과 spatial correlation을 더 독립적으로 연산**

-----

# 3. Prior work

-----

# 4. The Xception architecture

-----

# 5.Experimental evaluation
## 5.1 The JFT dataset
## 5.2 Optimization configuration
## 5.3 Regularization configuration
## 5.4 Training infrastructure
## 5.5 Comparison with Inception V3
### 5.5.1 Classification performance
### 5.5.2 Size and speed
## 5.6 Effect of the residual connections
## 5.7 Effect of an intermediate activation after pointwise  convolutions

-----

# 6. Future directions

-----

# 7. Conclusions

-----

# 8. References
- [https://arxiv.org/abs/1610.02357](https://arxiv.org/abs/1610.02357)
- [http://openresearch.ai/t/xception-deep-learning-with-depthwise-separable-convolutions/49](http://openresearch.ai/t/xception-deep-learning-with-depthwise-separable-convolutions/49)
- [http://jaejunyoo.blogspot.com/2018/02/pr12-video-34-inception-and-xception.html](http://jaejunyoo.blogspot.com/2018/02/pr12-video-34-inception-and-xception.html)
- [https://www.slideshare.net/ssuser06e0c5/convolution-77257148](https://www.slideshare.net/ssuser06e0c5/convolution-77257148)