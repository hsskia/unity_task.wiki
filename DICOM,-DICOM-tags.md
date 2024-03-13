## DICOM
- 의료 영상에서 정보를 처리, 저장, 통신할 때 지켜야할 표준 규약 
- DICOM 파일은 이 DICOM 규약을 따르고 파일의 확장자는 .dcm
- 메타 정보(환자 정보, 이미지 속성 등)와 Object 정보(이미지)로 구성
- 예시로는 X-ray, MRI, 초음파 영상

<div align="center">
  <p>
  <img width = "500" alt="image" src="https://github.com/hsskia/task/assets/162946806/8f7497b9-74c5-4868-8a6d-8eea20c85cf1">
  <br>
  </p>
</div>

## DICOM tags
- 파일 내의 정보를 식별하는 용도로 사용
- (그룹 번호, 요소 번호)의 쌍으로 표현

<div align="center">
  <p>
  <img alt="image" src="https://github.com/hsskia/task/assets/162946806/3740b917-3718-46ba-8f8f-2dac7c8fcfc8">
  <br>
  </p>
</div>

- Coordinate system for medical imaging (LPS, RAS, ..)
  - World coordinate system: MRI 스캐너나 환자에 적용되는 좌표계로 일반적으로 사용되는 데카르트 좌표계(x,y,z)
  - Anatomical coordinate system: 해부학적 좌표계. 머리와 발(Superior and Inferior), 전면과 후면(Anterior and Posterior), 좌우(Left and Right)를 분리하는 plane에 따라 표현 
    - LPS(Left, Posterior, Superior): DICOM에서 주로 사용. 오른쪽으로부터 왼쪽면, 전방으로부터 후방면, 하부로부터 상부면의 방향을 갖는 좌표계 
    - LPS를 P축 방향으로 90도 눕히면 World coordinate system과 같은 좌표로 표현 가능
    - RAS(Right, Anterior, Superior): 좌우/전후면이 LPS와 반대인 방법으로 좌표를 표현
  - Image coordinate system: ijk로 좌표를 표현하는 방법. 인덱스 i는 좌에서 우, j는 위에서 아래, k는 전방에서 후방으로 표현

(왼쪽부터 World/Anatomical/Image coordinate system)

<div align="center">
  <p>
  <img width = "500" alt="image" src="https://github.com/hsskia/task/assets/162946806/ca85ee53-1130-4dff-8c34-2bc06437415a">
  <br>
  </p>
</div>

- Pixel spacing: CT와 같은 의료데이터에서 한 픽셀의 크기
- Slice thickness: CT 데이터 각 절편의 두께
  - 두께가 클수록 인체의 구조를 넓게 보여주지만 슬라이스 간격 간의 정보가 부족할 수 있어 적절한 두께를 선택하는 것이 좋다. 

<div align="center">
  <p>
  <img alt="image" src="https://github.com/hsskia/task/assets/162946806/68810143-f874-4619-8dbd-33350e55287f">
  <br>
  </p>
</div>


- Pixel spacing과 Slice thickness 모두 mm 단위로 표현
- Image Orientation (Patient): DICOM에서 의료 이미지가 환자의 실제 물리적인 공간에서 어떻게 위치하는지를 나타내는 메타 데이터
  - DICOM tag로는 (0020, 0037)
  - "Ax, Ay, Az, Bx, By, Bz" 6개의 elements
  - 의료 이미지를 실제 환자 위치에 일치 시키기 위해서는 어떠한 변환이 필요하기 때문에 주어진 의료 영상 좌표에 이 Image Orientation (Patient)를 적용
- Patient Position: Patient position은 의료 영상에서 환자가 어떤 위치에 있는지를 나타내고 9가지 위치로 나타낼 수 있다. Or DICOM에서 환자의 실제 위치를 나타내는 좌표. 
  - Supine: 환자가 등을 눕힌 상태로 촬영
  - Prone: 복부를 눕힌 상태 촬영
  - Erect: 환자가 서있는 상태
  - Decubitus: 좌 혹은 우 측면으로 누워있는 상태
  - Head First: 머리 먼저 촬영
  - Feet First: 발 먼저 촬영
  - Right Side: 오른쪽 먼저 촬영
  - Left Side: 왼쪽 먼저 촬영