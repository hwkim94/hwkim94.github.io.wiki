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
![table1-2-3](https://files.slack.com/files-pri/T1J7SCHU7-FD42R3H0A/table2.png?pub_secret=8a729c61c9)

#### 5.1.1.2 How does Global Context improve the performance
![fig5](https://files.slack.com/files-pri/T1J7SCHU7-FD42R3150/fig5.png?pub_secret=31dc4c52ac)

### 5.1.2 Row-Column Max Pooling
![table4](https://files.slack.com/files-pri/T1J7SCHU7-FD42R3WHY/table4.png?pub_secret=530d1e6b38)

## 5.2 Pascal VOC
![table6-7](https://files.slack.com/files-pri/T1J7SCHU7-FD3V776M9/table6.png?pub_secret=f9f6d7d8e5)

### 5.2.1 Efficiency Study
![table8](https://files.slack.com/files-pri/T1J7SCHU7-FD482R66R/table8.png?pub_secret=4d58da2b3c)

## 5.3 MS COCO
![table-9-10-11](https://files.slack.com/files-pri/T1J7SCHU7-FD3SS6KLL/table9.png?pub_secret=834643d2ca)

-----

# 6. Conclusion
- Global Context Module은 더 좋은 feature map을 추출하는 역할을 한다.
- RCMPooling은 더 정확한 score를 추출하는 역할을 한다.

-----

# 7. Reference
- [http://www.skicyyu.org/Paper/RFCN_plus_plus.pdf](http://www.skicyyu.org/Paper/RFCN_plus_plus.pdf)