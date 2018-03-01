# 1. Abstract
**과거의 sequence labeling 작업에는 전문지식을 요구했지만, 이 논문에서는 BLSTM, CNN, CRF를 이용하여 사전작업이 없는 end-to-end model을 제시**

-----

# 2. Introduction
POS-tagging, NER 분야에 대해서 sequence labeling 실험

-----

# 3. NN Architecture
## 3.1 [CNN for character-level Representation](https://hwkim94.github.io/deeplearning/cnn/charcnn/nlp/paperreview/2018/02/27/charCNN2.html)
![cnn](https://files.slack.com/files-pri/T1J7SCHU7-F9HME6355/cnn.png?pub_secret=f2be846acb)

## 3.2 BLSTM
### 3.2.1 [LSTM](https://hwkim94.github.io/deeplearning/rnn/lstm/nlp/paperreview/2018/02/21/LSTM1.html)
![lstm](https://files.slack.com/files-pri/T1J7SCHU7-F9G0NS33J/lstm.png?pub_secret=871f71a7a8)

### 3.2.2 [BLSTM](https://hwkim94.github.io/deeplearning/rnn/lstm/nlp/paperreview/2018/02/21/BLSTM1.html)
LSTM 2개를 사용하여 seqeuence를 forward, backward 방향으로 각각 넣은 후 concatenate하여 사용
 
## 3.3 CRF


## 3.4 BLSTM-CNN-CRF

-----

# 4. NN Training
## 4.1 Parameter Initialization
## 4.2 Optimization Algorithm
## 4.3 Tuning Hyper-Parameter

-----

# 5. Experiment
## 5.1 Data Set
## 5.2 Main Results
## 5.3 Comparison with previous word
### 5.3.1 POS tagging
### 5.3.2 NER
## 5.4 Word Embedding
## 5.5 Effect of Dropout
## 5.6 OOV Error Analysis

-----

# 6. Related Work

-----

# 7. Conclusion

-----

# 8. Reference
- [https://arxiv.org/abs/1603.01354](https://arxiv.org/abs/1603.01354)
- [https://zzozzolev.github.io/2016/lstm/cnn/crf/sequence-labeling/End-to-end-Sequence-Labeling-via-Bi-directional-LSTM-CNNs-CRF/](https://zzozzolev.github.io/2016/lstm/cnn/crf/sequence-labeling/End-to-end-Sequence-Labeling-via-Bi-directional-LSTM-CNNs-CRF/)
- Ybigta deepNLP-study