<h1>‘Hot-Link &amp; Bandwidth Abuse’ 문제를 막는 방법</h1>
<blockquote>
<p>“만약 악의적인 사용자가 우리 서비스에 이미지를 올린 뒤, 해당 S3 URL을 외부 사이트에 퍼가서 마음대로 트래픽을 발생시키면 전송료가 폭증할 텐데, 이런 ‘핫링크 남용’ 문제를 어떻게 막아야 할까?”</p>
</blockquote>
<h2>1. 문제 정의</h2>
<ul>
<li><strong>Hot‑Link(핫링크)</strong>: 외부 사이트가 우리 CDN/S3 경로를 직접 <code>&lt;img src&gt;</code> 로 호출해 트래픽을 소비하는 행위</li>
<li><strong>위험</strong>
<ul>
<li><strong>전송료 폭증</strong>: CloudFront·S3 데이터 전송 요금 증가</li>
<li><strong>서비스 품질 저하</strong>: 캐시 히트율↓, 엣지 PoP 부하↑</li>
<li><strong>콘텐츠 도용</strong>: 저작권·브랜드 이미지 훼손</li>
</ul>
</li>
</ul>
<hr>
<h2>2. 위협 식별 &amp; 징후</h2>

징후 | 지표 | 확인 방법
-- | -- | --
특정 IP·ASN 대량 요청 | CloudFront Requests, WAF Rate metric | CloudWatch / WAF 실시간
Referrer NULL·타 도메인 | CloudFront Access‑Log cs(Referer) | Athena 쿼리
회피형 User‑Agent (bot) | ua 필드 탐색 | Amazon Kinesis Firehose → S3 분석
전송요금 급등 | Cost Explorer CloudFront-DataTransfer-Out-Bytes | Cost Anomaly Detection 경보

<hr>
<h2>3. 방어 레이어 별 비교</h2>

계층 | 기법 | 특징 | 장·단점 | 권장 상황
-- | -- | -- | -- | --
전송(Edge) | Signed URL / Cookie | 만료·IP범위 포함 서명 토큰 | 캐시 재활용률 관리 필요 | 로그인 사용자, 개인 콘텐츠
  | WAF Rate‑Based Rule | 분당 n회 이상 블록 | 공유IP 환경 오탐 가능 | DDoS·스크래핑 완화
오리진(S3) | Origin Access Control(OAC) | S3를 Private 유지 | 설정 단순, 공개 차단 | 모든 환경(기본)
애플리케이션 | Download Token DB 저장 | 세밀한 권한·통계 | 서버 라운드트립 필요 | 비공개 다운로드, 영수증 등
비용통제 | Budgets & Auto‑WAF Action | 한도 초과 시 자동 차단 | 초기 설정 필요 | 소규모 팀 비용 폭주 방지

<hr>
<h2>4. 주요 솔루션 세부 가이드</h2>
<h3>4‑1. CloudFront Signed URL / Cookie</h3>
<ol>
<li>
<p><strong>키쌍 생성</strong>: RSA 2048 → CloudFront <strong>Key Group</strong> 업로드</p>
</li>
<li>
<p><strong>백엔드</strong>(Spring)에서 <code>CloudFrontUrlSigner</code>로 URL 서명</p>
<ul>
<li>정책 예: <code>ResourcePath:/user/*</code>, <code>Expires:+120s</code>, <code>IP:203.0.113.0/24</code></li>
</ul>
</li>
<li>
<p><strong>쿠키 방식</strong>: <code>CloudFront-Signature</code>, <code>Key-Pair-Id</code>, <code>Policy</code> 3종 세트 → 브라우저 Set‑Cookie</p>

쿠키 이름 | 역할 | 주요 내용
-- | -- | --
CloudFront-Key-Pair-Id | 어떤 공개 키로 검증할지 지정 | • Key group 또는 Trusted key group 에 등록된 공개 키 ID. • CloudFront는 이 ID로 대응하는 공개 키를 찾아 서명을 검증합니다.
CloudFront-Policy(또는 CloudFront-Expires) | 요청 허용 조건을 담은 정책(Policy) 자체 | • Base64-URL 인코딩된 JSON 문서. • 포함 정보 — Resource(허용 경로 패턴), DateLessThan(만료 시각, Unix epoch), IpAddress(선택) 등. • Custom Policy를 쓰면 CloudFront-Policy가, Canned Policy를 쓰면 대신 CloudFront-Expires(만료 타임스탬프)만 전달됩니다.
CloudFront-Signature | 정책 무결성 서명 | • 위 Policy(또는 “경로+만료” 문자열)를 RSA-SHA1로 서명한 값.• 사이트 간 복사·변조를 막고, CloudFront가 정책이 진짜임을 입증합니다.


<blockquote>
<p><strong>요약 흐름</strong></p>
<ol>
<li><strong>백엔드</strong>가 <em>정책 → SHA1 해시 → RSA 개인키로 서명</em> → 세 쿠키를 <strong>Set-Cookie</strong> 헤더로 반환.</li>
<li><strong>브라우저</strong>가 CloudFront 도메인에 요청 → 세 쿠키 자동 전송.</li>
<li><strong>CloudFront</strong>는 <code>Key-Pair-Id</code>에 해당하는 공개 키로 <code>Signature</code>를 검증하고, <code>Policy</code> 조건(경로, IP, 만료)을 모두 만족하면 오리진(S3 등)에 요청을 프록시합니다.</li>
</ol>
</blockquote>
</li>
<li>
<p><strong>캐시 고려</strong>:</p>
<ul>
<li>Signed <em>URL</em>: 객체별 서명값 달라 <strong>캐시 적중률↓</strong></li>
<li>Signed <em>Cookie</em>: 동일 객체 동일 쿠키로 <strong>캐시 히트율↑</strong></li>
</ul>
</li>
<li>
<p><strong>TTL 전략</strong>: Public 이미지(썸네일) 10‑30 min, Private 파일 1‑5 min</p>
</li>
</ol>
<!-- notionvc: d4102d08-a862-4cd5-bea5-6200ed7fa0b8 -->

<h3>4‑2. AWS WAF Hot‑Link 룰</h3>
<pre><code class="language-yaml">IF  request.header['referer'] NOT contains &quot;app.example.com&quot;
THEN block (403)
</code></pre>
<ul>
<li><strong>Rate‑Based Rule</strong>: 2분당 2000 requests/IP 초과 시 1시간 차단</li>
<li><strong>Header Tamper 방지</strong>: 추가로 <code>User‑Agent</code> 길이·정규식 필터</li>
</ul>
<h3>4‑3. 비용 알람 &amp; 자동 대응</h3>
<ol>
<li><strong>AWS Budgets</strong> – ‘DataTransfer‑CF’ 5 USD 초과 시 SNS 주제 발행</li>
<li><strong>Lambda</strong> Budget Action → WAF Rule Priority 0 ‘Block‑All’ enable</li>
<li><strong>복구 절차</strong>: 원인 분석 후 Rule disable → 캐시 무효화</li>
</ol>
<hr>
<h2>5. 구현 체크리스트</h2>
<ul>
<li>[ ]  S3 버킷 <strong>Public Access Block</strong> 유지 &amp; OAC 연결</li>
<li>[ ]  CloudFront 배포 Behaviour <code>/images/*</code> → Cache Policy: <code>Signed‑Cookie</code></li>
<li>[ ]  RSA Private Key 안전보관 (Parameter Store SecureString)</li>
<li>[ ]  백엔드 <code>/images/token</code> API 구현 – 403 on quota exceed</li>
<li>[ ]  WAF WebACL 연동 &amp; 테스트 (Referrer + Rate)</li>
<li>[ ]  <strong>Cost Anomaly Detection</strong> 활성화, <code>cloudfront</code> DIMENSION 추적</li>
<li>[ ]  월간 트래픽 리포트 Athena→QuickSight 대시보드</li>
</ul>
<hr>
<h2>6. 참고 리소스</h2>
<ul>
<li>AWS Docs » <em>Serving private content with CloudFront signed URLs and signed cookies</em></li>
<li>AWS Samples » <em>cloudfront‑signed‑url‑spring‑boot</em> (GitHub)</li>
<li>AWS WAF Developer Guide » <em>Managing rate‑based rules</em></li>
</ul>
<hr>
<blockquote>
<p>요약 — Signed URL/Cookie로 1차 인증, WAF와 Budgets로 2차 한도 방어를 구축하면, 공유 URL이 퍼져도 몇 분 내 무효화되고, 전송료 폭주 시 자동 차단까지 가능하다.</p>
</blockquote>
<!-- notionvc: a097145d-ab11-463c-be08-ebe28ad8103e -->