# S2. 도메인 + 영속성 (Robot/Task, JPA, Flyway, REST 등록)

> 단계: **Phase S2**
> 선행: S1 (백엔드 골격) 완료. S0 의 RDS 가 있으면 좋지만, 로컬 PostgreSQL/H2 로도 진행 가능.
> 목적: F1 (로봇 등록), F4 (작업 등록) 가 동작한다. DB 스키마 V1 이 Flyway 로 관리된다.
> 기준 문서: `00_mini croms.md` §3 (F1, F4), §6 (헥사고날), §7 (ERD), §9 (API)

---

## 1. 결과물 (DoD)

- [ ] `POST /api/robots` 로 로봇 등록 → 200, DB INSERT 확인
- [ ] `POST /api/tasks` 로 작업 등록 → 200, status=PENDING 확인
- [ ] `GET /api/robots`, `GET /api/robots/{id}` 동작
- [ ] `GET /api/tasks`, `GET /api/tasks/{id}` 동작
- [ ] Flyway V1__init.sql 적용으로 5개 테이블 (`robot`, `robot_state_latest`, `robot_state_history`, `task`, `task_log`) 생성
- [ ] 도메인 패키지에 `Robot`, `Task`, `Position`, `Battery` 가 **POJO** 로 존재 (JPA 어노테이션 0)
- [ ] JPA 엔티티는 `adapter/out/persistence/` 에 별도로 존재, 도메인과 매퍼로 변환
- [ ] 단위 테스트: `DispatchPolicyTest` (도메인 순수 로직) — 아직 실제 분배는 S4. 여기선 도메인 모델/Position 거리 계산 테스트만.
- [ ] 통합 테스트 1개: `@DataJpaTest` 또는 `@SpringBootTest` — 로봇 INSERT/SELECT 1회

---

## 2. 작업 목록

### 2-1. 의존성 추가 (`build.gradle.kts`)

- [ ] `spring-boot-starter-data-jpa`
- [ ] `org.postgresql:postgresql`
- [ ] `org.flywaydb:flyway-core` + `flyway-database-postgresql` (Boot 3.4 호환)
- [ ] `spring-boot-starter-validation` (DTO 검증)
- [ ] (테스트) `org.testcontainers:postgresql`, `spring-boot-starter-test`
  - 또는 간단히 `h2database` 를 테스트 프로필에 추가 (단, Flyway 호환 issue 있을 수 있음)

### 2-2. 도메인 모델 (`domain/`)

> **import 금지: Spring, JPA, MQTT**. 순수 Java + 도메인 객체만.

- [ ] `domain/robot/Robot.java` — `id, vendor, model, fleetId, createdAt`
- [ ] `domain/robot/RobotId.java` — value object (record 권장)
- [ ] `domain/robot/Battery.java` — 0~100 검증
- [ ] `domain/robot/RobotState.java` — `IDLE / MOVING / WAIT / ERROR / CHARGING`
- [ ] `domain/robot/RobotSnapshot.java` — `(RobotId, Position, heading, Battery, RobotState, ts)`
- [ ] `domain/task/Task.java` — `id, type, destination(Position), status, assignedRobotId, timestamps`
- [ ] `domain/task/TaskStatus.java` — `PENDING / ASSIGNED / RUNNING / DONE / FAILED / UNASSIGNED`
- [ ] `domain/task/TaskType.java` — `GOTO / CLEAN / PATROL`
- [ ] `domain/fleet/Position.java` — `(int x, int y)`, `distanceTo(Position)` 메서드
- [ ] `domain/policy/DispatchPolicy.java` — 인터페이스 (실제 구현은 S4)

### 2-3. 단위 테스트 (도메인)

- [ ] `test/.../domain/fleet/PositionTest.java` — 거리 계산 (유클리드)
- [ ] `test/.../domain/robot/BatteryTest.java` — 범위 검증 (음수, 101 → 예외)
- [ ] `test/.../domain/task/TaskTest.java` — 상태 전이 규칙 (PENDING→ASSIGNED OK, DONE→PENDING 불가)
- [ ] `./gradlew test` 통과

### 2-4. Inbound Port / UseCase

- [ ] `application/port/in/RegisterRobotUseCase.java` (인터페이스 + Command DTO)
  ```java
  interface RegisterRobotUseCase {
      RobotId register(RegisterRobotCommand cmd);
  }
  record RegisterRobotCommand(String id, String vendor, String model, String fleetId) {}
  ```
- [ ] `application/port/in/CreateTaskUseCase.java`
  ```java
  interface CreateTaskUseCase {
      TaskId create(CreateTaskCommand cmd);
  }
  record CreateTaskCommand(TaskType type, int destX, int destY) {}
  ```

### 2-5. Outbound Port

- [ ] `application/port/out/RobotRepository.java`
  ```java
  interface RobotRepository {
      Robot save(Robot robot);
      Optional<Robot> findById(RobotId id);
      List<Robot> findAll();
      boolean existsById(RobotId id);
  }
  ```
- [ ] `application/port/out/TaskRepository.java`
  ```java
  interface TaskRepository {
      Task save(Task task);
      Optional<Task> findById(TaskId id);
      List<Task> findByStatus(TaskStatus status);
  }
  ```

### 2-6. Application Service (UseCase 구현)

- [ ] `application/service/RegisterRobotService.java` — `implements RegisterRobotUseCase`
  - 중복 ID 검사 → 있으면 도메인 예외 (`RobotAlreadyExistsException`)
  - 저장
- [ ] `application/service/CreateTaskService.java` — `implements CreateTaskUseCase`
  - Task 생성 (status=PENDING)
  - 저장
  - (분배 트리거는 S4 에서 추가 — 지금은 PENDING 으로만 둠)

### 2-7. JPA 엔티티 & Repository (`adapter/out/persistence/`)

> 도메인 POJO 와 **별개로** 만든다. 매퍼로 변환.

- [ ] `adapter/out/persistence/entity/RobotEntity.java` (`@Entity`, `@Table(name="robot")`)
- [ ] `adapter/out/persistence/entity/TaskEntity.java`
- [ ] `adapter/out/persistence/entity/RobotStateLatestEntity.java`
- [ ] `adapter/out/persistence/entity/RobotStateHistoryEntity.java` (S3 에서 사용 — 빈 엔티티만 생성)
- [ ] `adapter/out/persistence/entity/TaskLogEntity.java` (S3/S4 에서 채움)
- [ ] `adapter/out/persistence/jpa/RobotJpaRepository.java` (`extends JpaRepository<RobotEntity, String>`)
- [ ] `adapter/out/persistence/jpa/TaskJpaRepository.java`
- [ ] `adapter/out/persistence/RobotRepositoryAdapter.java` — `implements RobotRepository` (도메인↔엔티티 매핑)
- [ ] `adapter/out/persistence/TaskRepositoryAdapter.java` — `implements TaskRepository`
- [ ] `adapter/out/persistence/mapper/RobotMapper.java`, `TaskMapper.java` (static 메서드 또는 MapStruct)

### 2-8. Flyway 마이그레이션

- [ ] `src/main/resources/db/migration/V1__init_schema.sql` 작성
  - `00_mini croms.md` §7 ERD 의 5개 테이블
  - 인덱스: `robot_state_history (robot_id, ts DESC)`, `task (status, created_at)` 부분 인덱스
- [ ] `application-local.yml` 에 PostgreSQL 접속 정보 (또는 docker-compose 로 로컬 PostgreSQL 기동)
- [ ] `./gradlew bootRun` → Flyway 가 자동 마이그레이션 → 테이블 생성 로그 확인
- [ ] `psql` 로 `\dt` → 5 테이블 보임

### 2-9. REST 어댑터 (`adapter/in/web/`)

- [ ] `adapter/in/web/RobotController.java`
  - `POST /api/robots` → RegisterRobotUseCase
  - `GET /api/robots`
  - `GET /api/robots/{id}`
- [ ] `adapter/in/web/TaskController.java`
  - `POST /api/tasks` → CreateTaskUseCase
  - `GET /api/tasks`
  - `GET /api/tasks/{id}`
- [ ] `adapter/in/web/dto/RegisterRobotRequest.java`, `RobotResponse.java`, `CreateTaskRequest.java`, `TaskResponse.java`
- [ ] `adapter/in/web/ExceptionHandler.java` (`@RestControllerAdvice`)
  - `RobotAlreadyExistsException` → 409
  - `RobotNotFoundException` → 404
  - Bean Validation 실패 → 400

### 2-10. 통합 테스트

- [ ] `RobotControllerTest` — `@SpringBootTest` + `MockMvc`
  - POST → 200 + DB 적재 확인
  - 중복 POST → 409
  - GET → 200 + 응답 형태 확인
- [ ] (선택) Testcontainers 로 PostgreSQL 띄워서 Flyway 까지 통째로 검증
- [ ] `./gradlew test` 통과

### 2-11. application-prod.yml 갱신

- [ ] RDS 접속 정보 환경변수 참조
  ```yaml
  spring:
    datasource:
      url: jdbc:postgresql://${DB_HOST}:5432/${DB_NAME:minicroms}
      username: ${DB_USER:postgres}
      password: ${DB_PASSWORD}
    jpa:
      hibernate:
        ddl-auto: validate   # Flyway 가 스키마 관리, ddl-auto 는 validate 만
    flyway:
      enabled: true
      baseline-on-migrate: false
  ```

### 2-12. 커밋

- [ ] `git commit -m "feat(domain,api): Robot/Task 도메인 + JPA 어댑터 + REST 등록 API + Flyway V1"`
- [ ] `git push`

---

## 3. 검증 (M3 마일스톤)

```bash
# 로컬 PostgreSQL 기동 (또는 EC2 RDS 사용)
./gradlew bootRun --args='--spring.profiles.active=local'

# 로봇 등록
curl -X POST http://localhost:8080/api/robots \
  -H 'Content-Type: application/json' \
  -d '{"id":"r1","vendor":"A","model":"CLEANER-X1","fleetId":"f1"}'
# → 200, body 에 id=r1

# 중복 등록
curl -X POST http://localhost:8080/api/robots \
  -H 'Content-Type: application/json' \
  -d '{"id":"r1",...}'
# → 409

# 작업 등록
curl -X POST http://localhost:8080/api/tasks \
  -H 'Content-Type: application/json' \
  -d '{"type":"GOTO","destX":30,"destY":20}'
# → 200, status=PENDING

# 조회
curl http://localhost:8080/api/robots
curl http://localhost:8080/api/tasks
```

- [ ] 위 4개 요청이 모두 기대대로 응답
- [ ] DB 에서 직접 조회 시에도 데이터 일치

---

## 4. 산출물 트리 (S1 위에 추가되는 것만)

```
backend/src/main/
├── java/com/clobot/minicroms/
│   ├── domain/
│   │   ├── robot/        (Robot, RobotId, Battery, RobotState, RobotSnapshot)
│   │   ├── task/         (Task, TaskId, TaskStatus, TaskType)
│   │   ├── fleet/        (Position)
│   │   └── policy/       (DispatchPolicy 인터페이스만)
│   ├── application/
│   │   ├── port/
│   │   │   ├── in/       (RegisterRobotUseCase, CreateTaskUseCase + commands)
│   │   │   └── out/      (RobotRepository, TaskRepository)
│   │   └── service/      (RegisterRobotService, CreateTaskService)
│   └── adapter/
│       ├── in/web/       (RobotController, TaskController, dto/, ExceptionHandler)
│       └── out/persistence/ (entity/, jpa/, mapper/, *Adapter)
└── resources/
    └── db/migration/V1__init_schema.sql
```

---

## 5. 리스크 / 주의

- **도메인↔엔티티 매핑 중복**: 작은 프로젝트에선 도메인=엔티티로 통합하는 것도 합리적. 하지만 **면접 어필 목적**이라면 분리 유지 가치가 크다 (`request01` §5 가 강조한 헥사고날의 핵심).
- **Flyway baseline**: 운영(EC2 RDS) 에 처음 적용할 때 `baseline-on-migrate=true` 한 번 켤 수도 있다. 로컬엔 권장 안 함.
- **DDL-auto 함정**: `ddl-auto: update` 는 절대 금지 (스키마 표류). `validate` 또는 `none`.
- **트랜잭션 경계**: UseCase Service 레이어에 `@Transactional`. 도메인엔 절대 안 붙임.
- **ID 전략**: Robot.id 는 외부에서 받는 자연키(vendor-model-serial). Task.id 는 DB auto-increment. 두 가지 ID 전략이 섞이는 것이 정상.

---

## 6. 다음 단계

→ **S3**: `05_S3_mqtt_inbound.md` (시뮬레이터→MQTT→백엔드→DB 흐름)
