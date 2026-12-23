<!--
리뷰 기준은 REVIEW.md. 사람 리뷰어는 "의도 · 필요성 · 설계 영향 · 위험 등급" 을 보고,
줄 단위 지적은 교차 모델 AI 리뷰와 CI(./gradlew check)가 맡는다.
해당 없는 항목은 지우지 말고 "해당 없음" 과 이유를 쓴다.
-->

## 의도 — 왜 지금인가

<!-- 이 PR 이 해결하는 문제. Before → After 를 한두 문장으로. 관련 Task/ADR/이전 PR. -->

## 필요성

<!-- 이 변경이 없으면 무엇이 깨지거나 막히는가. 더 작은 대안은 왜 아닌가. -->

## 설계 영향

- 모듈 경계 (`apps → modules`, `queue-*` ↔ `reservation-*`, `*-domain` 순수성):
- 관련 불변식 (`I-xx`) 과 영향:
- 계약 문서 변경 (`INVARIANTS` · `IDEMPOTENCY_CONTRACT` · `HOLD_HTTP_CONTRACT` · `adr/`):
- 멱등 재생 대상 응답(규칙 24 예외) 변경 여부:

## 위험 등급

<!-- REVIEW.md "위험 등급" 에서 바뀐 경로 중 가장 높은 것. 하나만 남긴다. -->

- [ ] 🔴 HIGH — 사람이 반드시 본다
- [ ] 🟠 MEDIUM — 교차 모델 AI 리뷰 + CI 통과 시 머지 가능
- [ ] 🟢 LOW — CI 통과 시 머지 가능

근거가 된 경로:

## 실행한 테스트 명령과 결과

<!-- 리뷰어가 그대로 다시 돌릴 수 있게 명령 원문과 결과(통과/실패/스킵 개수)를 쓴다. 돌리지 못한 것은 못 했다고 쓴다. -->

```bash
docker info
./gradlew :modules:...:test --tests "..."
./gradlew check
```

| 명령 | 결과 |
|---|---|
| | |

## 순진한 구현이 먼저 실패한 기록 (CLAUDE.md 테스트 규칙 27)

<!-- 새 동시성 방어를 넣었다면: RED 를 재현한 테스트 이름, 순진한 구현(Naive*) 또는 RED 단계, 실패 개수,
     기록 위치(docs/experiments/TASK-*.md 의 절 링크). 넣지 않았다면 "해당 없음". -->

## 리뷰

- 구현 모델: <!-- 예: Codex (gpt-5.x) / Claude Opus 5.5. 브랜치 이름이 아니라 커밋의 Co-Authored-By 로 판단하고 근거를 쓴다 (CLAUDE.md 완료 전 검증 5) -->
- 리뷰 모델과 명령: <!-- Codex 구현 → Claude `/code-review`, Claude 구현 → `/codex:review`. 구현 모델과 같거나 더 높은 모델 -->
- 리뷰 지적과 처리: <!-- REVIEW.md 규칙 ID(R-xx)로. 반영 커밋 / 반영하지 않은 이유 -->

## 남은 위험
