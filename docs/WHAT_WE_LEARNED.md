# What We Learned

2026-12-13 실측 갱신. [Building Blocks Tested](BUILDING_BLOCKS_TESTED.md)에
구성요소별 결과와 실행 집계를 함께 기록한다.

## Product feedback

1. **Risk lives in the declaration, and nothing checks it.** The default action
   policy trusts `min_scope="READ_ONLY"` completely. A one-word mistake turns a
   write into an unconfirmed action. A load-time check in the runtime (or an
   `openminion tools lint` command) that flags READ_ONLY tools calling
   `open(..., "w")`, `subprocess`, or HTTP writes would catch this class of bug
   for every builder.
2. **`tags=("read_only",)` looks like a declaration but is not.** The decorator
   docstring says so; a runtime warning when that tag is used without
   `min_scope` would make it visible where people actually look.
3. **Host processes need their own scope.** Running `git log` and running
   `pytest` are both "exec", but only one can change state. Today the choice is
   READ_ONLY (no confirmation) or a write class (always confirmed). A
   per-command allowlist on a tool, or a documented `EXEC_READ` pattern, would
   let builders express "read-only command" honestly.
4. **A fixture provider for tests.** `echo` cannot satisfy `output_type`, so
   structured agents cannot be wiring-tested offline. A built-in provider that
   replays responses from a JSON file would make agent tests deterministic.

## Measured on public OpenMinion projects

Static pass over 18 community projects (74 tools discovered):

- 0 high findings after the false-positive fix below; 1 READ_ONLY tool runs
  `pytest` on a target directory (executes project code without confirmation);
  2 READ_ONLY tools run `git` read commands (acceptable, reported as medium for
  review).
- The first version of the scanner reported 6 high findings that were all
  `str.replace(a, b)` mistaken for `Path.replace(target)`. Telling them apart by
  argument count removed all six. Lesson: shape-based effect matching needs a
  regression corpus of real projects, not only synthetic fixtures.

## 구조화 출력은 모델 응답 계약을 대신하지 않는다

확인한 SDK 0.1.24의 `Agent(output_type=...)`는 모델에 JSON Schema를 강제하는
옵션이 아니라 응답을 Pydantic으로 검증하는 옵션이다. SDK 소스 위치는
`src/openminion/api/agent.py:253-285`의 `_coerce_output`이다.
기존 `ToolReview`는 `tool`과 `verdict`만 필수였다. 모델이 `explanation`을 반환하면
모르는 키는 조용히 버려지고, `rationale`·`evidence_lines` 등은 빈 기본값으로
검증을 통과하여 리뷰가 `ok`로 기록됐다. 따라서 `ok`만으로 설명의 보존을
판단할 수 없었다. 이전 픽스처 리뷰의 비어 있지 않은 rationale은 0/8이었다.

현재 우회는 [`judge.py`](../src/scope_audit/judge.py)의 `output_type=str`(134행),
`response_value`(116행), `parse_review`(69행), `review`의 정규화 후 검증(175–177행)이다.
원문에서 접두사·코드 펜스·중첩 JSON·래퍼·키 대소문자를 정규화하고
`explanation`/`reason`을 `rationale`, `lines`/`evidence`를 `evidence_lines`로 연결한다.
비어 있는 설명이나 근거 필드 누락은 `invalid_output`이다. 빈 근거 배열 자체는
허용하되, 설명에서 줄 번호를 추측하거나 정적 근거를 모델 근거로 대신 채우지 않는다.
각 요청에도 출력 필드를 명시한다. 픽스처 실모델 결과는 8/8 `ok` 및 설명·유효 근거
8/8로 개선됐다. 이는 파싱 성공이며 의미 판단의 정확도 보증은 아니다.

## 두 가지 시간 제한을 구분한다

이전 실행 인계에 따르면 첫 모델 적재가 gateway 경로의 `chat_turn_timeout_seconds=90`
제한에 걸려 설정을 상향했다. SDK 기본값 90초와 재사용 중인 격리 런타임의
현재 값 `runtime.chat_turn_timeout_seconds=900`,
`gateway.api_turn_timeout_seconds=900`을 확인했다. 과거 실패 원로그는 이번에
확인하지 못했으므로 적재 원인은 인계에 따른 기록이며 재현 측정값과 구분한다.
이 값과 `Agent.run(timeout_seconds=...)`의 도구별 대기 예산은 별개다.
이번 코퍼스는 CLI 기본 `--timeout 300`으로 실행했으며, 두 프로세스 모두
제한 안에서 완료됐다. 첫 적재에 걸린 정확한 시간은 별도 기록이 없으면
90초로 추정하지 않는다. 이번 성공을 콜드 스타트 재시험으로 해석하지 않는다.

픽스처 8개 세션은 격리 `sessions.db`에서 2026-12-12 22:12:44.634986 UTC부터
22:14:00.149220 UTC까지 75.514초였다(세션별 경과 합계 74.975초).
이는 DB 타임스탬프 기반 실행 구간이며, CLI 초기화·종료를 포함한 전체 벽시계는
기록이 없어 알 수 없다. `run-fix/report.json`의 8/8 결과와 대조했다.

## 코퍼스 실모델 검토

18 community projects를 먼저 `--static --fail-on none`으로 감사했다.
전체 74개 도구 중 flagged는 16개였으며 선정 기준은 단순 finding 개수가 아니라
[`report.py`](../src/scope_audit/report.py)의 `run_audit`와 동일한
“감지된 effect가 있거나 high/medium finding이 있는 도구”다.
flagged 최다 2개 프로젝트(3개·2개)를 `--review flagged --fail-on none`으로
순차 실행했다. 동률은 디렉터리명 오름차순으로 결정했다.

에이전트 모델 구성요소는 Ollama `gemma4:26b-a4b` (`localhost:11434`).
실행시간은 36.879초·24.060초, 합계 60.939초이며 모두 종료 코드 0이었다.
5/5 리뷰에 설명과 범위 내 근거가 남았고, provider_error·invalid_output·타임아웃은
각 0이었다. consistent 4개, under_declared 1개이며, 모델 전용 SA100 1개가 추가됐다.
범위 밖 인용 2건은 버렸다. 선택된 두 프로젝트의 finding은 정적
0 high / 3 medium / 5 low에서 검토 후 0 high / 4 medium / 5 low가 됐다.
종료 코드 0은 `--fail-on none`의 실행 완료를 뜻하며 “문제 없음” 판정이 아니다.
고위험 후보 위주 표본이므로 전체 커뮤니티 품질이나 모델 정확도로 일반화하지 않는다.
