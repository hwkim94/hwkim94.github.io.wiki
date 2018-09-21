# 1. Abstract
- image detection 분야에 CNN을 적용
- CNN을 통해 object의 위치를 찾아내고 분리하기 위하여 bottom-up region proposal 방식 사용
- 데이터가 부족하면 pre-train한 후에 fine-tunning
- 당시 성능이 제일 좋던 OverFeat 모델보다 좋은 성능

-----

# 2. Introduction

-----

# 3. Object detection with R-CNN
## 3.1 Module design
### 3.1.1 Region Proposals
### 3.1.2 Feature Extraction

## 3.2 Test-time detection
### 3.2.1 Run-time Analysis

## 3.3 Training
## 3.3.1 Supervised Pre-training
## 3.3.2 Domain-Spcific fine-tuning
## 3.3.3 Object Category Classifiers

## 3.4 Results on PASCAL VOC 2010-12
## 3.5 Results on ILSVRC2013 detection

-----

# 4. Visualization, ablation, and modes of error
## 4.1 Visualizing learned features

## 4.2 Ablation studies
### 4.2.1 Performance layer-by-layer, without fine-tuning
### 4.2.2 Performance layer-by-layer, with fine-tuning
### 4.2.3 Comparison to recent feature learning methods

## 4.3 Network architectures
## 4.4 Detection error analysis
## 4.5 Bounding-box regression
## 4.6 Qualitative results

-----

# 5. The ILSVRC2013 detection dataset
## 5.1 Dataset overview
## 5.2 Region proposals
## 5.3 Training data
## 5.4 Validation and evaluation
## 5.5 Ablation study
## 5.6 Relationship to OverFeat

-----

# 6. Semantic segmentation
## 6.1 CNN features for segmentation
## 6.2 Results on VOC 2011

-----

# 7. Conclusion

-----

# 8. Reference
- [https://arxiv.org/abs/1311.2524](https://arxiv.org/abs/1311.2524)