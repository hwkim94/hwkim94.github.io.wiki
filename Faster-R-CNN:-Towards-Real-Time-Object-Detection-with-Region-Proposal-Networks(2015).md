# 1. Abstract
- Faster R-CNN은 Fast R-CNN에 Region Proposal Network(RPN)을 도입
    - fully convolutional network(FCN)로 이루어져있으며, object의 bound와 object score를 계산한다. 
    - RPN의 output과 Fast R-CNN의 결과를 합치는 과정에서 attention mechanism을 사용
    - RPN은 image의 어느 부분에 집중해야할지 알려주는 역할 
    - Region proposal의 속도를 향상

-----

# 2. Introduction
- proposal들이 CNN feature를 공유하는 방식을 통해 속도가 빨라졌지만, Selective Search를 사용하는 Region proposal method는 greedy하게 진행되기 때문에 모델의 다른 부분에 비하면 속도가 많이 느리다는 단점이 존재
    - 따라서, region proposal의 속도를 높이기 위하여 RPN이라는 CNN layer를 사용 

- RPN
    - CNN을 통해 region proposal을 생성하는 layer
    - 다양한 범위의 scale의 object detection을 위하여 anchor box multiple scale 방식을 사용
    - RPN과 Fast R-CNN을 모두 학습시키기 위하여 object detection과 region proposal을 번갈아가면서 학습하기 때문에 빠르게 학습

-----

# 3. Related Work
- Object Proposals
- Deep Networks for Object Detection

-----

# 4. Faster R-CNN
![faster r-cnn](https://files.slack.com/files-pri/T1J7SCHU7-FCYQ7EFEG/faster.png?pub_secret=26474c5fe4)
- Modules
    - region proposal을 위한 FCN-based의 RPN
    - object detection을 위한 Fast R-CNN

- Attention
    - attetion을 사용하여 RPN이 Fast R-CNN이 어느 부분을 'look'해야할지 알려주는 구조

- sharing CNN layer
    - RPN과 Fast R-CNN이 하단의 같은 CNN layer을 공유

## 4.1 Region Proposal Networks
![rpn](https://files.slack.com/files-pri/T1J7SCHU7-FCZ0LV7M0/rpn.png?pub_secret=75c72a8d99)
- RPN
    - fully convolutional network로 구성
    - Fast R-CNN과 공유하는 하단의 CNN layer의 output을 input으로 사용
    - region proposal과 objectness score의 리스트를 반환
    
- Region Proposal
    - RPN의 input에 $$n \times n$$ filter를 sliding 시키며 feature map을 추출
    - sliding window로 생긴 각각의 feature map을 intermediate layer를 통하여 fixed size의 feature로 mapping
    - 해당 feature은 각각 bounding box regression layer와 box classification layer의 input으로 사용

### 4.1.1 Anchors
![anchor](https://files.slack.com/files-pri/T1J7SCHU7-FCYT10ZMZ/anchor.png?pub_secret=3c427ec7cb)

#### 4.1.1.1 Translation-Invariant Anchors
#### 4.1.1.2 Multi-Scale Anchors as Regression References

### 4.1.2 Loss Function
### 4.1.3 Training RPNs

## 4.2 Sharing Features for RPN and Fast R-CNN
## 4.2.1 4-Step Alternating Training

## 4.3 Implementation Details

-----

# 5. Experiments
## 5.1 Experiments on PASCAL VOC
### 5.1.1 Ablation Experiments on RPN
### 5.1.2 Performance of VGG-16
### 5.1.3 Sensitivities to Hyper-parameters
### 5.1.4 Analysis of Recall-to-IoU
### 5.1.5 One-Stage Detection vs. Two-Stage Proposal + Detection

## 5.2 Experiments on MS COCO
### 5.2.1 Faster R-CNN in ILSVRC & COCO 2015 competitions

## 5.3 From MS COCO to PASCAL VOC

-----

# 6. Conclusion

-----

# 7. Reference
- [https://arxiv.org/abs/1506.01497](https://arxiv.org/abs/1506.01497)
- [https://curt-park.github.io/2017-03-17/faster-rcnn/](https://curt-park.github.io/2017-03-17/faster-rcnn/)
- [https://laonple.blog.me/220782324594](https://laonple.blog.me/220782324594)
- [http://mark12kim.blogspot.com/2017/10/faster-r-cnn.html](http://mark12kim.blogspot.com/2017/10/faster-r-cnn.html)
- [https://medium.com/@lsrock125/faster-r-cnn-%EB%85%BC%EB%AC%B8%EC%9D%BD%EA%B8%B0-1a7fdc9c43ee](https://medium.com/@lsrock125/faster-r-cnn-%EB%85%BC%EB%AC%B8%EC%9D%BD%EA%B8%B0-1a7fdc9c43ee)
- [https://www.youtube.com/watch?v=kcPAGIgBGRs](https://www.youtube.com/watch?v=kcPAGIgBGRs)