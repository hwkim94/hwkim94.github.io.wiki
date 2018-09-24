# 1. Abstract
- one-stage detector는 빠르지만 성능이 two-stage detector에 비해서 떨어진다.
    - 극단적인 foreground-background class 불균형 때문에 발생하는 문제
    - region proposal의 대부분이 background(negative) image이므로 굉장히 class가 불균형적임

- focal loss
    - object detection을 위한 loss function을 새로 정의
    - well-classified example(background)의 weight를 낮추고 hard example(object)의 weight는 높이는 방식
    - well-classified example(background)이 hard example(object)의 학습을 방해 못하도록 함

- RetinaNet
    - one-stage detector이지만, two-stage detector의 성능을 보여줌

-----

# 2. Introduction
![fig1-2](https://files.slack.com/files-pri/T1J7SCHU7-FCZNPDZ6X/fig1.png?pub_secret=6dc8cff55a)
- two-stage detector
    - sparse한(object보다 background가 훨씬 많으므로) object 후보군을 생성하고, 각 후보군에서 CNN으로 object를 분류하는 방식
    - SS, RPN과 같은 방식으로 object 후보군을 줄여가는 방식으로 background를 filtering해서 class imbalance를 처리함

- one-stage detector
    - dense한 object 후보군과 각 후보군의 class를 동시에 예측하는 방식
    - object 후보군을 줄이는 방식을 사용하지 않기 때문에 너무 많은 background 때문에 학습이 영향을 받음 

- focal loss
    - class imbalance를 해결하기 위한 loss function
    - 동적으로 cross-entropy의 크기를 조절
    - 학습하기 쉬운 background의 loss를 줄이고 학습하기 어려운 object에 집중하도록 설계

- RetinaNet
    - one-stage detector
    - feature pyramid, anchor boxes 사용

-----

# 3. Related Work
- Classic Object Detectors
- Two-stage Detectors
- One-stage Detectors
- Class Imbalance
- Robust Estimation

-----

# 4. Focal Loss
- cross entropy
    - cross entropy = $$-ylog(p) -(1-y)log(1-p)$$

- rewritten cross entropy 
    - rewritten cross entropy = $$ -log(p_t)$$
    - $$p_t$$ = $$$$

## 4.1 Balanced Cross Entropy
## 4.2 Focal Loss Definition
## 4.3 Class Imbalance and Model Initialization
## 4.4 Class Imbalance and Two-stage Detectors

-----

# 5. RetinaNet Detector
## 5.1 Archtecture
### 5.1.1 Feature Pyramid Network Backbone
### 5.1.2 Anchors
### 5.1.3 Classification Subnet
### 5.1.4 Box Regression Subnet

## 5.2 Inference and Training
### 5.2.1 Inference
### 5.2.2 Focal Loss
### 5.2.3 Initialization
### 5.2.4 Optimization

-----

# 6. Experiments
## 6.1 Training Dense Detection
### 6.1.1 Network Initialization
### 6.1.2 Balanced Cross Entropy
### 6.1.3 Focal Loss
### 6.1.4 Analysis of the Focal Loss
### 6.1.5 Online Hard Example Mining (OHEM)
### 6.1.6 Hinge Loss

## 6.2 Model Architecture Design
### 6.2.1 Anchor Density
### 6.2.2 Speed versus Accuracy

## 6.3 Comparison to State of the Art

-----

# 7. Conclusion

-----

# 8. Reference
- [https://arxiv.org/abs/1708.02002](https://arxiv.org/abs/1708.02002)
- [https://m.blog.naver.com/PostView.nhn?blogId=sogangori&logNo=221087066947&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F](https://m.blog.naver.com/PostView.nhn?blogId=sogangori&logNo=221087066947&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F)