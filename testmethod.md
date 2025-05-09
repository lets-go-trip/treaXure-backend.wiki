<html>
<body>
<!--StartFragment--><html><head></head><body>

### ✅ **Spring 기반 테스트 전략 요약표**
| 테스트 종류 | 목적 | 대표 기술 | 장점 | 단점 |
|-------------|------|------------|------|------|
| **단위 테스트** | 서비스 로직 검증 | @Mock, @InjectMocks | 빠르고 독립적 | DB 테스트 불가 |
| **슬라이스 테스트** | JPA Repository 검증 | @DataJpaTest | 빠름, JPA 테스트 특화 | 서비스/컨트롤러 제외 |
| **Testcontainers 통합 테스트** | 실제 DB 환경 검증 | @DataJpaTest or @SpringBootTest + Testcontainers | 실제 환경 유사 | 느림, Docker 필요 |
| **전체 통합 테스트** | 계층 간 연동 확인 | @SpringBootTest | 실제 흐름 검증 | 느림, 디버깅 어려움 |
| **WebMvcTest** | 컨트롤러 단독 테스트 | @WebMvcTest + @MockBean | 빠름, 웹 계층만 검증 | 실제 서비스 동작 아님 |
| **BDD 테스트** | 가독성 높은 테스트 | given-when-then (Mockito) | 명확한 의도 표현 | 작성 복잡 가능 |
| **REST API 테스트** | HTTP API 동작 확인 | RestAssured, MockMvc | 응답 검증 정확 | 느림, 설정 복잡 |

</body>
</html>