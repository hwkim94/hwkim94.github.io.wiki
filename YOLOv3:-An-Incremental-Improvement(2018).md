# 1. Abstract
- YOLOv3
    - YOLOv2보다 조금 더 큰 model
    - 성능 향상
    - 빠른 속도

-----

# 2. Introduction
- tech report 형식
    - 이것저것 시도했던 내용들이 적혀있는 tech report
- YOLOv3는 YOLOv2를 조금 개선한 모델

-----

# 3. The Deal
- 다른 논문들의 idea를 사용하여 YOLOv2를 개선

## 3.1 Bounding Box Prediction
![fig2](https://files.slack.com/files-pri/T1J7SCHU7-FCYMBBV8R/fig2.png?pub_secret=81ea348441)
-

## 3.2 Class Prediction


## 3.3 Predictions Across Scales


## 3.4 Feature Extractor
![table1-2](https://files.slack.com/files-pri/T1J7SCHU7-FD0AMULLF/table1.png?pub_secret=a091c556ab)
- Darknet에 shortcut connection을 적용
    - 더 깊은 layer를 가지게 되어 모델의 크기가 커짐 
    - 기존의 Darknet-19보다는 강력하고, resNet-101보다는 효율적인 성능 

## 3.5 Training
- multi-scale training, data augmentation, batch normalization 등등의 기법을 사용

-----

# 4. How We Do
![table3](https://files.slack.com/files-pri/T1J7SCHU7-FCZECP8PP/table3.png?pub_secret=b29de35b1f)

-----

# 5. Things We Tried That Didn’t Work
- Anchor box x, y offset predictions
- Linear x, y predictions instead of logistic
- Focal loss
    - RetinaNet에서 제안한 loss
    - background와 object에 대한 loss를 분리하여 적용
    - YOLO는 backgound가 class에 없으며, 이미 loss를 분리하여 적용하고 있으므로 큰 효과가 없음
- Dual IOU thresholds and truth assignment
    - Faster R-CNN처럼 IoU의 기준을 2개로 사용하는 것
    - Faster R-CNN의 경우 0.7 이상은 positive, 0.3 이하는 negative로 setting

-----

# 6. What This All Means
- YOLOv3는 빠르고 정확하다.
- 연구 윤리를 지켜야한다.

-----

# 7. Reference
- [https://pjreddie.com/media/files/papers/YOLOv3.pdf](https://pjreddie.com/media/files/papers/YOLOv3.pdf)
- [http://dhhwang89.tistory.com/138](http://dhhwang89.tistory.com/138)
- [https://towardsdatascience.com/yolo-v3-object-detection-53fb7d3bfe6b](https://towardsdatascience.com/yolo-v3-object-detection-53fb7d3bfe6b)