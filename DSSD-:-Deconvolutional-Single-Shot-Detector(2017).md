# 1. Abstract
- DSSD = ResNet + SSD + deconvolutional layer

-----

# 2. Introduction
- 논문에서 제시한 detection의 성능을 올리는 법
    - better feature network
    - more context
    - improving the spatial resolution

-----

# 3. Related Work
- VGGnet
- ResNet
- SPPnet
- Fast R-CNN, Faster R-CNN
- RFCN
- YOLO

-----

# 4. Deconvolutional Single Shot Detection(DSSD) model
- SSD
    - base network을 통해 feature 추출
    - base network를 기반으로 convolution layer을 통해 다양한 해상도에서 feature map 추출
    - 다양한 크기의 feature map에서 class score와 bounding box offset 예측
    - NMS

## 4.1 Using Residual-101 in place of VGG
### 4.1.1 Prediction module
### 4.1.2 Deconvolutional SSD
### 4.1.3 Deconvolution Module
### 4.1.4 Training

-----

# 5. Experiments
- Base Network

## 5.1 PASCAL VOC 2007
### 5.1.1 Ablation Study on VOC2007

## 5.2 PASCAL VOC 2012
## 5.3 COCO
## 5.4 Inference Time
## 5.5 Visualization

-----

# 6. Conclusion

-----

# 7. Reference
- [https://arxiv.org/abs/1701.06659](https://arxiv.org/abs/1701.06659)

