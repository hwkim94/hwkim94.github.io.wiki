# 1. Abstract 
- R-FCN
    - position-sensitive pooling과 RoI pooling을 통해 각 region의 위치정보를 보존하면서 연산을 공유
    - global context를 사용하지 못한다는 단점이 존재

- R-FCN++
    - Global Context Module
    - RCMPooling

-----

# 2. Introduction
![fig1](https://files.slack.com/files-pri/T1J7SCHU7-FD5D05DF0/fig1.png?pub_secret=c33066fd26)

-----

# 3. Related work
- Region-based CNN
- Proposal-free CNN
- Region-based FCN

-----

# 4. Our approach
![fig2](https://files.slack.com/files-pri/T1J7SCHU7-FD3A9FRNU/fig2.png?pub_secret=871767daaa)

- RoI-wise subnetwrok
    - 


## 4.1 Global Context Module
## 4.2 Row-Column Max Pooling
![fig3](https://files.slack.com/files-pri/T1J7SCHU7-FD47SHXV3/fig3.png?pub_secret=0daab73964)

-----

# 5. Experiments
## 5.1 Ablation Experiments
### 5.1.1 Global Context Module
#### 5.1.1.1 Global context information Design Choice
![fig4](https://files.slack.com/files-pri/T1J7SCHU7-FD47SJ4KX/fig4.png?pub_secret=534b3eb1c4)

#### 5.1.1.2 How does Global Context improve the performance
![fig5](https://files.slack.com/files-pri/T1J7SCHU7-FD3SFUXMJ/fig5.png?pub_secret=38ae285548)

### 5.1.2 Row-Column Max Pooling

## 5.2 Pascal VOC
## 5.3 MS COCO

-----

# 6. Conclusion

-----

# 7. Reference
- [http://www.skicyyu.org/Paper/RFCN_plus_plus.pdf](http://www.skicyyu.org/Paper/RFCN_plus_plus.pdf)