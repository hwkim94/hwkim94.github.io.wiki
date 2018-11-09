# 1. Abstract
- 연속적이고 안정적인 video style transfer를 위한 새로운 initialization과 loss 제안

-----

# 2. Introduction
- style transfer for image
    - content image와 style image에 CNN을 적용

## 2.1 style transfer for video
![fig1]()
- 일반적인 style transfer를 video의 frame에 각각 적용하면 frame별로 다르게 학습되어 discontinuous하기 때문에 stable하지 않다는 문제 발생

- white noise feature map
    - white noise로 부터 generated image를 생성

- temporal consistency
    - 자연스러운(smooth) 장면 전환(frame transition)을 위해서 두 frame의 deviation(편차)에 penalty를 적용
    - 단순한 image의 deviation에 편차에 penalty를 적용하는 것이 아니라, point trajectory에 penalty를 적용하는 optical flow 기법 사용
    - 즉, frame에서 사라진 물체에 대해서는 penalty를 적용하지 않고, 계속 화면에 존재하는(trajectory에 존재하는) 물체에만 penalty 적용

- long-term consistency
    - 만약 어떤 물체가 화면에 가려졌다가(occuluded) 다시 등장하게 된다면, 그 부분의 style이 기본과는 다르게 새로 학습되는 문제 발생
    - long term motion estimate를 통해 물체의 재등장시 frame간의 style을 같게 유지해줌

- multi-pass algorithm
    - image의 boundary에 content image에 없는 artifact(물체)가 생기는 경우가 존재
    - image에서는 크게 상관이 없지만, video에서는 카메라가 움직이면서 기존의 content와 증폭되기 때문에 문제가 발생
    - video의 forward/backward 방향을 번갈아가며 처리하는 multi-pass algorithm 방식으로 해결

-----

# 3. Related Work
- Style transfer using deep networks
- Painted animations

-----

# 4. Style Transfer in still images
- content loss
    - CNN을 통해 output의 feature map이 content image와 비슷해지도록 함
    - $$L_{content}$$ = $$\sum_{l \in #layers} \frac{1}{N_l M_l} \sum_{i,j} (F_{ij}^l - P_{ij}^l)^2$$
    - $$N_l, M_l$$ = size of $$l$$-th layer feature map
    - $$F_{ij}^l$$ = original image를 layer에 통과시켰을 때, output의 각 pixel값
    - $$P_{ij}^l$$ = generated image를 layer에 통과시켰을 때, output의 각 pixel값
    - 즉, 각 layer마다 content image와 generated image의 모양(content)가 얼마나 차이나는지를 loss로 사용

- style loss
    - output과 style image의 correlation을 통해 style이 비슷하도록 encoding
    - $$L_{style}$$ = $$\sum_{l \in #layers} \frac{1}{N_l^2 M_l^2} \sum_{i,j} (G_{ij}^l - A_{ij}^l)^2$$
    - $$N_l, M_l$$ = size of $$l$$-th layer feature map
    - $$A_{ij}^l$$ = $$\sum_{k=1}^{M_l} S_{ik}^l S_{jk}^l$$ = style image의 Gram Matrix
    - $$G_{ij}^l$$ = $$\sum_{k=1}^{M_l} F_{ik}^l F_{jk}^l$$ = gernerated image의 Gram Matrix
    - 즉, 각 layer마다 content image와 generated image의 style이 얼마나 차이나는지를 loss로 사용

- total loss
    - &&L_total&& = &&\alpha L_{content} + \beta L_{style}&&

-----

# 5. Style Transfer in videos
## 5.1 Short-term consistency by initialization
- 만약 연속적인 frame이 각각 다른 Gaussian noise로 부터 initialization될 경우, 두 frame이 서로 다른 local minima로 수렴하여 flickering 문제(같은 부분에 다른 style이 적용되는 문제)가 발생

- $$i$$-th generated image를 $$(i+1)$$-th frame의 initialization로 사용
    - 변화가 없는 부분은 그대로 style이 적용되고, 새로 등장하거나 변화되는 부분은 새롭게 학습
    - 하지만, motion이 있는 경우에는 움직이는 부분에 initialization이 부정확하게 되는 문제가 발생

- optical flow 적용
    - original image의 frame에서 측정된 optical flow field를 $$i$$-th generated image에 적용하여 $$(i+1)$$-th frame의 initialization로 사용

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
- [https://en.wikipedia.org/wiki/Optical_flow](https://en.wikipedia.org/wiki/Optical_flow)