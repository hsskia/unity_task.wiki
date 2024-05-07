- Point Cloud Registration: 다양한 시점이나 센서에서 수집한 point cloud 데이터를 정렬하여 하나의 공간상에 표현하는 기법
  - Point Cloud 는 2D 데이터와는 달리 정형화 되어있지 않고 순서도 무작위로 표현되기 때문에 point 간의 관계를 파악하기가 어렵다. 
  - 데이터를 가장 잘 정렬하는 transformation matrix 를 찾는 것이 중요
  - ICP, SURF 등과 같은 방법들을 사용

<div align="center">
  <p>
  <img width = "500" alt="image" src="https://github.com/hsskia/task/assets/162946806/4029e653-0034-4a42-8c6c-2a8e67b36913">
  <br>
  </p>
</div>

- Initial Registration: 빠르고 간단한 알고리즘을 사용하여 초기 추정값(transformation matrix)을 생성하고 초기 추정값을 기반으로 이미지간의 정합을 수행하는 task
  - 간단한 알고리즘을 사용하기 때문에 계산 비용이 크지 않음
  - Ex) 각 데이터의 대략적인 위치 및 방향을 파악할 수 있는 특징점이나 랜드마크(눈,코,입, 유두 등)를 활용하여 초기 정합

- Refine Registration: Initial Registration 의 결과를 활용하여 더 정교한 정합을 수행하는 task
  - Initial Registration 에서 발생한 오차를 보정하여 더 정확한 정합 가능
  - 초기 정합보다 복잡한 알고리즘으로 계산 비용 증가
  - **Initial Registration 이 크게 부정확할 경우 좋은 registration 이 이루어질 수 없기 때문에 결국 Initial Registration 에서 최대한 매칭을 잘 시키는 것이 중요하다.**
  - Iterative Closest Point(ICP): 두개의 point cloud 가 주어졌을 때, corresponding point 사이의 거리를 계산하여 이 거리를 최소화 하는 변환 행렬을 찾는 알고리즘
    - Registration 과정에서 최적화를 위해 사용
    - 데이터 포인트들을 가장 잘 매칭시키는 크기, 이동, 회전 등의 변환을 찾는 것
    - Nearest neighbors 등의 방법을 활용하여 동일한 매칭점을 찾을 수 있음
    - 점들 사이의 거리를 최소화하기 위해서는 최소 제곱법을 적용
