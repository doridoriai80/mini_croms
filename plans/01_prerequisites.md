# 사전 결정사항 & 외부 계정 준비

> 단계: **Phase -1 (S0 시작 전)**
> 목적: AWS 인프라 셋업을 시작하기 전에, 사용자 액션이 필요한 항목들을 모두 처리한다.
> 입력: `00_mini croms.md` §16
> 출력: 결정 로그, 발급된 키/시크릿, public GitHub 리포

---

## 1. 결정 로그 (사용자가 확정)

> 아래 8개 항목에 대해 사용자가 한 줄로 답을 적는다. 답이 정해지면 `00_roadmap.md` §5 표를 업데이트.

| # | 항목 | 옵션 | 결정 | 결정일 |
|---|---|---|---|---|
| Q1 | 도메인 이름 사용 | (a) Elastic IP (b) Route 53 + 도메인 | _____ | ___ |
| Q2 | HTTPS (TLS) | (a) Let's Encrypt (b) 자체 서명 (c) HTTP only | _____ | ___ |
| Q3 | MQTT TLS | (a) 8883 + TLS (b) 1883 + 내 IP only | _____ | ___ |
| Q4 | GitHub 리포 이름 | `mini-croms` 외 | _____ | ___ |
| Q5 | EC2 리전 | (a) ap-northeast-2 (b) us-east-1 | _____ | ___ |
| Q6 | RDS 인스턴스 | (a) db.t4g.micro (b) Aurora Serverless v2 | _____ | ___ |
| Q7 | 비밀 관리 | (a) Secrets Manager (b) SSM Parameter Store (c) EC2 `.env` | _____ | ___ |
| Q8 | 알림 (배포/장애) | (a) Slack (b) 이메일 (c) 없음 | _____ | ___ |

---

## 2. 외부 계정 / 키 준비 체크리스트

### 2-1. AWS

> 상세 가이드: **`01a_aws_account_setup.md`** (Root vs IAM 분리, MFA, Access Key 관리, CI/CD 자격증명 설계까지)

- [ ] AWS 계정 가입 + Root 계정 MFA 활성화 (Root 는 셋업 후 봉인)
- [ ] IAM 사용자 `kunwoo-admin` 생성 + MFA + `AdministratorAccess`
- [ ] IAM Billing Access 활성화 (Root 에서 1회)
- [ ] 결제 알림 임계값 설정 ($20/월 권장 — Budgets)
- [ ] 사용할 리전(서울 = `ap-northeast-2`) 결정 (Q5)
- [ ] AWS CLI v2 로컬 설치 + `aws sts get-caller-identity` → IAM 사용자 ARN 확인
- [ ] (S7 에서) CI/CD 용 자격증명 방식 결정: **EC2 SSH key** (MVP) 또는 OIDC + IAM Role (정석)

### 2-2. GitHub

- [ ] 새 리포지토리 생성: `mini-croms` (public) — Q4 결정 후
- [ ] 로컬 `git remote add origin git@github.com:<USER>/mini-croms.git`
- [ ] (선택) GitHub Personal Access Token 발급 (Settings → Developer settings → PAT classic, scope: `repo`, `workflow`)
- [ ] (선택) `gh` CLI 설치 + `gh auth login`

### 2-3. SSH 키 (EC2 접속용)

- [ ] EC2 키페어 생성 (콘솔: EC2 → Network & Security → Key Pairs)
  - 이름: `mini-croms-deploy`
  - 형식: `.pem` (OpenSSH)
- [ ] `.pem` 파일을 `~/.ssh/mini-croms-deploy.pem` 으로 이동, `chmod 400`
- [ ] (S7 CI/CD 용) 별도 GitHub Actions 전용 키페어 또는 같은 키 재사용 결정

### 2-4. 도메인 (Q1 선택 시)

- [ ] Route 53 호스팅 영역 생성 또는 외부 등록기관 사용
- [ ] A 레코드 → Elastic IP 매핑 준비 (실제 매핑은 S0 에서)

### 2-5. 로컬 개발 환경

- [ ] JDK 21 (LTS) 설치 — `java -version` = 21.x
- [ ] Gradle 8.x (Wrapper 자동 사용 가능)
- [ ] Docker Desktop / Colima 등 (`docker version` 확인)
- [ ] PostgreSQL 클라이언트 (`psql`) — DB 접속 검증용
- [ ] `mosquitto-clients` 설치 — `mosquitto_sub`, `mosquitto_pub` 로 MQTT 검증 가능
  - macOS: `brew install mosquitto`

---

## 3. 결정의 영향 (참고)

| 결정 | 영향받는 Phase | 영향 내용 |
|---|---|---|
| Q1 (도메인) | S0, S8 (README) | Nginx server_name, README 접속 URL |
| Q2 (TLS) | S0 | certbot 셋업 추가 단계 발생 여부 |
| Q3 (MQTT TLS) | S0, S6 (시뮬레이터) | 시뮬레이터 broker URL 이 `tcp://` vs `ssl://` 인지 |
| Q5 (리전) | S0 | 모든 AWS 리소스 생성 시 리전 고정 |
| Q6 (DB) | S2 | JDBC URL + RDS 비용 |
| Q7 (비밀) | S0, S1 (config), S7 (CI/CD) | Spring 의 외부 설정 로딩 방식이 바뀜 |

---

## 4. 완료 기준

- 위 결정 표 8칸이 모두 채워져 있다.
- AWS CLI 로컬 인증 OK
- GitHub `mini-croms` (또는 다른 이름) 리포가 public 으로 존재
- EC2 키페어 `.pem` 파일이 로컬에 안전하게 보관 (`chmod 400`)
- 로컬 JDK 21 / Docker / mosquitto-clients 동작

---

## 5. 다음 단계

→ **S0**: `02_S0_infra_setup.md` 로 진행
