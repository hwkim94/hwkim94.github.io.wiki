# 1. Summary
resNet의 성능을 확인하기 위하여 [original resNet](https://hwkim94.github.io/cnn/deeplearning/paperreview/2018/02/10/resNet1.html)과 [proposed resNet](https://hwkim94.github.io/cnn/deeplearning/paperreview/2018/02/11/resNet2.html)을 구현했다. 비교를 위하여 같은 layer 개수를 가진 CNN도 구현했다. 구현은 **tensorflow**로 했으며, 컴퓨팅 파워가 좋지는 않아서 학습시간은 대략 40시간정도 걸린 것 같다.

-----

# 2. Data set
원래 [논문](https://arxiv.org/abs/1512.03385)에서 사용했던 **CIFAR10** 데이터를 사용했다. 32X32X3 크기의 데이터이며 train set 50k, test set 10k로 구성되어 있으며, train set 중 10k를 validation set으로 사용했다. 

-----

# 3. Setting
- learning_rate = 0.005
- training_epochs = 50
- batch_size = 100

-----

# 4. Model
## 4.1 original resNet 
## 4.2 proposed resNet
## 4.3 32-layer CNN

-----

# 5. Result
## 5.1 Loss
![loss](https://files.slack.com/files-pri/T1J7SCHU7-F9BUB4YQ2/total_loss.png?pub_secret=8e697595dc)
- resNet의 경우 꾸준히 loss가 줄어들었지만, CNN의 경우 학습이 거의 되지 않았다.
    - CNN의 경우 layer수를 너무 많이 쌓아 학습이 잘 이뤄지지 않았다고 추정된다.
    - vanishing gradient나 local minimnum 문제가 발생한 것 같다.

- train loss의 경우 proposed resNet이 더 작았다.

- valid loss의 경우 서로 비슷했다. 특이한 점은 20 epoch부터는 증가하는 모양새를 보여준다. 
    - overfitting이 발생해서 그런 것으로 추정된다.

## 5.2 Accuracy
![acc](https://files.slack.com/files-pri/T1J7SCHU7-F9C2FHCS1/total_acc.png?pub_secret=0b261b7605)
- CNN의 경우 학습이 잘 되지 않았다.
- proposed resNet이 꾸준히 성능이 좋았다.

-----

6. Comment
처음에 논문의 Experiment 부분을 잘못읽어서 데이터의 크기가 훨씬 컸던 ImageNet 데이터에 맞는 모델을 만들어서 성능이 좋지않았다. 하지만 논문에서 CIFAR10 데이터를 대상으로 모델을 구현한대로 paramter의 수를 조정했더니, 그제서야 성능이 괜찮게 나왔다. 처음 구현해본 것이라 중간에 실수도 많았지만, 결과는 비교적 괜찮게 나온 것 같다.

-----

7. 코드