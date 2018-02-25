# 1. Abstract
- sequence의 구조를 가정하지 않는 end-to-end 모델
- LSTM Encdoer-Decoder
    - **자연어의 특성인, 다양한 길이의 문장을 다룰 수 있음**
- 긴 문장을 다루는 것에도 문제가 없음
- 순서가 중요한 sequence, 사용법이 변하는 word에 대해서도 robust
- 문장을 거꾸로 넣은 것이 더 성능이 좋았다.
-----

# 2. Introduction

-----

# 3. Model
![model](https://files.slack.com/files-pri/T1J7SCHU7-F9E0KBERF/model.png?pub_secret=90698a0d49)

-----

# 4. Experiments
## 4.1 Dataset Details
## 4.2 Decoding and Rescoring
## 4.3 Reversing the Source Sentence
## 4.4 Training Details
## 4.5 Parallelization
## 4.6 Experimental Results
![result1](https://files.slack.com/files-pri/T1J7SCHU7-F9FJCKZ1V/result1.png?pub_secret=caee511e34)
![result2](https://files.slack.com/files-pri/T1J7SCHU7-F9EGTC6EN/result2.png?pub_secret=dcad25ed20)
## 4.7 Performance on long sentences
![result3](https://files.slack.com/files-pri/T1J7SCHU7-F9DT09J80/result3.png?pub_secret=91fba1edf2)
## 4.8 Model Analysis

-----

# 5. Related Work

-----

# 6. Conclusion

-----

# 7. Reference
-[https://arxiv.org/abs/1409.3215](https://arxiv.org/abs/1409.3215)
-[https://kangbk0120.github.io/articles/2018-02/seq-2-seq](https://kangbk0120.github.io/articles/2018-02/seq-2-seq)
-Ybigta deepNLP-study