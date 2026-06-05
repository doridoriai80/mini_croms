# S7. Docker 화 + GitHub Actions CI/CD

> 단계: **Phase S7**
> 선행: S2~S5 (백엔드가 완전 동작), S0 (EC2/RDS/Mosquitto 가동 중)
> 목적: F13. `git push origin main` → 자동 빌드 → GHCR 푸시 → EC2 SSH 배포 → 헬스체크 → 실패 시 롤백.
> 기준 문서: `00_mini croms.md` §4-4 (CI/CD), §10-3 (배포 시퀀스), §13 (리스크), §14 (보안)

---

## 1. 결과물 (DoD)

- [ ] `backend/Dockerfile` (multi-stage: builder + jre-slim, 최종 이미지 < 250MB)
- [ ] `docker-compose.yml` (EC2 용) — backend + nginx (mosquitto/postgres 는 S0 에서 시스템 서비스로 떠 있어서 compose 에 안 넣어도 됨, 단 mosquitto 만 compose 로 옮길 수도)
- [ ] `docker-compose.local.yml` — 로컬 통합 검증용 (mosquitto + postgres + backend)
- [ ] `.github/workflows/deploy.yml` — main 푸시 시 작동
- [ ] `git push` → 5분 이내 EC2 에 새 버전 배포 + `/actuator/health` 200
- [ ] 헬스체크 실패 시 이전 태그로 자동 롤백
- [ ] GHCR 에 이미지가 푸시되어 있음 (`ghcr.io/<user>/mini-croms-backend:<sha>` + `:latest`)

---

## 2. 작업 목록

### 2-1. Dockerfile (백엔드)

> 위치: `backend/Dockerfile`

핵심 요건:
- [ ] Multi-stage: 1단계 `eclipse-temurin:21-jdk` 로 build, 2단계 `eclipse-temurin:21-jre-jammy` 또는 `21-jre-alpine` 로 실행
- [ ] `WORKDIR /app`, `COPY` 시 layer 캐시 활용 (의존성 먼저, 소스 나중)
- [ ] non-root user 로 실행 (`USER 1000`)
- [ ] `HEALTHCHECK CMD curl -f localhost:8080/actuator/health || exit 1`
- [ ] `EXPOSE 8080`
- [ ] `ENTRYPOINT ["java","-jar","app.jar"]`

### 2-2. .dockerignore

- [ ] `backend/.dockerignore` 에 `.gradle`, `build/`, `*.log`, `.idea`, `.git`, `application-local.yml`

### 2-3. docker-compose (EC2)

> 위치: `docker-compose.yml` (repo root)

서비스:
- [ ] `backend`: image `ghcr.io/<user>/mini-croms-backend:${TAG:-latest}`, ports `8080:8080`, env_file `.env`, `restart: unless-stopped`
- [ ] `nginx`: image `nginx:alpine`, ports `80:80`, `443:443`, volumes mount `nginx/mini-croms.conf` + `letsencrypt/`
- [ ] (선택) `mosquitto`: image `eclipse-mosquitto:2.0`, ports `1883`, volume mount config/data
- [ ] 외부 DB (RDS) 는 compose 밖. 환경변수로 endpoint 주입.

EC2 의 `.env`:
```
TAG=sha-abc1234
DB_HOST=<RDS-endpoint>
DB_PASSWORD=<from SSM>
MQTT_HOST=localhost
MQTT_BACKEND_PASSWORD=<from SSM>
```

### 2-4. Nginx 리버스 프록시 설정

> 위치: `nginx/mini-croms.conf`

핵심 라우팅:
- `/` → `backend:8080/`  (정적 대시보드도 백엔드 static/ 가 서빙하므로 그냥 프록시)
- `/api/*` → `backend:8080/api/*`
- `/ws/*` → `backend:8080/ws/*`  (`Upgrade`, `Connection`, `Host` 헤더 전달)
- `/actuator/health` → `backend:8080/actuator/health`

(HTTPS 적용 시) 80 → 443 리다이렉트 + Let's Encrypt 인증서.

### 2-5. 로컬 통합용 compose

> 위치: `docker-compose.local.yml`

- [ ] backend (build 컨텍스트 = `./backend`)
- [ ] mosquitto (1883)
- [ ] postgres:16 (5432, dev 용 DB)
- [ ] (선택) backend 가 mosquitto/postgres 가 준비된 뒤 시작하도록 `depends_on` + healthcheck

### 2-6. GitHub Actions Workflow

> 위치: `.github/workflows/deploy.yml`

#### 트리거
- [ ] `push: branches: [main]`
- [ ] `workflow_dispatch` (수동)

#### Job: build-and-push
- [ ] `actions/checkout@v4`
- [ ] `actions/setup-java@v4` (Temurin 21)
- [ ] `./gradlew clean test build -p backend`
- [ ] `docker/setup-buildx-action@v3`
- [ ] `docker/login-action@v3` → GHCR (with `${{ secrets.GITHUB_TOKEN }}`)
- [ ] `docker/build-push-action@v5`
  - context: `./backend`
  - tags: `ghcr.io/<user>/mini-croms-backend:sha-${{ github.sha }}` + `:latest`
  - cache: GitHub Actions cache

#### Job: deploy (needs: build-and-push)
- [ ] `appleboy/ssh-action@v1` (env: HOST, USER, KEY, TAG=sha-xxx)
- [ ] EC2 에서:
  ```
  cd /opt/mini-croms
  PREVIOUS=$(cat .env | grep TAG=)
  sed -i "s/^TAG=.*/TAG=sha-${{ github.sha }}/" .env
  docker compose pull backend
  docker compose up -d backend
  # 헬스체크
  for i in {1..5}; do
    sleep 5
    curl -fsS http://localhost:8080/actuator/health && exit 0
  done
  # 롤백
  echo "$PREVIOUS" > .env.bak && sed -i "s/^TAG=.*/$PREVIOUS/" .env
  docker compose pull backend
  docker compose up -d backend
  exit 1
  ```

### 2-7. GitHub Secrets 등록

저장소 Settings → Secrets → Actions:
- [ ] `EC2_HOST` = Elastic IP
- [ ] `EC2_USER` = `ubuntu`
- [ ] `EC2_SSH_KEY` = `mini-croms-deploy.pem` 의 **private key 전체 내용** (BEGIN/END 포함)
- [ ] (선택) `EC2_PORT` = 22

> GHCR 푸시는 자동으로 `${{ secrets.GITHUB_TOKEN }}` 사용 — 별도 등록 불필요.

### 2-8. EC2 사전 준비

- [ ] `/opt/mini-croms` 디렉토리 생성, 소유자 `ubuntu:ubuntu`
- [ ] `docker-compose.yml`, `nginx/`, `.env`, `mosquitto/` 를 EC2 에 1회 수동 복사
  - 이후엔 GitHub Actions 가 이미지만 갈아끼움 (설정 파일 변경 시엔 수동 또는 별도 워크플로)
- [ ] `cd /opt/mini-croms && docker compose up -d` 로 첫 기동 검증
- [ ] `curl localhost:8080/actuator/health` → UP

### 2-9. GHCR 패키지 가시성

- [ ] 첫 푸시 후 GHCR 패키지 생성됨 (private)
- [ ] EC2 가 pull 하려면 인증 필요 → 옵션:
  - (a) 패키지를 **public** 으로 전환 (시연용 프로젝트라면 OK)
  - (b) EC2 에서 `docker login ghcr.io -u <user> -p <PAT>` 1회 실행
- [ ] 권장: (a) public 으로 전환 (`Package settings → Change visibility`)

### 2-10. 워크플로 첫 실행 검증

- [ ] 작은 변경 1줄 (예: README typo) 커밋 + push
- [ ] Actions 탭에서 워크플로 그린 라이트 확인
- [ ] EC2 에서 `docker compose ps` 로 새 이미지 태그 확인
- [ ] 브라우저에서 대시보드 정상 로드

### 2-11. 롤백 검증 (의도적 실패)

- [ ] 백엔드 application.yml 에 일부러 잘못된 DB URL 주입한 브랜치 머지
- [ ] 헬스체크 실패 → 워크플로가 이전 태그로 자동 롤백
- [ ] EC2 의 `docker compose ps` → 이전 SHA 로 돌아가 있음
- [ ] (검증 후 수정 커밋으로 복구)

### 2-12. 커밋

- [ ] `git commit -m "ci: GitHub Actions 워크플로 + Dockerfile + EC2 배포 자동화 (F13)"`

---

## 3. 검증 (M8 마일스톤)

- [ ] `git push origin main` → 5분 이내 EC2 에 새 이미지 도착
- [ ] 헬스체크 5회 재시도 후 그린 → 워크플로 성공
- [ ] 일부러 실패한 빌드 → 자동 롤백 + 알림
- [ ] EC2 에서 `docker images` 보면 최근 2~3개 SHA 만 남음 (오래된 건 prune 권장)
- [ ] GHCR 에 새 태그 표시

---

## 4. 산출물 트리 (추가분)

```
.github/
└── workflows/
    └── deploy.yml
backend/
├── Dockerfile
└── .dockerignore
docker-compose.yml             (EC2 용)
docker-compose.local.yml       (로컬 통합)
nginx/
└── mini-croms.conf
mosquitto/
└── mini-croms.conf            (S0 에서 만든 것의 사본)
infra/
└── ec2-prepare.sh             (수동 1회 셋업 스크립트)
```

---

## 5. 리스크 / 주의

- **SSH key 노출**: Private key 는 반드시 GitHub Secrets 에만. `.pem` 파일을 절대 커밋 X. `.gitignore` 에 `*.pem`.
- **GHCR private + EC2 pull 실패**: 첫 시도에서 가장 흔한 실패. public 전환 또는 PAT 인증 둘 중 하나 선택.
- **헬스체크 5회 실패 = 롤백**: 만약 첫 배포부터 실패하면 "이전 태그" 가 존재하지 않을 수 있음. 최초 1회는 수동 배포 권장.
- **DB 마이그레이션 충돌**: Flyway 가 자동 실행되는데, 신/구 컨테이너가 잠시 공존하면 충돌 가능. MVP 는 1대 운영이라 영향 적음. 운영 환경이면 blue/green 검토.
- **이미지 크기**: alpine 베이스는 가볍지만 일부 라이브러리(특히 mqtt) 가 musl 호환성 이슈가 있을 수 있음. 처음엔 `jre-jammy` 안전.
- **빌드 캐시**: GitHub Actions cache 가 잘 안 잡히면 매번 5분씩 걸림. `cache-from: type=gha` 추가.
- **첫 워크플로 실행 ≠ 끝**: 한 번 그린 라이트가 끝이 아니라, 2~3회 연속 성공해야 신뢰 가능. 무관한 commit 으로 검증.
- **OIDC 미사용 정당화**: 면접에서 "ECR + IAM OIDC 가 정석이지만, GHCR + SSH 로 30분에 동작시키고 IAM 권한은 EC2 Role 로만 제한"이라 설명 (request01/03 의 일관된 메시지).

---

## 6. 다음 단계

→ **S8**: `10_S8_finalization.md` (충돌 회피 F10, README 한/영, demo.gif, 보안 체크리스트)
