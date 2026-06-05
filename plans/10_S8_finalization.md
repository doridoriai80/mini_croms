# S8. 마무리 (충돌 회피 / README / demo.gif / 보안 / 면접 자료)

> 단계: **Phase S8** (마지막)
> 선행: S0~S7 의 P0 가 모두 동작
> 목적: 면접/제출 가능 상태로 만들기. 시간 남으면 F10 (충돌 회피) 추가. README 한/영 완성. demo.gif 캡처. 보안 체크리스트 통과.
> 기준 문서: `00_mini croms.md` §11 (데모), §14 (보안), §15 (DoD), `request03` §11 (제출 전 체크)

---

## 1. 결과물 (DoD = 프로젝트 완성)

`00_mini croms.md` §15 의 8개 항목 모두 충족:

1. [ ] **AWS 운영**: `https://<EC2>/` 접속 시 대시보드 로드, `/actuator/health` UP
2. [ ] **CI/CD**: main 푸시 → 자동 빌드/배포/헬스체크 자동 통과
3. [ ] **데모 6단계** 가 60초 안에 끊김 없이 시연
4. [ ] **로컬 시뮬레이터** 3대가 vendor 다르게 동시 동작
5. [ ] **README** 한/영, GitHub public, demo.gif 첨부
6. [ ] **헥사고날** 패키지 구조 유지 (도메인이 Spring/JPA/MQTT import 0)
7. [ ] **테스트**: 도메인/유스케이스 단위 + 1개 통합 테스트 최소
8. [ ] **보안 체크리스트** 통과

---

## 2. 작업 목록

### 2-1. (P1) 충돌 회피 — F10

> 시간 남으면. 못해도 OK (P1).

- [ ] `domain/fleet/CellLock.java` — 격자맵의 (x,y) 점유 추적
- [ ] `DispatchPolicy` 에 후보 필터로 "현재 점유된 셀로 가는 로봇은 WAIT" 추가
- [ ] 시뮬레이터에 `WAIT` 상태 처리 (이동 1 tick 멈춤)
- [ ] 통합 테스트 1개: 두 작업이 같은 셀이면 두 번째 로봇 WAIT

> **트레이드오프**: F10 을 다 만들지 못해도, **설계 문서로 1쪽 정리**해두면 면접에서 "구현 시간 부족으로 설계만 했음" 으로 어필 가능.

### 2-2. README (한글) — repo root

> 위치: `/Users/kunwoo1110/Workspace/mini_croms/README.md`

필수 섹션 (`request02` §3-3 추천 순서):

1. [ ] **Why Mini CROMS** — 한 줄 메시지 (스마트홈 이기종 통합 → 로봇 이기종 관제)
2. [ ] **Architecture** — `00_mini croms.md` §2 Mermaid 다이어그램 임베드
3. [ ] **Demo Scenario** — §11 6단계
4. [ ] **Features** — F1~F13 표 (P0 / P1 / P2 라벨)
5. [ ] **Quick Start** — `docker compose -f docker-compose.local.yml up -d` 한 줄
6. [ ] **API & MQTT Topics** — §8, §9 표 임베드
7. [ ] **What I Learned** — ROS/SLAM/AMR 개념을 어떻게 MQTT/WS 로 매핑했는가
8. [ ] **Next Steps** — 헥사고날의 가치, F10/F11/F12 확장 방향

### 2-3. README (영문)

> 위치: `README.en.md`

- [ ] 위 8개 섹션을 영문으로
- [ ] 자기소개 1분 영문 (`request03` §6-2) 의 한 단락 포함
- [ ] GitHub repo 메인에서 영문이 첫 화면이도록 link 안내

### 2-4. demo.gif 캡처

- [ ] 6단계 시나리오 (§11) 를 60초 GIF 로
  - 추천 도구: macOS 의 `Cmd+Shift+5` → mov → `ffmpeg -i in.mov -vf "fps=10,scale=800:-1" out.gif`
- [ ] 파일 위치: `docs/demo.gif` (4MB 이하)
- [ ] README 상단에 `![demo](docs/demo.gif)` 임베드

### 2-5. 아키텍처 그림 인덱스 정리

- [ ] `docs/architecture.md` — `00_mini croms.md` 의 9개 다이어그램을 한 곳에 정리
- [ ] README 에서 `docs/architecture.md` 로 링크

### 2-6. 보안 체크리스트 (`00_mini croms.md` §14)

배포 직전 1회 점검:

- [ ] Mosquitto anonymous 비활성화, user/pw 적용
- [ ] 1883 은 내 IP only
- [ ] EC2 SG / ufw 점검
- [ ] RDS public access OFF, EC2-SG 만 허용
- [ ] 비밀번호 보관 위치 확인 (SSM / `.env` chmod 600)
- [ ] Actuator: `/health` 만 공개, 나머지 차단
- [ ] Nginx 기본 페이지 제거, (Q2=a 면) HTTPS 강제
- [ ] `.gitignore`: `.env`, `*.pem`, `application-local.yml` 포함 확인
- [ ] GitHub Actions secrets 마스킹 확인 (로그에서 값이 안 보임)
- [ ] GHCR 패키지 가시성 (public 으로 전환 시 코드는 이미 public 이므로 OK)

### 2-7. 테스트 정리 (DoD #7)

- [ ] 도메인 단위 테스트 (`./gradlew test` 의 빠른 것들) 가 5개 이상
- [ ] 통합 테스트 (`@SpringBootTest` 또는 Testcontainers) 가 최소 1개
- [ ] CI 에서 `gradle test` 통과 (S7 워크플로의 일부)

### 2-8. 면접용 자료 (제출 후에도 활용)

> 본 프로젝트와는 분리되지만 같이 정리.

- [ ] 자소서 한/영 4단락 (request03 §6-1, §6-2)
- [ ] 면접 Q&A 노트:
  - 회사 이해 (CROMS vs CHAMELEON)
  - MQTT 선택 이유
  - 헥사고날 선택 이유
  - 1883 평문의 리스크와 닫는 법
  - GitHub Actions SSH vs OIDC
  - 롤백/Blue-Green 전략
- [ ] 역질문 3개 (request03 §2-3)

위치 권장: `interview/` 디렉토리 (이 repo 의 일부 또는 별도 사설 노트).

### 2-9. README 정리: 결과 사진/메트릭

- [ ] 대시보드 스크린샷 1장
- [ ] `docker ps` 결과 1장
- [ ] GitHub Actions 그린 라이트 스크린샷 1장
- [ ] (선택) Lighthouse / 응답시간 측정 1장

### 2-10. 비용/운영 안내

- [ ] README 끝에 "월 예상 비용 ~$15" 명시 (t3.small + db.t4g.micro)
- [ ] "데모 후 정지/삭제 절차" 1단락
  - EC2 stop / Elastic IP 분리 / RDS snapshot 후 삭제

### 2-11. 최종 푸시

- [ ] `git add . && git commit -m "docs: README 한/영 + demo.gif + 보안 체크 + 아키텍처 다이어그램 인덱스"`
- [ ] `git push origin main`
- [ ] GitHub 에서 repo 가 public 인지 재확인
- [ ] About 섹션에 한 줄 설명 + 데모 URL 등록

### 2-12. 최종 데모 시연 리허설

- [ ] EC2 가 떠 있는 상태에서
- [ ] 새 터미널에서 시뮬레이터 3대 기동
- [ ] 브라우저 열기 → 대시보드 로드
- [ ] curl 로 작업 등록
- [ ] 화면 변동 관찰
- [ ] **타이머로 60초 이내 시연 완료** 확인

---

## 3. 검증 (M9 마일스톤)

`00_mini croms.md` §15 의 8개 DoD 모두 [x] 표시 가능한 상태

---

## 4. 산출물 트리 (최종)

```
mini_croms/                        (repo root)
├── README.md                      (한글)
├── README.en.md                   (영문)
├── docs/
│   ├── architecture.md            (다이어그램 모음)
│   ├── demo.gif
│   └── (스크린샷 png들)
├── plans/                         (본 plans/ 디렉토리)
│   ├── 00_roadmap.md ~ 10_S8_finalization.md
├── infra/
│   ├── README.md
│   ├── ec2-prepare.sh
│   ├── mosquitto/mini-croms.conf
│   └── nginx/mini-croms.conf
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── build.gradle.kts
│   ├── README.md
│   └── src/...                    (S1~S5 산출물)
├── simulator/
│   ├── README.md
│   ├── build.gradle.kts
│   ├── scripts/run-3-bots.sh
│   └── src/...                    (S6 산출물)
├── docker-compose.yml             (EC2)
├── docker-compose.local.yml
├── .github/workflows/deploy.yml
├── .gitignore                     (.env, *.pem, application-local.yml 포함)
└── 00_*.md                        (기존 4개 기획 문서, 그대로 유지)
```

---

## 5. 리스크 / 주의

- **마지막에 시간 부족**: 욕심 내지 말기. P1 (F10) 은 안 해도 DoD 충족. README 와 데모 GIF 가 더 중요.
- **demo.gif 용량**: 5MB 넘으면 GitHub 에서 자동 재생 안 됨. ffmpeg 의 `-vf "fps=10,scale=800:-1"` + 60초 컷.
- **EC2 데모 중 다운**: 시연 직전 1시간 안에 `curl /actuator/health` 1회 점검 + `docker compose ps` 확인. compose restart 정책 = `unless-stopped`.
- **민감정보 노출**: `.env` 가 어쩌다 GitHub 에 푸시되면 즉시 BFG/`git filter-repo` 로 제거 + 키 회전. **푸시 전 `git status` 습관**.
- **재현성**: README 의 Quick Start 를 **다른 머신에서 한 번 실행해보기**. 본인 환경에서만 동작하는 함정 방지.

---

## 6. 다음 단계

- 본 프로젝트의 구현은 완료
- 이후엔 면접 대비 / 자소서 보강 (이는 별도 트랙 — `02_profile/`, `06_interview/` 산출물)
- 프로젝트 자체의 확장 아이디어는 README 의 "Next Steps" 에 정리
