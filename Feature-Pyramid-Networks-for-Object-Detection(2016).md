# 1. Abstract
- feature pyramid
    - 다양한 scale의 object를 찾기 위한 방법
    - 하지만, 연산이 많다는 단점이 존재

- FPN(Feature Pyramid Network)
    - top-down architecture with lateral connection 사용

-----

# 2. Introduction
![fig1]()
- Featurized image pyramid
    - hand-engineered feature를 사용하여 pyramid 구성하기 때문에 다양한 scale에 대하여 학습
    - 각 level에서 독립적으로 feature를 추출하여 object detection
    - 하지만, 연산량과 시간 관점에서 비효율적이며 현실에 적용하기 어려움

- Single feature map
    - conv layer가 scale 변화에 robust하기 때문에, conv layer를 통해서 feature를 압축
    - 하지만, multi-scale feature representation을 사용하지 않으므로 성능이 부족

- Pyramidal feature hierarchy
    - 서로 다른 scale의 feature map을 사용하여 multi-scale feature representation 추출
    - 각 level에서 독립적으로 feature를 추출하여 object detection
    - 하지만, 이미 계산되어 있는 higher-resolution map을 재사용하지 않음

- Feature Pyramid Network
    - top-down pathway과 lateral connection을 이용하여 저해상도와 고해상도를 묶음
    - multi-scale feature representation을 효율적으로 사용

-----

# 3. Related Work
- Hand-engineered features and early neural networks
- Deep ConvNet object detectors
- Methods using multiple layers

-----

# 4. Feature Pyramid Networks
## 4.1 Bottom-up pathway
## 4.2 Top-down pathway and lateral connections

-----


# 5. Applications
## 5.1 Feature Pyramid Networks for RPN
## 5.2 Feature Pyramid Networks for Fast R-CNN

-----

# 6. Experiments on Object Detection
## 6.1 Region Proposal with RPN
### 6.1.1 Ablation Experiments
### 6.1.1.1 Comparisons with baselines
### 6.1.1.2 How important is top-down enrichment?
### 6.1.1.3 How important are lateral connections?
### 6.1.1.4 How important are pyramid representations?

## 6.2 Object Detection with Fast/Faster R-CNN
### 6.2.1 Fast R-CNN (on fixed proposals)
### 6.2.2 Faster R-CNN (on consistent proposals)
### 6.2.2.1 Sharing features
### 6.2.2.2 Running time

### 6.2.3 Comparing with COCO Competition Winners

-----

# 7. Extensions: Segmentation Proposals
## 7.1 Segmentation Proposal Results

-----

# 8. Conclusion

-----

# 9. Reference
- [https://arxiv.org/abs/1612.03144](https://arxiv.org/abs/1612.03144)
- [http://jeonseoungseon.blogspot.com/2017/06/fpn.html](http://jeonseoungseon.blogspot.com/2017/06/fpn.html)
- [https://medium.com/@lsrock125/feature-pyramid-networks-for-object-detection-%EB%85%BC%EB%AC%B8%EC%9D%BD%EA%B8%B0-e4e577c4b423](https://medium.com/@lsrock125/feature-pyramid-networks-for-object-detection-%EB%85%BC%EB%AC%B8%EC%9D%BD%EA%B8%B0-e4e577c4b423)