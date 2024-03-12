API는 어플리케이션 단계에서 사용자의 입력에 따른 정확한 출력을 만들기 위해 필요한 프로그램들간의 소통 규칙이다. 특히 Web API는 컴퓨터들 간의 통신 규약을 의미(강제가 아닌 권고사항)하는데 개발자들이 이 규약을 잘 지키지않아 중요한 규칙을 뽑아서 6개의 가이드라인을 만들었고 이 가이드라인이 Rest API이다. Restful API는 이 Rest API를 모두 충족하는 API이다.

보통 Rest API를 작성했다고 하면 HTTP Request를 다음과 같이 사용한다.

- GET(READ): 데이터 조회(가져옴)
- POST(CREATE): 데이터 생성
- PATCH(UPDATE): 데이터 일부 업데이트
- PUT(UPDATE): 데이터 전체 업데이트
- DELETE(DELETE): 데이터 삭제