# 1. Abstract
**RNN은 sequential data를 처리하는 것에서 강력하지만, 각 time step에서 previous hidden state를 사용하여 current hidden state를 연산해야하므로 병렬처리가 되지않기 때문에 데이터를 처리하는 것에 시간이 오래걸린다는 단점이 있다. QRNN은 convolution과 pooling을 통해 sequential data를 병렬처리하며 처리시간을 단축했다.**

-----

# 2. Introduction
QRNN은 CNN과 RNN의 장점을 섞어놓은 Architecture이다. CNN처럼 time step과 mini-batch를 통한 병렬처리가 가능하고, RNN처럼 각 element의 순서에 의존한다.

-----

# 3. Model
![model](https://files.slack.com/files-pri/T1J7SCHU7-F9GPA11MX/model.png?pub_secret=b489acf16b)


## 3.1 Variants
![model2](https://files.slack.com/files-pri/T1J7SCHU7-F9H9F3QFN/model2.png?pub_secret=aa348b6c08)

-----

# 4. Experiment
## 4.1 Sentiment Classification
## 4.2 Language Modeling
## 4.3 Character-level Neural Machine Translation

-----

# 5. Related Work

-----

# 6. Conclusion

-----

# 7. Reference
- [https://arxiv.org/abs/1611.01576](https://arxiv.org/abs/1611.01576)
- Ybigta deepNLP-study