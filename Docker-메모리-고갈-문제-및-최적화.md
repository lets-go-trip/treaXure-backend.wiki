<html>
<body>
<!--StartFragment--><h1>📋 트러블슈팅 과정</h1>
<h3>🔍 <strong>1. 문제 진단</strong></h3>
<ul>
<li><strong>증상</strong>: Docker 컨테이너가 <code>Thread starvation</code> 경고 후 강제 종료</li>
<li><strong>원인</strong>: EC2 t2.micro (1GB RAM)에서 JVM이 1024MB 힙 사용 → 메모리 고갈</li>
<li><strong>근본 원인</strong>: <code>Thread starvation or clock leap detected</code>는 CPU/메모리 리소스 부족의 신호</li>
</ul>
<h3>🛠️ <strong>2. 해결 방법 적용</strong></h3>
<h3><strong>A. JVM 메모리 최적화</strong></h3>
<pre><code># 변경 전: -Xms512m -Xmx1024m
# 변경 후: -Xms128m -Xmx300m  (70% 절약)
</code></pre>
<h3><strong>B. Docker 컨테이너 메모리 제한</strong></h3>
<pre><code class="language-yaml"># docker-compose.yml 추가
deploy:
  resources:
    limits:
      memory: 512M
    reservations:
      memory: 256M
</code></pre>
<h3><strong>C. 경량 베이스 이미지 적용</strong></h3>
<pre><code># 변경 전: eclipse-temurin:21-jdk (무거움)
# 변경 후: eclipse-temurin:21-jre-alpine (경량)
</code></pre>
<h3><strong>D. 실행 시 메모리 제한</strong></h3>
<pre><code class="language-bash">docker run -d --name treaxure-optimized 
  --memory=&quot;512m&quot; --memory-swap=&quot;768m&quot; 
  --restart=always -p 8081:8081 treaxure-optimized:latest
</code></pre>
<hr>
<h2>✅ <strong>3. 최적화 결과</strong></h2>

항목 | 이전 | 현재 | 개선 효과
-- | -- | -- | --
JVM 최대 힙 | 1024MB | 300MB | 70% 절약
컨테이너 메모리 | 제한없음 | 358MB/512MB | 69% 사용률
시스템 여유 메모리 | ~0MB | 142MB | 안정성 확보
CPU 사용률 | 높음 | 0.10% | 매우 안정


<hr>
<h2>🐳 <strong>앞으로 Docker 실행 방법</strong></h2>
<h3><strong>1. 기본 실행 (권장)</strong></h3>
<pre><code class="language-bash">cd ~/dev-environment  
  
\# 컨테이너 정리 (필요시)
docker stop treaxure-optimized 2&gt;/dev/null || true
docker rm treaxure-optimized 2&gt;/dev/null || true

\# 최적화된 컨테이너 실행
docker run -d --name treaxure-optimized 
  --memory=&quot;512m&quot; --memory-swap=&quot;768m&quot; 
  --restart=always 
  -p 8081:8081 
  treaxure-optimized:latest
</code></pre>
<h3><strong>2. Docker Compose 실행</strong></h3>
<pre><code class="language-bash">cd ~/dev-environment

\# 환경변수 파일 준비 (필요시)
\# .env 파일이 있다면

\# 컴포즈로 실행
docker-compose up -d backend

\# 또는 전체 서비스
docker-compose up -d
</code></pre>
<h3><strong>3. 이미지 재빌드 (코드 변경 시)</strong></h3>
<pre><code class="language-bash">cd ~/dev-environment

\# 기존 정리
docker stop treaxure-optimized &amp;&amp; docker rm treaxure-optimized

\# 새 이미지 빌드
docker build -f Dockerfile.backend -t treaxure-optimized .

\# 실행
docker run -d --name treaxure-optimized 
  --memory=&quot;512m&quot; --memory-swap=&quot;768m&quot; 
  --restart=always -p 8081:8081 treaxure-optimized:latest
</code></pre>
<hr>
<h2>📊 <strong>모니터링 방법</strong></h2>
<h3><strong>1. 실시간 리소스 모니터링</strong></h3>
<pre><code class="language-bash">
# 30초마다 컨테이너 상태 체크
watch -n 30 'docker stats treaxure-optimized --no-stream'

\# 출력 예시:
\# CONTAINER ID   NAME                 CPU %     MEM USAGE / LIMIT   MEM %
\# 230ee4619d2a   treaxure-optimized   0.10%     358.1MiB / 512MiB   69.95%
</code></pre>
<h3><strong>2. 로그 모니터링</strong></h3>
<pre><code class="language-bash">
# 실시간 로그 확인
docker logs -f treaxure-optimized

\# 경고 로그만 필터링
docker logs -f treaxure-optimized | grep -E &quot;starvation|OutOfMemory|ERROR|WARN&quot;

\# 최근 50줄 로그 확인
docker logs treaxure-optimized --tail 50
</code></pre>
<h3><strong>3. 시스템 전체 메모리 상태</strong></h3>
<pre><code class="language-bash">
# 시스템 메모리 사용량
free -h

\# 디스크 사용량 (100% 방지)
df -h

\# Docker 디스크 정리 (필요시)
docker system prune -f
</code></pre>
<h3><strong>4. 헬스체크</strong></h3>
<pre><code class="language-bash"># API 응답 확인
curl -s &lt;http://localhost:8081/swagger-ui/index.html&gt; | head -3

\# 컨테이너 상태 확인
docker ps | grep treaxure-optimized

\# 애플리케이션 포트 확인
netstat -tulpn | grep 8081
</code></pre>
<hr>
<h2>🚨 <strong>위험 신호 &amp; 대응 방법</strong></h2>
<h3><strong>⚠️ 경고 신호들</strong></h3>
<ol>
<li><strong>메모리 사용률 &gt; 90%</strong>: <code>docker stats</code>에서 확인</li>
<li><strong>Thread starvation 로그</strong>: 리소스 부족 신호</li>
<li><strong>컨테이너 재시작 반복</strong>: <code>docker ps</code> 상태 확인</li>
<li><strong>API 응답 없음</strong>: <code>curl</code> 테스트 실패</li>
</ol>
<h3><strong>🔧 즉시 대응 방법</strong></h3>
<pre><code class="language-bash">
# 1. 긴급 재시작
docker restart treaxure-optimized

\# 2. 리소스 확인
docker stats treaxure-optimized --no-stream
free -h

\# 3. 로그 점검
docker logs treaxure-optimized --tail 100 | grep -E &quot;ERROR|FATAL|OutOfMemory&quot;

\# 4. 완전 재배포 (최후 수단)
docker stop treaxure-optimized &amp;&amp; docker rm treaxure-optimized
docker run -d --name treaxure-optimized 
  --memory=&quot;512m&quot; --memory-swap=&quot;768m&quot; 
  --restart=always -p 8081:8081 treaxure-optimized:latest
</code></pre>
<hr>
<h2>📝 <strong>일일 운영 체크리스트</strong></h2>
<h3><strong>매일 확인사항</strong> ✅</h3>
<ul>
<li>[ ]  <code>docker ps</code> - 컨테이너 실행 상태</li>
<li>[ ]  <code>docker stats --no-stream</code> - 메모리 사용률 &lt; 80%</li>
<li>[ ]  <code>free -h</code> - 시스템 여유 메모리 &gt; 100MB</li>
<li>[ ]  <code>curl &lt;http://localhost:8081/swagger-ui/index.html</code>&gt; - API 응답 확인</li>
</ul>
<h3><strong>주간 확인사항</strong> 📅</h3>
<ul>
<li>[ ]  <code>docker logs treaxure-optimized | grep -c ERROR</code> - 에러 로그 수</li>
<li>[ ]  <code>df -h</code> - 디스크 사용률 &lt; 90%</li>
<li>[ ]  <code>docker system df</code> - Docker 디스크 사용량</li>
</ul>
<h3><strong>필요시 정리 작업</strong> 🧹</h3>
<pre><code class="language-bash"># Docker 정리 (디스크 부족시)
docker system prune -f

# 로그 정리 (용량 큰 경우)
docker logs treaxure-optimized 2&gt;/dev/null | wc -l  # 로그 줄 수 확인
\# 많다면 컨테이너 재시작으로 로그 초기화
</code></pre>
<hr>
<h2>🎯 <strong>장기 개선 권장사항</strong></h2>
<ol>
<li><strong>EC2 업그레이드</strong>: <code>t2.micro</code> → <code>t3.micro</code> (더 나은 CPU 크레딧)</li>
<li><strong>모니터링 도구</strong>: CloudWatch 또는 Prometheus 도입 → cloudwatch 도입 완료</li>
<li><strong>자동 재시작</strong>: systemd 서비스로 Docker 관리</li>
<li><strong>백업 전략</strong>: 정기적 DB 백업 및 이미지 백업</li>
</ol>
<!-- notionvc: d8664bc2-6778-40f0-89bf-fd71a3def30d --><!--EndFragment-->
</body>
</html>