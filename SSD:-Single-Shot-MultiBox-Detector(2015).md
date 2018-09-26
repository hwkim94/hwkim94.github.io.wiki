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
## 3.1 Model
### 3.1.1 Multi-scale feature maps for detection 
### 3.1.2 Convolutional predictors for detection
### 3.1.3 Default boxes and aspect ratios 

## 3.2 Training
### 3.2.1 Matching strategy
### 3.2.2 Training objective
### 3.2.3 Choosing scales and aspect ratios for default boxes 
### 3.2.4 Hard negative mining
### 3.2.5 Data augmentation

-----

# 4. Experimental Results
- Base network

## 4.1 PASCAL VOC2007
## 4.2 Model analysis
### 4.2.1 Data augmentation is crucial
### 4.2.2 More default box shapes is better
### 4.2.3 Atrous is faster
### 4.2.4 Multiple output layers at different resolutions is better

## 4.3 PASCAL VOC2012
## 4.4 COCO
## 4.5 Preliminary ILSVRC results
## 4.6 Data Augmentation for Small Object Accuracy
## 4.7 Inference time

-----

# 5. Related Work

-----

# 6. Conclusion

-----

# 7. Reference
- [https://arxiv.org/abs/1512.02325](https://arxiv.org/abs/1512.02325)
- [https://www.evernote.com/client/snv?noteGuid=86db4277-e2ac-4fa9-a12c-d2ab5aca1c65&noteKey=faa1cfa40047e57f&sn=https%3A%2F%2Fwww.evernote.com%2Fshard%2Fs156%2Fsh%2F86db4277-e2ac-4fa9-a12c-d2ab5aca1c65%2Ffaa1cfa40047e57f](https://www.evernote.com/client/snv?noteGuid=86db4277-e2ac-4fa9-a12c-d2ab5aca1c65&noteKey=faa1cfa40047e57f&sn=https%3A%2F%2Fwww.evernote.com%2Fshard%2Fs156%2Fsh%2F86db4277-e2ac-4fa9-a12c-d2ab5aca1c65%2Ffaa1cfa40047e57f)

