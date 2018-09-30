# 1. Abstract
- per-region subnetwork는 많은 시간을 소모하므로, R-FCN에서는 모든 region이 연산을 공유
    - 연산 공유를 통해 발생하는 object detection의 translation variance(object의 위치가 바뀌면 detection의 결과도 바뀌어야 함)를 해결하기 위하여 position-sensitive score map 적용
    

-----

# 2. Introduction
![fig1](https://files.slack.com/files-pri/T1J7SCHU7-FD3PQ1E4U/fig1.png?pub_secret=a0b3f80240)
- image classification
    - translation invariance
    - object의 label만 예측하면 되므로 object의 위치가 바뀌어도 크게 영향을 받지 않기 때문에 FCN을 통하여 모든 연산을 공유해도 큰 영향을 받지 않음

- image detection
    - translation variance
    - object의 label과 position을 예측해야하며, object의 위치가 바뀌면 결과도 바뀌어야 함
    - 하지만, FCN은 translation invariance한 특성을 가지고 있기 때문에 detection에 적합하지 않음
    - 이를 위하여 per-region computation을 하면, 많은 시간과 연산을 필요로 하기 때문에 비효율적

- R-FCN(Region-based Fully Convolutional Network)
    - shared fully convolutional architecture
    - position-sensitive score map을 통해 FCN에 translation variance한 성질을 통합
    - position-sensitive score map은 position 정보를 encoding
    - position-sensitive RoI pooling을 통하여 position-sensitive score map의 position정보를 예측에 사용
    - detection을 위한 추가적인 fc layer 혹은 conv layer는 없음
 
-----

# 3. Our approach
![fig2](https://files.slack.com/files-pri/T1J7SCHU7-FD51799AT/fig2.png?pub_secret=6ae8769a9f)

## 3.1 Overview
- two-stage detector
- not per-region computation

### 3.1.1 R-FCN
1. feature extraction by convolution
2. region proposal using feature map by RPN
3. produce position-sensitive score map using feature map
    - 각각의 $$(C+1)$$개의 class 마다 $$k^2$$개의 score map 생성
    - 즉, $$k^2 (C+1)$$ channel 생성
    - $$k$$ = spatial grid
    - $$(C+1)$$ = # of class + background

4. position-sensitive RoI pooling
    - 각각의 RoI마다 RoI pooling을 하여 $$k \times k times (C+1)$$ tensor 생성
    - 각각의 $$k \times k$$개의 RoI grid는 $$k^2$$개의 score map 중에서 하나씩 pooling()
    - 특정 위치를 학


## 3.2 Backbone architecture
## 3.3 Position-sensitive score maps & RoI pooling
## 3.4 Training
## 3.5 Inference
## 3.6 À trous and stride
## 3.7 Visualization


-----

# 4. Related Work

-----

# 5. Experiments
## 5.1 Experiments on PASCAL VOC
### 5.1.1 Comparisons with Other Fully Convolutional Strategies
### 5.1.1.1 Naïve Faster R-CNN
### 5.1.1.2 Class-specific RPN
### 5.1.1.3 R-FCN without position-sensitivity

### 5.1.2 Comparisons with Faster R-CNN Using ResNet-101
### 5.1.3 On the Impact of Depth
### 5.1.4 On the Impact of Region Proposals

## 5.2 Experiments on MS COCO

-----

# 6. Conclusion and Future Work

-----

# 7. Reference
- [https://arxiv.org/abs/1605.06409](https://arxiv.org/abs/1605.06409)
- [http://openresearch.ai/t/r-fcn-object-detection-via-region-based-fully-convolutional-networks/78](http://openresearch.ai/t/r-fcn-object-detection-via-region-based-fully-convolutional-networks/78)

