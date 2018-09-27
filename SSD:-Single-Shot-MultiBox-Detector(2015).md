# 1. Abstract
- region proposal대신 anchor box 사용
    - 각 anchor box의 class와 offset 정보를 예측

- 해상도가 다른 feature map들을 묶어서 다양한 크기의 object를 예측

-----

# 2. Introduction
- anchor box 사용
- CNN을 통한 anchor box의 class와 offset 정보 예측
- 다양한 크기의 filter 사용하여 다양한 비율의 object 예측
- 다양한 feature map을 사용하여 multi-scaling

-----

# 3. The Single Shot Detector (SSD)
![fig2](https://files.slack.com/files-pri/T1J7SCHU7-FD1H6B44U/fig2.png?pub_secret=f6e45bc20a)

## 3.1 Model
- CNN을 통해 bounding box의 정보와 class 정보를 예측
    - base network(backbone network)와 auxiliary structure로 구성
- NMS를 통해 최종적인 bounding box를 선택
 
### 3.1.1 Multi-scale feature maps for detection 
![fig1](https://files.slack.com/files-pri/T1J7SCHU7-FD1K2G6NQ/fig1.png?pub_secret=81d08e7536)
- feature map의 크기를 점점 줄이는 방식으로 multi-scale에 대하여 학습
- 각 크기의 feature layer마다 다른 filter를 사용

### 3.1.2 Convolutional predictors for detection
- 3x3 filter 사용
    - 각 크기의 feature map마다 다른 filter 사용
    - 각각의 cell마다 anchor box의 class score와 offset 정보를 예측

### 3.1.3 Default boxes and aspect ratios 
- 각각의 cell마다 anchor box의 class score와 offset 정보를 예측
    - input size: $$w \times h \times d$$
    - output size: $$w \times h \times (A \times (C+4))$$
    - $$A$$ = anchor box의 개수
    - $$C$$ = class의 개수
    - $$4$$ = offset의 개수

- 각 크기의 feature map마다 적용
    - feature map 크기에 따라서 적용하는 anchor box의 크기가 다름

## 3.2 Training
- ground truth bounding box가 각 크기의 feature map에 맞게 변환되어 적용되어야 함

### 3.2.1 Matching strategy
- ground truth bounding box와 IoU가 0.5보다 높은 모든 anchor box에 대하여 학습진행
    - ground truth bounding box마다 하나의 box를 학습시키는게 아니라, 여러 개의 anchor를 학습시키므로 다양한 anchor에 대하여 학습이 가능

### 3.2.2 Training objective
- $$L(x,c,l,g)$$ = $$\frac{1}{N} (L_{conf}(x,c) + \alpha L_{loc}(x,l,g))$$
    - $$x_{ij}^p$$ = indicator for matching gound truth box and predicted box
    - $$l$$ = predicted box(ground truth box와 IoU가 0.5 이상인 anchor box)
    - $$g$$ = ground truth box
    - $$(cx,cy,w,h)$$ = offset of anchor box
    - $$d$$ = anchor box
    - $$N$$ = the number of matched box
    - $$i$$ = $$i$$-th anchor box, $$j$$ = $$j$$-th ground truth box, $$p$$ = category $$p$$

- $$L_{conf}(x,c)$$ = $$-\sum_{i}^{N} x_{ij}^p log(\hat{c}_i^p) - \sum_{i \in Neg} log(\hat{c}_i^0)$$
    - $$\hat{c}_i^p$$ = \frac{exp(c_i^p)}{\sum_{p} c_i^p}

- $$L_{loc}(x,l,g)$$ = $$\sum_{i}^{N} \sum_{m \in cx,cy,w,h} x_{ij}^{k} smooth_{L1} (l_i^m - \hat{g}_j^m)$$
    - $$\hat{g}_j^{cx}$$ = $$g_j^{cx} - d_i^{cx} / d_i^w$$
    - $$\hat{g}_j^{cy}$$ = $$g_j^{cy} - d_i^{cy} / d_i^h$$
    - $$\hat{g}_j^{w}$$ = $$log(\frac{g_j^w}{d_i^w})$$
    - $$\hat{g}_j^{h}$$ = $$log(\frac{g_j^h}{d_i^h})$$
    - predicted box와 ground truth box의 offset 정보에 관한 loss

### 3.2.3 Choosing scales and aspect ratios for default boxes 
### 3.2.4 Hard negative mining
### 3.2.5 Data augmentation

-----

# 4. Experimental Results
- Base network
    - pre-trained VGG16 사용
    - fc layer를 conv layer로 바꾸고, 마지막 pooling layer의 크기와 stride 조절
    - fine-tuning

## 4.1 PASCAL VOC2007
![fig](https://files.slack.com/files-pri/T1J7SCHU7-FD1M4T059/table1.png?pub_secret=087d18839f)
- localization error가 낮음
    - offset과 class를 직접적으로 학습하기 때문

- bounding box의 크기에 민감
- 작은 object를 예측하는 성능이 부족
- 다양한 비율의 object를 잘 예측
    - 각각의 feature map마다 다양한 anchor box를 사용하기 때문

## 4.2 Model analysis
### 4.2.1 Data augmentation is crucial
![table2](https://files.slack.com/files-pri/T1J7SCHU7-FD1H6MZHA/table2.png?pub_secret=fac9773b96)

### 4.2.2 More default box shapes is better
### 4.2.3 Atrous is faster

### 4.2.4 Multiple output layers at different resolutions is better
![table3](https://files.slack.com/files-pri/T1J7SCHU7-FD1NQ037C/table3.png?pub_secret=3666bda54f)

## 4.3 PASCAL VOC2012
![table4](https://files.slack.com/files-pri/T1J7SCHU7-FD158UY6M/table4.png?pub_secret=37617a9e8a)

## 4.4 COCO
![talbe5](https://files.slack.com/files-pri/T1J7SCHU7-FD1TXRB7F/table5.png?pub_secret=f36520b09d)

## 4.5 Preliminary ILSVRC results
- SSD는 high quality real-time detectir

## 4.6 Data Augmentation for Small Object Accuracy
![table6](https://files.slack.com/files-pri/T1J7SCHU7-FD2047QLV/a.png?pub_secret=83ce01f7c2)


## 4.7 Inference time
![table7](https://files.slack.com/files-pri/T1J7SCHU7-FD2Q612QP/table7.png?pub_secret=cdf7a52133)

-----

# 5. Related Work
- DPM(Deformable Part Model)
- SS(Selective Search)
- R-CNN, Fast R-CNN, Faster R-CNN
- SPPnet
- MultiBox
- YOLO 

-----

# 6. Conclusion
- 다양한 크기의 feature map을 사용하여 multi-scale convolutional bounding box을 만들어낸 것이 핵심

-----

# 7. Reference
- [https://arxiv.org/abs/1512.02325](https://arxiv.org/abs/1512.02325)
- [https://www.evernote.com/client/snv?noteGuid=86db4277-e2ac-4fa9-a12c-d2ab5aca1c65&noteKey=faa1cfa40047e57f&sn=https%3A%2F%2Fwww.evernote.com%2Fshard%2Fs156%2Fsh%2F86db4277-e2ac-4fa9-a12c-d2ab5aca1c65%2Ffaa1cfa40047e57f](https://www.evernote.com/client/snv?noteGuid=86db4277-e2ac-4fa9-a12c-d2ab5aca1c65&noteKey=faa1cfa40047e57f&sn=https%3A%2F%2Fwww.evernote.com%2Fshard%2Fs156%2Fsh%2F86db4277-e2ac-4fa9-a12c-d2ab5aca1c65%2Ffaa1cfa40047e57f)

