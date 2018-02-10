Welcome to the hwkim94.github.io wiki!

# 1. Abstract
- [resNet](https://hwkim94.github.io/cnn/deeplearning/paperreview/2018/02/10/resNet1.html)이 왜 성능이 좋은지에 대한 논문
- resNet은 서로 다른 길이의 path들의 collection이다.
    - path끼리의 연관성이 적다
    - 여러 길이의 path들은 *ensemble*과 같은 역할을 한다.
- 실제로 모델에 많은 영향을 미치는 것은 짧은 path
    - 만약 110-layers model이라면, 실제로는 10-34 layers 깊이의 path들이 핵심

-----

# 2. Introduction
-resNet
    - shortcut path는 데이터를 바로 다른 레이어로 보낼 수 있다.
    - resNet을 통하여 더 깊게 모델을 만들 수 있다.
    - **test시에 layer를 빼도 크게 영향이 없다.**(VGG의 경우, 하나만 빼도 치명적)
- path의 길이는 binomial distribution을 따른다.
    - n개의 layer라면, n/2-layer를 지나는 path가 가장 많음
    - 실제로 gradient에 영향을 미치는 path는 n/2보다 짧은 path
- **resNet은 모델이 깊어지며 발생하는 vanishing gradient 문제를 해결해서 성능이 좋은 것이 아니라, 깊어질수록 effective path를 많이 만들어 ensemble과 같은 역할을 해서 성능이 좋은 것**

## Unraveled View
![unraveled View](https://files.slack.com/files-pri/T1J7SCHU7-F982X10EA/unrabeled.png?pub_secret=b25bbbc12f)
- network를 펼쳐놓은 형태

-----

# 3. Related Work
- The sequential and hierarchical computer vision pipeline
- Residual networks
- Highway networks
    - $${y_{i+1}} = {f_{i+1}}({y_{i}}) \cdot {t_{i+1}}({y_{i}}) + {y_{i}} \cdot (1-{t_{i+1}}({y_{i}}))$$
    - residual network의 일반형
    - main path와 shortcut path에 곱해질 가중치값을 학습
- Investigating neural networks
- Ensembling
- Dropout

-----

# 4. The unraveled view of residual networks

-----

# 5. Lesion study

-----

# 6. The importance of short paths in residual networks

-----

# 7. Discussion

-----

# 8. Conclusion

-----

# 9. Reference
- [https://arxiv.org/abs/1605.06431](https://arxiv.org/abs/1605.06431)