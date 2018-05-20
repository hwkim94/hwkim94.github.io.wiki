# 1. Abstract
- 2012 ILSVRC 우승작
- 최초로 딥러닝에 GPU를 통한 연산을 도입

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
### 4.1.1 Fault of Other Activation Functions
![activation]()
- sigmoid
    - $$\mid x \mid$$가 커질 경우, gradient가 0과 가까워지기 때문에, chain rule을 사용하는 gradient descent기법에서 gradient vanishing 문제가 발생할 위험이 크다.
    - gradient는 chain rule에 의하여 input값에 영향을 받게 되는 특성이 있다. 또한, sigmoid의 결과값은 $$[0,1]$$범위에 존재하므로 다음 layer의 input값은 반드시 양수가 된다. 따라서 모든 parameter의 gradient값이 항상 같은 부호를 같게 되므로, gradient descent시에 지그재그로 움직이게 된다.


### 4.1.2 ReLu
![relu]()
- ReLU가 gradient descent 연산에서 다른 activation function보다 더 빠르게 학습됨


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
- [https://ujjwalkarn.me/2016/08/09/quick-intro-neural-networks/](https://ujjwalkarn.me/2016/08/09/quick-intro-neural-networks/)
- [https://m.blog.naver.com/PostView.nhn?blogId=laonple&logNo=220654387455&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F](https://m.blog.naver.com/PostView.nhn?blogId=laonple&logNo=220654387455&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F)
- [http://nmhkahn.github.io/NN](http://nmhkahn.github.io/NN)