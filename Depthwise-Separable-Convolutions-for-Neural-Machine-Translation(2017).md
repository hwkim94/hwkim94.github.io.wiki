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
- Depthwise separable convolution with residual connection
    - parameter를 효과적으로 줄임
    - channel과 space를 따로 연산
- Super-separable convolution
    - Sub-separable convolution(grouped convolution)의 변형
- dilation기법 삭제
    - convolution의 window를 크게 만들어서 삭제

## 3.1 Separable convolutions and grouped convolutions
- regular convolution
    - $$Conv(W,y)_{(i,j)}$$ = $$sigma_{w,h,d = 0}^{W,H,D} W_{(w,h,d)} \cdot y_{(i+w,j+h,d)}$$
    - **filter의 크기 = $$W \times H \times D$$**

- pointwise convolution
    - $$PointwiseConv(W,y)_{(i,j)}$$ = $$sigma_{d = 0}^{D} W_{d} \cdot y_{(i,j,d)}$$
    - 1x1 convolution
    - $$y_{(i,j,1)} ~ y_{(i,j,D)}$$의 정보를 합침, 즉, 모든 channel의 정보만 연산
    - **filter의 크기 = $$1 \times 1 \times D$$**

- depthwise convolution
    - $$DepthwiseConv(W,y)_{(i,j,k)}$$ = $$sigma_{w,h = 0}^{W,H} W_{(w,h)} \cdot y_{(i+w,j+h,k)}$$
    - channel과는 독립적인 spatial한 convolution
    - d-th channel의 y_{(i,j,d)}~y_{(i+w,j+h,d)}의 정보를 합침, 즉, 한 channel내의 spatial한 정보만 연산 
    - **filter의 크기 = $$W \times H \times 1$$**

- depthwise separable convolution 
    - $$DepthwiseSepConv(W_{p}, W_{d}, y)_{(i,j)}$$ = $$PointwiseConv(W_{p}, DepthwiseConv(W_{d}, y)_{(i,j)})_{(i,j)}$$
    - depthwise convolution을 한 후, pointwise convolution
    - spatial feature combination step과 channel combination step의 분리
    - 같은 channel내의 feature끼리는 highly correlated 되어 있지만, 각 channel끼리는 다른 filter를 적용했으므로 독립적이다. 따라서, 각 channel의 feature를 연산한 후 각 channel간의 정보를 나중에 합쳐야한다. 하지만 기존의 convolution은 이 두 개를 한 번에 처리해야 했으므로 inefficient하며 feature의 특성을 제대로 반영할 수 없다. 
    - **filter의 크기 = $$W \times H  + D$$**

- sub-separable convolution(grouped convolution)
    - $$SupSepConv(W,y)_{(i,j,k)}$$ = $$sigma_{w,h,d = 0}^{W,H,\frac{D}{g}} W_{(w,h,d)} \cdot y_{(i+w,j+h,kg+d)}$$
    - input tensor의 channel을 g등분한 후, 각각에 대하여 regular convolution을 하고, 다시 concatenation
    - regular convolution과 depthwise separable convolution의 중간에 위치
    - **filter의 크기 = $$\frac{W \times H \times D}{g}$$**

## 3.2 Super-separable convolutions
- super-separable convolution
    - $$SuperSepConv(W_{p}, W_{d}, y)_{(i,j,k)}$$ = $$DepthwiseSepConv(W_{p}^{k}, W_{d}^{k}, y[i,j,kg:(k+1)g])_{(i,j)}$$
    - input tensor의 channel을 g등분한 후, 각각에 대하여 depthwise separable convolution을 하고, 다시 concatenation
    - **filter의 크기 = $$W \times H + frac{D}{g}$$**

## 3.3 Parameter count comparison across convolution types


## 3.4 Filter dilation and convolution window size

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
- [https://blog.yani.io/filter-group-tutorial/](https://blog.yani.io/filter-group-tutorial/)
- Ybigta deepNLP-study