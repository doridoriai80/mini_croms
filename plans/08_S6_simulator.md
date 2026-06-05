# S6. 시뮬레이터 멀티 vendor (Java 21 CLI)

> 단계: **Phase S6**
> 선행: S3 (백엔드가 status 수신/적재), S4 (백엔드가 cmd 발행)
> 목적: F8. vendor A/B/C 의 시뮬레이터 3대가 (로컬에서) EC2 Mosquitto 에 동시 연결되어 status 발행 + cmd 수신 + 이동 시뮬레이션.
> 기준 문서: `00_mini croms.md` §3 (F8), §4-5 (실행 예시)

---

## 1. 결과물 (DoD)

- [ ] `simulator/` 디렉토리에 별도 Gradle 프로젝트 (백엔드와 분리)
- [ ] `java -jar simulator-1.0.jar --robot.id=r1 --robot.vendor=A --robot.model=CLEANER-X1 --mqtt.broker=tcp://<EC2-IP>:1883 --mqtt.user=sim --mqtt.password=xxx` 실행 가능
- [ ] 1초 주기로 status publish (`clobot/robots/{id}/status`)
- [ ] cmd 수신 시 (`clobot/robots/{id}/cmd`) 이동 시뮬레이션 시작 → 매 tick 마다 x/y 변경
- [ ] 목적지 도달 시 `task_ack` publish (`{task_id, result:DONE}`)
- [ ] 배터리: idle = -1/min, moving = -2/min (단순)
- [ ] 3 vendor (A/B/C) 의 모델/색상이 다르게 식별됨 (대시보드에서)
- [ ] 한 셸 스크립트(`run-3-bots.sh`) 로 3대 동시 기동

---

## 2. 작업 목록

### 2-1. 프로젝트 생성

- [ ] `simulator/` 디렉토리에 Gradle - Kotlin DSL, Java 21 신규 프로젝트
- [ ] 의존성:
  - `org.eclipse.paho:org.eclipse.paho.client.mqttv3:1.2.5`
  - `info.picocli:picocli:4.7.x` (CLI 인자 파싱)
  - `com.fasterxml.jackson.core:jackson-databind`
  - `org.slf4j:slf4j-simple` (로깅, Spring 없음)
- [ ] Application 플러그인 + `mainClass = "com.clobot.simulator.VirtualRobotApp"`
- [ ] `./gradlew run --args="--robot.id=r1 ..."` 로 실행 가능하게

### 2-2. CLI 인자 (picocli)

```
--robot.id=<string>        (필수)
--robot.vendor=<A|B|C>     (필수)
--robot.model=<string>     (필수)
--robot.fleet=<string>     (선택, default "default")
--mqtt.broker=<url>        (필수, ex: tcp://EC2:1883)
--mqtt.user=<string>       (선택)
--mqtt.password=<string>   (선택)
--start.x=<int>            (선택, default 0)
--start.y=<int>            (선택, default 0)
--battery=<int>            (선택, default 100)
--tick.ms=<int>            (선택, default 1000)
```

### 2-3. 코드 구조

```
simulator/src/main/java/com/clobot/simulator/
├── VirtualRobotApp.java         (main + picocli)
├── RobotConfig.java             (parsed CLI args)
├── Robot.java                   (상태: x, y, battery, state, destination)
├── mqtt/
│   ├── MqttBridge.java          (Paho client wrapper)
│   ├── StatusPublisher.java     (1초 주기 status)
│   ├── CommandSubscriber.java   (cmd 수신)
│   └── AckPublisher.java        (task_ack)
└── motion/
    └── SimpleMover.java         (격자 이동: 1 cell/tick)
```

### 2-4. MQTT 연결 + 자동 재연결

- [ ] `MqttClient` (sync) 또는 `MqttAsyncClient`
- [ ] `MqttConnectOptions.setAutomaticReconnect(true)`
- [ ] `setKeepAliveInterval(30)` 
- [ ] `client.setCallback(...)` 로 connectionLost 시 로그

### 2-5. 메인 루프 (단순 스케줄러)

- [ ] `ScheduledExecutorService` 1개
- [ ] 매 tick (1000ms):
  1. 이동 처리 (목적지 있으면 1 cell 다가가기)
  2. 배터리 감소 (state 별 차등)
  3. status JSON 만들어 publish
  4. 목적지 도달했으면 → state=IDLE, task_ack publish, destination 클리어

### 2-6. cmd 수신 처리

- [ ] 토픽 SUBSCRIBE: `clobot/robots/{id}/cmd`
- [ ] payload 파싱: `{cmd, x, y, task_id}`
- [ ] `cmd=goto` → `robot.destination = Position(x,y)`, `state=MOVING`, `taskId` 기억

### 2-7. ack 발행 시점

- [ ] 도달 후 1 tick 뒤에 `task_ack` publish: `{task_id, result:"DONE", ts}`
- [ ] 배터리 0 도달 시 `result:"FAILED"` + reason

### 2-8. 멀티 인스턴스 실행 스크립트

`simulator/scripts/run-3-bots.sh`:

```bash
#!/bin/bash
BROKER=${BROKER:-tcp://localhost:1883}
USER=${MQTT_USER:-sim}
PASS=${MQTT_PASSWORD:-changeme}

run() {
  java -jar build/libs/simulator-1.0.jar \
    --robot.id=$1 --robot.vendor=$2 --robot.model=$3 \
    --mqtt.broker=$BROKER --mqtt.user=$USER --mqtt.password=$PASS \
    --start.x=$4 --start.y=$5 &
}

run r1 A CLEANER-X1 0 0
run r2 B DELIVER-Y2 5 5
run r3 C PATROL-Z3 10 10

wait
```

- [ ] `chmod +x scripts/run-3-bots.sh`

### 2-9. 사전 등록 절차 안내

> 시뮬레이터를 띄우기 전에 백엔드에 로봇이 등록되어 있어야 함.
> `simulator/README.md` 에 절차 정리:

```bash
# 1) 백엔드에 3대 등록
for id in r1 r2 r3; do
  curl -X POST $API/api/robots -H 'Content-Type: application/json' \
    -d "{\"id\":\"$id\",\"vendor\":\"A\",\"model\":\"X1\",\"fleetId\":\"default\"}"
done

# 2) 시뮬레이터 3대 기동
BROKER=tcp://<EC2-IP>:1883 ./scripts/run-3-bots.sh
```

### 2-10. 검증

- [ ] 로컬에서 백엔드 + 시뮬레이터 3대 동시 기동 → 대시보드에 3대가 다른 색으로 표시
- [ ] `POST /api/tasks` → 가장 가까운 로봇이 ASSIGNED → 화면에서 그 로봇이 목적지로 이동
- [ ] 도달 후 status=IDLE 로 복귀, 작업 패널 DONE

### 2-11. EC2 Mosquitto 로 전환 시연

- [ ] `BROKER=tcp://<EC2-IP>:1883` 로 같은 스크립트 실행
- [ ] EC2 의 백엔드(또는 로컬 백엔드 + prod 프로필 + EC2 MQTT) 와 통신 확인
- [ ] **이것이 "로컬 시뮬레이터 ↔ AWS 백엔드" 데모 시나리오 핵심**

### 2-12. 커밋

- [ ] `git commit -m "feat(simulator): vendor A/B/C 멀티 시뮬레이터 + cmd 수신/ack (F8)"`

---

## 3. 검증 (M7 마일스톤)

```bash
# 백엔드는 EC2 에 떠 있다고 가정
# 로컬에서

curl -X POST http://<EC2>/api/robots -d '{"id":"r1","vendor":"A","model":"CLEANER-X1","fleetId":"f1"}' \
  -H 'Content-Type: application/json'
# (r2, r3 도 동일하게)

BROKER=tcp://<EC2-IP>:1883 ./simulator/scripts/run-3-bots.sh
# 3개 프로세스 백그라운드 기동

# 브라우저 → http://<EC2>/  대시보드에 3대 점이 다른 색으로 표시
# curl 로 작업 등록 → 화면에서 한 로봇이 이동

# 종료
kill %1 %2 %3
```

- [ ] 3대 동시 표시
- [ ] 각각 다른 vendor 색상
- [ ] cmd → 이동 → ack 흐름 완전 동작

---

## 4. 산출물 트리

```
simulator/
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew, gradlew.bat
├── README.md
├── scripts/
│   └── run-3-bots.sh
└── src/main/java/com/clobot/simulator/
    ├── VirtualRobotApp.java
    ├── RobotConfig.java
    ├── Robot.java
    ├── mqtt/
    │   ├── MqttBridge.java
    │   ├── StatusPublisher.java
    │   ├── CommandSubscriber.java
    │   └── AckPublisher.java
    └── motion/
        └── SimpleMover.java
```

---

## 5. 리스크 / 주의

- **재연결 시 메시지 유실**: `cleanSession=true` 이면 OK. status 는 어차피 1초마다 새로 옴.
- **시간 보정**: `System.currentTimeMillis()` 만 사용. NTP 자동 동기화 가정.
- **로깅 폭주**: 1초마다 publish 로그는 너무 시끄러움. DEBUG 레벨로.
- **JVM 부팅 시간**: 3대 동시 기동 시 2~3초 걸린다. 큰 문제 X.
- **Vendor 별 차이 표현 — 단순화 권장**: protocol 자체를 다르게 만들지 않음 (모두 MQTT 동일 토픽). vendor 필드는 메타데이터로만. 면접에선 "실제로는 vendor 별 어댑터 패턴으로 분기, 본 MVP 는 통합 인터페이스만 시연" 으로 설명.
- **EC2 1883 인증 실패**: 비밀번호 잘못 전달이 가장 흔함. `mosquitto_pub` 으로 같은 인자 검증 후 시뮬레이터에 주입.

---

## 6. 다음 단계

→ **S7**: `09_S7_docker_cicd.md` (Dockerfile + docker-compose + GitHub Actions)
