# 1. Abstract
- YOLO는 image detection을 bounding box problem과 class probability 문제로 생각
    - 과거의 모델은 대부분 classification에서 detection으로 목적을 변경한 모델

- YOLO는 하나의 Neural Network로 bounding box와 class probability를 모두 예측하는 모델
    - 다른 모델에 비하여 빠르기 때문에 실시간 처리가 가능
    - 성능이 조금 뒤쳐지는 단점이 존재하기는 하지만, 배경에 대한 FP(false positive)는 낮음
    - 즉, 객체에 대한 general representation을 학습

-----

# 2. Introduction
![fig1](https://files.slack.com/files-pri/T1J7SCHU7-FCZ7XD8NR/fig1.png?pub_secret=548090b04f)
- 사람은 image를 봤을 때, 빠르고 정확하게 어떤 Object들이 어디에 위치해 있고 어떤 상황인지 한 눈에 파악 가능

- R-CNN
    - potential bounding box를 생성하고 각각의 bounding box마다 classifier를 수행한 후에 다시 bounding box를 정리하는 방식
    - pipeline이 복잡하고 각각의 component가 각각 학습되기 때문에 속도가 느림

- YOLO
    - unified model
    - object detection을 single regression problem으로 생각
    - bounding box와 class probability를 동시에 추론
    - single convolutional network가 동시에 여러 개의 bounding box와 type을 예측
    - full image를 학습

- YOLO의 장점
    - detection을 single regression problem으로 치환했기 때문에 pipeline이 간단하여 빠름
    - full image를 학습하기 때문에 appearance뿐만 아니라 class의 context 정보도 학습가능하여 background에 관한 error가 낮음
    - object의 generalizable representation을 더 잘 학습하기 때문에 train data와 test data의 domain이 달라져도 좋은 성능을 보여준다.

- YOLO의 단점
    - 성능이 다른 모델에 비해 조금 떨어진다.

-----

# 3. Unified Detection
![yolo](https://files.slack.com/files-pri/T1J7SCHU7-FD0FHTLDU/fig2.png?pub_secret=634a9b9f3d)
- object detection의 bounding box와 class probability를 single neural network로 통합
- 전체 image에서 동시에 bounding box와 object class를 예측
- 즉, 물체를 각각 찾는 것이 아니라, 전체 image를 고려하여 찾는 것

1. 먼저 image를 $$S \times S$$개의 grid cell로 나눔
2. 각각의 grid cell은 $$B$$개의 bounding box들을 만들고, 각각의 box에 대하여 confidence score를 계산
    - confidence score = $$P(Object) \times IoU$$
    - confidence score는 'box 안에 object가 얼마나 있는가?'와 'object인지 아닌지를 얼마나 잘 예측했는가?'를 반영
    - 따라서, 각 bounding box는 (x,y,w,h)와 confidence score라는 5개의 value로 구성
    - (x,y) = bounding box의 중심좌표
3. 각각의 grid cell은 $$C$$개의 object class에 대하여 조건부 확률을 예측
    - 조건부 확률 = $$P(class_i \mid Object)$$
    - box의 개수에 상관없이 하나의 grid cell에서는 하나의 확률set $$(P(class_1 \mid Object), \cdots , P(class_C \mid Object))$$만 예측
4. 실제 bounding box를 예측할 때는 confidence score와 conditional class probability를 곱해서class-specific confidence score를 계산
    - class-specific confidence score = $$P(class_i \mid Object) \times P(Object) \times IoU$$ = $$P(class_i) \times IoU$$
    - 즉, 각 box마다 '각 class에 대한 확률'과 '얼마나 box가 잘 만들었는지'를 나타냄

## 3.1 Network Design
![fig3](https://files.slack.com/files-pri/T1J7SCHU7-FCYHAM22V/fig3.png?pub_secret=7dd2b2d0ae)


## 3.2 Training
## 3.3 Inference
## 3.4 Limitations of YOLO

-----

# 4. Comparison to Other Detection Systems
## 4.1 Deformable parts models
## 4.2 R-CNN
## 4.3 Other Fast Detectors
## 4.4 Deep MultiBox
## 4.5 OverFeat
## 4.6 MultiGrasp

-----

# 5. Experiments
## 5.1 Comparison to Other Real-Time Systems
## 5.2 VOC 2007 Error Analysis
## 5.3 Combining Fast R-CNN and YOLO
## 5.4 VOC 2012 Results
## 5.5 Generalizability: Person Detection in Artwork

-----

# 6. Real-Time Detection In The Wild

-----

# 7. Conclusion

-----

# 8. Reference
- [https://arxiv.org/abs/1506.02640](https://arxiv.org/abs/1506.02640)
- [https://curt-park.github.io/2017-03-26/yolo/](https://curt-park.github.io/2017-03-26/yolo/)
- [https://jamiekang.github.io/2017/06/18/you-only-look-once-unified-real-time-object-detection/](https://jamiekang.github.io/2017/06/18/you-only-look-once-unified-real-time-object-detection/)
- [https://mc.ai/yolounified-real-time-object-detection%EB%85%BC%EB%AC%B8%EC%9D%BD%EA%B8%B0/](https://mc.ai/yolounified-real-time-object-detection%EB%85%BC%EB%AC%B8%EC%9D%BD%EA%B8%B0/)