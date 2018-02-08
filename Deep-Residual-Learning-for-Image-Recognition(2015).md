# Abstract
- residual : 남은, 나머지의, 잔여의
- model을 더 깊게 만드는 것이 목적
- resNet을 통하여 layer가 깊어질수록 성능이 좋아짐

# Introduction
- network depth is crucial importance, 하지만 layer가 늘어날 수록 문제가 발생
- vanishing/exploding gradient문제가 발생
    - normalized initialization과 intermediate normalization layers(batch normalization)로 해결
- degradation problem 문제 발생
    - depth가 깊어져도 더 이상 error가 줄어들지 않고 오히려 늘어남
    - 이 문제를 해결하기 위해 residual learning을 제시
- residual learning
    - layer를 그냥 쌓는 것이 아니라 residual mapping을 통하여 쌓음
    - residual mapping = F(x) + x

## residual block
![residual block](https://files.slack.com/files-pri/T1J7SCHU7-F967PC3L4/rb.png?pub_secret=d4fd4fb528)

- shortcut connection(path)과 main connection(path)으로 나누어짐
    - shortcut connection : 1개 이상의 layer를 뛰어 넘는 것, 즉 identity mapping
    - main connection : 그대로 layer를 통과
- 두 path의 결과를 더해줘서 activation function에 넣어줌
- 이렇게 쌓은 모델이 optimize하기 더 쉽고, 더 깊은 모델을 만들어 성능이 좋아짐

# Related Work
### Residual Representations
### Shortcut Connections

# Deep Residual Learning
## Residual Learning
- multiple nonlinear layers가 complicated functions를 근사할 수 있다고 가정하면, residual functions도 근사 가능
- 따라서 H(x) = F(x) + x를 구현하지 않고, residual function F(x) = H(x) - x를 구현 후 변환
- identity mapping layer가 쌓이게 되면, 적어도 없는 것보다는 error가 커지지는 않음
    - 최소한 input 그대로를 output으로 내보냄
- 만약 학습과정에서 optimal function이 identity에 수렴하면, 어디가 문제인지 찾아낼 수 있음
    - 기존의 방식대로 학습한다면, 새로운 모델을 다시 학습시켜야하므로 보다 간편해짐 
    - identity와 수렴하는 이유 : shortcut path가 있으므로, layer가 0으로 수렴하면 identity가 됨

## Identity Mapping by Shortcuts
- input과 output의 차원이 같다면,
    - ![1](https://files.slack.com/files-pri/T1J7SCHU7-F965XUR7V/1.png?pub_secret=b5bc4bf6ab)
    - 만약 2개의 layer를 skip한다면, y = W1*ReLu(W2*x) + x

- input과 output의 차원이 다르다면, shortcut connection을 linear projextion
    - ![2](https://files.slack.com/files-pri/T1J7SCHU7-F95K36W4Q/2.png?pub_secret=8d5e0a41c1)

- 여러 개의 layer를 skip하면서 shortcut path를 만들어봤지만, 오직 한 개의 layer만 skip할 경우에는 y = Wx + x 형태의 linear layer가 되어버리므로 효과가 없음
- shortcut path는 parameter를 요구하지도 않고, computer complexity를 증가시키지도 않음
