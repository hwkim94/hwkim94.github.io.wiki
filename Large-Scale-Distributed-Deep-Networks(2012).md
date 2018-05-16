# 1. Abstract
- TensorFlow의 전신인 DistBelief를 공개한 논문
- large-scale distributed training을 위한 algorithm 소개
    - Downpour SGD, Sandblaster L-BFGS

-----

# 2. Introduction
- DL의 경우 parameter와 data 등 scale이 커지면 accuracy도 높아짐
- GPU를 사용하면 학습속도가 빨라짐
    - 하지만, data의 용량이 너무 커서 GPU 혹은 CPU 용량에 적합하지 않아 사용이 불가능할 수도 있음
    - model의 scale을 낮춰 학습시키는 방법도 있지만, scale을 크게하는 것이 성능이 좋음

- 따라서, cluster환경을 통한 distributed learning을 framework인 DistBelief를 통해 제시
    - Model Parallelism within(via multi-threading) & across(via message passing) machine
    - Data Parallelism

- Downpour SGD
    - asynchronous SGD
    - Adagrad adaptive learning rates와 결합될 경우, nonconvex optimization에서도 좋은 성능

- L-BFGS
    - 다양한 종류의 SGD보다 성능이 훨씬 좋거나 비슷

- model의 size가 커질 경우, GPU보다 훨씨 빠름
- parameter의 개수가 커질 경우, ImageNet에서 state-of-the-art

-----

# 3. Previous work
- machine learning algorithm
- convex
- distributing gradient computation
- Model Parallelism, Data Parallelism
- MapReduce, GraphLab

-----

# 4. Model parallelism
![Model parallelism](https://files.slack.com/files-pri/T1J7SCHU7-FAR4KPHSS/mp.png?pub_secret=12c6aad9a2)

- model을 partition들로 나누어 각각 연산하는 것
    - 자신의 partition에 없는 다른 node(neuron)의 연산은 해당 node가 속해있는 partition을 담당하는 machine이 연산
    - 각 node의 연산 결과를 다른 node로 전달할 때, machine들간의 communication 발생

- large-scale model의 경우, 많은 parameter를 가지기 때문에 높은 연산비용을 가지게됨
    - Model Parallelism을 사용할 경우, network비용(communication 비용)이 기존 비용을 넘어설 때까지 분산처리 가능
    - fully-connected structure model보다 local-connected structure model이 적합

-----

# 5. Distributed optimization algorithms
![Distributed optimization](https://files.slack.com/files-pri/T1J7SCHU7-FAR4KN6NS/dis.png?pub_secret=fa296ba9be)

## 5.1 Downpour SGD
## 5.2 Sandblaster L-BFGS

-----

# 6. Experiments
## 6.1 Model parallelism benchmarks
## 6.2 Optimization method comparisons
## 6.3 Application to ImageNet

-----

# 7. Conclusions
** cluster of machines to train even modestly sized deep networks significantly faster than a GPU**

-----

# 8. Reference
-[http://www.cs.toronto.edu/~ranzato/publications/DistBeliefNIPS2012_withAppendix.pdf](http://www.cs.toronto.edu/~ranzato/publications/DistBeliefNIPS2012_withAppendix.pdf)