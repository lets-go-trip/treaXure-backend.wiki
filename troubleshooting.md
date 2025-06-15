### [소은]
[01. Swagger JWT 토큰 관련 문제](./Swagger-JWT-토큰-관련-문제)  
> Swagger UI에서 GET /api/members/me 호출 시 Failed to fetch 메시지 발생, Network 상태 코드 0 확인 
 
[02. Swagger 최신 버전과 RestControllerAdvice 어노테이션을 함께 사용했을 때](./Swagger-최신-버전과-RestControllerAdvice-어노테이션을-함께-사용했을-때)  
> 모든 API 호출에서 500 Internal Server Error 발생, 응답 바디 { "code": "SE", "message": "Server error." }  

[03. AWS S3 + CloudFront 정리 (403 에러 해결 포함)](./AWS-S3-CloudFront-정리-\(403-에러-해결-포함\))  
> CloudFront 배포에서 403 에러 발생  


[04. AWS Lambda Sharp 라이브러리 호환성 문제](./AWS-Lambda-Sharp-라이브러리-호환성-문제)  
> Lambda의 실행 환경(`linux-arm64`)과 개발자의 로컬 빌드 환경(`darwin-arm64`)이 다름. `sharp`는 네이티브 바이너리를 포함하는 패키지로, **실행 환경에 맞게 빌드된 버전이 필요**  

[05. WAF 설정, Lambda 재귀 호출 문제](./WAF-설정-Lambda-재귀-호출-문제)  
> WAF 웹 ACL "treaxure-image-protection"이 CloudFront 배포와 연결되어 있지 않음에도 비용 발생
> Lambda 함수(treaThumbFn)가 무한 루프에 빠짐

[06. EC2에 Spring Boot 서버 배포 및 RDS 연결](./EC2에-SpringBoot-서버-배포-및-RDS-연결)  
> 프로젝트 초기 배포 파이프라인 구축 과정에서 발생한 환경·데이터·배포 이슈와 해결 과정을 상세 기록

[07. Docker 메모리 고갈 문제 및 최적화](./Docker-메모리-고갈-문제-및-최적화)  
> Docker 컨테이너가 Thread starvation 경고 후 강제 종료. EC2 t2.micro를 사용하기 때문에 메모리 최적화 필요