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
- **gate를 통하여 RNN에서 vanishing gradient때문에 멀리 있는 정보가 잘 전달되지 않는 단점 해결**
    - cell state는 통해 큰 연산 없이 계속 network를 통과
    - **즉, 오래된 정보를 잘 전달해준다고 해줄 수 있음**
    - 다른 관점에서 보면 gradient를 잘 전달해주므로 vanishing gradient 문제 해결

## 4.1 LSTM
![lstm](https://files.slack.com/files-pri/T1J7SCHU7-F9F7APJKW/lstm.png?pub_secret=0ea3a2a4eb)
![Formula](https://files.slack.com/files-pri/T1J7SCHU7-F9BNRBP5J/math2.png?pub_secret=252df47e14)
- $${f_{t}}$$ = forget gate 
    - $$\sigma$$를 통하여 previous state $${c_{t-1}}$$ 얼마나 기억할지 결정
- $${i_{t}}$$ = input gate
    - $$\sigma$$를 통하여 새로운 값 $${g_{t}}$$을 얼마나 반영할지 결정
- $${o_{t}}$$ = output gate
    - $$\sigma$$를 통하여 다음 cell에서 current state $${c_{t}}$$를 얼마나 영향을 줄지 결정
- $${g_{t}}$$ = cell input activation function
    - 새로운 input $${x_{t}}$$과 전달받은 이전의 값$${h_{t-1}}$$을 같이 연산하여 새로운 정보를 생성
- $${c_{t}}$$ = cell state
    - forget gate $${f_{t}}$$와 previous state $${c_{t-1}}$$를 element-wise product하여 $${c_{t-1}}$$가 얼마나 남을지를 결정
    - input gate $${i_{t}}$$와 $${g_{t}}$$를 element-wise product하여 더해줘 current state $${c_{t}}$$ update
- $${h_{t}}$$ = hidden state
    - $${o_{t}}$$와 곱해져서, 다음 cell에 현재의 정보를 넘겨줌
- $$\sigma$$ = sigmoid
    - sigmoid는 0~1 범위의 값을 출력하므로 각 gate에서 얼마나 영향을 줄지를 결정
    - 0을 출력할 경우엔 완전히 영향을 주지않고, 1을 출력할 경우 그대로 정보가 전달됨
- $$\odot$$ = element-wise product

## 4.2 GRU
![gru](https://files.slack.com/files-pri/T1J7SCHU7-F9EJ51TPA/gru.png?pub_secret=3144a658b4)
![formula](https://files.slack.com/files-pri/T1J7SCHU7-F9EJC122C/formula.png?pub_secret=82e223b12f)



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