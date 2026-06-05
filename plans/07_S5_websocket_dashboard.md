# S5. WebSocket + 간이 대시보드

> 단계: **Phase S5**
> 선행: S3 (상태 수신), S4 (분배). 대시보드 자체는 백엔드와 병렬 작업 가능.
> 목적: F7 (실시간 푸시), F9 (간이 대시보드 — 로봇/작업/맵 3 패널)
> 기준 문서: `00_mini croms.md` §3 (F7, F9), §9 (WebSocket STOMP), §10-1 (시퀀스)

---

## 1. 결과물 (DoD)

- [ ] 브라우저로 `http://localhost:8080/` (또는 `/dashboard/`) 접속 시 대시보드 로드
- [ ] WebSocket 연결 (`/ws/fleet`, STOMP) 성공 (브라우저 콘솔에 "STOMP CONNECTED")
- [ ] 시뮬레이터가 status publish 하면 → 브라우저의 로봇 패널이 1초 이내 갱신
- [ ] 작업 등록/할당/완료 시 → 작업 패널이 갱신
- [ ] Canvas 맵에 로봇 위치가 점/아이콘으로 표시되고 1초마다 이동
- [ ] HTML+JS 합쳐 **200줄 이내** (오버스펙 금지)
- [ ] React/Vue 사용 안 함

---

## 2. 작업 목록

### 2-1. 백엔드: WebSocket STOMP 설정

> 위치: `adapter/in/ws/`

- [ ] 의존성 `spring-boot-starter-websocket`
- [ ] `FleetWebSocketConfig.java` (`@EnableWebSocketMessageBroker`)
  - 엔드포인트: `/ws/fleet`
  - SimpleBroker: `/topic`
  - applicationDestinationPrefix: `/app` (사용 안 해도 OK — 클라가 publish 하지 않음)
- [ ] CORS: 일단 `setAllowedOriginPatterns("*")` (단순화). prod 에선 Nginx 동일 출처라 자동 통과.

### 2-2. Outbound Port: FleetEventPublisher

> 위치: `application/port/out/FleetEventPublisher.java`

```java
interface FleetEventPublisher {
    void publishRobotChanged(RobotSnapshot snapshot);
    void publishTaskChanged(Task task);
}
```

### 2-3. Outbound Adapter: StompFleetEventPublisher

> 위치: `adapter/out/ws/StompFleetEventPublisher.java`

- [ ] `SimpMessagingTemplate` 주입
- [ ] `publishRobotChanged` → `convertAndSend("/topic/robots", RobotView)`
- [ ] `publishTaskChanged` → `convertAndSend("/topic/tasks", TaskView)`
- [ ] DTO: `RobotView`, `TaskView` (도메인을 직접 노출 X)

### 2-4. 이벤트 발행 연결

- [ ] `UpdateRobotStateService` (S3) 끝에 `fleetEventPublisher.publishRobotChanged(...)` 호출
- [ ] `DispatchTaskService` (S4) 의 ASSIGNED/UNASSIGNED 시점에 `publishTaskChanged`
- [ ] `CompleteTaskService` (S4) 의 DONE/FAILED 시점에 `publishTaskChanged`

### 2-5. 대시보드 정적 파일

> 위치: `backend/src/main/resources/static/` (또는 별도 `dashboard/` 디렉토리 → S7 의 Nginx 가 서빙)

가장 단순한 방법: Spring Boot 가 static/ 폴더를 직접 서빙 → MVP 에 적합.

- [ ] `static/index.html` — 3 패널 레이아웃 (로봇 / 작업 / 맵)
- [ ] `static/app.js` — STOMP 연결 + 렌더링 (~ 100~150 줄)
- [ ] `static/style.css` — 최소 CSS (20 줄)

### 2-6. HTML 구조 (참고용 — 실제 코드는 구현 시점에)

```
- #robot-panel: 로봇 카드 리스트 (id, vendor, battery, state, x/y)
- #task-panel: 작업 리스트 (id, status, dest, assignedRobot)
- #map-canvas: 50x50 격자 캔버스 (1셀 = 10px)
```

### 2-7. STOMP 클라이언트 (JS)

- [ ] CDN 로드: `@stomp/stompjs` (CDN 한 줄 `<script>`)
- [ ] 연결: `new Client({brokerURL: 'ws://localhost:8080/ws/fleet', ...})`
- [ ] SUBSCRIBE `/topic/robots` → `state.robots[id] = msg; render()`
- [ ] SUBSCRIBE `/topic/tasks` → `state.tasks[id] = msg; render()`
- [ ] 초기 데이터: 페이지 로드 시 `GET /api/robots`, `GET /api/tasks` 로 한 번 채우기 (WS 는 변동분만 받음)
- [ ] 재연결: STOMP Client 자동 재연결 옵션 사용

### 2-8. Canvas 렌더링

- [ ] `drawGrid()` — 50x50 격자선
- [ ] `drawRobots()` — 각 로봇을 vendor 별 색상으로 점 찍기
- [ ] `drawTasks()` — PENDING/ASSIGNED 작업 목적지를 십자로 표시
- [ ] 1초마다 또는 이벤트마다 redraw

### 2-9. 작업 등록 UI (선택 — 시간 남으면)

- [ ] 페이지 상단에 input (`destX, destY`) + 버튼 → `fetch POST /api/tasks`
- [ ] 없어도 OK. curl 로 시연 가능.

### 2-10. 통합 테스트 (선택)

- [ ] `WebSocketStompIntegrationTest` — Spring 내장 STOMP 클라이언트로 SUBSCRIBE 후 status publish → 메시지 수신 확인
- [ ] 브라우저 자동화는 과함. 수동으로 충분.

### 2-11. 수동 시연 검증

```bash
# 1) 백엔드 기동
./gradlew bootRun

# 2) 브라우저 → http://localhost:8080
#    → DevTools 콘솔에 "STOMP CONNECTED" 보임

# 3) 시뮬레이터 status 루프 (S3 의 mosquitto_pub 또는 S6 의 simulator.jar)

# 4) 브라우저 로봇 패널이 1초마다 갱신되는지 확인

# 5) curl 로 작업 등록
curl -X POST localhost:8080/api/tasks -H 'Content-Type: application/json' \
  -d '{"type":"GOTO","destX":30,"destY":20}'

# 6) 작업 패널에 PENDING → ASSIGNED 변동 확인
```

### 2-12. 커밋

- [ ] `git commit -m "feat(ws,dashboard): STOMP 실시간 푸시 + Vanilla 대시보드 (F7, F9)"`

---

## 3. 검증 (M6 마일스톤)

- [ ] 브라우저 DevTools Network 탭에 `/ws/fleet` 연결이 101 Switching Protocols
- [ ] 1초마다 frame 이 들어옴
- [ ] 백엔드 재시작 시 클라이언트가 자동 재연결
- [ ] HTML+JS 줄 수 카운트: `wc -l static/index.html static/app.js` → < 250 줄

---

## 4. 산출물 트리 (추가분)

```
backend/src/main/
├── java/com/clobot/minicroms/
│   ├── application/port/out/FleetEventPublisher.java
│   └── adapter/
│       ├── in/ws/
│       │   ├── FleetWebSocketConfig.java
│       │   └── dto/ (RobotView, TaskView)
│       └── out/ws/
│           └── StompFleetEventPublisher.java
└── resources/static/
    ├── index.html
    ├── app.js
    └── style.css
```

---

## 5. 리스크 / 주의

- **CORS / 출처**: 로컬에선 같은 8080 이라 문제 없음. EC2 에선 Nginx 가 같은 도메인으로 묶어주므로 문제 없음. 별도 도메인이면 CORS 설정 필요.
- **WebSocket vs SockJS**: SockJS 폴백은 IE 시절 유물. Boot 3.4 + 최신 브라우저 대상이면 native WebSocket 만으로 충분 (단순화).
- **메시지 폭주**: 로봇 10대 × 1Hz = 10 msg/sec. 클라이언트 1명이면 부담 없음. 다수 클라이언트(평가자 동시 접속) 시연 시도 그 정도면 OK.
- **state 키**: JS 의 `state.robots` 는 객체로 두고 robot id key. Map 보다 객체가 JSON.stringify 디버깅 편함.
- **시간 동기화**: ts 는 epoch millis. 클라가 `new Date(ts)` 로 표시.
- **Canvas 좌표계**: 보통 y 가 아래로 증가. 로봇 격자맵 표시 시 y 방향 뒤집을지 결정 필요. MVP 는 그대로 사용.
- **줄 수 폭주 방지**: CSS 욕심 X. Vanilla 의 미덕은 "코드가 짧다" 임. 50줄 초과 시 뭔가 잘못된 것.

---

## 6. 다음 단계

→ **S6**: `08_S6_simulator.md` (멀티 vendor 시뮬레이터 3대)
