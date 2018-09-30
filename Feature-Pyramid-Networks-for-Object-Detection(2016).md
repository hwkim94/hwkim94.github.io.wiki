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
- Single feature map
- Pyramidal feature hierarchy
- Feature Pyramid Network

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