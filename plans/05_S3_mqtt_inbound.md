# S3. MQTT 인바운드 (상태 수신 → 영속화)

> 단계: **Phase S3**
> 선행: S1 (백엔드 골격), S2 (도메인 + JPA). S0 의 Mosquitto 가 있으면 좋지만, **로컬 Mosquitto** 로 먼저 진행 권장.
> 목적: F2 (상태 수신), F3 (영속화). 시뮬레이터 1대가 1초 주기로 status 를 publish 하면 `robot_state_latest` 가 upsert 되고 `robot_state_history` 에 append 된다.
> 기준 문서: `00_mini croms.md` §3 (F2, F3), §8 (MQTT 토픽), §10-2 (시퀀스)

---

## 1. 결과물 (DoD)

- [ ] 백엔드가 Mosquitto 에 SUBSCRIBE: `clobot/robots/+/status`, `clobot/robots/+/task_ack`
- [ ] `mosquitto_pub` 으로 status 메시지 발행 → 1초 이내 DB 에 적재
- [ ] `robot_state_latest` UPSERT, `robot_state_history` INSERT
- [ ] 알 수 없는 robot_id 로 들어온 메시지 → 무시 + WARN 로그 (등록되지 않은 로봇)
- [ ] payload JSON 검증 실패 → ERROR 로그 + 메시지 drop (재시도 안 함, idempotent)
- [ ] `clobot/robots/{id}/task_ack` 수신 시 `task` 테이블 상태가 갱신됨 (TaskAck 처리는 S4 와 연동 가능 — 최소 로그라도 남김)

---

## 2. 작업 목록

### 2-1. 의존성 추가

- [ ] `org.springframework.integration:spring-integration-mqtt`
- [ ] `com.fasterxml.jackson.core:jackson-databind` (Boot 기본 포함)
- [ ] (테스트) `io.moquette:moquette-broker` 또는 Testcontainers `eclipse-mosquitto` 이미지

### 2-2. 로컬 Mosquitto (개발용)

> S0 의 EC2 Mosquitto 를 쓸 수도 있지만, 처음엔 로컬이 빠르다.

- [ ] `docker run --rm -p 1883:1883 -v ./mosquitto.conf:/mosquitto/config/mosquitto.conf eclipse-mosquitto`
- [ ] `mosquitto.conf` 로컬용 (anonymous 허용 — 개발 편의)
  ```
  listener 1883
  allow_anonymous true
  ```
- [ ] `mosquitto_pub -h localhost -t 'clobot/test' -m 'hi'` / `mosquitto_sub -h localhost -t 'clobot/#' -v` 검증

### 2-3. 설정 (application-local.yml)

```yaml
clobot:
  mqtt:
    broker-url: tcp://localhost:1883
    client-id: mini-croms-backend
    username:       # 로컬은 빈 값
    password:
    topics:
      status: clobot/robots/+/status
      task-ack: clobot/robots/+/task_ack
      cmd-prefix: clobot/robots/   # S4 에서 사용
```

application-prod.yml:
```yaml
clobot:
  mqtt:
    broker-url: tcp://${MQTT_HOST}:1883
    client-id: mini-croms-backend-${HOSTNAME}
    username: ${MQTT_BACKEND_USER:backend}
    password: ${MQTT_BACKEND_PASSWORD}
```

### 2-4. Spring Integration MQTT 설정

> 위치: `adapter/in/mqtt/MqttInboundConfig.java`

- [ ] `@ConfigurationProperties("clobot.mqtt")` 로 위 설정 바인딩
- [ ] `MqttPahoClientFactory` 빈 — broker URL, username/password
- [ ] `MqttPahoMessageDrivenChannelAdapter` 빈 — 위 토픽 2개 구독, QoS 1
- [ ] `IntegrationFlow` 빈 — 어댑터 → 채널 → 메시지 헨들러
- [ ] 토픽별 분기는 `Header.MQTT_RECEIVED_TOPIC` 기준 (router)

### 2-5. 상태 수신 핸들러

> 위치: `adapter/in/mqtt/RobotStatusListener.java`

- [ ] payload(JSON 문자열) 를 `RobotStatusMessage` DTO 로 역직렬화
  ```java
  record RobotStatusMessage(int x, int y, int heading, int battery, String state, long ts) {}
  ```
- [ ] 토픽에서 robot_id 추출 (`clobot/robots/{id}/status` → `{id}`)
- [ ] `UpdateRobotStateUseCase.update(robotId, snapshot)` 호출
- [ ] 예외 시 ERROR 로그 + drop (재시도 X — QoS 1 의 At-Least-Once 는 클라이언트가 책임)

### 2-6. UseCase: 상태 갱신

> 위치: `application/port/in/UpdateRobotStateUseCase.java`

- [ ] 인터페이스
  ```java
  interface UpdateRobotStateUseCase {
      void update(RobotId id, RobotSnapshot snapshot);
  }
  ```
- [ ] 구현: `application/service/UpdateRobotStateService.java`
  - 로봇 존재 검증 (없으면 WARN + return — 무시)
  - `RobotStateStore.upsertLatest(snapshot)` + `RobotStateStore.appendHistory(snapshot)` 호출
  - (S5 에서 추가) `FleetEventPublisher.publishRobotChanged(snapshot)` 호출

### 2-7. Outbound Port + Adapter

- [ ] `application/port/out/RobotStateStore.java`
  ```java
  interface RobotStateStore {
      void upsertLatest(RobotSnapshot snapshot);
      void appendHistory(RobotSnapshot snapshot);
      Optional<RobotSnapshot> findLatest(RobotId id);
      List<RobotSnapshot> findAllLatest();
  }
  ```
- [ ] `adapter/out/persistence/RobotStateStoreAdapter.java` — `implements RobotStateStore`
  - upsert 는 PostgreSQL `INSERT ... ON CONFLICT (robot_id) DO UPDATE` 사용 (Native Query 또는 `JpaRepository#saveAndFlush` + 사전 select)
- [ ] JPA Repository 추가: `RobotStateLatestJpaRepository`, `RobotStateHistoryJpaRepository`

### 2-8. Task Ack 수신 (최소)

> S4 에서 본격적으로 다루지만, 최소한 토픽은 받아둔다.

- [ ] `adapter/in/mqtt/TaskAckListener.java` — JSON 파싱 + 로그 출력
- [ ] `task_log` 테이블에 `event=ACK` row 만 남김
- [ ] task status 갱신은 S4 에서

### 2-9. 통합 테스트

- [ ] `MqttInboundIntegrationTest` — Testcontainers Mosquitto 또는 Moquette 임베디드 브로커
  1. 백엔드 기동
  2. 로봇 r1 등록 (REST)
  3. `clobot/robots/r1/status` 에 publish
  4. 1초 대기 후 DB 조회 → `robot_state_latest` 에 r1 row 존재, history 1개

### 2-10. 시뮬레이터 PoC (S6 의 전조)

> 본격 시뮬레이터는 S6. 여기선 1대로 빠르게 검증할 미니 스크립트만.

옵션 1: 간단히 `mosquitto_pub` 루프 (Bash)
```bash
while true; do
  mosquitto_pub -h localhost -t 'clobot/robots/r1/status' \
    -m "{\"x\":$RANDOM,\"y\":$RANDOM,\"heading\":0,\"battery\":80,\"state\":\"IDLE\",\"ts\":$(date +%s)000}"
  sleep 1
done
```

옵션 2: `simulator/` 디렉토리 미리 만들기 시작 (Java picocli — S6 에서 채움)

### 2-11. EC2 Mosquitto 로 전환 검증 (선택, S0 완료 시)

- [ ] 백엔드에 `--spring.profiles.active=prod` + 환경변수로 EC2 broker URL 주고 로컬 기동
- [ ] EC2 Mosquitto 에 publish → 로컬 백엔드에서 수신 + 적재 동작
- [ ] (이 검증으로 S6/S7 의 신뢰성을 미리 확보)

### 2-12. 커밋

- [ ] `git commit -m "feat(mqtt): 상태 수신 + robot_state_latest/history 적재 (F2, F3)"`

---

## 3. 검증 (M4 마일스톤)

```bash
# 1) 백엔드 기동
./gradlew bootRun

# 2) 로봇 등록
curl -X POST localhost:8080/api/robots -H 'Content-Type: application/json' \
  -d '{"id":"r1","vendor":"A","model":"CX1","fleetId":"f1"}'

# 3) status 발행 (1회)
mosquitto_pub -h localhost -t 'clobot/robots/r1/status' \
  -m '{"x":10,"y":5,"heading":90,"battery":80,"state":"IDLE","ts":1717800000000}'

# 4) DB 조회
psql -d minicroms -c 'SELECT * FROM robot_state_latest'
# → r1 row 존재
psql -d minicroms -c 'SELECT COUNT(*) FROM robot_state_history WHERE robot_id=$$r1$$'
# → 1

# 5) 1초 주기 루프 실행 후 5초 대기 → history 5개 누적
```

- [ ] 등록되지 않은 robot_id 로 publish → 로그에 WARN, DB 변동 없음
- [ ] 잘못된 JSON publish → 로그에 ERROR, 백엔드 안 죽음 (계속 다음 메시지 처리)

---

## 4. 산출물 트리 (추가분)

```
backend/src/main/java/com/clobot/minicroms/
├── application/
│   ├── port/
│   │   ├── in/UpdateRobotStateUseCase.java
│   │   └── out/RobotStateStore.java
│   └── service/UpdateRobotStateService.java
└── adapter/
    ├── in/mqtt/
    │   ├── MqttInboundConfig.java
    │   ├── MqttProperties.java
    │   ├── RobotStatusListener.java
    │   └── TaskAckListener.java
    └── out/persistence/
        ├── RobotStateStoreAdapter.java
        ├── entity/RobotStateLatestEntity.java        (S2 에서 빈 골격 → S3 채움)
        ├── entity/RobotStateHistoryEntity.java
        └── jpa/RobotStateLatestJpaRepository.java
        └── jpa/RobotStateHistoryJpaRepository.java
```

---

## 5. 리스크 / 주의

- **Spring Integration MQTT 버전 호환성**: Boot 3.4 + spring-integration-mqtt 6.x. Paho 클라이언트는 자동으로 함께 들어옴.
- **QoS 1 중복 처리**: 같은 메시지가 두 번 와도 OK. `robot_state_latest` 는 upsert 라 idempotent. `history` 는 동일 ts 가 들어오면 중복 row 가 생기지만 시각화엔 영향 없음. (엄격하게 막으려면 `(robot_id, ts)` unique 인덱스 + `ON CONFLICT DO NOTHING`)
- **payload 크기**: status JSON 은 ~100 bytes. 1초/대 × 10대 = 1MB/시간 미만. 부담 없음.
- **타임존**: ts 는 epoch millis 로 통일. DB 컬럼은 `timestamptz`. 변환 함수 한 곳(매퍼)에만.
- **EC2 Mosquitto 인증**: prod 프로필 사용 시 username/password 필수. anonymous 차단 상태이므로 빠뜨리면 connect 실패.
- **백엔드 재기동 시 누적 메시지**: `cleanSession=true` 이면 끊긴 동안의 메시지는 잃는다. 시연 규모에선 OK (retained 도 안 씀).

---

## 6. 다음 단계

→ **S4**: `06_S4_dispatch_engine.md` (작업 분배 + MQTT 명령 발행)
