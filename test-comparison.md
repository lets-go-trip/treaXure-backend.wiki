<html>
<body>
<!--StartFragment--><h2>✅ 현업에서 가장 자주 쓰는 Spring 테스트 TOP 3</h2>
<ol>
<li><strong>단위 테스트 (Mockito 기반)</strong> → <code>Service</code> 계층 테스트</li>
<li><strong>슬라이스 테스트 (<code>@DataJpaTest</code>)</strong> → <code>Repository</code> 계층 검증</li>
<li><strong>통합 테스트 (<code>@SpringBootTest</code>)</strong> → 전체 흐름 검증</li>
</ol>
<hr>
<h2>1. 🧪 <strong>단위 테스트 (Service 계층, Mockito 사용)</strong></h2>
<h3 사용 목적:</h3>
<p>비즈니스 로직만 검증하고, Repository는 모킹(mock)으로 처리해 외부 의존성 제거.</p>
<h3>코드 예시:</h3>
<pre><code class="language-java">@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void 사용자명으로_조회하면_정상적으로_리턴된다() {
        // Given
        String username = &quot;testuser&quot;;
        User user = new User(username, &quot;test@example.com&quot;);
        when(userRepository.findByUsername(username)).thenReturn(Optional.of(user));

        // When
        UserDto userDto = userService.findUserByUsername(username);

        // Then
        assertThat(userDto.getUsername()).isEqualTo(&quot;testuser&quot;);
        verify(userRepository).findByUsername(username); // 호출 여부 검증
    }
}
</code></pre>
<hr>
<h2>2. 🗃 <strong>슬라이스 테스트 (<code>@DataJpaTest</code>)</strong></h2>
<h3>사용 목적:</h3>
<p>JPA Repository에서 JPQL/쿼리 동작이 잘 되는지 빠르게 검증.</p>
<h3>코드 예시:</h3>
<pre><code class="language-java">@DataJpaTest
class UserRepositoryTest {

    @Autowired
    private UserRepository userRepository;

    @Test
    void 사용자명을_기반으로_조회할_수_있다() {
        // Given
        User saved = userRepository.save(new User(&quot;testuser&quot;, &quot;test@example.com&quot;));

        // When
        Optional&lt;User&gt; found = userRepository.findByUsername(&quot;testuser&quot;);

        // Then
        assertThat(found).isPresent();
        assertThat(found.get().getEmail()).isEqualTo(&quot;test@example.com&quot;);
    }
}
</code></pre>
<hr>
<h2>3. 🌐 <strong>통합 테스트 (<code>@SpringBootTest</code>)</strong></h2>
<h3>사용 목적:</h3>
<p>Controller → Service → Repository 전체 흐름을 실제처럼 테스트.</p>
<p>REST API 전체 동작도 같이 확인 가능.</p>
<h3>코드 예시:</h3>
<pre><code class="language-java">@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
class UserControllerIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private UserRepository userRepository;

    @BeforeEach
    void setup() {
        userRepository.save(new User(&quot;testuser&quot;, &quot;test@example.com&quot;));
    }

    @Test
    void 사용자명으로_사용자정보_API_조회() throws Exception {
        mockMvc.perform(get(&quot;/api/users/testuser&quot;))
            .andExpect(status().isOk())
            .andExpect(jsonPath(&quot;$.username&quot;).value(&quot;testuser&quot;))
            .andExpect(jsonPath(&quot;$.email&quot;).value(&quot;test@example.com&quot;));
    }
}
</code></pre>
<hr>
<h2>📝 결론</h2>

테스트 | 주 대상 | 특징 | 실제 현업 사용도
-- | -- | -- | --
단위 테스트 (Mockito) | Service | 빠르고 독립적 | ⭐⭐⭐⭐
슬라이스 테스트 (@DataJpaTest) | Repository | 쿼리 검증에 최적 | ⭐⭐⭐⭐
통합 테스트 (@SpringBootTest) | 전체 흐름 | 전체 연동 확인 | ⭐⭐⭐


<!-- notionvc: 62298edd-bfc7-45b0-94fb-d4fcfcb49446 --><!--EndFragment-->
</body>
</html>