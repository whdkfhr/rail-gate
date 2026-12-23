# RailGate — 대기열 HTTP 계약

> 상태: **설계 계약 v0.1** (2026-12-23). 결정 Q1~Q8 은 모두 권장안으로 채택했다 (§11).
> **구현 상태** — 없음. `queue-service` 는 골격, `queue-domain` 은 소스 없음, `queue-token` 에는 입장 토큰 **검증기만** 있다.
> 이 문서는 대기열 등록 → 순번 조회 → 입장 → 입장 토큰 수령을 구현하기 전의 계약이다.
>
> 관련: [REQUIREMENTS.md](REQUIREMENTS.md) FR-1·P-6~P-11, [INVARIANTS.md](INVARIANTS.md) I-1~I-7·I-20,
> [ARCHITECTURE.md](ARCHITECTURE.md) §2·§4·§5.2~5.4·§6, [ADR-015](adr/ADR-015-login-and-admission-tokens.md) (입장 토큰),
> [ADR-003](adr/ADR-003-queue-position-and-ticket.md) (순번 조회·대기표·폴링 분산),
> [ADR-011](adr/ADR-011-redis-fail-closed.md) (Redis 장애), [ADR-017](adr/ADR-017-queue-rate-limit-and-macro-scope.md) (요청 제한·매크로 범위),
> [HOLD_HTTP_CONTRACT.md](HOLD_HTTP_CONTRACT.md) (문서 형식·오류 규약), CLAUDE.md 규칙 4·7·14·18·21~24·34·35

이 문서의 각 항목은 셋 중 하나로 표시한다.

| 표시 | 뜻 |
|---|---|
| **[확정]** | 이번에 정한 계약. 구현은 이것을 따른다 |
| **[제안]** | 권장안. 구현 Task 에서 바꿀 수 있지만 바꾸면 이 문서를 고친다 |
| **[가정값]** | 수치. 설정으로 빼고 측정으로 정한다 (P-10, ADR-015 D-A4 와 같은 취급) |

---

## 1. 범위와 전제

| 이 문서가 정하는 것 | 정하지 않는 것 |
|---|---|
| 대기열 HTTP·SSE 엔드포인트, 상태 전이, Redis 키와 Lua 원자성 경계, TTL, 토큰 재수령, 폴링·재접속 분산, 요청 제한, Redis 장애 동작 | 관리자 오픈·마감·입장 속도 조정 API(FR-1.10, 후속), 액세스 토큰 발급(ADR-015 D-A1), blocklist, 대기열 샤딩(Phase 6), 결제 완료 시 자동 반납(Phase 4) |

**전제**

- 대기열 단위는 판매 회차다. 경로의 `{eventId}` = 입장 토큰 `evt` = `sale_event.id` (ADR-015 D-A3).
- 로그인 필수다 (P-9). 새로고침 판정 키는 `(userId, eventId)` 이며 기기와 무관하다.
- queue-service 는 MySQL·reservation-service 를 호출하지 않는다 (절대 규칙 3·4). 회차의 오픈 여부는 Redis 의 회차 메타(§4)로 판단한다.
- 대기 시간 규모: 100만 명을 초당 55명씩 들이면 마지막 사용자는 약 5시간(18,182초)을 기다린다. 로컬 모델(5만 명, 초당 3명)도 약 4.6시간이다.
  **"수 시간 대기"가 정상 경로**라는 것이 이 계약 전체의 출발점이다 (§11 Q1).

---

## 2. 상태 전이 [확정]

엔트리는 **등록 한 번 = 순번(seq) 하나**에 대응한다. 한 seq 의 상태는 앞으로만 간다.

```mermaid
stateDiagram-v2
    [*] --> WAITING: 등록 (Lua: INCR seq)
    WAITING --> ADMITTED: 승격 (스케줄러 Lua)
    WAITING --> LEFT: 취소 DELETE
    ADMITTED --> ACTIVE: 토큰 수령 (Lua)
    ADMITTED --> EXPIRED: 미수령 60초 경과
    ADMITTED --> LEFT: 나가기 DELETE
    ACTIVE --> ACTIVE: 재수령 (같은 토큰, 만료 불변)
    ACTIVE --> EXPIRED: 수령 후 10분 경과
    ACTIVE --> LEFT: 나가기 DELETE (슬롯 반납)
    EXPIRED --> [*]
    LEFT --> [*]
```

| 상태 | 뜻 | Active Set 에 포함 | 기한 (Redis `TIME` 기준) |
|---|---|---|---|
| `WAITING` | 대기 중 | 아니오 | **없음** (§11 Q1) |
| `ADMITTED` | 승격됐고 토큰 미수령 | 예 | `admitDeadline = 승격 시각 + 60초` (P-7) |
| `ACTIVE` | 토큰 수령 | 예 | `activeUntil = 첫 수령 시각 + 10분` (P-7) |
| `EXPIRED` | 기한 경과 | 아니오 | 종료 |
| `LEFT` | 사용자가 취소·나가기 | 아니오 | 종료 |

- **EXPIRED·LEFT 뒤 재등록은 새 seq, 맨 뒤다** (P-8). 응답의 `requeued: true` 로 클라이언트가 경고를 띄운다 (FRONTEND §4).
- **WAITING·ADMITTED·ACTIVE 중 재등록은 같은 seq 와 현재 상태를 돌려준다** (I-2). 새 seq 를 만들지 않는다.
- 상태 판정의 시각은 **Lua 안의 `redis.call('TIME')`** 이다. 애플리케이션 시각을 Lua 인자로 넘기지 않는다 —
  인스턴스 간 시계 오차로 기한 판정이 갈리지 않게 하기 위해서다 (규칙 7 과 같은 이유, 시계가 MySQL 대신 Redis 다).
- `EXPIRED` 는 따로 쓰는 상태가 아니다. 저장된 `ADMITTED`·`ACTIVE` 의 기한이 `TIME` 보다 앞이면 그 자리에서 `EXPIRED` 로 판정한다.

---

## 3. 엔드포인트 [확정]

경로 접두사는 `/api/queue` 이며 queue-service(WebFlux)가 그대로 매핑한다 (선점 계약 §2 와 같은 방식).

| # | 메서드·경로 | 인증 | Redis | 용도 |
|---|---|---|---|---|
| E1 | `POST /api/queue/events/{eventId}/entries` | `Authorization` | Lua 1회 | 등록 (재등록이면 기존 seq) |
| E2 | `GET /api/queue/events/{eventId}/position` | `Queue-Ticket` | **0회** | 순번 조회 (폴링) |
| E3 | `GET /api/queue/events/{eventId}/stream` | `Queue-Ticket` | **0회** | 순번 push (SSE) |
| E4 | `POST /api/queue/events/{eventId}/admission-token` | `Authorization` | Lua 1회 | 입장 토큰 수령·재수령 |
| E5 | `DELETE /api/queue/events/{eventId}/entries/{seq}` | `Authorization` + `Queue-Ticket` | Lua 1회 | 대기 취소 / 입장 후 나가기 |

- **E2·E3 은 Redis 에 닿지 않는다.** 대기표(서명된 seq)와 인스턴스 로컬 스냅샷으로 계산한다 (§5, ADR-003). 이것이
  "순번 조회의 Redis 도달 < 10 TPS"(REQUIREMENTS §4)를 지키는 방법이다.
- **E2·E3 은 액세스 토큰을 요구하지 않는다.** 대기는 수 시간이고 액세스 토큰 수명은 30분(가정)이다. 조회에 로그인을 요구하면
  대기 중 재로그인이 반복된다. 대기표 유출로 드러나는 것은 남의 **위치**뿐이며 수령(E4)·취소(E5)는 액세스 토큰이 있어야 한다.
- **E1·E4 는 `Idempotency-Key` 를 요구하지 않는다** — 규칙 14 의 예외다. 근거는 §7.3 과 §11 Q3.
- **E5 는 자연 멱등**이다 (규칙 18). 경로에 `seq` 를 넣어 **현재 엔트리의 seq 가 같을 때만** 지운다. 옛 탭이 보낸 늦은 DELETE 가
  재등록한 새 엔트리를 지우지 못하게 하기 위해서다. 대상이 없거나 이미 끝났어도 204.

### 3.1 E1 — 등록

```http
POST /api/queue/events/7/entries
Authorization: Bearer <액세스 토큰>
```

본문은 받지 않는다(있으면 400 `INVALID_REQUEST`). 사용자는 액세스 토큰 `sub` 에서, 회차는 경로에서 온다.

```http
HTTP/1.1 201 Created            ← 새 seq. 기존 엔트리를 돌려주면 200 OK
Content-Type: application/json
Cache-Control: no-store
X-Trace-Id: 4bf92f3577b34da6a3ce929d0e0e4736

{
  "eventId": 7,
  "seq": 123457,
  "state": "WAITING",
  "requeued": false,
  "ticket": "<대기표>",
  "position": { ...E2 본문과 같은 형식... }
}
```

- `state` 가 `ADMITTED`·`ACTIVE` 면 클라이언트는 바로 E4 로 간다.
- `requeued` 는 이 사용자의 직전 엔트리가 `EXPIRED`·`LEFT` 였고 이번에 새 seq 를 받았을 때만 `true` 다.
- 재등록(200)도 대기표를 **다시 서명해** 준다. 응답이 유실돼도 E1 을 다시 부르면 같은 seq 의 대기표를 받는다.

### 3.2 E2 — 순번 조회

```http
GET /api/queue/events/7/position
Queue-Ticket: <대기표>
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "state": "WAITING",
  "seq": 123457,
  "ahead": 81230,
  "precision": "ESTIMATED",
  "estimatedWaitSeconds": 1477,
  "pollAfterMs": 57340,
  "snapshotAgeMs": 420,
  "stale": false,
  "admissionSoon": false
}
```

| 필드 | 뜻 |
|---|---|
| `state` | `WAITING` 또는 `TURN_REACHED`. 스냅샷만으로는 ADMITTED·취소·만료를 구분할 수 없으므로, `seq ≤ admittedSeq` 이면 "차례가 지나갔다" 만 알린다. 클라이언트는 즉시 E4 를 부른다 |
| `ahead` | 앞 대기 인원. `precision` 이 `EXACT` 면 실제 값, `ESTIMATED` 면 추정치 (§5.2) |
| `precision` | `EXACT` / `ESTIMATED` (FR-1.4) |
| `estimatedWaitSeconds` | `ahead ÷ 관측 입장 속도` (§5.2) |
| `pollAfterMs` | **서버가 정한 다음 조회까지의 간격**, jitter 적용 완료 (§6.1). `TURN_REACHED` 면 0 |
| `snapshotAgeMs`·`stale` | 스냅샷 나이. Redis 장애로 갱신이 멈추면 `stale: true` (§9) |
| `admissionSoon` | `TURN_REACHED` 이거나 `estimatedWaitSeconds ≤ 600` [가정값] 이면 `true`. 클라이언트는 이때 **액세스 토큰을 미리 확보한다** (§11.3) |

### 3.3 E3 — SSE

```http
GET /api/queue/events/7/stream
Accept: text/event-stream
Queue-Ticket: <대기표>
```

```text
retry: 4210
id: 88213
event: position
data: {"state":"WAITING","seq":123457,"ahead":81230,"precision":"ESTIMATED","estimatedWaitSeconds":1477,"pollAfterMs":57340,"snapshotAgeMs":420,"stale":false}
```

- `data` 는 E2 본문과 같다. `id` 는 스냅샷 버전이다. 재연결 시 `Last-Event-ID` 는 받기만 하고 의미를 두지 않는다 —
  위치는 언제나 최신 스냅샷으로 다시 계산하면 되므로 놓친 이벤트를 재생할 필요가 없다.
- 브라우저 기본 `EventSource` 는 요청 헤더를 붙일 수 없다. 대기표를 쿼리 문자열에 넣지 않기 위해(ADR-015 §3 과 같은 이유 —
  접근 로그·Referer 에 남는다) **[제안]** 클라이언트는 fetch 기반 SSE 클라이언트를 쓴다. FRONTEND §4 의 구현 메모로 옮길 항목이다.
- 전송 빈도와 재접속 분산은 §6.2.

### 3.4 E4 — 입장 토큰 수령·재수령

```http
POST /api/queue/events/7/admission-token
Authorization: Bearer <액세스 토큰>
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{ "eventId": 7, "admissionToken": "<ADR-015 §4 입장 토큰>", "expiresAt": "2026-12-23T13:40:12Z" }
```

| 저장된 상태 (Lua 가 `TIME` 으로 판정) | 처리 | 응답 |
|---|---|---|
| `ADMITTED`, `TIME < admitDeadline` | `ACTIVE` 로 전이, `claimedAt = TIME`, `activeUntil = claimedAt + 10분`, Active Set 점수를 `activeUntil` 로 | 200 + 토큰 |
| `ACTIVE`, `TIME < activeUntil` | **변경 없음** — 저장된 `claimedAt` 으로 같은 토큰을 다시 서명 | 200 + **같은 바이트** (§7) |
| `WAITING` | 변경 없음 | 409 `QUEUE_TURN_NOT_REACHED` |
| 기한 지난 `ADMITTED`·`ACTIVE` | 변경 없음 (청소는 스케줄러) | 409 `ADMISSION_EXPIRED` — 재등록하면 맨 뒤 |
| `LEFT`, 엔트리 없음 | 변경 없음 | 409 `QUEUE_ENTRY_NOT_FOUND` |

- 서명은 **Lua 밖, 애플리케이션에서** 한다. Lua 는 `(seq, claimedAt)` 만 돌려준다. Lua 가 실패하거나 Redis 가 응답하지 않으면
  **토큰을 만들지 않는다** (§9, I-7).
- 토큰 claim 은 ADR-015 §4 그대로이며 이 계약이 정하는 값은 `iat = claimedAt`(초), `exp = activeUntil`(초),
  `jti = "q.{eventId}.{seq}"` 다.

### 3.5 E5 — 대기 취소 / 나가기

```http
DELETE /api/queue/events/7/entries/123457
Authorization: Bearer <액세스 토큰>
Queue-Ticket: <대기표>
```

- 액세스 토큰 `sub` = 대기표 `sub`, 경로 `eventId` = 대기표 `evt`, 경로 `seq` = 대기표 `seq` 를 확인한다. 아니면 403.
- Lua: 이 사용자의 **현재 seq 가 경로 seq 와 같을 때만** `WAITING` 이면 대기 ZSET 에서, `ADMITTED`·`ACTIVE` 면 Active Set 에서 빼고 `LEFT` 로 쓴다.
- 결과와 관계없이 **204** (규칙 18). 이미 종료됐거나 seq 가 다르면 아무것도 바꾸지 않는다.
- `ACTIVE` 에서 나가도 **이미 발급한 입장 토큰은 `exp` 까지 유효하다** (blocklist 없음). 상한 해석은 §11 Q4.

---

## 4. Redis 키 [확정]

모든 키는 hash tag `{evt:E}` 로 같은 슬롯에 둔다 — Lua 가 여러 키를 원자적으로 다루려면 필요하다 (ARCHITECTURE §6 의 단일 슬롯 집중은 Phase 6 의 몫).

| 키 | 타입 | 내용 | 쓰는 곳 |
|---|---|---|---|
| `rg:{evt:E}:meta` | Hash | `status`(`SCHEDULED`·`OPEN`·`CLOSED`), `target`(Active 상한), `ratePerSec`(P-10), `maxBatch`, `epoch`·`sealedRunId`·`epochOffset`(ADR-011 §5) | 시드·운영 (FR-1.10 전에는 시드만) |
| `rg:{evt:E}:seq` | String | 현재 epoch 의 `counter` (`INCR`). 발급 seq = `epoch × 2^40 + counter` (ADR-011 §5.1) | 등록 |
| `rg:{evt:E}:waiting` | ZSET | member = `userId`, score = `seq` | 등록·승격·취소 |
| `rg:{evt:E}:active` | ZSET | member = `userId`, score = 기한(ms). ADMITTED 는 `admitDeadline`, ACTIVE 는 `activeUntil` | 승격·수령·나가기 |
| `rg:{evt:E}:admitted_seq` | String | 마지막으로 승격한 seq 의 **최댓값** (I-4 주의문) | 승격 |
| `rg:{evt:E}:u:{userId}` | Hash | `seq`, `state`, `admitDeadline`, `claimedAt`, `activeUntil` | 모든 Lua |
| `rg:{evt:E}:stats` | Hash | 최근 승격 기록으로 계산한 관측 입장 속도(EWMA), 미수령 만료 누계 | 승격 |
| `rg:{evt:E}:promote_budget` | Hash | `credit`(남은 승격 예산, 실수), `at`(마지막 충전 시각 ms, Redis `TIME`) — **스케줄러가 몇 대든 공유하는** 입장 속도 예산 | 승격 |

**TTL**

| 대상 | TTL | 근거 |
|---|---|---|
| WAITING 엔트리 | **개별 TTL 없음** | §11 Q1 — 대기는 수 시간이다. 떠난 사람은 승격 뒤 미수령 60초에서 정리된다 |
| ADMITTED | 60초 [가정값] — `active` 점수와 사용자 Hash 의 `admitDeadline` 으로 표현 | P-7 |
| ACTIVE | 10분 [가정값] — `activeUntil`. 입장 토큰 `exp` 와 같은 값 | P-7, ADR-015 §4 |
| 모든 키의 키 TTL | 회차 `CLOSED` 뒤 24시간 [가정값]. 쓸 때마다 `EXPIRE` 로 다시 건다 | 메모리 회수용 안전망일 뿐 상태 판정에 쓰지 않는다 |

- 상태 판정은 **키 만료가 아니라 저장된 기한과 `TIME` 의 비교**로 한다. 키 만료는 비동기라 판정 시점을 보장하지 않는다.
- Active 인원은 `ZCOUNT active (TIME) +inf` 로 센다. 기한 지난 member 는 세지 않으므로 청소가 늦어도 I-5 는 영향받지 않는다.

---

## 5. Lua 원자성 경계 [확정]

**스크립트 하나 = 판정과 쓰기 한 묶음.** check-then-act 를 Java 와 Redis 왕복으로 쪼개지 않는다 (I-1·I-5 의 "깨지는 조건").

| 스크립트 | 원자적으로 하는 일 | 지키는 불변식 |
|---|---|---|
| `register` | `meta.status = OPEN` 확인 → 인자 epoch 와 `meta.epoch` 비교(작으면 거절, 크면 올리고 `counter` 초기화) → 사용자 Hash 읽기 → 상태 판정 → 살아 있으면 기존 seq 반환, 아니면 `INCR seq`(`< 2^40` 확인) + Hash 쓰기 + `ZADD waiting` | I-1, I-2, I-3 |
| `promote` | `now = TIME` → `ZREMRANGEBYSCORE active -inf now`(청소) → `current = ZCOUNT active now +inf` → 예산 충전 `credit = min(credit + (now − at) × ratePerSec ÷ 1000, ratePerSec × 1초)`, `at = now` → `n = min(target − current, floor(credit), maxBatch)` → `credit −= n` → `ZPOPMIN waiting n` → 각 사용자 Hash 를 `ADMITTED` 로, `ZADD active admitDeadline` → `if maxSeq > admitted_seq then SET` | I-4, I-5, P-10 |
| `claim` | 사용자 Hash 읽기 → §3.4 표대로 판정 → `ADMITTED` 면 `ACTIVE` 로 전이하고 `active` 점수 갱신 → `(seq, claimedAt, activeUntil)` 반환 | I-5, I-7 의 전제 |
| `leave` | 현재 seq = 인자 seq 확인 → `ZREM waiting`/`ZREM active` → `LEFT` | I-5 (슬롯 반납), 규칙 18 |
| `snapshot` (읽기 전용) | `GET admitted_seq`, `GET seq`, `ZCARD waiting`, `ZRANGE waiting 0 999 WITHSCORES`, `ZCOUNT active now +inf`, `HGET stats rate` | — (§5.2) |

- **`promote` 의 n 은 Lua 안에서 계산한다.** 스케줄러 리더 락(ARCHITECTURE §2)은 Redis 왕복을 줄이는 최적화일 뿐이며,
  락 없이 스케줄러 여러 대가 돌아도 상한을 넘지 않아야 한다 (T-7).
- **입장 속도(P-10)도 Lua 안의 공유 예산으로 지킨다.** 스케줄러마다 `ratePerSec × tick` 씩 꺼내면 3대가 같은 초에 돌 때 설정의 3배가
  들어온다 (Active 상한은 지켜져도 속도는 깨진다). 예산은 Redis `TIME` 경과에 비례해서만 차고, 최대 1초치(버스트 상한 [가정값])까지만 쌓인다.
  그래서 임의 구간 `[t, t+Δ]` 의 총 승격 수 ≤ `ratePerSec × (Δ + 1초)` 가 스케줄러 수와 무관하게 성립한다.
- `ZPOPMIN` 은 score(=seq) 순서로 꺼내므로 승격은 FIFO 다. 그래서 `seq ≤ admitted_seq` 는 "승격됐거나, 그 전에 취소·만료됐다" 를 뜻한다 (§3.2 `TURN_REACHED`).
- 스크립트 안의 `TIME` 은 Redis 7 의 기본 효과 복제(effects replication)에서 허용된다. 복제본·AOF 에는 결과 쓰기가 남는다.

### 5.1 서버가 Redis 에 보내는 횟수 (하드웨어 독립 지표)

| 요청 | Redis 왕복 |
|---|---|
| E1 등록 | 1 (`register`) |
| E2 조회, E3 push | **0** |
| E4 수령 | 1 (`claim`) |
| E5 취소 | 1 (`leave`) |
| 스냅샷 | 인스턴스당 1초에 1 [가정값] |
| 승격 | 스케줄러 tick 당 1 |

스냅샷 Lua 는 회차별 키를 읽으므로 스냅샷은 **회차마다** 따로 갱신한다.

**순번 조회의 Redis 도달 TPS = Σ(인스턴스) 그 인스턴스가 갱신하는 회차 수 × 스냅샷 빈도** 다. 조회 요청 수와는 무관하지만
**인스턴스 수와 회차 수에는 비례한다.** 모든 인스턴스가 E 개 회차를 갱신하면 `인스턴스 수 × E × 빈도` 이고, 5대·2회차·1Hz 면 이미 10 TPS 다.

- **갱신 대상은 그 인스턴스가 최근 60초 안에 조회(E2·E3)를 받은 회차뿐이다** [확정]. 조회가 없는 회차는 갱신하지 않는다.
- **전체 갱신 예산** — 스냅샷 Redis 도달을 `B = 10 TPS 미만`(REQUIREMENTS §4 목표)으로 묶는다. 인스턴스는 활성 회차 수 `E_i` 와 인스턴스 수 `I`
  (설정값)로 회차당 빈도를 `f = min(1Hz, B ÷ (I × E_i))` 로 낮춘다 [가정값]. 빈도가 낮아지면 위치 갱신과 `TURN_REACHED` 인지가 늦어지므로
  §6.1 의 `snapshotPeriod` 에 `1 ÷ f` 를 쓰고 `maxPoll` 을 함께 줄인다 (설정 검증이 같은 식으로 확인한다).
- `1 ÷ f` 가 미수령 기한을 지킬 수 없을 만큼 커지면(예: 5초 초과 [가정값]) 인스턴스별 갱신을 버리고, 스케줄러 리더가 회차당 1회 만든 스냅샷을
  Pub/Sub 로 뿌리는 방식으로 바꾼다 — 이때 Redis 도달은 `회차 수 × 빈도` 로 인스턴스 수와 무관해진다. **후속 검토**이며 이 계약은 구현하지 않는다.
- REQUIREMENTS §4 의 트래픽 모델은 **판매 회차 하나**다. "10 TPS 미만" 은 회차 하나·인스턴스 9대 이하에서 1Hz 그대로 성립하고, 그 밖에서는 위 예산으로
  빈도를 낮춰 성립시킨다.
- 측정 범위: `railgate.queue.redis.calls{script="snapshot"}` 의 초당 합(모든 인스턴스·모든 회차)이 "순번 조회의 Redis 도달 TPS" 다.
  보조 지표는 `Redis 왕복 수 ÷ 조회 요청 수` 이며 0 에 수렴해야 한다 (규칙: 절대 TPS 대신 비율 지표).

### 5.2 위치 계산 (인스턴스 로컬)

스냅샷 `S = { admittedSeq, lastSeq, waitingCount, head[≤1000], activeCount, rate, version, fetchedAt }` 로 계산한다.

**epoch 보정** — seq 는 epoch 가 바뀌면 2^40 단위로 건너뛴다 (ADR-011 §5.1). 아래 식의 뺄셈은 seq 를 그대로 쓰지 않고
밀도 계산용 연속 번호 `idx(seq) = epochOffset(epoch(seq)) + counter(seq)` 로 바꿔서 한다. `epochOffset` 은 봉인 때 직전 epoch 의
마지막 counter 를 누적해 `meta` 에 기록한 값이다. 비교(`≤`)는 seq 그대로 해도 같다. 복구 직후에는 잃은 발급 때문에 `idx` 가 겹칠 수 있으나
ESTIMATED 추정치에만 영향이 있다.

- `seq ≤ admittedSeq` → `TURN_REACHED`, `ahead = 0`.
- `seq ≤ head 의 마지막 score` → `head` 에서 이분 탐색한 위치 = **`EXACT`** 인 `ahead`.
- `seq > lastSeq` (스냅샷보다 늦게 등록 — 등록 직후와 **빈 대기열의 첫 등록**이 여기에 해당) → `ahead = waitingCount + (seq − lastSeq − 1)` = **`ESTIMATED`**.
  스냅샷의 대기자는 모두 앞이고, 스냅샷 뒤 `seq` 전까지 등록한 사람은 전부 살아 있다고 본다. 나눗셈이 없어 빈 스냅샷(`lastSeq = admittedSeq = 0`)에서도 정의된다.
- 그 밖(`admittedSeq < seq ≤ lastSeq`) → `ahead = (seq − admittedSeq − 1) × waitingCount ÷ (lastSeq − admittedSeq)` = **`ESTIMATED`**.
  이 구간에서는 분모 ≥ `seq − admittedSeq` ≥ 1 이다. 취소로 생긴 구멍을 "남은 구간의 평균 밀도"로 보정한다. 앞쪽 1,000명 밖에서는 구멍 분포를 모르므로 정확한 값을 주지 않는다 (FR-1.4).
- 분기 순서는 위에서 아래다. E1 응답의 `position` 도 같은 규칙으로 계산한다.
- `estimatedWaitSeconds = ahead ÷ rate` (rate = 최근 60초 승격 인원의 EWMA, 0 이면 `meta.ratePerSec`).
- 떠났지만 취소하지 않은 사람(유령)은 `waitingCount` 에 남아 `ahead` 를 부풀린다. 실제 값도 같은 사람을 세므로 EXACT 구간에서도 같다.
  유령 비율은 "승격 → 미수령 만료" 누계로 관측한다 (§10 메트릭).

---

## 6. 폴링 분산과 재접속 분산 [확정]

### 6.1 폴링 — 서버가 다음 조회 시점을 정한다

```
base        = clamp(estimatedWaitSeconds × 0.05 초, 2초, 40초)              [가정값]
pollAfterMs = min(base × U(0.8, 1.2), maxPoll)                               [가정값 ±20%]
maxPoll     = admitWindow − snapshotPeriod − margin = 60 − 1 − 14 = 45초     [가정값]
TURN_REACHED → 0,   stale → min(max(pollAfterMs, 5초), maxPoll)
```

- **최대 조회 간격은 미수령 기한(ADMITTED 60초)에 묶인다.** 앞사람들의 대량 취소로 예상보다 일찍 승격돼도, 서버가 지정한 간격을 지킨
  사용자는 `maxPoll + 스냅샷 주기 + 요청 지연(margin)` 안에 `TURN_REACHED` 를 본다. 이 합이 `admitWindow` 를 넘지 않는 것을
  **설정 검증으로 강제한다** (기동 시 위반이면 실패). `admitWindow` 를 줄이면 `maxPoll` 도 같이 줄어든다.

- 다음 조회 간격은 **200 본문의 `pollAfterMs`** 로 준다. `Retry-After` 는 429·503 에만 쓴다 — 200 의 `Retry-After` 는 HTTP 의미가 아니어서
  프록시·클라이언트 라이브러리가 해석을 보장하지 않는다.
- jitter 는 **서버가 적용해서** 준다. 클라이언트마다 난수 구현이 달라도 분포가 같다.
- 클라이언트가 `pollAfterMs` 보다 일찍 와도 거절하지 않는다. E2 는 Redis 를 쓰지 않으므로 이른 조회의 비용은 앱 CPU 뿐이다 (§8).
- 규모 감각 [가정값]: 100만 명 중 대부분은 평균 40초 간격이라 E2 는 약 2.5만 TPS, 입장 2분 이내(약 6,600명)는 2초 간격이라 약 3,300 TPS.
  전부 Redis 0회다.

### 6.2 SSE — 전송 빈도와 재접속

| 상황 | 동작 |
|---|---|
| 정상 전송 | 스냅샷이 바뀔 때 계산하되, 연결마다 **직전 전송 후 `pollAfterMs` 가 지났을 때만** 보낸다. 먼 사용자는 약 40초에 한 번, 가까운 사용자는 2초마다. **`TURN_REACHED` 로 바뀌면 간격과 무관하게 즉시 보낸다** |
| 연결 시 `retry:` | `3초 + U(0, min(30초, base))` [가정값] — 연결마다 다르다 |
| 계획된 종료(배포·축소) | 연결마다 `retry: U(0, 30초)` 를 담은 `event: reconnect` 를 보내고 닫는다. 끊긴 연결이 한 시점에 몰리지 않는다 |
| 예기치 않은 단절(인스턴스 죽음) | 서버가 `retry:` 를 새로 보낼 수 없으므로 **클라이언트가** 첫 재접속을 `U(0, 30초)` 뒤에 한다. 연속 실패는 지수 백오프(최대 60초)에 full jitter |
| 재접속 실패·SSE 거절 | 마지막 `pollAfterMs` 를 따라 E2 폴링으로 폴백한다 (FR-1.5, FRONTEND §4) |
| 인스턴스 SSE 연결 상한 도달 | 503 `QUEUE_UNAVAILABLE` + `Retry-After: U(5, 30)` → 클라이언트는 폴링으로 폴백 |
| **연결 후 Redis 장애** (스냅샷 나이 ≤ 10초) | `stale: true` 인 `position` 이벤트를 계속 보낸다 |
| **연결 후 Redis 장애** (스냅샷 나이 > 10초) | 이미 200 으로 스트리밍 중이라 상태 코드·`Retry-After` 를 바꿀 수 없다. 대신 `retry: <ms>` 와 `event: unavailable`, `data: {"code":"QUEUE_UNAVAILABLE","retryAfterMs":<ms>}` 를 보내고 **연결을 닫는다**. `<ms>` = `U(5, 30)초`, 연결마다 다르다. 클라이언트는 `retryAfterMs` 뒤에 재연결하고, 재연결이 503 이면 그 `Retry-After` 를 따른다 |

- 재접속이 몰려도 Redis 에는 영향이 없다 (E3 은 Redis 0회). 몰림이 위협하는 것은 queue-service 의 연결 수락과 TLS 핸드셰이크다.

---

## 7. 토큰 수령 응답 유실과 재수령 [확정]

### 7.1 규칙

- 첫 수령에서 Lua 가 `claimedAt` 을 저장한다. 재수령은 **저장된 `claimedAt` 과 seq 로 같은 claim 을 만들어 다시 서명**한다.
- HS256 서명은 결정적이므로 **헤더·claim 직렬화 바이트가 같으면 토큰 바이트가 같다.** 구현은 claim 순서와 숫자 표현을 고정한다.
- 응답 본문(`eventId`, `admissionToken`, `expiresAt`)도 바이트까지 같다.
- `exp` 는 첫 수령 기준이다. **재수령으로 수명이 늘지 않는다.**
- `activeUntil` 이 지나면 재수령도 409 `ADMISSION_EXPIRED` 다.

### 7.2 바이트가 달라지는 경우 (허용)

| 경우 | 결과 |
|---|---|
| 서명키 교체 뒤 재수령 | 새 키로 서명한 다른 바이트. claim 은 같고 둘 다 유효 (검증기가 두 키를 받는 교체 기간 동안) |
| Redis 장애로 `claimedAt` 이 유실된 뒤 재수령 (ADR-011 §5) | 다시 `ADMITTED`→`ACTIVE` 로 처리되면 새 `claimedAt`. 옛 토큰은 자기 `exp` 까지 유효 |

### 7.3 `Idempotency-Key` 를 요구하지 않는 이유 (규칙 14 의 예외)

규칙 14 는 "상태를 바꾸는 POST 는 멱등키 필수" 다. E1·E4 는 **`(userId, eventId)` 가 자연 멱등키**라 같은 사용자의 반복 요청이
같은 결과로 수렴한다 (I-2 와 같은 논리). 클라이언트 키를 따로 받으면 키마다 다른 결과가 생길 여지만 늘고, 키 저장소(MySQL)는
queue-service 의 경로에 둘 수 없다 (절대 규칙 3). 이 예외는 [ADR-003](adr/ADR-003-queue-position-and-ticket.md) §6 에 적었다.

---

## 8. 요청 제한 [확정]

자세한 근거와 "이번에 막지 않는 것" 은 [ADR-017](adr/ADR-017-queue-rate-limit-and-macro-scope.md).

| 층 | 대상 | 기준 | 한도 [가정값] | 초과 시 |
|---|---|---|---|---|
| Nginx | `/api/queue/**` | 클라이언트 IP | 200 r/s, burst 1,000 / 동시 연결 1,000 | 429 `RATE_LIMITED` + `Retry-After` |
| queue-service 인스턴스 로컬 | E1 | 사용자 | 1 r/s, burst 3 | 429 `RATE_LIMITED` + `Retry-After` |
| 〃 | E4 | 사용자 | 2 r/s, burst 5 | 〃 |
| 〃 | E5 | 사용자 | 1 r/s, burst 3 | 〃 |
| 〃 | E3 | 사용자 | 동시 SSE 2개 | 429 → 폴링 |
| — | E2 | 제한 없음 | — | Redis 0회라 비싸지 않다 |

- 사용자 제한은 **Redis 를 쓰지 않는다** (인스턴스 로컬 버킷, 크기 상한·접근 후 만료). 인스턴스가 N 대면 실효 한도는 최대 N 배다. 받아들인다.
- IP 한도는 **홍수만 막는 높은 값**이다. 통신사 NAT·학교·회사 망은 한 IP 뒤에 수천 명이 있을 수 있다.
- `Retry-After` 는 초 단위 정수이며 jitter 를 넣는다 (`ceil(대기 필요 시간 × U(1, 1.5))`).
- 429 는 오류율·ERROR 로그에 넣지 않는다 (규칙 22).

---

## 9. Redis 장애 — fail-closed [확정]

자세한 근거와 복구 절차는 [ADR-011](adr/ADR-011-redis-fail-closed.md).

| 경로 | Redis 장애 중 | 근거 |
|---|---|---|
| E1 등록 | 503 `QUEUE_UNAVAILABLE` + `Retry-After: U(5, 15)`. **Redis 재시작·페일오버 뒤에는 epoch 를 올려 배포할 때까지 계속 503** (ADR-011 §5.3) | 순번을 Redis 밖에서 발급하면 I-1·I-3 을 지킬 수 없다. 유실된 발급 수를 확인할 수 없으면 재사용을 막을 수 없다 |
| E4 수령 | 503 `QUEUE_UNAVAILABLE` + `Retry-After` — **Lua 성공 없이는 토큰을 절대 만들지 않는다** | I-5·I-7. fail-open 이면 전원 입장 → MySQL 붕괴 |
| E5 취소 | 503 `QUEUE_UNAVAILABLE` + `Retry-After` | 상태를 바꿀 수 없다 |
| E2·E3 조회 | 스냅샷 나이 ≤ 10초 [가정값] 이면 200 + `stale: true`, 그보다 오래되면 503 `QUEUE_UNAVAILABLE`. **이미 열린 SSE 는 `event: unavailable` 후 종료** (§6.2) | 오래된 위치를 보여 주는 것은 해롭지 않다. 너무 오래되면 거짓이다 |
| 승격 스케줄러 | 멈춘다 | 승격 = 입장 허용이다 |
| **이미 입장한 사용자의 좌석 선점** | **영향 없음** — 입장 토큰은 서명만으로 검증된다 | I-20, NFR-4, ADR-015 §4 |

- Redis 명령 타임아웃은 200ms [가정값]. 타임아웃·연결 실패는 전부 503 이며 오류율·ERROR 에 포함한다 (규칙 21 의 5xx).
- 상태를 바꾸는 Lua 가 타임아웃으로 끝나면 **실행됐는지 알 수 없다.** E1·E4·E5 가 전부 자연 멱등이라 클라이언트가 같은 요청을 다시 보내면 수렴한다.

---

## 10. 오류 응답과 관측

### 10.1 오류 코드 [확정]

본문은 규칙 24 의 `{ code, message, traceId }` 이며 `traceId` = `X-Trace-Id`. 이 계약에는 **재생 대상 응답이 없다**
(저장된 응답을 돌려주는 경로가 없고, E4 의 같은 바이트는 재계산으로 만든다). `message` 는 코드마다 고정 문구다.

| 상태 | `code` | 언제 | 오류율 |
|---|---|---|---|
| 400 | `INVALID_REQUEST` | 경로 변수 형식, E1 에 본문 | 미포함 |
| 401 | `AUTHENTICATION_REQUIRED` + `WWW-Authenticate: Bearer` | E1·E4·E5 액세스 토큰 문제 (ADR-015 §3) | 미포함 |
| 401 | `QUEUE_TICKET_INVALID` + `WWW-Authenticate: Queue-Ticket` | 대기표 없음·중복 헤더·서명·형식·용도·만료 | 미포함 |
| 403 | `QUEUE_TICKET_USER_MISMATCH` | E5 에서 대기표 `sub` ≠ 액세스 토큰 `sub` | 미포함 |
| 403 | `QUEUE_TICKET_SCOPE_MISMATCH` | 대기표 `evt` ≠ 경로 `eventId`, 또는 E5 의 경로 `seq` ≠ 대기표 `seq` | 미포함 |
| 404 | `QUEUE_EVENT_NOT_FOUND` | `meta` 없음 | 미포함 |
| 409 | `QUEUE_NOT_OPEN` / `QUEUE_CLOSED` | E1 에서 `meta.status` 가 `SCHEDULED` / `CLOSED` | 미포함 |
| 409 | `QUEUE_TURN_NOT_REACHED` | E4, 아직 `WAITING` | 미포함 |
| 409 | `ADMISSION_EXPIRED` | E4, 기한 지난 `ADMITTED`·`ACTIVE` | 미포함 |
| 409 | `QUEUE_ENTRY_NOT_FOUND` | E4, 엔트리 없음·`LEFT` | 미포함 |
| 429 | `RATE_LIMITED` + `Retry-After` | §8 | 미포함 |
| 503 | `QUEUE_UNAVAILABLE` + `Retry-After` | §9, SSE 상한 | **포함** |

401(자격 증명이 없거나 믿을 수 없음)과 403(유효하지만 이 요청에 쓸 수 없음)의 기준은 ADR-015 §5 를 따른다.

### 10.2 대기표 형식 [확정 — ADR-003 §4]

| 항목 | 값 |
|---|---|
| 전달 | `Queue-Ticket: <token>` 헤더. 쿼리 문자열·쿠키로 받지 않는다 |
| 형식 | JWS, `alg=HS256` 만, `typ: "queue-ticket+jwt"` |
| claim | `iss="railgate-queue"`, `aud="railgate-queue"`, `sub`(사용자 id), `evt`(회차 id), `seq`(양수 `long` 10진 문자열), `iat`, `exp`, `jti`, `token_use="queue_ticket"` |
| 수명 | 12시간 [가정값] — 최장 대기보다 길게 |
| 서명키 | **대기표 전용 키 `K_ticket`**. `K_access`·`K_admission` 과 달라야 한다 (기동 시 같으면 실패) |
| 검증자 | queue-service 만. reservation-service 는 대기표를 받지 않는다 |

### 10.3 로그·메트릭 [확정]

- 로그에 대기표·입장 토큰·액세스 토큰 원문을 남기지 않는다 (규칙 34). MDC 에 `traceId`, `userId`, `eventId`, `seq`.
- 메트릭 (규칙 35):

| 메트릭 | 용도 |
|---|---|
| `railgate.queue.http.responses{endpoint, status, code}` | 응답 분류. 409·429 는 오류율 밖 |
| `railgate.queue.redis.calls{script}` | §5.1 의 Redis 왕복 ÷ 조회 요청 비율 |
| `railgate.queue.snapshot.age` | 스냅샷 나이, `stale` 판정 근거 |
| `railgate.queue.active.count`, `railgate.queue.waiting.count` | I-5 관측, 대기 규모 |
| `railgate.queue.admission.unclaimed_expired` | 승격 뒤 미수령 만료 수. 승격 수로 나눈 값이 유령 비율 r — 입장 속도가 병목이면 실사용자 처리량이 `1 − r` 배가 된다 (ADR-003 §3, §11 Q1 의 비용) |
| `railgate.queue.admission.left_with_token` | 토큰을 받은 뒤 나간 수 = 상한 초과 가능 폭 (§11 Q4 의 비용) |
| `railgate.queue.sse.connections`, `railgate.queue.sse.reconnects` | 재접속 분산 확인 |
| `railgate.queue.rate_limited{layer, endpoint}` | 요청 제한 오탐 감시 |

---

## 11. 결정 기록 (Q1~Q8, 2026-12-23 모두 권장안 채택)

각 결정은 대안·근거·포기하는 것을 적는다. ADR 로 뺀 것은 링크만 둔다.

| # | 결정 | 상세 |
|---|---|---|
| Q1 | 대기 중 엔트리는 개별 TTL 없음. 정리는 승격 뒤 미수령 60초 | [ADR-003](adr/ADR-003-queue-position-and-ticket.md) §3 |
| Q2 | 서명된 대기표 + 인스턴스 로컬 스냅샷으로 위치 계산, 앞쪽 1,000명만 EXACT | [ADR-003](adr/ADR-003-queue-position-and-ticket.md) §4 |
| Q3 | 재수령은 같은 바이트의 토큰, `exp` 불변, 멱등키 대신 자연 멱등 | 아래 §11.1 |
| Q4 | "나가기" 로 Active 슬롯 즉시 반납, 발급된 토큰은 만료까지 유효 | 아래 §11.2 |
| Q5 | 서버 지정 `pollAfterMs` (2~45초, ±20%, 미수령 기한에 연동), SSE 재접속 0~30초 분산 | [ADR-003](adr/ADR-003-queue-position-and-ticket.md) §5 |
| Q6 | 사용자별 로컬 제한 + 높은 IP 홍수 한도. 다계정·봇 탐지·CAPTCHA 는 범위 밖 | [ADR-017](adr/ADR-017-queue-rate-limit-and-macro-scope.md) |
| Q7 | 오픈 순간에도 엄격한 선착순 | [ADR-017](adr/ADR-017-queue-rate-limit-and-macro-scope.md) §5 |
| Q8 | Redis 장애 시 등록·수령 503, 조회는 10초 이내 스냅샷만 | [ADR-011](adr/ADR-011-redis-fail-closed.md) |
| Q9 | 수령 시점의 로그인 만료: 입장 임박 신호로 미리 확보, 수령 기한 60초 유지 (2026-12-23 추가) | 아래 §11.3 |

### 11.1 Q3 — 토큰 수령 응답 유실

| | 대안 | 판정 |
|---|---|---|
| **A** | **`claimedAt` 만 저장하고 재요청마다 같은 입력으로 재서명 → 같은 바이트** | **선택** |
| B | 재요청마다 새 토큰(새 `jti`·`iat`) 발급 | 기각 — 같은 사용자에게 동시에 유효한 토큰이 여러 개 생기고, `exp` 를 새로 잡으면 재수령으로 수명을 늘릴 수 있다 |
| C | 첫 토큰 원문을 Redis 에 저장하고 돌려준다 | 기각 — 결과는 A 와 같은데 토큰 원문이 저장소에 남는다 (규칙 34 의 정신) |
| D | 수령은 한 번만 | 기각 — 응답이 유실되면 차례가 온 사용자가 입장하지 못한다 |

- **근거** — 응답 유실은 수 시간 기다린 사용자에게 가장 비싼 실패다. 같은 바이트는 클라이언트가 어떤 응답을 받았든 결과가 같다는
  가장 강한 보장이고, 저장하는 것은 시각 하나뿐이다. `(userId, eventId)` 가 자연 멱등키라 클라이언트 멱등키가 필요 없다 (§7.3).
- **포기하는 것** — 규칙 14 에 예외가 하나 생긴다. 키 교체·Redis 데이터 유실 때는 바이트가 달라진다 (§7.2). claim 직렬화를
  고정해야 하므로 JWT 라이브러리의 기본 직렬화를 그대로 믿을 수 없다 (구현에서 테스트로 고정).

### 11.2 Q4 — Active 슬롯 조기 반납

| | 대안 | 판정 |
|---|---|---|
| A | 반납 없음. 슬롯은 `activeUntil` 까지 묶인다 | 기각 — 예매를 마치거나 떠난 사용자의 슬롯이 최대 10분 빈다. 입장 속도가 그만큼 준다 |
| **B** | **E5 "나가기" 로 Active Set 에서 즉시 제거. 토큰은 `exp` 까지 유효** | **선택** |
| C | 나가기 + reservation-service 가 blocklist 조회 | 기각 — 선점 경로가 Redis 를 읽게 되어 Redis 장애 시 fail-closed 면 I-20·NFR-4 를 깨고, fail-open 이면 blocklist 가 무의미하다 |

- **근거** — 슬롯 회전이 대기 시간을 직접 줄인다. 나가는 사용자는 대부분 정말 끝난 사람이고, 나간 뒤 토큰을 계속 써도 얻는 것은
  "이미 가진 입장 권한" 뿐이다. 1인 4석 상한(I-12)과 토큰 수명 10분이 피해를 묶는다.
- **포기하는 것 — I-5 의 대상이 좁아진다.** I-5 가 보장하는 것은 **Active Set 크기(ADMITTED + ACTIVE) ≤ target** 이다.
  **실제 입장 토큰 보유자 수는 target + (최근 10분간 토큰을 받고 나간 수)까지 늘 수 있다.** 이 폭을
  `railgate.queue.admission.left_with_token` 으로 관측한다. INVARIANTS I-5 문구를 이에 맞게 고치는 것은 후속 문서 작업이다 (§13).
- 결제 완료 시 자동 반납은 reservation-service → queue-service 의 비동기 이벤트가 필요하다 (Phase 4, Kafka). 지금은 클라이언트가
  예매 완료 화면에서 E5 를 부른다.

---

### 11.3 Q9 — 수령 시점의 액세스 토큰 만료

**문제** — 대기 조회(E2·E3)는 대기표만 쓰지만 수령(E4)은 액세스 토큰이 필요하다. 액세스 토큰 최대 수명은 30분이고
(`AccessTokenProperties.maxLifetime`, ADR-015 §3), 대기는 수 시간이다. 대기 중 받은 토큰은 차례가 올 때쯤 거의 확실히 만료돼 있다.
수령 기한 60초 안에 처음 이 사실을 알면 사용자는 60초 안에 다시 로그인해야 한다.

**현재 인증 구현 (2026-12-23 확인)** — 액세스 토큰 **검증만** 있다 (reservation-service, Task 2J-B). 로그인·토큰 발급 엔드포인트,
사용자 테이블, 리프레시 토큰은 **없다** (ADR-015 §6 D-A1 결정 대기). queue-service 에는 액세스 토큰 검증도 아직 없다.
그래서 이 계약은 대기열 쪽 신호와 클라이언트 규칙만 정하고, 토큰을 새로 받는 수단은 D-A1 에 요구사항으로 넘긴다.

| | 대안 | 판정 |
|---|---|---|
| **A** | **입장 임박 신호(`admissionSoon`)로 차례 전에 액세스 토큰을 확보하게 하고, 수령 기한 60초는 유지** | **선택** |
| B | 수령 기한을 3~5분으로 늘린다 | 기각 — 떠난 사람(유령)도 그만큼 슬롯을 점유한다. 유령 하나의 비용이 3~5배가 되어 입장 속도가 준다 (ADR-003 §3) |
| C | 대기표만으로 수령 (액세스 토큰 불필요) | 기각 — 대기표는 조회 전용이라 유출을 허용했다 (ADR-003 §4). 수령까지 열면 유출된 대기표로 남이 수령해 피해자의 10분이 흘러간다. 선점에는 어차피 액세스 토큰이 필요하다 |
| D | 대기 중에도 액세스 토큰을 계속 갱신 | 기각 — 5시간 동안 30분마다 갱신이 필요하고, 갱신 수단(D-A1)이 없다 |

**클라이언트 규칙 [확정]** — `admissionSoon = true` 를 받으면

1. 보유한 액세스 토큰의 `exp` 가 `지금 + estimatedWaitSeconds + 60초 + 여유 60초` 보다 이르면 **새 액세스 토큰을 확보한다**
   (D-A1 이 제공하는 수단: 리프레시든 재로그인이든).
2. 확보할 수 없으면 즉시 "곧 입장합니다. 다시 로그인해 주세요" 를 안내한다. 예상 대기가 10분이면 60초가 아니라 **약 10분의 여유**가 생긴다.
3. 재로그인은 순번을 잃지 않는다. 엔트리는 `(userId, eventId)` 에 묶여 있으므로 같은 계정이면 대기표와 seq 가 그대로다 (P-9).
4. 그래도 기한을 놓치면 409 `ADMISSION_EXPIRED` → 재등록은 맨 뒤 (P-8).

E4 가 401 `AUTHENTICATION_REQUIRED` 를 받아도 엔트리 상태는 바뀌지 않는다. 기한 안에 다시 로그인해 E4 를 부르면 수령된다.

**D-A1 에 넘기는 요구사항** — ① 대기 중인 사용자가 **몇 분 안에** 새 액세스 토큰을 받을 수 있어야 한다. ② 새 토큰의 `sub` 는
같은 사용자여야 한다 (순번 유지의 전제). 리프레시 토큰을 도입한다면 수명은 최장 대기(약 5시간) + 여유보다 길어야 한다.
리프레시 토큰이 없으면 1번은 재로그인 안내로만 동작한다.

**근거** — 문제는 "만료된다" 가 아니라 "만료를 60초 남기고 처음 안다" 다. 입장이 가까워졌다는 정보는 서버가 이미 갖고 있으므로
(예상 대기) 그것을 신호로 주면 기한을 늘리지 않고도 여유를 앞당길 수 있다. 10분은 액세스 토큰 수명(30분)보다 짧으므로, 신호를 받고
새로 받은 토큰은 수령 시점까지 유효하다.

**포기하는 것**

- 예상 대기가 틀리면(대량 취소) 신호가 늦어 여유가 줄어든다. 최대 폴링 45초(§6.1)가 하한을 보장할 뿐이다.
- 브라우저를 닫아 둔 사용자에게는 신호가 닿지 않는다. 이들은 기한을 놓치고 유령처럼 정리된다.
- D-A1 이 정해지기 전까지 자동 갱신은 없고 재로그인 안내만 있다.

---

## 12. 테스트 시나리오 (구현 Task 의 인수 기준)

동시성 테스트는 `CountDownLatch` 로 동시 출발시키고(규칙 25), Redis 는 Testcontainers 를 쓴다(규칙 26). 새 동시성 방어마다
**순진한 구현(Lua 를 Java 왕복으로 쪼갠 것)으로 먼저 실패시킨 기록**을 남긴다(규칙 27).

### I-1·I-2 — 사용자당 유효 엔트리 하나, 재등록은 기존 순번

| # | 시나리오 | 기대 |
|---|---|---|
| Q-1 | (T-1) 같은 사용자가 E1 을 100번 동시 호출 | `seq` 카운터 +1, 100개 응답의 seq 동일, 201 하나·200 99개, `waiting` member 1개 |
| Q-2 | 순차 재요청 10회 | seq 불변, 매번 유효한 대기표 |
| Q-3 | ADMITTED·ACTIVE 중 E1 | 같은 seq, `state` 가 현재 상태, 새 seq 없음 |
| Q-4 | EXPIRED·LEFT 뒤 E1 | 새 seq (> 이전 seq), `requeued: true` |
| Q-5 | 순진한 구현(HGET 과 INCR 을 따로) 으로 Q-1 | **실패 기록** — seq 중복 발급 재현 |

### I-3 — 순번 단조 증가, 재사용 없음

| # | 시나리오 | 기대 |
|---|---|---|
| Q-6 | (epoch 0) 서로 다른 사용자 10,000명 동시 등록 | seq 집합 크기 = 10,000, 최댓값 = 10,000 |
| Q-7 | 50,100개 발급 후 counter 가 100 인 시점의 데이터로 Redis 복원 (**어떤 가정 보정폭보다 큰 유실**) | epoch 를 올리기 전: E1 전부 503, 새 seq 0개. 올린 뒤: 새 seq 의 최솟값 > 복원 전 발급된 50,100개 대기표의 모든 seq |
| Q-7b | Redis 재시작만 하고 데이터는 온전 (`run_id` 만 바뀜) | 등록 503 유지 — 온전함을 확인할 수 없으므로 epoch 를 올릴 때까지 열지 않는다 |
| Q-7c | 새 epoch 배포 중 옛 epoch 설정으로 뜬 인스턴스가 E1 | Lua 거절 (옛 epoch 로 발급 0) |
| Q-7d | 테스트용으로 counter 상한을 작게 설정하고 상한까지 발급 | 상한 다음 등록 거절, epoch 범위를 넘는 seq 0개 |

### I-4 — `admitted_seq` 감소 없음

| # | 시나리오 | 기대 |
|---|---|---|
| Q-8 | 스케줄러 3대 락 없이 30초 동시 실행, 100ms 마다 샘플링 | 감소 구간 0 |
| Q-8b | (P-10) 스케줄러 3대 락 없이 30초, 여유 슬롯 충분 | 총 승격 수 ≤ `ratePerSec × 31`. 순진한 구현(스케줄러마다 `ratePerSec × tick`)은 약 3배 — **실패 기록** |
| Q-9 | 승격 직전에 앞쪽 사용자 다수가 E5 로 취소 | `admitted_seq` = 실제로 꺼낸 seq 의 최댓값 (인원 수가 아님) |

### I-5 — Active Set 크기 ≤ target

| # | 시나리오 | 기대 |
|---|---|---|
| Q-10 | (T-7) 스케줄러 3대 락 없이 30초 + 수령·나가기·만료 혼합, 100ms 샘플링 | `ZCOUNT active now +inf` 최댓값 ≤ target |
| Q-11 | 순진한 구현(ZCOUNT 를 Java 에서 읽고 n 을 넘김)으로 Q-10 | **실패 기록** — target 초과 재현 |
| Q-12 | ADMITTED 사용자가 60초 동안 수령하지 않음 | 60초 뒤 슬롯이 다음 승격에 쓰인다, E4 는 409 `ADMISSION_EXPIRED`, `unclaimed_expired` +1 |
| Q-13 | ACTIVE 사용자가 E5 | 다음 tick 에 슬롯 재사용, 기존 입장 토큰으로 선점은 여전히 성공(§11.2), `left_with_token` +1 |

### I-6 — 입장 토큰은 `(userId, eventId)` 에 묶인다

| # | 시나리오 | 기대 |
|---|---|---|
| Q-14 | E4 로 받은 토큰을 ADR-015 검증기로 검증 | `sub` = 액세스 토큰 사용자, `evt` = 경로 회차, `exp` = `activeUntil` |
| Q-15 | 사용자 A 의 대기표로 사용자 B 가 E5 | 403 `QUEUE_TICKET_USER_MISMATCH`, 상태 불변 |
| Q-16 | 회차 E1 의 대기표로 회차 E2 조회 | 403 `QUEUE_TICKET_SCOPE_MISMATCH` |
| Q-17 | 대기표를 `Admission-Token` 자리에, 입장 토큰을 `Queue-Ticket` 자리에 | 각각 401 (키·`typ`·`token_use`·`aud` 가 다르다) |

### I-7 — 입장 권한 없이는 좌석 API 불가 (발급 측)

| # | 시나리오 | 기대 |
|---|---|---|
| Q-18 | WAITING 사용자가 E4 | 409 `QUEUE_TURN_NOT_REACHED`, 토큰 없음 |
| Q-19 | E4 처리 중 Redis 중단(Lua 실패·타임아웃 주입) | 503, **토큰이 응답에 없다** |
| Q-20 | 응답 유실을 흉내 내 E4 재호출 | 200, 본문 바이트 동일, `exp` 불변 |
| Q-21 | 같은 사용자 E4 50번 동시 호출 (ADMITTED 상태에서) | 전이 1회, 50개 응답 바이트 동일 |
| Q-22 | `activeUntil` 경과 후 E4 | 409 `ADMISSION_EXPIRED` |

### I-20 — Redis 장애에서도 초과 예매 없음, 입장한 사용자는 계속

| # | 시나리오 | 기대 |
|---|---|---|
| Q-23 | (T-8) Redis 10초 pause 중 | E1·E4·E5 503 + `Retry-After`, 승격 0, **이미 받은 입장 토큰으로 선점은 정상** |
| Q-24 | pause 0~10초 구간의 E2 | `stale: true` 200, 10초 넘으면 503 |

### 폴링·재접속 분산

| # | 시나리오 | 기대 |
|---|---|---|
| Q-25 | E2 10,000회 | Redis 명령 증가분 = 그 기간의 스냅샷 횟수뿐 (조회당 0) |
| Q-25b | 인스턴스 5대가 회차 2개를 모두 조회받는 상태 30초 | `snapshot` 호출 합 < 10 TPS (회차당 빈도가 예산으로 낮아짐), `maxPoll` 이 낮아진 빈도에 맞춰 줄어 Q-34 가 여전히 성립 |
| Q-25c | 한 인스턴스가 60초 동안 조회를 받지 않은 회차 | 그 회차 스냅샷 갱신 0 |
| Q-26 | 예상 대기 시간을 바꿔 가며 `pollAfterMs` 표본 1,000개 | 전부 [1.6초, 45초], TURN_REACHED 는 0, 상한에 걸리지 않는 구간의 평균이 base 의 ±5% 이내 |
| Q-34 | 서버 지정 간격을 정확히 지키는 클라이언트가 `ahead` 큰 상태에서 앞사람 대량 취소로 즉시 승격 | 다음 조회에서 `TURN_REACHED`, 승격 후 60초 안에 수령 성공 |
| Q-35 | `maxPoll + snapshotPeriod + margin > admitWindow` 설정으로 기동 | 기동 실패 |
| Q-36 | 빈 대기열의 첫 등록, 스냅샷 갱신 전 E1·E2 | 0 나눗셈 없음, `ahead = 0`, `ESTIMATED` |
| Q-37 | 스냅샷 이후 등록한 사용자(`seq > lastSeq`) E2 | `ahead = waitingCount + (seq − lastSeq − 1)` |
| Q-38 | SSE 연결 중 Redis 를 15초 pause | 10초까지 `stale: true` 이벤트, 이후 `event: unavailable` + `retryAfterMs` ∈ [5초, 30초] 후 연결 종료, 클라이언트는 그 뒤 재연결 |
| Q-27 | SSE 1,000연결에 계획된 종료 | 재접속 시각이 30초에 걸쳐 퍼지고 어떤 1초 구간도 전체의 10% 를 넘지 않는다 [가정값] |
| Q-28 | SSE 상한 도달 | 503 + `Retry-After`, 클라이언트 폴링 전환 (FRONTEND 테스트) |

### 요청 제한·매크로

| # | 시나리오 | 기대 |
|---|---|---|
| Q-29 | 한 사용자가 E1 을 초당 20회 | 한도 초과분 429 `RATE_LIMITED` + `Retry-After`, seq 는 그래도 1개 |
| Q-30 | 같은 IP 뒤 서로 다른 사용자 500명이 정상 간격으로 등록·조회 | 429 0건 (공유 IP 오탐 없음) |
| Q-31 | 429·409 대량 발생 | 서버 오류율 불변, ERROR 로그 0 |

### 기타

| # | 시나리오 | 기대 |
|---|---|---|
| Q-32 | E5 의 늦은 요청: 옛 seq 로 DELETE 했는데 이미 재등록해 새 seq | 204, 새 엔트리 불변 (규칙 18) |
| Q-33 | 로그 전체에서 토큰·대기표 원문 검색 | 0건 |

### 수령 시점 로그인 만료 (Q9)

| # | 시나리오 | 기대 |
|---|---|---|
| Q-39 | `estimatedWaitSeconds` 가 601초 → 600초로 바뀔 때 E2·E3 | `admissionSoon` 이 `false` → `true`. `TURN_REACHED` 면 항상 `true` |
| Q-40 | ADMITTED 사용자가 만료된 액세스 토큰으로 E4, 기한 안에 새 토큰으로 다시 E4 | 첫 요청 401, 상태 불변. 두 번째 200 + 토큰 |
| Q-41 | 대기 중 재로그인(같은 `sub`) 후 E1 | 같은 seq, 200 (순번 유지) |
| Q-42 | (FRONTEND) `admissionSoon` 수신, 토큰 갱신 불가 | 즉시 재로그인 안내, 재로그인 후 대기 화면 복귀 |

---

## 13. 다른 문서와 어긋나는 곳 (후속 문서 작업)

이 Task 범위는 이 문서와 ADR 이므로 아래는 고치지 않았다. 구현 Task 시작 전에 맞춘다.

| 문서 | 고칠 것 |
|---|---|
| REQUIREMENTS P-6 | "엔트리 TTL 30분" → "대기 중 개별 TTL 없음, 미수령 60초에서 정리" (§11 Q1) |
| INVARIANTS I-5 | 상한 대상을 "Active Set 크기(ADMITTED + ACTIVE)" 로 명시하고 나가기 후 토큰 유효를 적는다 (§11.2) |
| INVARIANTS I-1 | `HGET entry` → 사용자별 Hash `rg:{evt:E}:u:{userId}` (§4) |
| ARCHITECTURE §9 | ADR-003·011 링크, ADR-017 행 추가 |
| ARCHITECTURE §3 "대기열 입장 범위" | D-A3 채택으로 "후속 결정" 문구가 낡았다 |
| FRONTEND §4 | fetch 기반 SSE, `pollAfterMs` 준수, `TURN_REACHED` → E4, `requeued` 경고, 예매 완료 시 E5 |
| ADR-015 §8 D-A4 | 입장 토큰 수명 = `activeUntil − claimedAt` 으로 고정됨을 적는다 |
| ADR-015 §6 D-A1 | §11.3 의 요구사항(대기 중 몇 분 안에 같은 `sub` 의 새 액세스 토큰, 리프레시 도입 시 수명 > 최장 대기)을 결정 기준에 넣는다 |
| FRONTEND §4 | `admissionSoon` 처리(토큰 확보·재로그인 안내) |

## 14. 열린 문제

- **액세스 토큰을 새로 받는 수단** — §11.3 으로 대기열 쪽은 정했지만, 로그인·발급·리프레시가 아직 없다 (ADR-015 D-A1). 발급이 생기기
  전에는 대기열을 실제 사용자 흐름으로 끝까지 돌릴 수 없다 (테스트는 테스트 도우미 토큰으로 한다, ADR-015 §6).
- **ADMITTED 60초와 백그라운드 탭** — 서버 지정 간격은 최대 45초로 기한 안에 들어오게 묶었지만(§6.1), 브라우저가 숨겨진 탭의 타이머를
  늦추면 클라이언트가 그 간격을 지키지 못할 수 있다. SSE 의 `TURN_REACHED` 즉시 전송은 네트워크 이벤트라 타이머 제약을 덜 받는다.
  실제 브라우저에서 측정이 필요하다.
- 수치는 모두 가정값이다 (P-10 55명/s, 스냅샷 1초, 앞쪽 1,000명, jitter 폭, 요청 한도). Phase 3 부하 테스트로 정한다.
