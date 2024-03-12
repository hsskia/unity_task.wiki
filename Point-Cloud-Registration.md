- Point Cloud Registration: 다양한 시점이나 센서에서 수집한 point cloud 데이터를 정렬하여 하나의 공간상에 표현하는 기법
  - Point Cloud는 2D 데이터와는 달리 정형화 되어있지 않고 순서도 무작위로 표현되기때문에 point간의 관계를 파악하기가 어렵다. 
  - 데이터를 가장 잘 정렬하는 transformation matrix를 찾는 것이 중요
  - 서로 대응되는 point를 찾기위해서 ICP, SURF 등과 같은 방법들을 사용

<div align="center">
  <p>
  <img width = "500" alt="image" src="https://github.com/hsskia/task/assets/162946806/4029e653-0034-4a42-8c6c-2a8e67b36913">
  <br>
  </p>
</div>

- Initial Registration: 빠르고 간단한 알고리즘을 사용하여 초기 추정값을 생성하고 초기 추정값을 기반으로 이미지간의 정합을 수행하는 task
  - 간단한 알고리즘을 사용하기 때문에 계산 비용이 크지 않음
  - Ex) 각 데이터의 대략적인 위치 및 방향을 파악할 수 있는 특징점이나 랜드마크를 활용하여 초기 정합

- Refine Registration: Initial Registration의 결과를 활용하여 더 정교한 정합을 수행하는 task
  - Initial Registration에서 발생한 오차를 보정하여 더 정확한 정합 가능
  - 보다 복잡한 알고리즘으로 계산 비용
  - **Initial Registration이 크게 부정확할 경우 좋은 registration이 이루어질 수 없기 때문에 결국 Initial Registration에서 최대한 매칭을 잘 시키는 것이 중요하다.**

- Iterative Closest Point (ICP): 두개의 point cloud가 주어졌을 때, corresponding point 사이의 거리를 계산하여 이 거리를 최소화하는 변환 행렬을 찾는 알고리즘
  - 데이터 포인트들을 가장 잘 매칭시키는 크기, 이동, 회전 등의 변환을 찾는 것
  - 좌표마다 다른 좌표와의 모든 거리를 계산하면 비효율적이기 때문에 nearest neighbors 등과 같은 방법을 활용하여 연산량을 줄일 수 있음
  - 점들 사이의 거리를 최소화하기 위해서는 최소 제곱법을 적용

<br><br>

----------------------------------------------------------------------------------예전 답변--------------------------------------------------------------------------------
- Global registration: point cloud 데이터 전체에 대해 변환 행렬을 추정하는데 초점을 맞춘 기법.
  - Point cloud간의 변환이 클 때나 상대적으로 큰 공간을 다룰 때 유용
  - 많은 데이터를 고려하기 때문에 위치 추정이 정확하지 않은 초기 단계에서도 안정적인 결과를 제공
  - 연산량이 많다는 단점 또한 존재~~
- Local registration: 작은 지역 영역에 대해서만 변환 행렬을 추정하는 기법
  - Point cloud가 서로 가까이 위치하고, 변환이 작을 때 유용
  - Global registration에 비해 변환 정확도가 떨어질 수 있으나 계산 비용이 상대적으로 낮고 필요한 데이터의 양이 적음
