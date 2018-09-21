# 1. Abstract

-----

# 2. Introduction
## 2.1 R-CNN and SPPnet
## 2.2 Contributions

-----

# 3. Fast R-CNN architecture and training
## 3.1 The RoI pooling layer
## 3.2 Initializing from pre-trained networks

## 3.3 Fine-tuning for detection
### 3.3.1 Multi-task loss
### 3.3.2 Mini-batch sampling
### 3.3.3 Back-propagation through RoI pooling layer
### 3.3.4 SGD hyper-parameters

## 3.4 Scale invariance

-----

# 4. Fast R-CNN detection
## 4.1 Truncated SVD for faster detection

-----

# 5. Main results
## 5.1 Experimental setup
## 5.2 VOC 2010 and 2012 results
## 5.3 VOC 2007 results
## 5.4 Training and testing time
## 5.5 Which layers to fine-tune?

-----

# 6. Design evaluation
## 6.1 Does multi-task training help?
## 6.2 Scale invariance: to brute force or finesse?
## 6.3 Do we need more training data?
## 6.4 Do SVMs outperform softmax?
## 6.5 Are more proposals always better?
## 6.6 Preliminary MS COCO results

-----

# 7. Conclusion

-----

# 8. Reference
[https://www.cv-foundation.org/openaccess/content_iccv_2015/papers/Girshick_Fast_R-CNN_ICCV_2015_paper.pdf](https://www.cv-foundation.org/openaccess/content_iccv_2015/papers/Girshick_Fast_R-CNN_ICCV_2015_paper.pdf)