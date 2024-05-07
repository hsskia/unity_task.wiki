- 동시적 위치추정 및 맵핑
- 현재 객체가 존재하는 위치(localization)와 주변 환경 정보(mapping)를 파악하는 기법
- 프로그램이 시작된 시점부터 지속적으로 객체의 위치를 추정하면서 위치와 맵핑 정보를 업데이트
- 센서 데이터를 모두 얻은 뒤 map 을 만들면 Offline SLAM, 실시간으로 map 과 localization 을 수행하면 Online SLAM

<div align="center">
  <p>
  <img width = "500" alt="image" src="https://github.com/hsskia/task/assets/162946806/22cf299e-345f-4a4f-88e6-31625826af8d">
  <br>
  </p>
</div>

- Kalman Filter, Particle Filter, Graph-based 와 같은 방법으로 SLAM의 문제를 풀 수 있다. 
- Kalman Filter 는 데이터가 선형/가우시안 분포를 따를 때, Particle Filter 와 Graph-based는 데이터가 비선형/비가우시안 일 때 주로 사용