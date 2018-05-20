# 1. Abstract
- 2012 ILSVRC 우승작
- 최초로 GPU를 통한 연산

-----

# 2. Introduction
- 더 좋은 성능을 보이기 위해서는 많은 데이터와, 강력한 모델이 필요
- CNN
    - 많은 image를 학습하기 위해서는 모델의 capacity가 커야하는데, 이를 CNN이 해결
    - width, height, depth를 조절하여 모델의 capacity를 결정
    - 더 적은 connection과 parameter를 가지고 있으므로 상대적으로 학습하기 쉬움
    - 주변 pixel의 정보도 같이 활요하므로 정보를 잘 담고있음

- GPU
    - 하지만, 여전히 CNN도 많은 연산량을 가지고 있음
    - GPU를 통해 해결


-----

# 3. DataSet
- ILSVRC-2010

-----

# 4. Architecture
## 4.1 ReLU Nonlinearity
## 4.2 Training on Multiple GPUs
## 4.3 Local Response Normalization
## 4.4 Overlapping Pooling
## 4.5 Overall Architecture

-----

# 5. Reducing Overfitting
## 5.1 Data Augmentation
## 5.2 Dropout

-----

# 6. Details of learning

-----

# 7. Results
## 7.1 Qualitative Evaluations

-----

# 8. Discussion

-----

# 9. Reference

- [https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf)