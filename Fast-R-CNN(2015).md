# 1. Abstract
R-CNN을 개선한 논문으로 속도와 정확도 모두를 높이려는 시도

-----

# 2. Introduction
- image detection은 image의 위치를 찾고 bounding box까지 찾아내야하므로 단순한 image classification보다 어렵다.
- R-CNN은 image detection 분야에 CNN을 도입한 모델이다.

## 2.1 R-CNN and SPPnet
![rcnn-sppnet](https://files.slack.com/files-pri/T1J7SCHU7-FCYMRPSQ4/rcnn.png?pub_secret=2bfe4d8b1a)
### 2.1.1 R-CNN
- R-CNN의 학습과정이 multi-stage pipeline이므로 복잡하다. 
- SVM과 Bounding-Box Regeressor를 학습시키기 위해서는 CNN의 결과가 모두 disk에 저장되어야 하므로 시간 및 용량이 많이 요구된다.
- R-CNN은 모든 proposal에 대하여 각각 CNN연산 및 SVM, Selective Search를 해줘야하므로 Object detection 속도가 느리다. 

### 2.1.2 SPPnet
- 반면에 SPPnet은 CNN computation을 공유하는 방식으로 R-CNN보다 속도가 빠르다. 
- R-CNN의 학습과정이 multi-stage pipeline이므로 복잡하다.
- feature들이 모두 disk에 저장되어야 하므로 시간 및 용량이 많이 요구된다.
- convolution layer가 update되지 않기 때문에 성능의 한계가 존재한다.

## 2.2 Contributions
- 성능향상
- single-stage pipeline with multi-task loss
- updating convolution layer by fine tuning
- disk를 사용하지 않음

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
- [https://www.cv-foundation.org/openaccess/content_iccv_2015/papers/Girshick_Fast_R-CNN_ICCV_2015_paper.pdf](https://www.cv-foundation.org/openaccess/content_iccv_2015/papers/Girshick_Fast_R-CNN_ICCV_2015_paper.pdf)
- [https://laonple.blog.me/220776743537](https://laonple.blog.me/220776743537)