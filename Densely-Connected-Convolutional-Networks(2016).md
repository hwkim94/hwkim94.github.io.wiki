# 1. Abstract
- 기존에 resNet이 성능이 좋았던 것은 input과 가까운 layer와 output과 가까운 layer가 connected 되어 있기 때문

- denseNet에서는 모든 layer끼리 연결시켜서 model을 구성
    - 즉, preceding layer의 모든 feature map이 subsequent layer의 input이 됨
    - $$L$$개의 layer가 있으면 $$\frac{L(L+1)}{2}$$ 개의 connection 존재

- denseNet의 장점
    - vanishing gradient 해결
    - feature propagation 강화
    - feature의 재사용
    - parameter 수의 감소
    
-----

# 2. Introduction
- CNN 모델은 처음에 제시되었던 것보다 훨씬 깊어지고 있다.
    - 이로 인해 vanishing gradient 문제 발생
    - 이 문제를 해결하는 방안이 많이 제시, 대표적으로 resNet, highway Network, Fractal Net
    - 이러한 모델들의 공통점은 shortcut path를 사용

## 2.1 denseNet
- layer간의 정보 흐름을 최대화하기 위하여 모든 layer를 연결
    - feed-forward한 특성을 보존하기 위하여 previous layer는 모든 subsequent layer의 input으로 사용됨
    - **resNet과 달리 feature map들의 summation을 사용하지 않고, concatenation 사용**
    - 따라서, $$l$$-th layer는 $$l$$개의 input을 가지게 되며,  $$l$$-th layer의 output은 $$L-l$$개의 layer의 input으로 사용됨

- 기존의 모델들보다 더 적은 parameter 사용
    - 기존의 모델들은 많은 parameter를 사용하여 보존되어야 하는 정보와 새로 만들어내는 정보를 subsequent layer로 전달
    - resNet은 이러한 두 부분을 분리하였고, denseNet도 이러한 철학을 반영
    - **resNet의 경우는 각 layer마다 weight를 가지므로 모델이 무겁지만, denseNet의 경우는 각 layer에서 'collective knowledge(집단지성)'을 합치는 weight만 가지고, 이전의 정보를 그대로 보존하므로 상대적으로 가벼움**
    - 모델의 마지막 부분에서 모든 feature들을 고려하여 decision

- gradient의 흐름이 향상됨
    - 모든 layer가 gradient에 바로 접근 가능. 따라서, 모델이 깊어져도 학습이 가능
    - 즉, 더 쉽게 학습이 됨
    - regularizing 효과




-----

# 3. Related Work
- cascade structure
- Highway Networks
- ResNet
- GoogLeNet
- NIN, DSN, DFN

-----

# 4. DenseNet

-----

# 5. Experiment
## 5.1 Dataset
## 5.2 Training
## 5.3 Classification Results on CIFAR and SVHN
## 5.4 Classification Results on ImageNet

-----

# 6. Discussion

-----

# 7. Conclusion

-----

# 8. Reference
- [https://arxiv.org/abs/1608.06993](https://arxiv.org/abs/1608.06993)
- [http://openresearch.ai/t/densenet-densely-connected-convolutional-networks/42](http://openresearch.ai/t/densenet-densely-connected-convolutional-networks/42)