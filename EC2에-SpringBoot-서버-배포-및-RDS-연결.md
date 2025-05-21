## 1. Docker 디스크 공간 부족

### 증상

- `docker build` 중 `no space left on device` 오류 발생, 빌드 중단.
- `docker system df` 결과 Images 18 GB, Containers 12 GB 등 불필요 자원 다수.

### 원인

- JAR 이미지(≈300 MB)를 반복 빌드하며 **dangling 이미지**가 지속적으로 누적.

### 해결

```bash
# 가용 용량 확인
docker system df
# 불필요 데이터 일괄 정리
docker system prune -af     # -a: 모든 unused, -f: confirm
```

- prune 후 25 GB → 6 GB 로 회수, 빌드 재시도 성공.
- **예방**: GitHub Action 빌드 시 `docker build --pull --rm` 옵션 사용 + 주기적 크론 청소.

---

## 2. 데모 JAR 손상·매니페스트 오류

### 증상

```
Error: Invalid or corrupt jarfile demo-0.0.1.jar
```

또는 `no main manifest attribute` 경고로 컨테이너 실행 실패.

### 원인

- 임시 데모 JAR 업로드 과정에서 손상. 실제 프로젝트 JAR에는 Manifest(`Main-Class`, `Start-Class`)가 정상 포함.

### 해결

```bash
# before
COPY demo.jar app.jar
# after (CI 산출물 사용)
COPY treaxure-0.0.1-SNAPSHOT.jar app.jar
```

- 빌드 이미지 확인: `jar tvf app.jar | grep META-INF/MANIFEST.MF` → Main‑Class 존재 확인.

---

## 3. RDS 연결 실패

### 증상

```
Caused by: com.mysql.cj.jdbc.exceptions.CommunicationsException: Communications link failure
dbName=treaxure??  Unknown database
```

### 원인

- `application-prod.yml` 에 DB 이름을 `treaxure-db` 로 오타.

### 해결

```yaml
spring:
  datasource:
    url: jdbc:mysql://<rds-endpoint>:3306/treaxure?serverTimezone=Asia/Seoul&characterEncoding=utf8
```

- 적용 후 `flyway migrate` 와 DataSource 초기화 성공.

---

## 4. CloudFront 설정·Private Key 누락

### 증상

- 프런트에서 이미지 요청 시 403 AccessDenied, `The request signature we calculated does not match`.

### 원인

- `CF_KEY_PAIR_ID`, `CF_DOMAIN` 환경변수 미설정.
- 컨테이너 내 private key(`/keys/cf_private_key.pem`) 부재 또는 권한 `0644`.

### 해결

```bash
# Dockerfile.backend
ENV CF_DOMAIN=dxxxx.cloudfront.net \
    CF_KEY_PAIR_ID=K7XXXXXXXXX \
    CF_SIGNED_URL_EXPIRE=300

COPY cloudfront_keys/cf_private_key.pem /keys/cf_private_key.pem
RUN chmod 400 /keys/cf_private_key.pem

```

- 확인: `curl -I "https://$CF_DOMAIN/<path>?Expires=...&Signature=...&Key-Pair-Id=$CF_KEY_PAIR_ID"` → 200 OK

---

## 5. 더미 데이터 PRIMARY KEY 충돌

### 증상

```
ERROR 1062 (23000): Duplicate entry '1' for key 'member.PRIMARY'
```

- `import.sql` 실행 중단, Flyway 롤백.

### 원인

- 여러 테이블 dump 시 **PK 값 1~N** 이 겹침. auto‑increment 초기화 안 됨.

### 해결

```sql
-- member 테이블 AUTO_INCREMENT 1000부터 재시작
ALTER TABLE member AUTO_INCREMENT = 1000;
-- place, mission 등도 동일 방식 조정

```

- 또는 삽입 스크립트에 `INSERT ... ON DUPLICATE KEY UPDATE` 옵션 사용.

---

## 6. 더미 이미지 URL 404

### 증상

- 초기 데이터의 Unsplash 썸네일이 404 → 프런트에 broken image.

### 원인

- Unsplash 랜덤 URL은 24 시간 후 만료; 직접 링크가 아닌 redirection 결과를 저장해 발생.

### 해결

1. Unsplash Source API 대신 **`images.unsplash.com/photo-<id>?q=80&w=400`** 형태의 영구 URL 사용.
2. 스크립트 재실행으로 레코드 업데이트.

```sql
UPDATE mission SET img_url = 'https://images.unsplash.com/photo-1501785888041-af3ef285b470?q=80&w=400' WHERE id=5;
```

---

## 결과

- 빌드 파이프라인 정상화: Docker 공간 관리 + 유효 JAR 적용
- 운영 환경 연결 OK: RDS·CloudFront·S3 이미지 접근 모두 정상
- 초기 데이터 스크립트 완료: PK 충돌·이미지 404 해결

---

## 교훈

> 배포 자동화 전에 디스크·환경변수·데이터 스크립트 3가지를 반드시 체크리스트화하여 실행 전 검증하자!
> 
1. **디스크 관리 자동화**: CI/CD 파이프라인에 `docker system prune` 또는 빌드 캐시 만료 정책을 주기적으로 실행해 공간 부족을 사전 예방한다.
2. **빌드 산출물 검증**: 배포 직전에 `jar tf`·`unzip -l` 등으로 Manifest 및 Main‑Class 존재 여부를 자동 확인해 손상된 JAR 배포를 차단한다.
3. **환경 변수 체크리스트**: `env.example` 파일을 유지하고, `entrypoint.sh` 초기에 필수 환경 변수를 검사하여 누락 시 즉시 실패하도록 한다.
4. **데이터베이스 초기화 스크립트 점검**: AUTO_INCREMENT, FK 제약을 고려해 dump 시퀀스를 재설정하고, id 충돌을 예방하는 시나리오 테스트를 포함한다.
5. **외부 자원 링크 검증**: Unsplash·S3 등 외부 URL은 만료 가능성을 고려해 주기적인 헬스체크 및 대체 로직을 구현한다.
6. **통합 Smoke Test**: Docker 컨테이너 기동 후 RDS 연결, CloudFront 서명 URL, 이미지 업로드까지 포함한 E2E 테스트를 스테이징 단계에서 자동 실행한다.