# 1. Abstract
**convolution을 factorizing(분해)하여 더 효율적인 Network를 구성**

-----

# 2. Introduction
- 2014년 ILSVRC에서 좋은 성적을 보여준 VGGNet과 GoogLeNet은 2012년 ILSVRC의 우승자인 AlexNet보다 더 깊어졌고, 성능도 개선됨
- GoogLeNet은 VGGNet이나 AlexNet보다 parameter의 수가 적으며, 연산량도 훨씬 줄어들게 되므로 더 효율적
- 하지만, GoogLeNet은 구조가 복잡하여 응용하거나 변형하기에 어려움
- 이 논문에서는 Inception을 변형하여 효율성을 증대시킴

-----

# 3. General Design Principles
1. Avoid representational bottlenecks, especially early in the network.
    - 병목구간처럼 데이터가 축약됐다가 다시 들어나는 형태는 바람직하지 않음
    - 즉, 데이터는 전체적이 Network에 따라서 서서히 차원이 줄어들어야 함

2. Higher dimensional representations are easier to process locally within a network.
    - 차원의 크기가 크다면, 국지적으로 처리하는 것이 편하다.
    - 따라서, convolution을 할 때 더 국지적으로 집중을 더 잘 할 수 있고 feature를 더 많이 추출할 수 있다.
    - 뿐만 아니라, 학습도 빠르게 해주는 효과가 있다.

3. Spatial aggregation can be done over lower dimensional embeddings without much or any loss in representational power.
    - 한 embedding을 낮은 차원의 embedding으로도 공간적 통합을 하는 것은 정보의 손실이 거의 없다.
    - 차원을 축소하더라도, 인접한 unit과의 상관관계는 소실되지 않음. 즉, 정보전달에 큰 영향이 없음
    - 차원의 감소는 학습을 빠르게 한다.

4. Balance the width and depth of the network.
    - layer의 depth와 width 모두 Network에서 중요하다. 하지만, 컴퓨터 자원은 제한되어 있으니 잘 분배되어야한다.

-----

# 4. Factorizing Convolutions with Large Filter Size
- GoogLeNet의 좋은 결과는 dimension reduction의 영향이 크다.
    - 3x3, 5x5 convolution 이전에 1x1 convolution을 통한 dimension reduction
- parameter의 수를 줄여 computational cost를 줄임
    - 더 빠른 학습이 가능
    - 절약된 컴퓨터 자원은 모델의 성능을 더 높이는 것에 사용 될 수 있음

# 4.1 Factorization into smaller convolutions


# 4.2 Spatial Factorization into Asymmetric Convolutions

-----

# 5. Utility of Auxiliary Classifiers

-----

# 6. Efficient Grid Size Reduction

-----

# 7. Inception-v2

-----

# 8. Model Regularization via Label Smoothing

-----

# 9. Training Methodology

-----

# 10. Performance on Lower Resolution Input

-----

# 11. Experimental Results and Comparisons

-----

# 12. Conclusions

-----

# 13. Reference
- [https://arxiv.org/abs/1512.00567](https://arxiv.org/abs/1512.00567)
- [https://norman3.github.io/papers/docs/google_inception](https://norman3.github.io/papers/docs/google_inception)
- [https://laonple.blog.me/220686328027](https://laonple.blog.me/220686328027)