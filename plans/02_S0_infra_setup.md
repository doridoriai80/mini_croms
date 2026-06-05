# S0. AWS 인프라 부트스트랩

> 단계: **Phase S0**
> 선행: `01_prerequisites.md` 완료 (Q1~Q8 결정, AWS/GitHub 계정, SSH 키 준비)
> 목적: EC2 + RDS + Mosquitto + Nginx 가 떠 있고, 로컬에서 `mosquitto_pub` 으로 EC2 브로커에 메시지를 발행할 수 있는 상태를 만든다.
> 산출물: 가동 중인 AWS 리소스 + `infra/` 디렉토리의 셋업 스크립트/문서
> 기준 문서: `00_mini croms.md` §4-2, §4-3, §4-5

---

## 1. 결과물 (Definition of Done — Phase 단위)

- [ ] EC2 (t3.small, Ubuntu 22.04, Elastic IP) 인스턴스 가동
- [ ] RDS (PostgreSQL 16, db.t4g.micro) 가동, EC2 에서만 접근 가능
- [ ] Mosquitto 가 EC2 에서 user/pw 인증으로 가동 (1883/tcp, anonymous 차단)
- [ ] Nginx 가 EC2 에서 80/(443) 으로 가동 (정적 페이지 hello world 로 검증)
- [ ] 로컬에서 `mosquitto_pub -h <EC2-IP> -p 1883 -u sim -P xxx -t 'clobot/test' -m 'hello'` 가 성공
- [ ] 로컬에서 `psql` 로 RDS 직접 접속 시도 → **거부됨** (RDS-SG 가 EC2-SG 만 허용)
- [ ] EC2 에서 `psql -h <RDS-endpoint> -U postgres` 접속 OK
- [ ] `infra/README.md` 에 위 셋업 과정 재현 가능한 형태로 정리됨

---

## 2. 작업 목록

### 2-1. VPC / 네트워크 (수동, AWS Console 또는 CLI)

- [ ] 기본 VPC 사용 (별도 VPC 만들지 않음 — 시간 절약)
- [ ] Public Subnet 1개 (EC2용), Private Subnet 1개 (RDS용) 결정
  - 동일 AZ 또는 RDS Subnet Group 용으로 2 AZ 확보 (RDS 는 Subnet Group 필요)
- [ ] Internet Gateway 가 기본 VPC 에 붙어 있는지 확인

### 2-2. Security Group 생성

- [ ] **EC2-SG** 생성
  - Inbound 22/tcp: 내 IP only (`curl ifconfig.me` 로 확인)
  - Inbound 80/tcp: 0.0.0.0/0
  - Inbound 443/tcp: 0.0.0.0/0
  - Inbound 1883/tcp: 내 IP only (로컬 시뮬레이터용)
  - Outbound: all
- [ ] **RDS-SG** 생성
  - Inbound 5432/tcp: **EC2-SG** 만 (Source 에 SG-ID 지정)
  - Outbound: all

### 2-3. EC2 인스턴스

- [ ] AMI: Ubuntu Server 22.04 LTS (HVM, SSD)
- [ ] 인스턴스 유형: `t3.small`
- [ ] 키페어: `mini-croms-deploy` (사전 준비된 것)
- [ ] 네트워크: 기본 VPC, Public Subnet, **Public IP 자동 할당 ON**
- [ ] 스토리지: 20GB gp3
- [ ] 보안 그룹: **EC2-SG**
- [ ] 태그: `Name=mini-croms-ec2`, `Project=mini-croms`
- [ ] 인스턴스 시작
- [ ] Elastic IP 할당 + 인스턴스에 연결 (재시작해도 IP 고정)
- [ ] `ssh -i ~/.ssh/mini-croms-deploy.pem ubuntu@<Elastic-IP>` 접속 확인

### 2-4. RDS 인스턴스

- [ ] DB Subnet Group 생성 (Private Subnet 2개 포함 — 다른 AZ)
- [ ] 엔진: PostgreSQL 16.x
- [ ] 인스턴스: `db.t4g.micro`
- [ ] 스토리지: 20GB gp3, **Storage autoscaling OFF**
- [ ] DB 이름: `minicroms`
- [ ] 마스터 사용자: `postgres`
- [ ] 마스터 비밀번호: 강한 비밀번호 (Q7 정책에 따라 보관)
- [ ] VPC 보안 그룹: **RDS-SG**
- [ ] Public access: **NO**
- [ ] 백업: 7일, PITR OFF (비용 절감)
- [ ] Multi-AZ: OFF
- [ ] 인스턴스 생성 후, 엔드포인트 주소 기록

### 2-5. 비밀 보관 (Q7 결정 반영)

#### Q7 = SSM Parameter Store 일 때 (추천)
- [ ] `/mini-croms/db/password` (SecureString) 등록
- [ ] `/mini-croms/mqtt/sim/password` (SecureString) 등록
- [ ] EC2 IAM Role 에 `ssm:GetParameter` 권한 부여 (인스턴스 프로파일 attach)

#### Q7 = EC2 `.env` 일 때 (제일 간단)
- [ ] `/home/ubuntu/.env` 생성, `chmod 600`
- [ ] `DB_PASSWORD=...`, `MQTT_SIM_PASSWORD=...` 작성

### 2-6. EC2 내부 셋업 (SSH 후)

```bash
# 패키지 설치
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-v2 nginx mosquitto mosquitto-clients postgresql-client
sudo usermod -aG docker ubuntu
# (재로그인 필요)
```

- [ ] Docker 설치 + `docker version` 확인
- [ ] Nginx 기동 (`sudo systemctl enable --now nginx`) → 외부에서 `http://<Elastic-IP>` 접속 시 default page 보임
- [ ] Mosquitto 설치 확인 → `systemctl status mosquitto`

### 2-7. Mosquitto 설정 (user/pw 인증)

- [ ] `/etc/mosquitto/passwd` 파일 생성
  ```bash
  sudo mosquitto_passwd -c /etc/mosquitto/passwd sim
  # 비밀번호 입력 (= Q7 의 MQTT_SIM_PASSWORD)
  sudo mosquitto_passwd /etc/mosquitto/passwd backend
  # 백엔드용 별도 사용자
  ```
- [ ] `/etc/mosquitto/conf.d/mini-croms.conf` 작성
  ```
  listener 1883
  allow_anonymous false
  password_file /etc/mosquitto/passwd
  ```
- [ ] `sudo systemctl restart mosquitto`
- [ ] 로컬에서 검증
  ```bash
  # 터미널 1
  mosquitto_sub -h <Elastic-IP> -p 1883 -u sim -P <pw> -t 'clobot/test' -v
  # 터미널 2
  mosquitto_pub -h <Elastic-IP> -p 1883 -u sim -P <pw> -t 'clobot/test' -m 'hello'
  ```
  → 터미널 1 에 `clobot/test hello` 출력되면 OK

### 2-8. RDS 연결 검증

- [ ] EC2 에서
  ```bash
  psql -h <RDS-endpoint> -U postgres -d minicroms
  # 비밀번호 입력
  postgres=# \l
  ```
  → 접속 OK
- [ ] 로컬에서 같은 명령 → **연결 거부** (RDS-SG 가 차단)

### 2-9. Nginx 리버스 프록시 설정 준비 (S5/S7 에서 사용)

> 실제 백엔드/대시보드 라우팅은 백엔드가 생긴 뒤에 적용. 지금은 default 만 동작.

- [ ] `/etc/nginx/sites-available/mini-croms.conf` 의 골격만 작성 (TODO 표시)
- [ ] HTTPS (Q2 = Let's Encrypt 선택 시): `sudo apt install certbot python3-certbot-nginx` 설치만 해두기 (도메인이 있을 때 실제 발급)

### 2-10. 비용/관리 점검

- [ ] AWS Billing 대시보드에서 일일 비용 확인
- [ ] 만약 데모를 며칠씩 끈 채 유지하지 않는다면, "Stop EC2" 절차 문서화 (Elastic IP 는 떼지 않으면 분리 시 과금이지만, 붙어 있으면 무료)

---

## 3. 산출물 (코드/문서)

> 이 단계에서 "소스" 는 없다. 단, 셋업을 재현 가능하게 만드는 **문서**를 남긴다.

- `infra/README.md` — 위 작업의 명령어/스크린샷 정리
- `infra/mosquitto/mini-croms.conf` — mosquitto 설정 파일 사본
- `infra/nginx/mini-croms.conf` — nginx 설정 골격 (TODO 포함)
- (선택) `infra/scripts/ec2-bootstrap.sh` — apt install + systemctl enable 모아둔 스크립트

---

## 4. 검증 (M1 마일스톤)

- [ ] `ssh ubuntu@<Elastic-IP>` 접속 OK
- [ ] `curl http://<Elastic-IP>` → Nginx default page
- [ ] 로컬: `mosquitto_pub` 으로 publish → 다른 터미널의 `mosquitto_sub` 가 수신
- [ ] EC2: `psql` 로 RDS 접속 OK
- [ ] 로컬: `psql` 로 RDS 접속 **실패** (보안 그룹 정책 확인)
- [ ] AWS Billing: 예상 일일 비용 = ~$0.5 (t3.small) + ~$0.5 (db.t4g.micro) = **~$1/일**

---

## 5. 리스크 / 주의

- **1883 평문 노출 금지**: Inbound source 는 "내 IP only". 외부 시연 필요 시 8883/TLS 로 전환 (S8 보안 체크리스트 참조).
- **EC2 비용**: t3.small 약 $15/월. 사용 안 할 땐 stop. **Elastic IP 는 instance 에 붙어 있을 때만 무료**, 떼면 시간당 과금됨.
- **RDS 비밀번호**: 한 번 잃어버리면 마스터 비밀번호 reset 절차가 번거롭다. Q7 정책대로 한 곳에 보관.
- **mosquitto_passwd 파일 권한**: `chmod 600 /etc/mosquitto/passwd`, owner `mosquitto:mosquitto`. 권한 잘못되면 인증 실패.

---

## 6. 다음 단계

→ **S1**: `03_S1_backend_skeleton.md` (Spring Boot 헥사고날 골격)
- S0 과 S1 은 **병렬 가능**: 인프라 셋업 대기 시간 동안 로컬 백엔드 골격 작업 가능.
