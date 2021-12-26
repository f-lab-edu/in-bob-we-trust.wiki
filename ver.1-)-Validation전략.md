## Contents

1. 유효성 정의
2. 프로젝트 Validation 전략
3. Validation 검사목록
    1. Controller
    2. Service
    3. Repository

## 1. 유효성 정의

- 관점별
    - 물리적 유효성 : 객체의 데이터, 값 자체에 대한 유효성 `yyyy-mm-dd` `id > 0`
    - 논리적 유효성 : **Business Rule** 과 같은 유효성 `ex. 픽업요청시간 < 배달완료시간`
- 계층별
    - 어플리케이션 계층별 요구되는 유효성

## 2. 프로젝트 Validation 계획

<img src="https://user-images.githubusercontent.com/61615301/146349853-d71214cc-3228-42ef-90ef-7b700a0ed94d.png" width="600px" />

## 3. 유효성 검사목록
- DDL 과 entity 매칭
