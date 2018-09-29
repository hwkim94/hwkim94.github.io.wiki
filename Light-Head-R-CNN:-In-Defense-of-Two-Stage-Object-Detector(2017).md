# 1. Abstract
- 'two-stage detector는 왜 느릴까?' 라는 고찰
    - body(region proposal) 이후에 heavy head(bounding box regression, label classification)한 구조를 가짐
    - 예를 들어, Faster R-CNN의 경우 body 이후에 각각의 RoI에 대하여 2개의 fc layer가 존재

-----

# 2. Introduction
![fig1]()
- one-stage detector
    - bounding box와 label을 하나의 layer를 통해 예측
    - 빠르다는 장점

- two-stage detector
    - body(region proposal)와 head(recognition of proposal)로 구성
    - 느리지만 좋은 성능

- two-stage detector의 단점
    - backbone network 이후에 heavy head를 가지기 때문에 연산량이 많아 속도에 큰 영향을 가짐
    - 예를 들어, Faster R-CNN은 per-region proposal이므로 각각의 RoI에 2개의 fc layer 존재
    - 예를 들어, R-FCN은 비록 모든 RoI의 연산은 공유하지만 여전히 모델 규모에 따라 연산량이 크게 증가

- Light-Head R-CNN
    - efficient accurate two-stage detector
    - large-kernel separable convolution을 적용하여 light head(thin feature maps)을 가짐

-----

# 3. Related works
- R-CNN 계열
- FPN
- SPPnet
- YOLO
- SSD

-----

# 4. Our Approach
## 4.1 Light-Head R-CNN
### 4.1.1 R-CNN subnet
### 4.1.2 Thin feature maps for RoI warping

## 4.2 Light-Head R-CNN for Object Detection
### 4.2.1 Basic feature extractor
### 4.2.2 Thin feature maps
### 4.2.3 R-CNN subnet
### 4.2.4 RPN

-----

# 5. Experiments
## 5.1 Implementation Details

## 5.2 Ablation Experiments
### 5.2.1 Baselines
### 5.2.2 Thin feature maps for RoI warping
### 5.2.2.1 Large separable convolution
### 5.2.3 R-CNN subnet

## 5.3 Light-Head R-CNN: High Accuracy
## 5.4 Light-Head R-CNN: High Speed

-----

# 6. Conclusion

-----

# 7. Reference
- [https://arxiv.org/abs/1711.07264](https://arxiv.org/abs/1711.07264)
- [https://github.com/MagmaTart/Paper-Reading/blob/master/summarys/Light-Head-R-CNN.md](https://github.com/MagmaTart/Paper-Reading/blob/master/summarys/Light-Head-R-CNN.md)
