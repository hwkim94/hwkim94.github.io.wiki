# 1. Abstract
- 연속적이고 안정적인 video style transfer를 위한 새로운 initialization과 loss 제안

-----

# 2. Introduction
- style transfer for image
    - content image와 style image에 CNN을 적용

- style transfer for video
    - 일반적인 style transfer를 video의 frame에 각각 적용하면 frame별로 다르게 학습되어 discontinuous하기 때문에 stable하지 않다는 문제 발생
    - 자연스러운(smooth) 장면 전환(frame transition)을 위해서 두 frame의 deviation(편차)에 penalty를 적용



-----

# 3. Related Work
- Style transfer using deep networks
- Painted animations

-----

# 4. Style Transfer in still images

-----

# 5. Style Transfer in videos
## 5.1 Short-term consistency by initialization
## 5.2 Temporal consistency loss
## 5.3 Long-term consistency
## 5.4 Multi-pass algorithm

-----

# 6. Experiments
## 6.1 Implementation details
### 6.1.1 Runtime

## 6.2 Short-term consistency
## 6.3 Long-term consistency and multi-pass algorithm

-----

# 7. Conclusion

-----

# 8. Reference
- [https://arxiv.org/abs/1604.08610](https://arxiv.org/abs/1604.08610)