# RailGate — 리뷰 규칙

사람 리뷰어와 AI 리뷰어(Claude `/code-review`, Codex `/codex:review`)가 **같은 기준**으로 PR 을 보기 위한 파일이다.
규칙의 원본은 `CLAUDE.md`·`docs/INVARIANTS.md`·`docs/IDEMPOTENCY_CONTRACT.md`·`docs/HOLD_HTTP_CONTRACT.md` 이고,
이 파일은 그것을 **"리뷰 때 무엇을 보고 무엇을 돌리면 되는가"** 로 옮긴 것이다. 둘이 어긋나면 원본이 이긴다 — 이 파일을 고친다.

## 왜 이렇게 나눴나

- 이 저장소의 PR 은 대부분 에이전트(Codex·Claude)가 만든다. PR 은 빨리 쌓이는데 사람이 모든 줄을 읽을 수는 없다.
  그래서 **사람은 의도·필요성·설계(모듈 경계·불변식)를 보고, 줄 단위 지적은 AI 리뷰와 CI 가 맡는다.**
- 무엇을 사람이 꼭 봐야 하는지는 PR 마다 판단하지 않고 **바뀐 경로로 정한다**(아래 위험 등급). 판단을 PR 작성자(=에이전트)에게
  맡기면 위험한 변경일수록 "괜찮다" 고 쓰기 쉽다. 경로 규칙은 기계적으로 확인할 수 있다.
- 리뷰는 **구현한 모델과 다른 모델**이 한다. 같은 모델은 같은 맹점을 공유한다. 아래 "있었던 일" 의 대부분은 구현 당시의 테스트가 통과한
  상태에서 다른 관점의 리뷰로 드러났다.
- AI 리뷰어는 이 파일의 **규칙 ID(R-xx)를 인용**해 지적한다. 근거 없는 취향 지적은 줄이고, 지적과 확인 명령이 한 쌍이 되게 한다.

---

## 위험 등급

PR 이 여러 등급의 경로를 건드리면 **가장 높은 등급**을 따른다. 등급 표기는 `🔴 HIGH` / `🟠 MEDIUM` / `🟢 LOW` 로 쓴다.

경로 약칭: `RS` = `apps/reservation-service/src/main/java/com/railgate/reservation`, `RI` = `modules/reservation-infra/src/main`

### 🔴 HIGH — 사람이 반드시 본다 (AI 리뷰 + CI 통과만으로 머지하지 않는다)

| 경로 | 이유 |
|---|---|
| `RI/java/**` | 좌석·quota·멱등키 SQL. 조건부 UPDATE, 잠금 순서, `FORCE INDEX`, `NOW(3)` — I-8·I-9·I-11·I-12·I-18 |
| `RI/resources/db/migration/**` | 스키마. 이미 적용된 V 는 되돌릴 수 없다 |
| `RS/application/hold/**`, `RS/application/idempotency/**`, `RS/application/expiry/**` | 트랜잭션 경계, quota → seat → key 잠금 순서, TX0/TX1/TX2 |
| `RS/api/security/**`, `modules/queue-token/src/main/**`, `RS/config/WebSecurityConfig.java`, `RS/config/AccessTokenDecoderConfig.java`, `RS/config/AdmissionTokenConfig.java` | 인증·입장 토큰 검증 — I-6·I-7 |
| `RS/api/hold/HoldHttpResponses.java`, `RS/api/hold/HoldErrorCode.java` (PR #37) | 멱등 재생 대상 응답. 바이트가 바뀌면 남은 키의 재생이 깨진다 — 규칙 24, D1 |
| `apps/*/src/main/resources/application*.yml` | 커넥션 초기화(`innodb_lock_wait_timeout`), 리스, 스케줄러 활성화, 보안 설정 |
| `.github/workflows/**`, `.claude/settings.json`, `build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml` | 검증 자체(CI, `verifyArchitectureRules`, 위험 명령 차단)를 바꾼다 |
| `CLAUDE.md`, `REVIEW.md`, `docs/INVARIANTS.md`, `docs/*_CONTRACT.md`, `docs/adr/**` | 규칙·계약 자체를 바꾼다 |

다음은 경로와 무관하게 🔴 로 올린다.

- 기존 테스트를 **삭제하거나 단언을 약하게** 바꾼 PR (특히 동시성·RED 재현 테스트)
- `@Disabled`, 반복 횟수 축소, 타임아웃 확대로 테스트를 통과시킨 PR

### 🟠 MEDIUM — AI 리뷰(교차 모델) + CI 통과 시 머지 가능

- `modules/*-domain/src/main/**` — 순수 Java 상태 머신. 도메인 순수성은 `verifyArchitectureRules` 가 기계적으로 막는다
- 위 🔴 에 없는 `apps/**/src/main/**` (예: `RS/api/trace/**`, 그 밖의 `RS/config/**`, `apps/queue-service/**`)
- `modules/common/src/main/**`

사람은 PR 본문의 의도·필요성·설계 영향만 확인한다.

### 🟢 LOW — CI 통과면 머지 가능

- `docs/experiments/**`, `README.md`, 그 밖의 `docs/**` (위 🔴 문서 제외)
- 테스트 코드만 추가 (`src/test/**`) — 단, 위 "🔴 로 올린다" 조건에 해당하지 않을 때
- `load-test/**`

---

## 규칙

형식: **ID** · 경로 · 지킬 것 · 확인 방법. 확인 방법의 테스트 이름은 저장소에 실제로 있는 것이다.

### 좌석·잠금 (근거: CLAUDE.md 동시성 규칙 1–9, INVARIANTS I-8·I-9·I-11·I-12)

- **R-01** · `RI/java/**/seat/**` · 좌석 상태 변경은 조건부 UPDATE 이고 성공 판정은 `affected_rows` 하나다. 상태를 `SELECT` 로 읽고
  그 값으로 `UPDATE` 여부를 정하는 코드가 diff 에 있으면 반려(TOCTOU). ·
  `SeatHoldRaceReproductionTest`(순진한 구현 `NaiveSeatHoldRepository` 가 실패함을 재현), `SeatHoldConcurrencyTest`
- **R-02** · `RI/java/**` · 여러 행을 잠그는 문장은 `seat_inventory.id` 오름차순. `IN` 절 리스트도 정렬해서 넘긴다.
  **만료·해제 경로도 예외가 아니다** — 보조 인덱스로 후보를 고르고(`FORCE INDEX (idx_…)` SELECT), 정렬한 뒤 PK 로 UPDATE 하는 2단계인지 본다. ·
  `MultiSeatHoldConcurrencyTest`, `SeatExpiryConfirmRaceTest`, `SeatReleaseRaceTest`, `UserHoldQuotaLockOrderTest`
- **R-03** · `RI/java/**` · `IN` 절 UPDATE 는 `FORCE INDEX (PRIMARY)`. 실행 계획 테스트는 **운영 SQL 상수를 그대로** EXPLAIN 해야 한다
  (테스트용 사본 SQL 을 EXPLAIN 하면 운영 SQL 변경을 못 잡는다). ·
  `JdbcSeatExpiryRepositoryTest`, `JdbcSaleEventScopeRepositoryTest`, `ExpirySweeperCostMeasurementTest`
- **R-04** · `RI/java/**/seat/**` · 확정·만료·해제 UPDATE 는 `hold_id` 조건을 포함하고, 만료는 `status IN ('HELD','PAYING')` 로
  `SOLD` 를 명시적으로 제외한다(I-11). 해제는 영향 0 행이어도 성공(자연 멱등, 규칙 18). ·
  `SeatExpiryConfirmRaceTest`, `SeatExpiryStaleCandidateTest`, `SeatReleaseStaleCandidateTest`, `JdbcSeatReleaseRepositoryTest`
- **R-05** · `RI/java/**` · 만료·오픈·리스 판정은 SQL 안의 `NOW(3)`. 애플리케이션 `Clock`/`Instant.now()` 값을 만료 조건 파라미터로
  넘기면 반려. · diff 에서 `expires_at`·`lease_until`·`opens_at` 비교식 확인, `JdbcSeatExpiryRepositoryTest`, `JdbcIdempotencyKeyRepositoryTest`
- **R-06** · `RI/java/**/quota/**`, `RS/application/**` · 1인당 상한은 `user_hold_quota` 카운터 행의 조건부 UPDATE 로만 검사한다.
  `SELECT COUNT(*)` 로 한도를 판단하면 반려. 잠금 순서는 **quota → seat → key**, 여러 quota 행은 `(sale_event_id, user_id)` 오름차순. ·
  `UserHoldQuotaRaceReproductionTest`, `UserHoldQuotaLockOrderTest`, `MultiSweeperQuotaSettlementTest`, `UserHoldQuotaScopeContractTest`
- **R-07** · `apps/*/src/main/resources/application*.yml`, `RS/config/ReservationPersistenceConfig.java` ·
  `innodb_lock_wait_timeout = 3` 이 커넥션 초기화에 남아 있어야 한다. · `ReservationServiceApplicationTest`
- **R-08** · `modules/**`, `apps/**` · Redis 분산 락을 정합성 수단으로 넣지 않는다. 넣는다면 DB 조건부 UPDATE 가 병행되는지, 해제가
  값 비교 후 삭제(CAS)인지 본다. 현재 코드에는 Redis 락이 없으므로 **도입 자체가 ADR 대상**이다. · `docs/adr/` 에 ADR 이 있는지

### 트랜잭션 (근거: CLAUDE.md 트랜잭션 규칙 10–13, IDEMPOTENCY_CONTRACT §5)

- **R-09** · `RS/application/**` · `@Transactional` 메서드(또는 `TransactionTemplate` 블록) 안에서 HTTP·PG·Kafka·파일 I/O 를 하지 않는다.
  이벤트는 Outbox INSERT 로(직접 `kafkaTemplate.send()` 금지, Outbox 는 아직 없음 — 도입 PR 은 🔴). 여러 좌석은 반복문이 아니라 단일 벌크 UPDATE. ·
  diff 의 트랜잭션 범위 안 호출 확인, `MultiSeatHoldTransactionBoundaryTest`, `MultiSeatHoldPartialFailureTest`

### 멱등성 (근거: CLAUDE.md 규칙 14–18, IDEMPOTENCY_CONTRACT §3·§5, ADR-009, INVARIANTS I-18)

- **R-10** · `RS/application/idempotency/**`, `RI/java/**/idempotency/**` · 멱등 코드를 고치는 PR 은 **`docs/IDEMPOTENCY_CONTRACT.md` §5 를 먼저 읽고** 본다.
  확인할 것: ① TX0 키 확보는 `REQUIRES_NEW` ② 성공 결과는 본 작업과 **같은 TX1** 에서 기록하고, 기록이 0 건이면 TX1 전체 롤백
  ③ TX2(업무 실패 기록·리스 포기)는 TX1 롤백이 확인된 경우에만 ④ 인수·완료·포기 UPDATE 가 **generation 과 fence 를 둘 다** 조건에 넣는다
  ⑤ 재시도는 TX0 의 MySQL 1213 데드락만(호출당 3회). ·
  `IdempotencyKeyGenerationTest`, `HoldIdempotencyFailureWindowTest`, `IdempotentHoldServiceTest`, `IdempotentHoldServiceIntegrationTest`,
  `IdempotencyKeyInsertDeadlockReproductionTest`, `JdbcIdempotencyKeyRepositoryTest`
- **R-11** · `RS/api/**` · 상태를 바꾸는 새 POST 는 `Idempotency-Key` 가 **필수**(누락 400). 선택 헤더로 두면 반려. 사용자 id 는
  인증 주체에서만 가져온다(본문·헤더에서 받지 않는다). · `HoldHttpContractTest`, `HoldControllerIntegrationTest` (PR #37)
- **R-12** · `RS/api/hold/HoldHttpResponses.java`, `HoldErrorCode.java` · 재생 대상 응답(201, 409 `SEAT_UNAVAILABLE`·`QUOTA_EXCEEDED`,
  422 `SALE_EVENT_SCOPE_REJECTED`)의 **상태·본문 바이트·`Location`·`Content-Type`** 을 바꾸지 않는다. 본문에 traceId 를 넣지 않는다.
  반대로 **현재 요청의 거절**(사전 조회 422 등)은 `{ code, message, traceId }` 를 갖는다 — 응답 형식은 코드가 아니라 *출처*(저장된 결과인가)로 정한다. ·
  `HoldHttpContractTest`, `HoldControllerIntegrationTest` 의 고정 리터럴 바이트 비교 (PR #37). HOLD_HTTP_CONTRACT §7.3

### 응답·관측 (근거: CLAUDE.md 응답 규약 21–24, 관측성 32–35, HOLD_HTTP_CONTRACT §6.2)

- **R-13** · `RS/api/**` · 409·429 는 정상 결과다 — ERROR 로그·오류율에 넣지 않는다. 클라이언트 분기는 본문 `code`.
  `IDEMPOTENCY_REQUEST_IN_PROGRESS`·429 는 `Retry-After` 필수. 5xx 만 ERROR. 오류 본문은 `{ code, message, traceId }`, 모든 응답에 `X-Trace-Id`. ·
  `HoldHttpContractTest`, `TraceIdFilterTest`
- **R-14** · `**/src/main/**` · 로그에 JWT 원문·카드 정보·요청 본문 전체를 남기지 않는다. 메트릭 태그는 **고정 값**만(사용자 id·키·경로 원문 금지).
  새 기능에는 Micrometer 메트릭이 따라온다. · diff 의 `log.`·`Tag.of`·`.tag(` 확인, `AccessTokenAuthenticationTest`(401 본문에 토큰 미노출)

### 토큰 검증 (근거: INVARIANTS I-6·I-7, ADR-015·016, TASK-002J-B·C)

- **R-15** · `RS/api/security/**`, `modules/queue-token/**` · 시각 claim(`iat`·`exp`·`nbf`)은 **서명 검증 뒤 원래 JSON 값**(정수 초, `Instant` 범위)으로
  판정한다. 라이브러리가 변환한 `Date`/`Instant` 를 쓰면 반려. 토큰 값에 skew 를 **더하지 않고** `now − skew` 처럼 현재 시각 쪽을 움직인다.
  범위 밖 값은 500 이 아니라 401. · `AccessTokenAuthenticationTest`, `AdmissionTokenVerifierTest`, `AdmissionTokenFilterTest`
- **R-16** · `RS/api/security/**`, `RS/config/WebSecurityConfig.java` · 보안 필터의 경로 판정은 MVC 와 **같은 매처**(`PathPatternRequestMatcher`, PR #37)로 한다.
  `getRequestURI()` 문자열 비교는 `%68olds` 같은 인코딩 경로로 우회된다. 입장 토큰의 `sub`·`evt` 는 요청 주체·대상과 대조한다(서명만으로는 부족). ·
  `AdmissionTokenFilterTest`
- **R-17** · `modules/queue-token/**`, `apps/**` · 두 서비스는 서로 HTTP 호출을 하지 않는다. 입장 판정은 서명 검증만으로(네트워크 없이). ·
  `verifyArchitectureRules`, diff 에 `RestClient`·`WebClient` 추가 여부

### 스키마 (근거: CLAUDE.md, PR #29 리뷰)

- **R-18** · `RI/resources/db/migration/**` · `main` 에 머지된 `V*.sql` 은 고치지 않고 새 V 를 추가한다(현재 V1–V7 모두 머지됨).
  `CHECK` 제약은 NULL 열에서 UNKNOWN 으로 통과한다 — 조건 분기마다 `IS NOT NULL` 이 필요한지 본다. 새 제약은 **실제 MySQL 에서 거부되는지**
  (오류 3819 + 제약 이름) 테스트한다. · `IdempotencyKeySchemaConstraintTest`, `SaleEventSchemaMigrationTest`, `UserHoldQuotaSchemaMigrationTest`

### 구조·테스트 (근거: CLAUDE.md 모듈 규칙·테스트 규칙 25–31, DEVELOPMENT_GUIDE)

- **R-19** · 전체 · 의존 방향 `apps → modules`, `*-domain` main 에 Spring/JPA/Redis 없음, `queue-*` ↔ `reservation-*` 직접 참조 없음,
  버전 문자열은 `libs.versions.toml` 에만. · `./gradlew verifyArchitectureRules` (check 에 포함)
- **R-20** · `**/src/test/**` · 새 동시성 방어에는 **순진한 구현이 먼저 실패한 기록**이 있어야 한다(규칙 27): `Naive*` 구현 또는 RED 단계 기록이
  `docs/experiments/TASK-*.md` 에 RED 개수와 함께 남아 있는지 본다. 동시 출발은 `CountDownLatch`, `Thread.sleep` 으로 타이밍 조절 금지.
  통합 테스트는 Testcontainers(임베디드 DB 금지). · 예: `SeatHoldRaceReproductionTest`, `UserHoldQuotaRaceReproductionTest`, `MultiSeatHoldPartialFailureTest`
- **R-21** · `docs/**`, PR 본문 · 부하 테스트 결과를 "증명" 이라고 쓰지 않는다. 주장은 구조적 논증 / 결정적 테스트 / 통계적 corroboration 으로 나눈다.
  성능 개선은 Before 수치가 먼저 있어야 한다. · INVARIANTS "불변식 주장의 3층 구조"

---

## 있었던 일

과거 PR 에서 **구현 테스트가 통과한 뒤** 리뷰·CI 로 드러난 실수다. 근거는 커밋 메시지와 PR 본문이며, 리뷰는 GitHub 리뷰 코멘트가 아니라
로컬 리뷰로 수행돼 커밋 제목의 `(PR #NN 리뷰)` 로 남아 있다. 새 PR 이 같은 영역을 건드리면 같은 패턴을 먼저 의심한다.

| PR · 커밋 | 무엇이 틀렸나 | 일반화한 패턴 | 규칙 |
|---|---|---|---|
| #28 · `307ff48` | 멱등키 INSERT 가 항상 fence=1 로 시작해, 보존 기간 뒤 삭제·재생성된 행을 과거 작업자(fence 1)가 완료·포기·인수할 수 있었다 | **fence 만으로는 행의 "세대" 를 구분 못 한다** → `generation`(UUID) 도입 | R-10 |
| #29 · `dc052de` | V7 의 `CHECK` 가 NULL 열에서 UNKNOWN 으로 평가돼 결과 없는 완료 행이 실제 MySQL 에 들어갔다. 이후 저장소의 결과 복원이 실패 | **SQL 3값 논리** — CHECK 는 UNKNOWN 을 통과시킨다 | R-18 |
| #32 · `841065a` | 같은 키 16개 동시 요청에서 TX0 INSERT 가 MySQL 데드락(1213). **로컬 통과, CI 348개 중 1개 실패**. 재현하니 40회 중 1회 | 같은 PK 를 지우는 트랜잭션 뒤에서 기다린 INSERT 끼리 S→X 데드락. **한 번의 초록 실행은 근거가 아니다** — 반복 실행 | R-10, R-20 |
| #33 · `acb6e04` | 입장 토큰의 `iat`·`exp`·`nbf` 에 `Long.MAX/MIN` 을 넣으면 `Instant.ofEpochSecond` 예외가 전파돼 **500** | 토큰 값은 공격자 입력이다 — **변환 전에 범위 검사**, 토큰 값에 덧셈 금지 | R-15 |
| #35 · `28a6e81` | 액세스 토큰의 잘못된 `nbf` 가 **200 으로 통과**. #33 리뷰 때 관측했으나 원인을 "변환에서 빠진다" 로 잘못 추정했고, 실제는 라이브러리의 초×1000 넘침으로 과거 시각이 된 것 | **라이브러리 변환을 믿지 말고 원래 JSON 값으로 판정**. 원인 추정은 확인 전까지 추정이라고 쓴다 | R-15 |
| #36 · `20393be` | 같은 넘침으로 먼 미래 `exp` 가 "지금+10분" 으로 감겨 최대 수명 검사를, `iat` 가 "지금" 으로 감겨 미래 발급 검사를 통과. 소수 초는 잘려 통과 | #35 를 `nbf` 만 고치고 `iat`·`exp` 는 "범위 밖" 으로 남겼던 것의 후속. **같은 결함은 같은 경로의 형제 필드에도 있다** | R-15 |
| #37 · PR 본문 | 입장 필터가 `/api/reservations/%68olds` 같은 인코딩 경로에서 필터를 건너뛰었다(500 → 고친 뒤 401) | 보안 경로 판정을 MVC 와 다른 기준으로 하면 우회된다 | R-16 |
| #37 · `a9efa3d` | ① multipart 가 켜져 있어 컨트롤러 전에 파싱돼 큰 파트가 계약의 415 대신 **413** ② 사전 조회 422(현재 요청 거절)가 저장된 422 와 같은 형식이라 traceId 가 빠짐 | 프레임워크 기본 선처리가 계약을 바꾼다. **응답 형식은 코드가 아니라 출처로 정한다** | R-12 |
| 대기열 계약 · `ceefa38` | 문서만 있는 계약에서 ① 스케줄러마다 `ratePerSec × tick` 을 꺼내 여러 대면 입장 속도가 배로 ② 빈 스냅샷에서 위치 식이 0 나눗셈 ③ 최대 폴링 간격(72초)이 미수령 기한(60초)보다 길어 간격을 지킨 사용자가 차례를 잃음 ④ 이미 열린 SSE 에 503 을 줄 방법이 없음 | **상한(I-5)만 원자적으로 지키고 속도 같은 다른 한도는 인스턴스별로 계산하기 쉽다.** 서로 다른 두 시간 상수(조회 간격·기한)는 관계를 명시하고 설정 검증으로 묶는다. 스트리밍 응답의 장애는 상태 코드가 아니라 이벤트로 정의한다 | R-xx 없음 (계약 문서) |
| 대기열 계약 · `2e3f2f2` | 유령 엔트리 비용을 슬롯 점유 시간으로만 계산해, 입장 속도가 병목일 때 유령도 승격 예산을 소비한다는 점을 빠뜨렸다 (r = 90% 에서 실제 10%, 문서는 91%). 같은 PR 에서 공유 예산을 추가한 직후였다 | **한도를 하나 추가하면 그 한도 아래의 비용 분석도 다시 한다.** 병목이 여럿이면 각 병목에서 따로 계산한다 | R-xx 없음 (계약 문서) |
| 대기열 계약 · `158b252` (사람 리뷰) | ① seq 복구의 보정폭(+40,000)이 "유실 발급 수 ≤ 보정폭" 을 전제해, 가정값(20,000 TPS)을 넘는 유실에서 seq 재사용(I-3) ② 스냅샷 Redis 도달을 `인스턴스 수 × 빈도` 로 계산해 회차 수를 빠뜨림 (5대·2회차면 이미 10 TPS). 두 번의 AI 교차 리뷰를 통과한 뒤 사람이 찾았다 | **보장 문장이 가정값에 기대고 있으면 보장이 아니다** — 가정 없이 닫히는 구조(epoch 분리)로 바꾸거나 확인할 수 없으면 막는다. 비용식은 키가 무엇 단위로 나뉘는지(회차별 키)부터 센다 | R-21 |

알려진 문서 불일치: `CLAUDE.md` 규칙 29 가 가리키는 `load-test/verify/consistency.sql` 은 아직 없다(`load-test/verify/user_hold_quota_drift.sql` 만 있다).
부하 테스트를 다루는 PR 은 이 파일을 만들거나 규칙을 고쳐야 한다.

---

## 검사

리뷰어(사람·AI)는 PR 본문의 "실행한 테스트" 를 **직접 다시 돌릴 수 있어야** 한다. 명령은 저장소 루트에서 실행한다.

```bash
docker info                     # reservation-infra·reservation-service 통합 테스트는 Testcontainers(MySQL 8.4) — Docker 필요
./gradlew check                 # CI 와 같은 명령. 전체 테스트 + verifyArchitectureRules
./gradlew verifyArchitectureRules   # 모듈 경계·도메인 순수성·버전 직접 명시만 빠르게
```

바뀐 모듈만 먼저 좁혀 돌린다.

| 바뀐 경로 | 명령 | Docker |
|---|---|---|
| `modules/reservation-domain` | `./gradlew :modules:reservation-domain:test` | 불필요 |
| `modules/queue-token` | `./gradlew :modules:queue-token:test` | 불필요 |
| `modules/reservation-infra` | `./gradlew :modules:reservation-infra:test --tests "*SeatHold*"` 처럼 영역별로 | 필요 |
| `apps/reservation-service` 보안 | `./gradlew :apps:reservation-service:test --tests "*AccessToken*" --tests "*AdmissionToken*"` | 필요(앱 컨텍스트) |
| `apps/reservation-service` 멱등 | `./gradlew :apps:reservation-service:test --tests "*Idempoten*"` | 필요 |
| 문서만 | `./gradlew check` 로 깨진 것이 없는지만 | 필요 |

- 동시성 테스트가 한 번 통과한 것은 근거가 약하다(#32). 의심되면 `--rerun-tasks` 로 다시 돌리고, 필요하면 해당 테스트를 반복 실행한다.
- 이 머신의 기본 `java` 는 17 이다. `./gradlew` 는 toolchain 21 을 쓰므로 그대로 쓰면 된다(CLAUDE.md "개발 환경").
- 부하 테스트를 돌렸다면 k6 CPU 90% 초과 측정은 무효(규칙 31).
