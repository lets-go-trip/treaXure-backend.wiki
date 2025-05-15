## 2주차 - 스프린트 데일리 스크럼 (5월 12일 - 5월 18일)

### 5월 12일 2025

- **어제 한 일**:
    - [소은]
        - DB 엔티티 구조 수정
        - 엔티티 DB에 반영되는지 확인
    - [다빈]
        - FE
            - MissionList 페이지 UI 제작
        - BE
            - Swagger UI 적용
            - 장소, 미션 Repository 계층 작성
- **오늘 할 일**:
    - [소은]
        - 엔티티, PK 이름 통합 변경
        - 사용자 CRUD 구현
            - 컨트롤러 , 서비스 구현
            - Swagger 사용하여 테스트
    - [다빈]
        - FE
            - MissionDetail 페이지 UI 제작
        - BE
            - 장소, 미션 CRUD 구현
                - 컨트롤러 구현
                - 서비스 구현
                - Swagger 테스트
- **이슈**:
    - H2 서버 예약어로 인해 테이블 이름(USER, LIKE)을 바꿀 필요가 있음
        - 자바 객체명도 함께 변경할 것
    - 엔티티와 DB 테이블에서의 PK 변수명 테이블명_id로 통일 예정

### 5월 13일 2025

- **어제 한 일**:
    - [소은]
        - [x]  엔티티, PK 이름 통합 변경
        - 사용자 CRUD 구현
            - [x]  컨트롤러 , 서비스, dto 구현
            - [ ]  Swagger 사용하여 테스트 → 오늘 오전 중 완료 예정
    - [다빈]
        - FE
            - [ ]  MissionDetail 페이지 UI 제작
        - BE
            - [x]  장소, 미션 CRUD 구현
                - [x]  컨트롤러 구현
                - [x]  서비스 구현
                - [x]  Swagger 테스트
- **오늘 할 일**:
    - [소은]
        - [x]  Member 부분 스웨거 에러 디버깅해서 pr요청 날리기
        - [x]  어떤 S3 쓸지 찾기
        - [x]  아키텍처 설계
        - [ ]  AWS 설정 (lightsail, S3, RDS)
    - [다빈]
        - FE
            - MissionDetail 페이지 UI 이어서 제작
        - BE
            - 장소, 미션 CRUD 구현
                - 컨트롤러 구현
                - 서비스 구현
                - Swagger 테스트
- **이슈**:
    - swagger  어노테이션(ApiResponse)으로 인한 가독성 저하
        - 간소화하는 것으로 결정
    - join할 때 직렬화가 되지 않으면 오류 발생
        - `JsonIgnoreProperties`
    - **Swagger와 @RestControllerAdvice 충돌 문제**
        - https://velog.io/@hann1233/RestControllerAdvice%EC%99%80-Swagger%EC%B6%A9%EB%8F%8C

### 5월 15일 2025

- **13-14 한 일**:
    - [소은]
        - [x]  Member 부분 스웨거 에러 디버깅해서 pr요청 날리기
        - [x]  어떤 S3 쓸지 찾기
        - [x]  아키텍처 설계
        - [x]  AWS 시스템 아키텍처 만드는 순서 정리 (S3, RDS, Lamda 등)
        - [ ]  AWS S3 설정하고, 이미지 넣기
        
    - [다빈]
        - FE
            - [x]  SignIn SignUp 페이지 UI 제작
            - [ ]  MissionDetail 페이지 UI 이어서 제작
        - BE
            - [x]  장소, 미션 CRUD 구현
            - [x]  Auth CRUD 구현
- **오늘 할 일**:
    - [소은]
        - [ ]  AWS S3 설정하고, 이미지 넣기
    - [다빈]
        - FE
            - SignIn SignUp 페이지 UI 이어서 제작
        - BE
            - OAuth
                - KAKAO
                - NAVER
                - GOOGLE
- **이슈**:
    - 깃허브 병합 전략 관련
