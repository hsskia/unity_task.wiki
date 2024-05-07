## Image Registration 특징
- 크기, 위치, 각도가 다른 이미지들을 매칭 시켜주는 영상 정합 task.
- 매칭을 위해서 영상 간의 연관 관계를 나타내는 최적의 transformation matrix 를 찾는 것이 목표
- 최적의 transformation matrix 는 두 영상의 차이를 최소화 시키는 matrix
- 움직이는 영상: moving/source image
- 고정된 영상: fixed/target/reference image
- 정합 완료 영상: moved/result/transformed image

## Image Registration 과정
1) 특징점 추출: 각 이미지에서 특징적인 포인트나 패턴 추출

2) 특징점 매칭: 특징점들 간의 거리나 유사도를 기반으로 특징점을 매칭

3) Transformation Matrix 예측: 매칭된 특징점을 바탕으로 transformation matrix 를 생성

4) Resample: transformation matrix 를 활용하여 정합 수행

5) 영상을 가장 잘 registration 하는 transformation matrix 를 찾을 때까지 최적화 반복


<div align="center">
  <p>
  <img width = "500" alt="image" src="https://github.com/hsskia/task/assets/162946806/22c214cc-c28a-4b21-9e1c-a2fc63790b67">
  <br>
  </p>
</div>

## Reference
- [Registration 블로그](https://pebpung.github.io/registration/2022/01/30/Registration-1.html)