<html>
<body>
<!--StartFragment--><html><head></head><body>

# Spring 기반 테스트 종류

### ✅ **Spring 기반 테스트 전략 요약**
| 테스트 종류 | 목적 | 대표 기술 | 장점 | 단점 |
|-------------|------|------------|------|------|
| **단위 테스트** | 서비스 로직 검증 | `@Mock`, `@InjectMocks` | 빠르고 독립적 | DB 테스트 불가 |
| **슬라이스 테스트** | JPA Repository 검증 | `@DataJpaTest` | 빠름, JPA 테스트 특화 | 서비스/컨트롤러 제외 |
| **Testcontainers 통합 테스트** | 실제 DB 환경 검증 | `@DataJpaTest` or `@SpringBootTest` + Testcontainers | 실제 환경 유사 | 느림, Docker 필요 |
| **전체 통합 테스트** | 계층 간 연동 확인 | `@SpringBootTest` | 실제 흐름 검증 | 느림, 디버깅 어려움 |
| **WebMvcTest** | 컨트롤러 단독 테스트 | `@WebMvcTest` + `@MockBean` | 빠름, 웹 계층만 검증 | 실제 서비스 동작 아님 |
| **BDD 테스트** | 가독성 높은 테스트 | given-when-then (Mockito) | 명확한 의도 표현 | 작성 복잡 가능 |
| **REST API 테스트** | HTTP API 동작 확인 | RestAssured, MockMvc | 응답 검증 정확 | 느림, 설정 복잡 |

<h3>💡 정리 메모</h3>
<ul>
<li><strong>&quot;단위(Unit)&quot;</strong> → &quot;하나의 메서드나 클래스 단독&quot;</li>
<li><strong>&quot;슬라이스(Slice)&quot;</strong> → &quot;계층 중 일부만 잘라 테스트&quot;</li>
<li><strong>&quot;통합(Integration)&quot;</strong> → &quot;여러 계층이 함께 동작하는지 확인&quot;</li>
<li><strong>&quot;전체 통합(Full Integration)&quot;</strong> → &quot;스프링 부트 전체 앱을 실제처럼 테스트&quot;</li>
</ul>
<!-- notionvc: f5ffe971-f1e5-4f0f-b328-e806a3cf7cf6 --><!--EndFragment-->

<!--StartFragment--><hr>
<h3>🧭 <strong>선택 가이드</strong></h3>

목적 | 추천 방법
-- | --
서비스 로직만 빠르게 검증하고 싶다 | ✅ Mockito 단위 테스트
Repository 쿼리가 정확한지 테스트하고 싶다 | ✅ `@DataJpaTest` or Testcontainers
실제 DB에서 운영 환경과 유사하게 테스트하고 싶다 | ✅ Testcontainers 통합 테스트
전체 기능 흐름(Controller → DB) 테스트 필요 | ✅ `@SpringBootTest`
Controller 입력/응답만 검증하고 싶다 | ✅ `@WebMvcTest`


</body>
</html>