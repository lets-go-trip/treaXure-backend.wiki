
## 3주차 - 스프린트 데일리 스크럼 (5월 19일 - 5월 25일)

### 5월 19일 2025

- **주말에 한 일**:
    - [소은]
        - [ ]  AWS S3 설정하고, 이미지 넣기
            - [x]  **Smoke Test**: Presigned 업로드 → 글 작성 → CF 이미지 조회 검증
            - [x]  Vue.js 언어로 이미지 올려서 url 받아오는 코드 작성해보기
            - [ ]  프론트 코드에 이미지 업로드 기능 반영
    - [다빈]
        - FE
            - [x]  SignIn SignUp 페이지 UI 이어서 제작
        - BE
            - [x]  OAuth
                - [x]  KAKAO
                - [x]  NAVER
                - [x]  GOOGLE
    - **이슈**:
        - Spring의 코드를 수정해도, vscode로 spring boot를 실행했을 때에 예전 코드가 반영되는 현상
        - WAF를 사용하고 있는데, 비용 발생
        - lamda function이 재귀적으로 호출
    
- **오늘 할 일**:
    - [소은]
        - [ ]  프론트 코드에 이미지 올리고 url 받아오는 코드 적용
        - [ ]  WAF 사용 취소
        - [ ]  lamda function 확인
    - [다빈]
        - FE
            - [ ]  내정보 페이지 UI
                - [ ]  로그아웃
                - [ ]  회원탈퇴
                - [ ]  내정보 보기
                - [ ]  내정보 수정
            - [ ]  내정보 페이지 백엔드 연결
        - BE
            - [ ]  USER 엔티티 point 추가
            - [ ]  point 관련 로직 추가