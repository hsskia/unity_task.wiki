## Docker
- 개별환경 중 하나로 애플리케이션 실행 환경을 코드로 작성할 수 있고, 리눅스에서 돌아가는 프로그램을 사용자의 PC에서도 쉽고(docker file을 통해) 빠르게(Container를 통해) 동작할 수 있도록 툴을 제공
- 개발자들의 운영체제가 달라서 발생할 수 있는 협업의 어려움을 해결할 수 있기 때문에 매우 유용한 개발환경

## Docker 구성
- Docker는 크게 Image, Registry, Repository로 구성
- Image: Registry에 저장되어 있는 파일이나 프로그램
- Repository: Registry 내의 도커 이미지가 저장되는 공간. 이미지 이름이 사용되기도 하고, Github 레포지토리와 유사한 개념으로 생각하면 쉽다. 
- Registry: image가 관리되는 공간으로 특별히 다른 것을 지정하지 않으면 도커 허브라는 원격 저장소를 기본 레지스트리로 설정. 도커 허브 외에도 회사 내부용 레지스트리나 Private Docker Hub등을 사용할 수 있다.
- 쉽게 말하면 Registry는 Github, Repository는 Github Repository, Image는 Registry 내부에 있는 파일이나 프로그램

<div align="center">
  <p>
  <img width = "500" alt="image" src="https://github.com/hsskia/task/assets/162946806/9413b744-fcdc-40e7-bd3d-5204688bb9af">
  <br>
  </p>
</div>

## Docker Code
- image 가져오기
  
```
docker image pull docker/whalesay:latest
```

- image 실행

```
docker container run --name 컨테이너_이름 docker/whalesay:latest cowsay boo
```

- image 삭제

```
docker image rm docker/whalesay
```

- 컨테이너 삭제
  
```
docker container rm 컨테이너_이름
```