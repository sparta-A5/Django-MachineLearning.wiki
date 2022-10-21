# Title : 트러블 슈팅
<br>

## 1. 머신러닝 run_cat.py 파일 import 문제 발생

### - 함수형으로 변경하여 출력하기 전 이미지 형태를 SVG로 변경하여 해결
* 프로젝트 views.py에 머신러닝 코드를 import하는 과정에서 plt(이미지 변환) 에러 발생하여 형태 변형 적용
* 스케일러블 벡터 그래픽스(Scalable Vector Graphics, SVG)는 2차원 벡터 그래픽을 표현하기 위한 XML 기반의 파일 형식으로, SVG 형식의 이미지와 그 작동은 XML 텍스트 파일들로 정의 되어 검색화·목록화·스크립트화가 가능하며 필요하다면 압축도 가능하다. / 내용 출처 : [위키피디아](https://ko.wikipedia.org/wiki/%EC%8A%A4%EC%BC%80%EC%9D%BC%EB%9F%AC%EB%B8%94_%EB%B2%A1%ED%84%B0_%EA%B7%B8%EB%9E%98%ED%94%BD%EC%8A%A4)

![image](https://user-images.githubusercontent.com/113072964/197095272-d6601b6b-9150-4fd2-b2b9-e5e38c38153d.png)

![image](https://user-images.githubusercontent.com/113072964/197094845-2898d990-ef69-4e20-82fa-116f764b57e9.png)
<br>
<br>
<br>https://github.com/sparta-A5/Django-MachineLearning/wiki/_new
<br>
<br>
## 2. 빈 폴더는 push에서 제외되는 문제 발생

### - 빈 폴더 내 .keep 파일 생성하여 해결
- git 자체적으로 push 기능에서 빈 폴더는 자동으로 인식하여 제외하도록 프로그램밍
- 숨김 파일을 이용하는 방식으로써 관례적으로 .keep 혹은 .gitkeep으로 사용

![image](https://user-images.githubusercontent.com/113072964/197096672-3b79a789-2820-4db6-84b0-c05072a04a2c.png)