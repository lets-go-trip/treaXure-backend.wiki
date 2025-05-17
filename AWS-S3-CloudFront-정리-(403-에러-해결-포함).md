<h2>1. S3 버킷 생성 및 기본 설정</h2>
<ul>
<li><strong>버킷 이름 예시</strong>: <code>my-app-static-assets</code></li>
<li><strong>리전</strong>: 예: <code>ap-northeast-2</code></li>
<li>퍼블릭 액세스 차단 설정: <strong>활성화 (권장 설정)</strong></li>
<li>객체 소유권 설정: <strong>버킷 소유자 적용</strong></li>
<li>버킷 생성 후, CloudFront에서 접근할 예정이므로 <strong>퍼블릭 액세스 허용 없이</strong> 설정 진행</li>
</ul>
<hr>
<h2>2. 테스트 이미지 업로드 (CLI)</h2>
<pre><code class="language-bash">aws s3 cp sample2.webp s3://my-app-static-assets/images/sample2.webp --acl private
</code></pre>
<ul>
<li><code>-acl private</code> 옵션을 통해 CloudFront 접근만 허용하도록 설정</li>
</ul>
<hr>
<h2>3. S3 버킷 정책 설정 (CloudFront용)</h2>
<pre><code class="language-bash">echo '{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [
    {
      &quot;Sid&quot;: &quot;AllowCloudFrontServicePrincipal&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Principal&quot;: {
        &quot;Service&quot;: &quot;cloudfront.amazonaws.com&quot;
      },
      &quot;Action&quot;: &quot;s3:GetObject&quot;,
      &quot;Resource&quot;: &quot;arn:aws:s3:::my-app-static-assets/*&quot;,
      &quot;Condition&quot;: {
        &quot;StringEquals&quot;: {
          &quot;AWS:SourceArn&quot;: &quot;arn:aws:cloudfront::[ACCOUNT_ID]:distribution/[DISTRIBUTION_ID]&quot;
        }
      }
    }
  ]
}' &gt; bucket-policy.json

aws s3api put-bucket-policy \\
  --bucket my-app-static-assets \\
  --policy file://bucket-policy.json
</code></pre>
<hr>
<h2>4. 첫 CloudFront 배포에서 403 에러 발생</h2>
<ul>
<li>기존 배포는 <code>/images</code>를 Origin Path로 사용해 URL이 이중 중복됨</li>
<li>OAI 방식이거나 설정 꼬임으로 OAC 비활성화 → 접근 권한 없음</li>
<li>Invalidation 및 버킷 정책 수정에도 효과 없음</li>
</ul>
<hr>
<h2>5. CORS 설정 확인 및 수정</h2>
<pre><code class="language-json">[
  {
    &quot;AllowedHeaders&quot;: [&quot;*&quot;],
    &quot;AllowedMethods&quot;: [&quot;GET&quot;, &quot;PUT&quot;],
    &quot;AllowedOrigins&quot;: [
      &quot;https://[CLOUDFRONT_DOMAIN]&quot;,
      &quot;&lt;http://localhost:8080&gt;&quot;
    ],
    &quot;ExposeHeaders&quot;: [&quot;ETag&quot;],
    &quot;MaxAgeSeconds&quot;: 3000
  }
]
</code></pre>
<pre><code class="language-bash">aws s3api put-bucket-cors \\
  --bucket my-app-static-assets \\
  --cors-configuration file://cors.json
</code></pre>
<blockquote>
<p>실수: 쉼표가 포함된 도메인 입력으로 CORS 무시됨 → 수정 후 정상 작동</p>
</blockquote>
<hr>
<h2>6. 문제 해결: CloudFront 새로 생성</h2>
<pre><code class="language-bash">aws cloudfront list-distributions
</code></pre>
<ul>
<li>기존 배포는 OAC 연결 실패 상태였고, <code>/images</code> Origin Path 설정 문제도 존재</li>
<li>새 CloudFront 배포 생성 시 OAC 정상 연결 및 버킷 정책 자동 업데이트 설정</li>
<li>생성된 배포:
<ul>
<li>ID 예시: <code>[NEW_DISTRIBUTION_ID]</code></li>
<li>도메인: <code>[NEW_CLOUDFRONT_DOMAIN]</code></li>
</ul>
</li>
</ul>
<pre><code class="language-bash">aws cloudfront get-distribution --id [NEW_DISTRIBUTION_ID] | grep Status
</code></pre>
<ul>
<li>생성 직후 상태: <code>InProgress</code></li>
<li>일반적으로 15~30분 이내에 <code>Deployed</code> 상태로 전환됨</li>
</ul>
<hr>
<h2>7. CloudFront Invalidation 수행</h2>
<pre><code class="language-bash">aws cloudfront create-invalidation \\
  --distribution-id [NEW_DISTRIBUTION_ID] \\
  --paths &quot;/*&quot;
</code></pre>
<ul>
<li>설정 반영을 위한 강제 캐시 무효화</li>
</ul>
<hr>
<h2>8. 최종 curl 테스트</h2>
<pre><code class="language-bash">curl -I https://[NEW_CLOUDFRONT_DOMAIN]/images/sample2.webp
</code></pre>
<p>정상 응답:</p>
<pre><code>HTTP/2 200
content-type: image/webp
</code></pre>
<hr>
<h2>🔁 기존 배포 삭제 시도 및 비활성화 문제</h2>
<pre><code class="language-bash">aws cloudfront get-distribution-config --id [OLD_DISTRIBUTION_ID] &gt; config.json
</code></pre>
<ul>
<li><code>&quot;Enabled&quot;: false</code>로 설정 변경 후 <code>If-Match</code>로 업데이트</li>
<li>상태 전파까지 시간이 걸리므로 <strong>수 분 대기 필요</strong></li>
</ul>
<pre><code class="language-bash">aws cloudfront delete-distribution --id [OLD_DISTRIBUTION_ID] --if-match [ETAG]
</code></pre>
<ul>
<li><code>DistributionNotDisabled</code> 오류 시 → 비활성화 상태가 아직 전파되지 않음</li>
</ul>
<hr>
<h2>⚠️ 삽질 요약 &amp; 배운 점</h2>

문제 | 원인 | 해결
-- | -- | --
CloudFront 403 | Origin Path 중복, OAC 미연결, 정책 미반영 | 새 배포 생성, OAC 새로 생성, 정책 재설정
CORS 실패 | 도메인 뒤에 쉼표 | JSON 수정 후 재적용
캐시 무효화 효과 없음 | 설정 적용 전 캐시 있음 | Invalidation "/*" 수행
삭제 실패 | CloudFront 비활성화가 아직 완료되지 않음 | 비활성화 후 대기, 이후 삭제 시도


<hr>
<h2>✅ 총평 &amp; 교훈</h2>
<ul>
<li>CloudFront는 <strong>OAC 방식으로 처음부터 세팅</strong>하는 것이 권장된다.</li>
<li>문제가 발생하면 아래 순서로 진단하자:
<ol>
<li>S3 객체 <code>-acl private</code> 확인</li>
<li>버킷 정책의 <code>Principal</code> 및 <code>SourceArn</code> 정확성</li>
<li>CloudFront Origin Path가 비었는지 확인</li>
<li>OAC 설정이 적용되었는지 확인 (기존 배포일 경우 삭제 후 재생성도 고려)</li>
<li>CloudFront Invalidation 수행</li>
<li>curl로 200 응답 확인</li>
<li>CloudFront 비활성화 후 삭제까지는 시간 필요하니 인내심 갖고 대기</li>
</ol>
</li>
</ul>
<hr>
<p>✅ 위 작업들은 모두 AWS CLI 기반으로 수행되었으며, 동일한 구조의 CDN 설정이 필요할 경우 이 템플릿을 참고할 것.</p>
<!-- notionvc: 360b283b-b2ad-4693-947a-b5997e7fb2f4 -->