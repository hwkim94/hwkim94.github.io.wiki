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
    - 학습하기 쉬운 것들의 loss를 줄이고 학습하기 어려운 object에 집중하도록 설계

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
- cross entropy in binary classification
    - $$CE(y, p)$$ = $$-ylog(p) -(1-y)log(1-p)$$

- cross entropy in multi-class classification
    - $$CE(y_t, p_t)$$ = $$ \sum -y_t log(p_t)$$

## 4.1 Balanced Cross Entropy
- $$\alpha$$-balanced cross entropy
    - $$\alpha$$-CE(y_t, p_t)$$ = $$ \sum -\alpha_t(y_t log(p_t))$$
    - $$\sum \alpha_t$$ = 1
    - class의 중요한 정도를 조절

- focal loss의 baseline으로 사용

## 4.2 Focal Loss Definition
- object detection의 가장 큰 문제는 쉽게 분류되는 negatives(background)가 너무 많아 gradient에 큰 영향을 미치는 것
    - 따라서, class의 중요도 뿐만 아니라 문제의 난이도도 고려를 해야함
    - 하지만, $$\alpha$$-balancing은 class의 중요도만 고려할 뿐 쉬운 문제와 어려운 문제를 따로 구분하지는 않음

### 4.2.1 Focal Loss
- focal loss
    - $$FL(y_t, p_t)$$ = $$\sum -\alpha_t (1-p_t)^{\gamma} (y_t log(p_t))$$
    - $$(1-p_t)^{\gamma}$$ = modulating factor
    - $$\gamma$$ = tunable focusing parameter $$\in [0,5]$$ 
    - 쉬운 문제와 어려운 문제를 구분하여 loss를 적용

1. $$y_t$$ = 1 , $$p_t \approx$$ 1
    - modulating factor $$\approx$$ 0
    - 즉, 잘 맞추는 것에 대한 loss가 낮음

2. $$y_t$$ = 1 , $$p_t \approx$$ 0
    - modulating factor $$\approx$$ 1
    - 즉, 잘 못맞추는 것에 대한 loss는 거의 변화가 없음

3. $$\alpha$$
    - class별로 중요도를 부여

4. $$\gamma$$
    - 값이 커질수록 낮은 loss를 적용받는 범위가 넓어짐($$\gamma$$ =0일 경우, cross entropy와 동일)
    - 즉, 쉽다고 판단되는 문제들이 많아지므로 어려운 문제들에 더욱 집중하게 됨

## 4.3 Class Imbalance and Model Initialization
- class imbalance가 심할 경우, 학습 초기에 dominant class가 loss에 지배적인 영향을 미치게 되므로 학습이 불안정적
- 따라서, 이럴 경우에는 prior $$p$$를 도입하여 model initialization을 해주는 방식으로 안정적이게 학습이 되도록 해야함

## 4.4 Class Imbalance and Two-stage Detectors
- two-stage detector들이 class imbalance를 다루는 방식
    - cascade stage : SS 등의 방식으로 region proposal의 수를 줄여나가는 것
    - biased mini-batch : mini-batch에서 object와 background를 1:3 비율로 sampling하는 것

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