## 전체 시스템 한눈에 보기
사용자-단의 **Vue SPA**부터 AWS 내부 **썸네일 파이프라인**까지—데이터가 흐르는 전 과정을 요약한 다이어그램입니다.

```mermaid
%% ===== COLOR & FONT CONFIG =====
%% Primary green palette
%% cluster bg  : #D7F0D1
%% cluster line: #5FA25C
%% node line   : #5FA25C
%% accent node : #A5D7A2
%% text color  : #0B3B0A
%% font        : 'Inter', 'Segoe UI', sans-serif
%% =================================

flowchart TD
    %% ---------- SUBGRAPHS ----------
    subgraph Client["Client"]
        direction TB
        class Client cluster
        VUE["Vue SPA<br/>(WebP 변환 + 게시글 에디터)"]
        class VUE node
    end

    subgraph Edge["Edge / CDN"]
        direction TB
        class Edge cluster
        CF["CloudFront + WAF<br/>(Signed Cookie · Hot-Link)"]
        class CF node
    end

    subgraph Storage["Object Storage"]
        direction TB
        class Storage cluster
        S3Static["S3-static<br/>정적 빌드"]
        S3Img["S3-images<br/>(원본·썸네일, Private)"]
        S3Thumb["S3-images/thumb<br/>썸네일"]
        class S3Static,S3Img,S3Thumb node
    end

    subgraph Compute["Compute"]
        direction TB
        class Compute cluster
        API["EC2 t4g.small<br/>Spring Boot API"]
        LAMBDA["Lambda (sharp)<br/>썸네일 생성"]
        class API,LAMBDA nodeAccent
    end

    subgraph Queue["Async Queue"]
        direction TB
        class Queue cluster
        SQSQ["SQS 이미지 이벤트"]
        class SQSQ node
    end

    subgraph DB["Database"]
        direction TB
        class DB cluster
        RDS["RDS MySQL<br/>(boards, users)"]
        class RDS node
    end

    %% ---------- FLOW ----------
    VUE -- "GET /(HTML·CSS·JS)" --> CF
    CF  -- "Static Assets" --> VUE

    VUE -- "POST /boards (CRUD)" --> API
    API -- "JDBC" --> RDS

    VUE -- "POST /images/presign" --> API
    API -- "URL JSON" --> VUE
    VUE -- "Multipart PUT" --> S3Img

    VUE -- "GET https://cdn/…" --> CF
    CF  -- "(miss)" --> S3Img
    S3Img --> CF --> VUE

    S3Img -- "ObjectCreated" --> SQSQ
    SQSQ  -- "trigger" --> LAMBDA
    LAMBDA -- "PutObject(thumbnail)" --> S3Thumb

    API -. "store post body with image URLs" .-> RDS

    %% ---------- STYLES ----------
    classDef cluster fill:#D7F0D1,stroke:#5FA25C,color:#0B3B0A,font-family:'Inter','Segoe UI',sans-serif,font-weight:bold;
    classDef node    fill:#FFFFFF,stroke:#5FA25C,color:#0B3B0A,font-family:'Inter','Segoe UI',sans-serif;
    classDef nodeAccent fill:#A5D7A2,stroke:#5FA25C,color:#0B3B0A,font-family:'Inter','Segoe UI',sans-serif;
```

### 주요 흐름 정리

1. **정적 리소스**
   `Vue SPA` 빌드를 **S3-static**에 두고, **CloudFront**가 캐싱·전송합니다.
2. **게시글 CRUD**
   프런트가 `/boards` API를 호출 → **Spring API**가 **RDS**에 게시글·이미지 URL 배열을 저장합니다.
3. **이미지 업로드**

   * API가 **Presigned URL** 발급
   * 프런트가 WebP로 변환된 파일을 **S3-images**에 직접 `PUT`
4. **썸네일 생성**
   S3 `ObjectCreated` 이벤트 → **SQS** → **Lambda(sharp)** → 300 px WebP 썸네일을 `/thumb/`에 저장
5. **보안·비용**
   **WAF Hot-Link 룰**로 외부 도메인 대량 요청을 차단, 모든 이미지 응답은 **Signed Cookie**를 요구합니다.