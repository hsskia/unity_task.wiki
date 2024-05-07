## ASP. NET
- 여러 os 환경에서 개발된 웹앱 및 서비스를 빌드하기 위해 마이크로소프트에서 개발한 오픈 소스 웹 프레임워크
- C# 과 같은 .NET 언어로 작성
- 웹 페이지 프레임워크, MVC(Model View Controller)와 같은 기능을 사용 가능

## MVC(Model, View, Controller)
- 하나의 어플리케이션, 프로젝트를 구성할 때 구성요소를 3가지 역할(model, view, controller)로 구분한 프로그래밍 디자인 패턴
- Model: 데이터를 처리하는 역할
- View: model 이 처리한 데이터를 사용자에게 보여주는 역할
- Controller: Client 의 요청에 맞는 데이터를 Model 로부터 받아오고 View 에 전달하는 역할
- Client 가 Controller 에 task 를 요청하면 Controller 가 Model 에 처리 요청을 하고, Model 이 데이터를 처리한 후 다시 Controller 가 결과를 받아 View 에 전달하고, View에서 결과값을 Client에게 보여주는 방식으로 동작

<div align="center">
  <p>
  <img width = "500" alt="image" src="https://github.com/hsskia/task/assets/162946806/8fe0e53d-b4b4-45a7-a709-e5c30d7060f4">
  <br>
  </p>
</div>

- 윈도우 서버와 완벽하게 통합되었고, Visual Studio를 비롯한 다른 Microsoft의 어플리케이션과 결합하여 웹 개발과 배포에 용이