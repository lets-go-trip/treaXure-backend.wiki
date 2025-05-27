## 전체 시스템 한눈에 보기
사용자-단의 **Vue SPA**부터 AWS 내부 **썸네일 파이프라인**까지—데이터가 흐르는 전 과정을 요약한 다이어그램입니다.

```mermaid  
flowchart TD
    %% ---------- 클라이언트 ----------
    Client["👤 사용자"]
    VUE["Vue SPA<br/>(에디터, KakaoMap, 이미지 업로드)"]
    Client --> VUE

    %% ---------- 정적 리소스 전달 ----------
    CF["CloudFront<br/>(정적 캐싱)"]
    S3Static["S3-static<br/>정적 빌드"]
    VUE -->|정적 리소스 요청| CF
    CF --> S3Static

    %% ---------- KakaoMap 연동 ----------
    KAKAO["KakaoMap API"]
    VUE -->|장소 탐색| KAKAO

    %% ---------- 이미지 Presigned Upload ----------
    API["Spring API<br/>(JWT, Presign, 평가)"]
    RDS["RDS MySQL<br/>(boards, users, similarityScore)"]
    OPENAI["OpenAI API<br/>(유사도 평가)"]
    S3Img["S3<br/>원본 이미지 (Private)"]
    S3Thumb["S3<br/>썸네일"]

    VUE -->|게시글·Presign 요청| API
    API -->|Presign URL 응답| VUE
    VUE -->|PUT 업로드| S3Img
    VUE -->|업로드 완료 확인| API

    %% ---------- 썸네일 생성 ----------
    SQSQ["SQS"]
    LAMBDA["Lambda (sharp)<br/>썸네일 생성"]
    S3Img -->|ObjectCreated| SQSQ --> LAMBDA --> S3Thumb

    %% ---------- 이미지 상태 확인 ----------
    VUE -->|GET 상태| API
    API --> S3Thumb

    %% ---------- 게시글 저장 및 점수 평가 ----------
    API -->|JDBC 저장| RDS
    API -->|JImageHash 평가| API
    API -->|유사도 평가| OPENAI
    API -->|점수 저장| RDS

    %% ---------- 점수 조회 ----------
    VUE -->|GET 점수| API
    API --> RDS

    %% ---------- 스타일 ----------
    classDef cluster fill:#D7F0D1,stroke:#5FA25C,color:#0B3B0A,font-family:'Inter','Segoe UI',sans-serif,font-weight:bold;
    classDef node fill:#FFFFFF,stroke:#5FA25C,color:#0B3B0A,font-family:'Inter','Segoe UI',sans-serif;
    classDef nodeAccent fill:#A5D7A2,stroke:#5FA25C,color:#0B3B0A,font-family:'Inter','Segoe UI',sans-serif;

    class Client,VUE,CF,S3Static,KAKAO,API,RDS,OPENAI,S3Img,S3Thumb,SQSQ,LAMBDA node
```

<hr>
<h2>🧭 전체 흐름 요약</h2>
<ol>
<li>
<p><strong>사용자 → Vue → CloudFront/S3</strong><br>
정적 자원 로딩</p>
</li>
<li>
<p><strong>Vue → API</strong><br>
게시글 생성, 이미지 업로드 presign, 업로드 확인</p>
</li>
<li>
<p><strong>S3 이미지 업로드 → SQS → Lambda</strong><br>
썸네일 자동 생성</p>
</li>
<li>
<p><strong>Spring API → OpenAI &amp; JImageHash 평가 → RDS 저장</strong><br>
AI 기반 유사도 평가 및 점수 기록</p>
</li>
<li>
<p><strong>Vue → API → RDS/S3 → 점수·상태 확인</strong></p>
</li>
</ol>


<hr>
<h2>유스케이스 다이어그램</h2>

```mermaid  
flowchart TD
    %% 사용자 영역
    subgraph A["👤 사용자"]
        direction TB
        user["사용자"]
    end

    %% 유스케이스 영역
    subgraph B["📌 주요 유스케이스"]
        direction TB
        login["로그인 / 회원가입"]
        browseMap["지도 탐색 - KakaoMap"]
        createPost["게시글 작성"]
        uploadImage["이미지 업로드 (S3 Presigned)"]
        checkStatus["썸네일 상태 확인"]
        getScore["유사도 점수 확인"]
        votePost["게시글 투표"]
        viewBoard["게시글 목록 / 상세"]
    end

    %% 외부 시스템 영역
    subgraph C["🛠 외부 시스템"]
        direction TB
        kakao["KakaoMap API"]
        spring["Spring API"]
        s3["S3 저장소"]
        openai["OpenAI API"]
        rds["RDS MySQL"]
    end

    %% 사용자 → 유스케이스
    user --> login
    user --> browseMap
    user --> createPost
    user --> uploadImage
    user --> checkStatus
    user --> getScore
    user --> votePost
    user --> viewBoard

    %% 유스케이스 → 시스템
    browseMap --> kakao
    createPost --> spring
    uploadImage --> s3
    checkStatus --> s3
    getScore --> spring --> openai
    getScore --> rds
    votePost --> rds
    viewBoard --> rds

    %% 스타일 정의
    classDef node fill:#FFFFFF,stroke:#5FA25C,color:#0B3B0A,font-family:'Inter','Segoe UI',sans-serif;
    classDef cluster fill:#D7F0D1,stroke:#5FA25C,color:#0B3B0A,font-family:'Inter','Segoe UI',sans-serif,font-weight:bold;

    class user,login,browseMap,createPost,uploadImage,checkStatus,getScore,votePost,viewBoard,kakao,spring,s3,openai,rds node
```
<hr>
<h3>✅ 설명</h3>
<ul>
<li>
<p><code inline="">user</code>는 하나의 중심 Actor로 표시</p>
</li>
<li>
<p>각 동작(유스케이스)은 타원형 <code inline="">node</code>로 표현</p>
</li>
<li>
<p>외부 시스템 (<code inline="">KakaoMap</code>, <code inline="">OpenAI</code>, <code inline="">S3</code>, <code inline="">Spring API</code>, <code inline="">DB</code>)은 보조 노드로 <code inline="">원형</code> 표현</p>
</li>
<li>
<p>Mermaid에선 유스케이스 다이어그램 전용 문법이 없어 <code inline="">flowchart</code> 기반으로 가장 가까운 구조로 구성</p>
</li>
</ul>
<hr>
<h3>🔍 주요 유스케이스 목록 포함</h3>

유스케이스 | 설명
-- | --
로그인/회원가입 | JWT 기반 인증
지도 탐색 | KakaoMap API 사용
게시글 작성 | 텍스트 + 이미지 presigned 방식
이미지 업로드 | S3에 직접 업로드
썸네일 상태 확인 | 썸네일 생성 완료 여부 확인
유사도 점수 확인 | OpenAI, JImageHash 활용 평가
게시글 투표 | 게시글 평가 시스템
게시글 조회 | 전체 목록 및 상세 내용 보기