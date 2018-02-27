# 1. Abstract
**GRU와 LSTM의 성능을 비교한 논문이며, 결론적으로 성능이 비슷하다고 한다.**

-----

# 2. Introduction
**GRU와 LSTM이 성능은 비슷하지만, GRU가 CPU의 연산량이과 연산에 필요한 parameter 개수에 관해서 LSTM보다 효율적이다.**


-----

# 3. Background: Recurrent Neural Network
**RNN은 vanishing/exploding gradient로 인한 long-term dependency 문제가 있다. 이러한 문제점을 LSTM이나 GRU 같은 gating unit을 통해 극복가능하다.**


-----

# 4. Gated Recurrent Neural Networks
![lstm, gru](https://files.slack.com/files-pri/T1J7SCHU7-F9F7AQ152/model.png?pub_secret=11d41cce4e)

## 4.1 LSTM
![lstm](https://files.slack.com/files-pri/T1J7SCHU7-F9F7APJKW/lstm.png?pub_secret=0ea3a2a4eb)

## 4.2 GRU
![gru](https://files.slack.com/files-pri/T1J7SCHU7-F9EJ51TPA/gru.png?pub_secret=3144a658b4)

## 4.3 Discussion

-----

# 5. Experiments Setting
![result1](https://files.slack.com/files-pri/T1J7SCHU7-F9G3HPHE2/result1.png?pub_secret=6eb810fa1d)
![result2](https://files.slack.com/files-pri/T1J7SCHU7-F9FBGPXFF/result2.png?pub_secret=fa364fca40)
![result3](https://files.slack.com/files-pri/T1J7SCHU7-F9F51S1MZ/result3.png?pub_secret=27f919bf0b)
## 5.1 Tasks and Datasets
## 5.2 Models

-----

# 6. Results and Analysis

-----

# 7. Conclusion

-----

# 8. Reference
- [https://arxiv.org/abs/1412.3555](https://arxiv.org/abs/1412.3555)
- [http://colah.github.io/posts/2015-08-Understanding-LSTMs/](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)
- [https://brunch.co.kr/@chris-song/9](https://brunch.co.kr/@chris-song/9)