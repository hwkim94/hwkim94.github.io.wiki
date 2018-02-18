# 1. Abstarct
pre-trained word vectors를 CNN에 사용하여 sentence classification에 적용하면 괜찮은 성능을 보여준다.

# 2. Introduction
- pre-trained 된 word vector를 다양한 channel로 분석하는 architecture 제시
- pre-trained vectors는 ‘universal’ feature extractors이므로 다양한 classification 작업에 적용 가능하다.

# 3. Model
![model](https://files.slack.com/files-pri/T1J7SCHU7-F9C1PKQ31/a1.png?pub_secret=19799297c5)
- input : $$k$$차원의 vector $$n$$개로 이루어진 sentence  = $$n*k$$ matrix로 표현가능
- convolution : window size를 바꿔가며 여러개의 filter를 생성 
    - 일반적인 CNN과 다른 것은 filter의 모양, m*m 크기의 filter를 사용하지 않음
    - 단어가 k차원의 vector이므로 m*k크기의 filter를 사용, m-gram과 같은 효과
- activation : tanh, relu와 같은 non-linear 함수 사용
- pooling : max-over-time-pooling(= max pooling)을 통하여 filter에서 가장 영향력이 큰 값을 추출
    - 문장의 길이에 따라 pooling방식을 조절
- output : fully-connected layer로 구성하여 softmax 적용

## Regulation
- dropout
    - output layer에 적용 
    - 베르누이분포로 random하게 선택된 unit만 back propagation으로 학습
    - $$y = w( z \odot r ) + b$$
    - $$r = [0,1,0,1, ...]$$ 형태의 vector, 베르누이확률로 학습될 unit 선택
    - $$z$$ = pooling으로 추출된 결과

- l2-norm
    - ||w|| > s인 경우, ||w|| = s가 되도록 보정

# 4. Datasets and Experimental Setup
![result](https://files.slack.com/files-pri/T1J7SCHU7-F9B3SGLMB/e1.png?pub_secret=f7f36dc250

- word2vec을 사용하여 pre-trained word vector를 만듦

# 5. Results and Discussion
# 6. Conclusion
- supervised pre-training of word vectors is an important ingredient in deep learning for NLP. 

# 7. Reference
- [https://arxiv.org/abs/1408.5882](https://arxiv.org/abs/1408.5882)
- Ybigta deepNLP-study