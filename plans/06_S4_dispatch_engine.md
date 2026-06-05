# S4. 분배 엔진 + MQTT 명령 발행

> 단계: **Phase S4**
> 선행: S2 (Task 엔티티), S3 (RobotStateStore 동작)
> 목적: F5 (분배 엔진 = 배터리>30% + 최근접), F6 (MQTT 명령 발행)
> 기준 문서: `00_mini croms.md` §3 (F5, F6), §8 (cmd 토픽), §10-1 (시퀀스)

---

## 1. 결과물 (DoD)

- [ ] `POST /api/tasks` 호출 시 자동 분배 트리거
- [ ] 배터리>30% 이고 가장 가까운 로봇이 선택됨
- [ ] 후보가 0대면 `task.status = UNASSIGNED` 로 저장 (예외 X)
- [ ] 선택된 로봇에 `clobot/robots/{id}/cmd` 발행 (`{cmd:"goto", x, y, task_id}`)
- [ ] `task` row 가 `status=ASSIGNED`, `assigned_robot_id=r1` 으로 갱신
- [ ] 시뮬레이터(또는 mosquitto_sub) 가 cmd 메시지를 수신함
- [ ] `task_ack` 수신 시 → `task.status = DONE` (또는 FAILED)
- [ ] `task_log` 에 모든 단계 (`CREATED`, `ASSIGNED`, `CMD_PUBLISHED`, `ACK`, `DONE`) 기록
- [ ] 도메인 단위 테스트: `DispatchPolicyTest` (후보 0, 1, 다수, 배터리 미달 등)

---

## 2. 작업 목록

### 2-1. 도메인: DispatchPolicy 구현

> 위치: `domain/policy/`

- [ ] `DispatchPolicy` 인터페이스 (S2 에서 정의됨)
  ```java
  interface DispatchPolicy {
      Optional<RobotId> select(List<RobotSnapshot> candidates, Position destination);
  }
  ```
- [ ] `BatteryAndDistancePolicy.java` — 구현체 (도메인 순수)
  - filter: `battery > 30` AND `state ∈ {IDLE, CHARGING}` (이동 중인 로봇 제외)
  - sort: `distanceTo(destination)` 오름차순
  - return: `Optional.ofNullable(first)`

### 2-2. 도메인 단위 테스트

- [ ] `DispatchPolicyTest`:
  - 후보 0 → empty
  - 모두 배터리 30 이하 → empty
  - 1대만 후보 → 그 1대
  - 다수 후보 → 거리 최소가 선택됨
  - 동일 거리 → 안정적 선택 (id alphabetical 정도)
- [ ] `./gradlew test` 통과 (도메인만 — Spring 안 띄움, 빠름)

### 2-3. Outbound Port: CommandPublisher

> 위치: `application/port/out/CommandPublisher.java`

- [ ] 인터페이스
  ```java
  interface CommandPublisher {
      void sendGoto(RobotId id, Position destination, TaskId taskId);
  }
  ```

### 2-4. Inbound Port: DispatchTaskUseCase

> S2 의 `CreateTaskService` 에서 호출되도록 확장.

- [ ] `application/port/in/DispatchTaskUseCase.java`
  ```java
  interface DispatchTaskUseCase {
      DispatchResult dispatch(TaskId taskId);
  }
  enum DispatchResult { ASSIGNED, UNASSIGNED, NOT_FOUND }
  ```

### 2-5. Service: DispatchTaskService

> 위치: `application/service/DispatchTaskService.java`

- [ ] 의존성 (생성자 주입): `TaskRepository`, `RobotStateStore`, `DispatchPolicy`, `CommandPublisher`, `FleetEventPublisher` (S5)
- [ ] 흐름:
  1. Task 조회 (없으면 NOT_FOUND)
  2. 후보 = `robotStateStore.findAllLatest()`
  3. `policy.select(candidates, task.destination)` → Optional<RobotId>
  4. 없으면 `task.markUnassigned()` + 저장 → return UNASSIGNED
  5. 있으면 `task.assignTo(robotId)` + 저장 + `commandPublisher.sendGoto(...)` + 이벤트 발행 → return ASSIGNED
- [ ] **트랜잭션**: 분배 + 저장은 한 트랜잭션. `sendGoto` 는 트랜잭션 commit 이후에 실행하는 게 안전 (`@TransactionalEventListener` 또는 service 분리). MVP 에선 같은 트랜잭션 내에서 발행해도 OK — 실패 시 재시도 없음을 명시.

### 2-6. CreateTaskService 확장

- [ ] `CreateTaskService.create()` 끝에 `dispatchTaskUseCase.dispatch(task.id)` 호출
- [ ] 또는 도메인 이벤트 `TaskCreated` → `@EventListener` 로 분리 (취향)

### 2-7. Outbound Adapter: MqttCommandPublisher

> 위치: `adapter/out/mqtt/MqttCommandPublisher.java`

- [ ] `implements CommandPublisher`
- [ ] Spring Integration MQTT outbound channel adapter 사용
  - 토픽: `clobot/robots/{id}/cmd`
  - QoS: 1
  - payload: `{"cmd":"goto","x":...,"y":...,"task_id":...}`
- [ ] 또는 단순히 `MqttPahoMessageHandler` 직접 빈으로 사용
- [ ] 발행 실패 시 로그 + 재시도 X (idempotency 는 task ack 로 보장)

### 2-8. TaskAck 처리 확장 (S3 에서 골격만 만든 것 완성)

- [ ] `adapter/in/mqtt/TaskAckListener` → `CompleteTaskUseCase.complete(taskId, result)` 호출
- [ ] `application/port/in/CompleteTaskUseCase.java`
- [ ] `application/service/CompleteTaskService.java`
  - task.markCompleted(result) 또는 markFailed
  - task_log INSERT (event=ACK / DONE / FAILED)
  - (S5) 이벤트 발행

### 2-9. TaskLog 적재

- [ ] `application/port/out/TaskLogRepository.java`
- [ ] `adapter/out/persistence/TaskLogRepositoryAdapter.java`
- [ ] 분배 서비스 / Ack 핸들러에서 단계별로 `taskLogRepository.append(taskId, event, payload)` 호출

### 2-10. 통합 테스트

- [ ] `DispatchEndToEndTest` (Testcontainers Mosquitto + PostgreSQL)
  1. 로봇 r1 등록 (REST)
  2. r1 의 status publish (battery=80, x=0, y=0)
  3. 백엔드가 latest 적재 후 (대기 1초)
  4. `POST /api/tasks {destX:10,destY:10}`
  5. mosquitto 구독자가 `clobot/robots/r1/cmd` 수신 확인
  6. `task` 테이블에서 r1 assigned 확인
  7. `clobot/robots/r1/task_ack {result:DONE}` publish
  8. `task.status = DONE` 확인
  9. `task_log` 에 5개 event 적재 확인

### 2-11. 명령어 검증 (수동)

```bash
# 백엔드 기동 후

# 터미널 1: cmd 토픽 구독
mosquitto_sub -h localhost -t 'clobot/robots/+/cmd' -v

# 터미널 2: 시뮬레이터 status 루프 (S3 의 스크립트)

# 터미널 3: 작업 등록
curl -X POST localhost:8080/api/tasks -H 'Content-Type: application/json' \
  -d '{"type":"GOTO","destX":30,"destY":20}'

# 터미널 1 에 다음 메시지가 출력되어야 함:
# clobot/robots/r1/cmd {"cmd":"goto","x":30,"y":20,"task_id":1}
```

### 2-12. 커밋

- [ ] `git commit -m "feat(dispatch,mqtt-out): 분배 엔진 + MQTT 명령 발행 + task ack 처리 (F5, F6)"`

---

## 3. 검증 (M5 마일스톤)

- [ ] `DispatchPolicyTest` 5+ 케이스 통과
- [ ] 수동 검증 (§2-11) 6단계 모두 OK
- [ ] 후보 0대 시 task.status=UNASSIGNED + 백엔드 안 죽음
- [ ] `SELECT * FROM task_log WHERE task_id=N` → 5단계 event 모두 보임

---

## 4. 산출물 트리 (추가분)

```
backend/src/main/java/com/clobot/minicroms/
├── domain/policy/
│   ├── DispatchPolicy.java                  (S2 에서 인터페이스만, 여기서 구현체)
│   └── BatteryAndDistancePolicy.java
├── application/
│   ├── port/
│   │   ├── in/DispatchTaskUseCase.java
│   │   ├── in/CompleteTaskUseCase.java
│   │   └── out/CommandPublisher.java
│   │   └── out/TaskLogRepository.java
│   └── service/
│       ├── DispatchTaskService.java
│       └── CompleteTaskService.java
└── adapter/
    └── out/
        ├── mqtt/MqttCommandPublisher.java
        └── persistence/
            ├── TaskLogRepositoryAdapter.java
            ├── entity/TaskLogEntity.java
            └── jpa/TaskLogJpaRepository.java
```

---

## 5. 리스크 / 주의

- **트랜잭션 vs MQTT 발행 순서**: 트랜잭션 안에서 publish 하면 발행은 성공했는데 DB 가 롤백될 수 있다 (반대도). MVP 에선 commit 이후 발행이 안전. `ApplicationEventPublisher` + `@TransactionalEventListener(phase=AFTER_COMMIT)` 패턴 권장.
- **여러 작업이 같은 로봇에 동시 할당되는 경쟁**: 분배 service 에 `@Transactional` + `findRobotForUpdate` 또는 단순히 분배를 single-thread Executor 로 직렬화. MVP 는 단일 백엔드이므로 큰 문제 없음.
- **stale RobotState**: `findAllLatest()` 가 1초 이상 오래된 데이터일 수 있다. 정책에서 `ts` 가 30초 이상 오래된 로봇은 배제 권장.
- **분배 실패 시 재시도**: PENDING 상태로 남기는 옵션도 있지만, MVP 는 UNASSIGNED 로 단순화. 면접에서 "재분배 스케줄러로 확장 가능" 으로 설명.
- **task_id long vs string**: 토픽 payload 의 `task_id` 는 숫자. JSON 직렬화 시 long 정확도 주의 (브라우저 JS 의 Number 한계).

---

## 6. 다음 단계

→ **S5**: `07_S5_websocket_dashboard.md` (실시간 푸시 + 브라우저 대시보드)
