# S1. 백엔드 골격 (Spring Boot 3.4 + 헥사고날)

> 단계: **Phase S1**
> 선행: `01_prerequisites.md` 완료 (JDK 21, Gradle, IDE)
> 병렬 가능: S0 와 동시 진행 가능
> 목적: 로컬에서 `./gradlew bootRun` 으로 기동되며 `/actuator/health` = UP 인 빈 백엔드를 만든다. 헥사고날 패키지 경계가 정의되어 있다.
> 기준 문서: `00_mini croms.md` §5, §6

---

## 1. 결과물 (DoD)

- [ ] `backend/` 디렉토리에 Gradle 멀티모듈 없이 단일 Spring Boot 3.4.x 프로젝트
- [ ] `./gradlew bootRun` 으로 8080 포트에서 기동
- [ ] `curl localhost:8080/actuator/health` 응답이 200 `{"status":"UP"}`
- [ ] `com.clobot.minicroms` 하위에 `domain` / `application` / `adapter` 패키지 골격 존재
- [ ] 도메인 패키지에는 **외부 의존성(Spring/JPA/MQTT) import 0**
- [ ] `application.yml` 과 `application-local.yml` 분리, `local` 프로필 동작
- [ ] `.gitignore` 에 `build/`, `*.log`, `.env`, `application-local.yml` 포함
- [ ] 최초 커밋 + 푸시 완료

---

## 2. 작업 목록

### 2-1. 프로젝트 생성

- [ ] `start.spring.io` 또는 IntelliJ 로 생성
  - Project: Gradle - Kotlin DSL
  - Language: Java
  - Spring Boot: 3.4.x (가장 최신 안정 버전)
  - Java: 21
  - Group: `com.clobot`
  - Artifact: `mini-croms`
  - Name: `mini-croms-backend`
  - Package name: `com.clobot.minicroms`
- [ ] 의존성 (이 단계에선 최소): Spring Web, Spring Boot Actuator, Lombok (선택), Spring Configuration Processor
- [ ] 생성된 zip 을 `<repo-root>/backend/` 에 풀기
- [ ] `cd backend && ./gradlew bootRun` 으로 첫 기동 확인

### 2-2. 패키지 골격 생성

> 이 단계에선 **빈 패키지 + package-info.java** 만 만든다. 클래스는 다음 Phase 에서.

```
backend/src/main/java/com/clobot/minicroms/
├── MiniCromsApplication.java        (Spring Boot main)
├── domain/
│   ├── robot/        (package-info.java: 도메인 - Robot 컨텍스트)
│   ├── task/         (package-info.java)
│   ├── fleet/        (package-info.java)
│   └── policy/       (package-info.java)
├── application/
│   ├── port/
│   │   ├── in/       (package-info.java: Inbound Ports)
│   │   └── out/      (package-info.java: Outbound Ports)
│   └── service/      (package-info.java: Use Case 구현)
└── adapter/
    ├── in/
    │   ├── web/      (package-info.java)
    │   ├── mqtt/     (package-info.java)
    │   └── ws/       (package-info.java)
    └── out/
        ├── persistence/ (package-info.java)
        ├── mqtt/       (package-info.java)
        └── ws/         (package-info.java)
```

- [ ] 위 디렉토리/`package-info.java` 모두 생성
- [ ] `package-info.java` 본문에는 **해당 패키지의 책임**을 1~2줄 주석으로 명시 (예: `// Outbound Port: 도메인이 인프라에 요청하는 인터페이스`)

### 2-3. 의존성 룰 강제 (선택 — 시간 남으면)

- [ ] **ArchUnit** 추가 (`testImplementation "com.tngtech.archunit:archunit-junit5:1.x"`)
- [ ] `src/test/java/com/clobot/minicroms/architecture/HexagonalRuleTest.java` 작성
  - 규칙 1: `domain.**` 은 `org.springframework.**`, `jakarta.persistence.**`, `org.eclipse.paho.**` import 금지
  - 규칙 2: `application.port.in.**` 은 인터페이스만 (구현체 금지)
  - 규칙 3: `adapter.in.**` 은 `adapter.out.**` 직접 의존 금지
- [ ] `./gradlew test` 통과

> ArchUnit 가 부담스러우면 이 항목은 P1 로 미룬다. 다만 **수동 코드 리뷰 시점에 한 번은 확인**.

### 2-4. 프로필 / 설정 분리

- [ ] `src/main/resources/application.yml` 작성 (공통 설정)
  ```yaml
  spring:
    application:
      name: mini-croms-backend
    profiles:
      active: local

  management:
    endpoints:
      web:
        exposure:
          include: health, info
    endpoint:
      health:
        show-details: never  # /env, /configprops 등 차단
  ```
- [ ] `src/main/resources/application-local.yml` 작성 (로컬 전용 — Git 에 올리지 않음)
  ```yaml
  # 빈 상태 — DB/MQTT 설정은 S2/S3 에서 추가
  ```
- [ ] `src/main/resources/application-prod.yml` 작성 (EC2 배포용 — Git 에 올리되 값은 환경변수로)
  ```yaml
  # 빈 상태 — DB/MQTT 설정은 S2/S3 에서 추가
  ```
- [ ] `.gitignore` 에 `application-local.yml` 추가

### 2-5. Actuator 확인

- [ ] `./gradlew bootRun`
- [ ] `curl http://localhost:8080/actuator/health` → 200 `{"status":"UP"}`
- [ ] `curl http://localhost:8080/actuator/env` → 401 또는 404 (노출 차단 확인)

### 2-6. 로깅 / JSON 인코더 (선택 — 시간 남으면 미루기)

- [ ] `logback-spring.xml` 에 JSON 인코더 (`logstash-logback-encoder`) 추가
- [ ] `local` 프로필은 사람이 읽기 좋은 포맷, `prod` 프로필은 JSON

### 2-7. 헬스체크 확장 (선택)

- [ ] `DbHealthIndicator`, `MqttHealthIndicator` 의 **스텁 클래스만** 추가 — 실제 구현은 S2/S3 에서 (지금은 항상 UP 반환)

### 2-8. README + 첫 커밋

- [ ] `backend/README.md` 작성: 빌드/기동 방법 한 줄
- [ ] 루트 `.gitignore` 확인 (build, .idea, .DS_Store, .env, *.pem, application-local.yml)
- [ ] `git add backend/ && git commit -m "feat(backend): bootstrap Spring Boot 3.4 with hexagonal package skeleton"`
- [ ] `git push origin main`

---

## 3. 검증 (M2 마일스톤)

- [ ] `./gradlew clean build` 통과
- [ ] `./gradlew bootRun` → 8080 LISTENING
- [ ] `curl localhost:8080/actuator/health` → 200 UP
- [ ] (ArchUnit 적용 시) `./gradlew test` 통과
- [ ] IntelliJ Project View 에서 `domain` / `application` / `adapter` 패키지가 한눈에 보임
- [ ] `domain/**/*.java` 에서 `import org.springframework` 검색 → 0 hits

---

## 4. 산출물 트리

```
backend/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle/wrapper/...
├── gradlew, gradlew.bat
├── README.md
└── src/
    ├── main/
    │   ├── java/com/clobot/minicroms/
    │   │   ├── MiniCromsApplication.java
    │   │   ├── domain/                  (4 패키지)
    │   │   ├── application/             (port/in, port/out, service)
    │   │   └── adapter/                 (in/web, in/mqtt, in/ws, out/*)
    │   └── resources/
    │       ├── application.yml
    │       ├── application-local.yml    (gitignored)
    │       └── application-prod.yml
    └── test/
        └── java/com/clobot/minicroms/
            └── (ArchUnit 테스트, 선택)
```

---

## 5. 리스크 / 주의

- **빌드 캐시 깨짐**: 처음 IntelliJ 가 Gradle import 하는 데 5~10분 걸릴 수 있다. 정상.
- **JDK 버전 혼동**: `java -version` 과 `./gradlew -version` 의 JVM 이 같은지 확인. 다르면 `gradle.properties` 에 `org.gradle.java.home` 지정.
- **헥사고날 ≠ 과도한 추상화**: 이 단계에선 **패키지 + package-info 만**. UseCase 인터페이스 등은 S2 에서 첫 도메인이 생길 때 같이 정의.
- **도메인 패키지 오염 방지**: ArchUnit 가 없다면 최소한 PR 시점에 `grep -r "import org.springframework" domain/` 확인 습관.

---

## 6. 다음 단계

→ **S2**: `04_S2_domain_persistence.md` (Robot/Task 엔티티 + JPA + Flyway + REST 등록 API)
