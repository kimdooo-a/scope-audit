# Building Blocks Tested

OpenMinion 0.1.24 (source checkout, commit `9204d66`), Python 3.12, Windows 11.
실측 갱신: 2026-12-13. 실모델 구성요소: Ollama `gemma4:26b-a4b`
(`localhost:11434`). 결과는 [What We Learned](WHAT_WE_LEARNED.md)와 연결된다.

| Building block | How scope-audit uses it | Result |
|---|---|---|
| `Agent(instructions=, output_type=, session_id=)` | one agent per audit, reused for every flagged tool | works (echo provider, 8 turns in 9.7 s) |
| `output_type` (Pydantic) | 출력 검증 | 모델에 스키마를 강제하지 않음. 선택 필드 누락·미지의 키는 빈 기본값·무시로 통과. 현재 `output_type=str` → 정규화 → `ToolReview` 검증; 픽스처 8/8, 코퍼스 5/5 설명·유효 근거 확인 |
| `AgentOutputValidationError.raw_text` | stored in `report.json` `judge_runs` for diagnosis | works |
| `ProviderError`, `TurnTimeoutError` | caught per tool; the audit continues with verdict `unclear` | 이번 코퍼스 실측: provider_error 0, invalid_output 0, 타임아웃 0. 성공 실행으로 예외 경로를 검증했다고 보지는 않음 |
| `Agent.run(timeout_seconds=)` | per-tool turn budget (`--timeout`) | 이번 실행은 도구당 300초, gateway 설정은 900초. 두 프로젝트 36.879초·24.060초에 종료 코드 0; 과거 90초 제한은 아래 연결 문서 참조 |
| `@tool` contract (`min_scope`, `dangerous`, `idempotent`, `tags`) | the rule set is derived from the decorator docstring | read from `openminion/tools/decorator.py` |
| `openminion.tools.ToolDecl` (plugin tools) | handlers are traced like decorated functions | SDK 플러그인 예제 및 픽스처에서 발견 확인 |
| `openminion config init --provider echo` | credential-free wiring check | works |
| `openminion doctor --check-turn --json` | pre-flight before a model-backed audit | 20 ok / 6 warn / 0 fail on echo |
| SDK examples (`tool_agent`, `structured_output`, `sessions`, `error_handling`, `starter/quickstart`) | baseline before building | all run on echo; structured examples end in the documented invalid-output path |

## What worked

- The public facade (`Agent`, `tool`, the three error types) was enough; no
  internal imports were needed for the agent itself.
- Typed output failure is explicit and carries the raw text, so the audit can
  degrade per tool instead of aborting.

## 실모델 감사 집계

- 픽스처: `run-fix/report.json`의 `judge_runs` 8/8 `ok`, 리뷰 8/8에 비어 있지 않은
  `rationale`과 함수 범위 내 `evidence_lines`. finding 4 high / 4 medium / 4 low.
  격리 런타임 `sessions.db`의 첫 세션 생성부터 마지막 갱신까지 75.514초,
  8개 세션별 경과 합계 74.975초. CLI 전체 벽시계 기록은 없어 이를 대신 주장하지 않는다.
  추출 근거: `../../runs/corpus-live/fixture-timing.json`.
- 18 community projects 전체 정적 감사: 18/18 종료 코드 0, 74개 도구,
  flagged 16개, 0 high / 3 medium / 15 low, 파싱 오류 0.
  개별 프로세스 벽시계 합계 4.334초(선정 계산·실행 사이 간격 제외).
- flagged 최다 2개 프로젝트(각 3개·2개)를 순차 실모델 검토:
  36.879초 + 24.060초 = 60.939초, 2/2 종료 코드 0 (`--fail-on none`).
  5/5 `ok`, 5/5 설명·유효 근거, consistent 4 / under_declared 1.
  선택된 두 프로젝트의 최종 finding 합계는 0 high / 4 medium / 5 low;
  모델 검토로 SA100 1개가 추가됐다. 전체 18개를 실모델 검토한 결과는 아니다.
- 코퍼스 출력은 `../../runs/corpus-live/`의 실행 기록과 보고서가 근거다.
  함수 밖 인용 2건을 제거했으며 판정 정확도의 독립 정답 평가를 수행하지 않았다.

## What did not (or not yet)

- The echo provider cannot exercise `output_type`: it returns the prompt
  prefixed with the agent name (`"openminion: ..."`), so any structured agent
  needs a real provider even for a wiring test.
- There is no documented scripted/fixture provider for deterministic
  end-to-end tests through the runtime; the tests here substitute a scripted
  reviewer at the application boundary instead.
