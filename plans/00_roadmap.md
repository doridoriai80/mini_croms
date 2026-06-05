# Mini CROMS 구현 로드맵 (전체)

> 작성일: 2026-06-05
> 기반 문서: `00_mini croms.md`, `00_클로봇 취업 준비 프로젝트 기획.md` (request01), `00_클로봇 취업 준비 프로젝트 기획2.md` (request02), `00_클로봇 통합 실행 가이드 & 전략 심화.md` (request03)
> 본 문서: 단계(Phase) 간 의존관계와 마일스톤을 잡는 인덱스. 각 단계의 상세 작업은 `01_S0_*.md` ~ `09_S8_*.md` 참조.

---

## 0. 사용 방법

- 각 Phase 파일은 **그 단계에서 해야 할 모든 작업**의 체크리스트.
- Phase 간 **선행 조건**이 있다. 예) S2 는 S1 완료 후에만 의미가 있다.
- 한 Phase 내에서도 순서가 정의되어 있으니 위에서 아래로 진행한다.
- 작업이 끝날 때마다 체크박스 `[ ]` → `[x]` 로 표시하고, **단계 끝에 커밋**.

---

## 1. Phase 의존 그래프

```
S0 (인프라) ──┐
              ├─→ S3 (MQTT 인바운드) ──┐
S1 (백엔드   ─┤                         ├─→ S4 (분배) ──→ S5 (WS+대시보드) ──┐
   골격)     │                         │                                      │
              └─→ S2 (도메인+DB) ──────┘                                      ├─→ S7 (Docker+CI/CD) ──→ S8 (마무리)
                                                                              │
                                       S6 (시뮬레이터 멀티 vendor) ──────────┘
```

- **S0** 과 **S1** 은 **병렬 가능** (인프라 셋업과 로컬 백엔드 골격 동시 진행 가능).
- **S2** 는 S1 의 패키지 구조가 잡힌 뒤에 진행.
- **S3** 는 S0 (Mosquitto) + S2 (영속성) 가 둘 다 끝나야 통합 검증 가능. 단, 로컬 Mosquitto 로 먼저 진행하고 EC2 Mosquitto 는 나중에 붙여도 됨.
- **S4** 는 S3 가 동작해야 의미가 있음 (상태 정보 없으면 분배할 대상 없음).
- **S5** 는 S4 가 동작해야 푸시할 이벤트가 생김. 단, 대시보드 자체(HTML/JS)는 병렬 작업 가능.
- **S6** (시뮬레이터) 는 S3 ~ S4 검증 시 1대로 먼저 만들고, 마지막에 멀티 vendor 로 확장.
- **S7** (Docker + CI/CD) 는 백엔드/시뮬레이터가 빌드 가능해진 뒤.
- **S8** 은 모든 기능이 P0 수준에서 동작한 뒤.

---

## 2. Phase 인덱스

| Phase | 이름 | 파일 | 핵심 산출물 | P0 기능 매핑 |
|---|---|---|---|---|
| **사전 결정** | 옵션 확정 + 외부 계정 준비 | `01_prerequisites.md` | 결정 로그, AWS/GitHub 계정 준비 | (없음 — 준비 단계) |
| **S0** | AWS 인프라 부트스트랩 | `02_S0_infra_setup.md` | EC2, RDS, SG, Mosquitto, Nginx 가 떠 있는 상태 | F13 일부 (기동 환경) |
| **S1** | Spring Boot 헥사고날 골격 | `03_S1_backend_skeleton.md` | `/actuator/health` UP 되는 빈 백엔드 | (골격) |
| **S2** | 도메인 + 영속성 | `04_S2_domain_persistence.md` | Robot/Task 엔티티 + Flyway V1 + REST 등록 API | F1, F4 |
| **S3** | MQTT 인바운드 (상태 수신) | `05_S3_mqtt_inbound.md` | 시뮬레이터→백엔드→DB 흐름 동작 | F2, F3 |
| **S4** | 분배 엔진 + 명령 발행 | `06_S4_dispatch_engine.md` | 작업 등록 → 자동 분배 → MQTT cmd 발행 | F5, F6 |
| **S5** | WebSocket + 대시보드 | `07_S5_websocket_dashboard.md` | STOMP 푸시 + Vanilla HTML 대시보드 | F7, F9 |
| **S6** | 시뮬레이터 멀티 vendor | `08_S6_simulator.md` | 3대 vendor 가 EC2 Mosquitto 에 동시 연결 | F8 |
| **S7** | Docker 화 + GitHub Actions CI/CD | `09_S7_docker_cicd.md` | `git push main` → 자동 빌드/배포 | F13 |
| **S8** | 마무리 (README/데모/충돌 회피) | `10_S8_finalization.md` | README 한/영, demo.gif, (가능시) F10 | F10(P1), 완성도 |

---

## 3. 마일스톤 (Definition of Done 체크포인트)

| 마일스톤 | 도달 조건 | 검증 방법 |
|---|---|---|
| **M1: 인프라 준비 완료** | S0 완료 | EC2 SSH 접속 OK, `mosquitto_sub -h <EC2> -t 'clobot/#' -v` 로 연결 OK |
| **M2: 백엔드 빈 깡통 기동** | S1 완료 | 로컬 `./gradlew bootRun` → `curl localhost:8080/actuator/health` = 200 UP |
| **M3: 로봇/작업 등록 가능** | S2 완료 | `POST /api/robots`, `POST /api/tasks` 로 INSERT → DB 조회 |
| **M4: 상태 수신/적재 동작** | S3 완료 | 로컬 시뮬레이터 1대 → `robot_state_latest` 1초마다 UPSERT, `robot_state_history` append |
| **M5: 분배/명령 발행 동작** | S4 완료 | `POST /api/tasks` → DB status=ASSIGNED + 시뮬레이터에 cmd 수신 |
| **M6: 실시간 대시보드 동작** | S5 완료 | 브라우저로 대시보드 접속 → 로봇/작업이 1초 주기로 실시간 변동 |
| **M7: 3 vendor 동시 시연** | S6 완료 | vendor A/B/C 시뮬레이터 3대 동시 기동 → 대시보드에 모두 표시 |
| **M8: 한 줄 배포** | S7 완료 | `git push main` 후 5분 이내 EC2 에 새 버전이 떠 있음 + 헬스체크 통과 |
| **M9: 데모 가능** | S8 완료 | §11 데모 시나리오 6단계가 60초 안에 끊김 없이 시연됨 |

---

## 4. 우선순위 원칙 (모든 Phase 공통)

1. **P0 가 모두 동작하지 않으면 P1/P2 는 손대지 않는다.** (`00_mini croms.md` §3 컷오프)
2. **인메모리 → DB 순서.** 처음부터 DB 통합하지 않고, 인메모리로 흐름 검증 후 JPA 전환. (`request02` §3-1)
3. **로컬 → EC2 순서.** 모든 통합 검증은 로컬에서 먼저, EC2 는 마지막에. CI/CD 도 마지막에.
4. **헥사고날 경계 유지.** 도메인 패키지는 Spring/JPA/MQTT import 0. (DoD §6)
5. **단계 끝마다 커밋 + 푸시.** "잔디 8칸 연속" 흔적이 PM 어필 포인트.

---

## 5. 사전에 확정해야 할 결정사항 (`00_mini croms.md` §16)

> S0 착수 전에 아래 8가지를 사용자가 확정한다. `01_prerequisites.md` 에 결정 로그를 남긴다.

| # | 항목 | 추천 |
|---|---|---|
| Q1 | 도메인 사용 여부 | Elastic IP 그대로 |
| Q2 | HTTPS (TLS) | Let's Encrypt + certbot |
| Q3 | MQTT TLS | 1883 + 내 IP only (시연 단순화) |
| Q4 | GitHub 리포 이름 | `mini-croms` |
| Q5 | EC2 리전 | `ap-northeast-2` (서울) |
| Q6 | RDS 인스턴스 | `db.t4g.micro` |
| Q7 | 비밀 관리 | SSM Parameter Store 또는 EC2 `.env` |
| Q8 | 알림 | 없음 |

---

## 6. 변경 이력

| 일자 | 변경 | 작성 |
|---|---|---|
| 2026-06-05 | 4개 문서 통합 후 단계별 작업 계획 분리 작성 | Claude |
