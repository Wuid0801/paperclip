# Phase 2. 기존 프로젝트 분석

- 기준 커밋: `master` `2f9dc4a4c` (2026-11-25)
- 방법: 코드만 읽었습니다. 설치·실행·테스트는 하지 않았습니다. `doc/` 문서는 오래됐을 수 있어서 코드를 기준으로 삼았습니다.
- 경로는 모두 저장소 루트 기준입니다. `file:line` 형식으로 표기합니다.
- 표시 규칙: **[확인]**은 코드를 직접 열어 재확인한 내용, **[추론]**은 코드 흐름으로 판단했지만 실행으로 검증하지 않은 내용입니다.

---

## 0. 목표별 핵심 발견

| 목표 | 지금 상태 | 가장 큰 레버 |
|---|---|---|
| 일거리가 있을 때만 실행 | 타이머를 켠 에이전트는 **할 일이 없어도 LLM을 띄우는 것이 서버 기본값**입니다. UI로 만든 에이전트만 skip이 켜져 있습니다. **[확인]** | `skipTimerWhenNoActionableWork`의 기본값을 true로 바꿉니다 (`server/src/services/heartbeat/timer-policy.ts:65-70`). |
| 토큰 감소 | `skills/paperclip/SKILL.md`가 84KB(약 21K 토큰)이고 모든 legacy 에이전트에 마운트됩니다. resume 때도 plan 본문과 정적 안내문을 다시 보냅니다. 재배정되면 항상 새 세션으로 시작합니다. **[확인]** | 프롬프트를 조립하는 3곳을 고칩니다(3.3절). skill을 다이어트합니다. |
| 업무당 비용 | 측정 장치는 이미 잘 되어 있습니다(`cost_events`, `promptMetrics`). 다만 **Codex는 비용(costUsd)이 항상 null**이고 ACP 엔진에는 cache write 토큰이 없습니다. | Phase 3 전에 비용 측정의 빈 곳을 메웁니다(5.4절). |
| 보안 | **Windows의 local_trusted 모드에서는 에이전트가 관리자 board 권한을 얻습니다.** 서버 env가 에이전트에 상속되고, CLI 권한 우회 플래그가 기본으로 켜져 있습니다. **[확인]** | 6.6절의 high 항목 3개를 먼저 고칩니다. |
| 결과 신뢰성 | 에이전트끼리 댓글을 주고받는 핑퐁은 막지 못합니다(댓글을 "진척"으로 셉니다). continuation과 재시도가 run을 추가로 만듭니다. | 순환 감지를 넣고 continuation 상한을 낮춥니다(4.4절). |

### Phase 1 상태 메모
- 브랜치는 `master` 하나이고, 리모트는 `origin`(본인 fork)만 있습니다. **`develop` 브랜치와 `upstream` 리모트는 아직 없습니다.**
- `node_modules`가 없습니다. 의존성 설치가 안 된 상태입니다.
- 지금 환경이 **Windows**라서 중요합니다.
  - 내장 runner(`paperclip_runner`)는 Linux(glibc)와 macOS만 지원합니다 (`packages/shared/src/agent-runner.ts:46-52`). Windows에서는 legacy `claude_local`/`codex_local`이 ACP 엔진으로 직접 실행됩니다.
  - bwrap 샌드박스도 Linux 전용입니다 (`packages/adapter-utils/src/local-process-sandbox.ts:347`).
  - 에이전트 프로세스 판별도 linux/darwin에서만 동작합니다 (6.6절 #1).

---

## 1. 모노레포와 디렉터리 구조

pnpm workspace와 turbo를 씁니다. Node는 24.11 이상이 필요합니다. 추적 파일은 16,830개이고, 그중 TS/TSX가 12,329개입니다.

| 영역 | 비테스트 TS 줄 수 | 역할 |
|---|---:|---|
| `server/src` | 763K | Express API와 오케스트레이션. `services/`에 비테스트 파일 2,018개 |
| `ui/src` | 428K | React + Vite 보드 UI. `pages/` 115개 |
| `packages/paperclip-runner` | 160K | Rust `runnerd`와 PRP 프로토콜. TS는 SDK와 레퍼런스 구현 |
| `packages/plugins` | 65K | 플러그인 SDK, 샌드박스 provider 10종(e2b, daytona, modal, k8s…), llm-wiki 등 |
| `packages/shared` | 59K | 타입, 상수, validator, API 경로 상수 |
| `packages/adapters` | 41K | claude-local, codex-local, cursor, gemini, grok, kimi, opencode, pi, hermes, openclaw |
| `packages/adapter-utils` | 40K | 어댑터 공통 코드(프로세스 실행, ACP 엔진, 세션 compaction) |
| `cli/src` | 30K | `paperclipai` CLI |
| `packages/db` | 22K | Drizzle 스키마 파일 약 230개(테이블 347개), 마이그레이션 509개 |

**server 내부에서 큰 덩어리** (`server/src/services/` 하위 폴더, 비테스트 파일 수):
- native-runtime 310, chat-channels 214, tool-access 96, heartbeat 64, connectors 58, recovery 47, public-mcp 40, voice 30
- 별도로 `server/src/google-workspace-rest-tools` 82

**`server/src/modules/`** — 새로 짠 3계층 모듈입니다(adapters → application → domain, `server/src/modules/README.md`).
- `agent-lifecycle`, `wake-queue`, `run-dispatch`, `execution-admission`, `active-run-watchdog`, `external-agents`
- 아직 많은 로직이 `services/heartbeat*.ts` 쪽에 남아 있습니다.

**리뷰 규칙**: `rules/*.mdc`. Phase 5와 직접 관련된 것은 두 가지입니다.
- `sleep-aware-background-work.mdc`: 새 polling을 금지하고 이벤트 기반을 요구합니다.
- `heartbeat-execution-boundaries.mdc`

> 규모 메모: 전체가 약 160만 줄이고 upstream PR 번호가 23,000을 넘었습니다. fork를 오래 유지하면 upstream과의 충돌 비용이 큽니다(8절 "판단 필요").

---

## 2. DB 스키마와 API

### 2.1 도메인별 테이블

| 도메인 | 대표 테이블 |
|---|---|
| 회사/프로젝트 | `companies`, `projects`, `project_access_members`(권한), `project_workspaces`, `goals` |
| 에이전트 | `agents`, `agent_config_revisions`, `agent_instruction_revisions`, `agent_runtime_state`, `agent_task_sessions` |
| 작업 | `issues`와 `issue_*` 약 30개, `documents`, `routines` |
| 실행 | `heartbeat_runs`, `heartbeat_run_events`, `agent_wakeup_requests`, `heartbeat_run_watchdog_decisions`, `automatic_run_brakes` |
| 비용/예산 | `cost_events`(원장), `run_usage_receipts`, `budget_policies`, `budget_incidents`, `budget_reservations` |
| 시크릿 | `company_secrets`(메타), `company_secret_versions`(암호문), `company_secret_bindings`, `secret_access_events` |
| 승인/감사 | `approvals`, `activity_log` |
| 인증 | `user`/`session`/`account`(better-auth), `board_api_keys`, `agent_api_keys` |

- 테이블 347개 중 306개에 `company_id`가 있습니다. 회사 단위 격리가 기본 축입니다.
- **`agents`에는 `projectId`가 없습니다.** **[확인]** 계층은 `agents.reportsTo`가 자기 참조로 만듭니다 (`packages/db/src/schema/agents.ts:37`).

### 2.2 토큰과 비용 저장 (Phase 3 측정 기준)

- **원장 `cost_events`** (`packages/db/src/schema/cost_events.ts`) **[확인]**
  - 연결: `agentId`, `issueId`, `projectId`, `heartbeatRunId`
  - 컬럼: `provider`, `model`, `inputTokens`, `cachedInputTokens`, `outputTokens`, `costCents`, `reportedUsageJson`
  - `usageKind`는 `agent | decision | fast_response | prompt_injection | responsibility_summary` 중 하나입니다. **에이전트 run이 아닌 보조 LLM 호출도 같은 원장에 기록됩니다.**
- **run 단위**: `heartbeat_runs.usageJson`에 정규화된 usage, model, costUsd, `sessionReused`/`freshSession`이 들어갑니다 (`server/src/services/heartbeat/run-completion.ts:657-700`).
- **흐름**: 어댑터 `onUsage` → `createRunUsageRecorder` → `accountRunCost` (`server/src/services/run-cost-accounting.ts:256`) → `cost_events` insert (`server/src/services/costs.ts:120`)
- **집계**: 에이전트 누적값은 `agent_runtime_state.total*`, 이슈 단위는 `GET /api/issues/:id/cost-summary` (`server/src/routes/costs.ts:233`)
- **예산**: `budget_policies`의 scope는 company/agent/project, 기간은 calendar_month_utc 또는 lifetime이고 hard-stop을 지원합니다.
- **cache write 토큰 전용 컬럼은 없습니다.**

### 2.3 시크릿
- 값은 `company_secret_versions.material`에 AES-256-GCM으로 암호화해 저장합니다 (`server/src/secrets/local-encrypted-provider.ts:223-234`).
- 마스터 키는 `PAPERCLIP_SECRETS_MASTER_KEY`에서 읽거나, home 아래 키 파일에서 읽고, 없으면 자동 생성합니다 (`:58-83`). **[확인]**
- 사용처는 `company_secret_bindings`로 참조 방식으로 연결합니다. 조회는 `secret_access_events`에 감사 기록이 남습니다.
- 약점은 6.4절에서 다룹니다.

### 2.4 DB 클라이언트
- `DATABASE_URL`이 있으면 외부 Postgres를 씁니다.
- 없으면 embedded-postgres(포트 54329)를 씁니다 (`server/src/index.ts:664-670`). 계정과 비밀번호가 **`paperclip/paperclip`로 고정**입니다. **[확인]**

### 2.5 API
- `createApp`(`server/src/app.ts:476`)이 `/api` 라우터를 만듭니다. 라우트 파일 125개가 각자 전체 경로를 선언합니다. 경로 상수는 `packages/shared/src/api.ts`에 있습니다.
- `actorMiddleware`는 `app.ts:667`에 붙습니다. 일부 webhook, MCP, runner 라우트는 그 앞에 마운트됩니다 (`:618-666`).
- 권한 검사는 라우트마다 `routes/authz.ts`의 `assertCompanyAccess` 등을 직접 호출합니다. 중앙 미들웨어가 아닙니다.
- **실시간**
  - WebSocket `/api/companies/:companyId/events/ws` (`server/src/realtime/live-events-ws.ts:110`)
  - 이벤트 버스는 프로세스 안의 EventEmitter입니다. 서버를 여러 대로 늘리면 실시간 로그가 깨집니다.
  - 폴링 API: `GET /api/heartbeat-runs/:runId/events`

---

## 3. 에이전트 생성과 실행 생명주기

### 3.1 생성
- `POST /companies/:companyId/agents` (`server/src/routes/agents.ts:4962`) → `requestHire(status:"idle")` → 기본 instructions 생성 → 기본 권한 부여
- 승인이 필요한 회사라면 `POST /agent-hires`를 거치고 상태가 `pending_approval`이 됩니다.
- **상태는 두 축입니다.**
  - `status`: active/paused/idle/running/error/pending_approval/terminated
  - `lifecycleState`: pending_approval→preparing→verifying→ready→…→terminated (`server/src/modules/agent-lifecycle/index.ts:88-116`)
- **verifying 단계는 실제 모델을 호출합니다.** claude에는 "Respond with hello."를 보냅니다 (`packages/adapters/claude-local/src/server/test.ts:408`). managed connection이 없는 로컬 에이전트는 통과 결과를 재사용하지 않아서 매번 다시 호출합니다.
- **기본 instructions는 `AGENTS.md` 하나뿐**입니다 (`server/src/services/default-agent-instructions.ts:3-6`). **[확인]**
  - `onboarding-assets/ceo/HEARTBEAT.md`, `SOUL.md`, `TOOLS.md`는 로드하는 코드가 없습니다.
  - 실제 운영 절차는 skill로 전달됩니다.
- **기본 팀**: teams-catalog의 `core-exec-team`이 `defaultInstall: true`입니다. CEO에게 반복 작업을 줍니다 (`packages/teams-catalog/catalog/bundled/company-defaults/core-exec-team/`).

### 3.2 run 한 번의 흐름

1. `enqueueWakeup`(`server/src/services/heartbeat/queue.ts:2785`)이 `agent_wakeup_requests`와 `heartbeat_runs(queued)`를 같은 트랜잭션에 넣습니다.
2. `claimQueuedRun`(`queue.ts:1024`) → `executeRun`(`server/src/services/heartbeat.ts:1959`) → `executeRunAttempt`(`:1997`)
3. agent를 로드하고 provider 한도를 확인합니다. issue context를 읽고 자동 checkout합니다 (`heartbeat.ts:2232-2478`).
4. 세션 조회 `getTaskSession`(`:2763`) → task context `prepareHeartbeatTaskContext`(`heartbeat/task-context.ts:60`)
5. 실행 설정, secret, skill을 해석하고(`heartbeat.ts:2953`) 세션을 선택합니다(`heartbeat/session-preparation.ts:79`). workspace를 준비합니다(`heartbeat.ts:2991`).
6. `executeHeartbeatRuntime`(`heartbeat/runtime-execution.ts:249`)이 `adapter.execute({..., onLog, onUsage})`를 호출합니다 (`:899-925`).
7. `completeRun`(`heartbeat/run-completion.ts:487`)이 마무리합니다: outcome 분류 → 비용 기록(`:823`) → 최종 응답을 issue 댓글로 작성(`:967`) → 세션 저장 → issue lock 해제 → agent 상태 확정

### 3.3 프롬프트 구성 (토큰이 주로 여기서 나감)

- **서버 쪽 조립** (`heartbeat/task-context.ts`, `task-markdown.ts`)
  - continuation summary ≤8KB
  - wake 댓글 ≤8개, 합계 ≤12K자
  - 조상 issue 최대 6개
  - description과 **plan 문서 본문은 길이 제한이 없습니다** (`task-markdown.ts:373-384`)
  - fresh 세션이면 이전 기록 handoff를 최대 24KB 추가합니다 (`session-preparation.ts:237-240`)
- **claude_local**
  - fresh 세션일 때만 `--append-system-prompt-file`로 AGENTS.md와 skill manifest를 넣습니다.
  - stdin에는 wake prompt, task markdown, template이 들어갑니다. template에는 connection guidance 약 4.5KB가 포함됩니다 (`packages/adapter-utils/src/server-utils.ts:215-219`).
- **skill**
  - legacy 어댑터에는 `paperclip`, `complain`, `suggestion-box`가 항상 마운트됩니다 (`server-utils.ts:4443-4460`).
  - `skills/paperclip/SKILL.md`는 **84,285B**입니다. **[확인]**
  - CEO는 core skill 5개를 받습니다.
- **크기 추정**: fresh 첫 run에서 Paperclip이 작성하는 텍스트는 약 3~10K 토큰입니다. 모델이 SKILL.md를 읽으면 약 21K 토큰이 더해집니다.
- **fresh와 resume의 결정**: `shouldResetTaskSessionForWake`(`heartbeat/run-state.ts:814-833`) **[확인]**
  - fresh가 되는 경우: `issue_assigned`, review recovery, approval 요청, **issue 범위가 없는 timer wake**
  - claude는 bundleKey, cwd, target이 하나라도 바뀌어도 fresh로 시작합니다 (`claude-local/src/server/execute.ts:796-824`).

### 3.4 위임과 팬아웃
- CEO가 skill API로 하위 issue를 만듭니다 → `issue_assigned` wake → 담당 에이전트는 **반드시 fresh 세션**으로 시작합니다.
- 자식 issue에 댓글이 달리거나 stop되면 담당자나 부모를 깨웁니다. 자식이 모두 끝나면 `issue_children_completed`로 부모를 깨웁니다.
- @멘션으로는 깨우지 않습니다 (`queue.ts:2894-2896`). **[확인]**
- 결과적으로 run 수는 대략 **1(CEO) + 자식 수 × (1 + 댓글·blocker wake 수) + 부모 재기동 1**입니다.

### 3.5 취소, 실패, 재시도
- 취소: `POST /heartbeat-runs/:runId/cancel` → `cancelRunInternal`(`heartbeat/run-control.ts:1232`)이 abort하고 프로세스를 종료합니다.
- 일시적 실패: 30초, 60초 간격으로 2회 재시도합니다 (`heartbeat/retries.ts:150-161`).
- **run을 추가로 만드는 경로**
  - max-turn 소진: continuation 2회 (`run-lifecycle.ts:301-308`)
  - plan만 내거나 빈 응답: liveness continuation 2회 (`recovery/run-liveness-continuations.ts:9`)
  - 성공했지만 댓글이 없음: 댓글을 요구하는 wake 1회 (`run-lifecycle.ts:2714`)
- 같은 run 안에서도 claude resume이 실패하면 fresh 세션으로 한 번 더 호출합니다 (`execute.ts:1408-1455`).

---

## 4. Heartbeat와 스케줄러

### 4.1 run을 시작하는 원인
모든 원인은 `heartbeat.wakeup`(`heartbeat.ts:4626`) → `enqueueWakeup`으로 모입니다.

| 원인 | 위치 |
|---|---|
| 타이머 | `heartbeat/scheduling.ts:1404-1424` (`reason: heartbeat_timer`) |
| 배정 | `issue-assignment-wakeup.ts:51-54`, `routes/issues.ts`의 여러 곳 |
| 댓글, 재오픈, 자식 완료 | `routes/issues.ts:20451, 20483, 20570` |
| 승인 | `routes/approvals.ts:94, 227, 500` |
| blocker 해소·정체 | `routes/issues.ts:20382`, `recovery/blocker-stall-wakeups.ts:386` |
| 채팅, 이메일, 연결 이벤트, 플러그인 | `email-channels.ts:1453`, `chat-completion-delivery.ts:415` 외 |
| 수동 실행 | `POST /agents/:id/wakeup`, `/heartbeat/invoke` |
| 재시도, continuation, watchdog, issue monitor, 좌초 작업 sweep | 3.5절, `task-watchdogs.ts:1631`, `scheduling.ts:832`, `recovery/assigned-work-sweep.ts` |

### 4.2 wakeup 파이프라인
- **enqueue 게이트 순서** (`queue.ts`)
  1. budget hard-stop (`:3423`)
  2. invokable이 아닌 agent 차단
  3. 타이머가 꺼져 있으면 skip
  4. `wakeOnDemand`가 false면 skip
  5. **할 일 없는 타이머 skip** (`:3478-3489`)
  6. rewake throttle (`:5000-5130`)
  7. daily cap (`:5395`)
- **중복 병합**
  - issue에 묶인 wake는 issue execution lock 기준으로 합칩니다 (`server/src/modules/wake-queue/domain/policy.ts:47-64`).
  - issue가 없는 wake는 같은 taskKey끼리 합칩니다.
- **동시성**: agent당 `maxConcurrentRuns` 기본 20 (`packages/shared/src/constants.ts:86`). 회사 단위 동시성 제한은 없습니다.
- **타이머 동작**: setInterval이 아니라 deadline 방식입니다. deadline은 `(lastHeartbeatAt ?? createdAt) + intervalSec`(`timer-policy.ts:152`)이고, run이 끝나면 `lastHeartbeatAt`이 갱신됩니다.

### 4.3 핵심 질문: 할 일이 없을 때도 LLM을 띄우는가?

**설정에 따라 다르고, 서버 기본값은 "띄운다"입니다.** **[확인]**

- 게이트 자체는 있습니다. `skipTimerWhenNoActionableWork`가 true이면 두 단계에서 막습니다.
  - deadline 계산 단계에서 deadline이 null이 되어 tick이 생기지 않습니다.
  - enqueue 단계에서 다시 확인해 skip합니다.
  - "할 일 있음"의 기준은 이 agent에게 배정된 todo 또는 in_progress issue가 있는지입니다.
- 그런데 기본값이 생성 경로마다 다릅니다.
  - 서버 parse 기본값: `false` (`timer-policy.ts:65-70`)
  - UI로 만든 agent: `true` (`ui/src/lib/new-agent-runtime-config.ts:13`)
  - API·CLI 생성(`routes/agents.ts:2238-2251`)과 company import: 값을 넣지 않으므로 `false`
  - board skill 예시(`skills/paperclip-board/SKILL.md:124`)는 `{"enabled":true,"intervalSec":300}`입니다. 이렇게 만든 agent는 **일이 없어도 5분마다, 하루 최대 288회** 실행됩니다.
- 타이머 자체(`heartbeat.enabled`)의 기본값은 false입니다. 사용자가 켜야만 동작합니다.
- **inbox 비용**: 타이머 wake에는 issue 범위가 없습니다. 그래서 에이전트는 매번 fresh 세션으로 시작해 `/agents/me`와 inbox 조회부터 합니다. skip을 켜도 할 일이 있을 때 issue를 지정하지 않고 깨우므로 inbox 탐색 비용이 한 번 더 듭니다.
- **[추론]** issue run이 `intervalSec`보다 오래 걸리면, 진행 중인 그 issue가 "할 일 있음"으로 잡힙니다. 그러면 타이머가 taskKey 없는 run을 하나 더 띄울 수 있습니다. 바꾸기 전에 `queue.test.ts`나 `scheduling.test.ts`로 확인해야 합니다.

### 4.4 루프와 폭주 방지

| 장치 | 동작 | 한계 |
|---|---|---|
| rewake throttle (`issue-rewake-throttle.ts`) | 진척 없는 run이 2회 이상이면 cooldown을 2분에서 두 배씩, 최대 30분까지 늘립니다. | **댓글 추가를 진척으로 봅니다.** 그래서 A↔B 에이전트 댓글 핑퐁을 막지 못합니다. 순환 감지는 없습니다. |
| 자기 자신 깨우기 방지 | 자기 issue에 자기가 단 댓글로는 깨우지 않습니다. | — |
| daily cap | `maxDailyRuns`, `maxDailyCostCents` | **기본값이 null이라 꺼져 있습니다.** |
| budget hard-stop | 범위를 pause하고 진행 중인 run을 취소합니다 (`budgets.ts:407`). | 예산 정책을 만들어야 동작합니다. |
| automatic run brake | 회사 단위. recovery run만 집계합니다 (`recovery/automatic-run-brake.ts`). | 일반 run은 대상이 아닙니다. |
| `cooldownSec` | UI와 import가 값을 넣습니다. | **서버 어디서도 읽지 않습니다.** |

### 4.5 서버 백그라운드 작업
- 대부분 `registerDeadlineWork`로 등록하고 DB notify로 깨어납니다 (`server/src/index.ts:1904-2104`). 재시도 간격은 `HEARTBEAT_SCHEDULER_INTERVAL_MS`이고 기본 30초입니다.
- `HEARTBEAT_SCHEDULER_ENABLED=false`로 하면 recovery와 dispatch까지 모두 꺼집니다. 타이머만 끄는 용도로는 쓸 수 없습니다.

---

## 5. Adapter 구조

### 5.1 등록 지점 (Claude·Codex만 남길 때의 지도)
- server
  - import: `server/src/adapters/registry.ts:17-138`
  - 등록 목록: `:1025-1046`
  - `server/src/adapters/builtin-adapter-types.ts`
- shared: `packages/shared/src/constants.ts:36-52` (`AGENT_ADAPTER_TYPES`)
- ui: `ui/src/adapters/registry.ts`
- cli: `cli/src/adapters/registry.ts`
- package.json 의존성: server, ui, cli 세 곳
- 그 밖에 `gemini_local` 같은 이름을 하드코딩한 비테스트 파일이 약 32개 있습니다. server가 grok-local을 import하고(`agent-runner-selection.ts:6`), UI가 kimi-local을 import합니다.
- **코드를 고치지 않는 방법**: `PAPERCLIP_ADAPTERS` 또는 `PAPERCLIP_ADAPTERS_FILE`로 활성 목록을 지정합니다 (`server/src/adapters/adapter-registry-config.ts:8-46`). 다만 **선택 메뉴에서 숨기기만** 합니다. 기존 에이전트는 계속 실행됩니다.

### 5.2 계약 (`packages/adapter-utils/src/types.ts`)
- `ServerAdapterModule` (`:508`)
  - `execute`, `testEnvironment`, `sessionCodec`, `listModels`, `getConfigSchema` 등
- `UsageSummary` (`:33-40`): `inputTokens`, `outputTokens`, `cachedInputTokens?`, `cacheWriteTokens?`
- `AdapterExecutionContext`: `onUsage`(실시간 사용량), `onMeta`(`promptMetrics`, 프롬프트 크기 분해)

### 5.3 claude-local과 codex-local
- **기본 엔진은 CLI가 아니라 ACP입니다** (`claude-local/src/server/acp.ts:92-97`). **[확인]**
- **Claude**
  - CLI 엔진은 `claude --print --output-format stream-json`로 실행하고 프롬프트를 stdin으로 넘깁니다.
  - `--dangerously-skip-permissions`가 **기본값 true**입니다 (`execute.ts:449`). **[확인]**
  - 모델 결정 순서: `config.model` → `ANTHROPIC_MODEL` → `claude-opus-5-5`
  - 로컬 timeout은 기본 무제한입니다.
- **Codex**
  - CLI 엔진은 `codex exec --json`입니다.
  - `--dangerously-bypass-approvals-and-sandbox`가 **기본값 true**입니다 (`codex-local/src/index.ts:20`). **[확인]**
  - **같은 파일의 설명문(`index.ts:305` 부근)은 "bypass를 켜지 않는다"고 적고 있어 코드와 맞지 않습니다.**
- **ACP 엔진** (두 어댑터의 기본값)
  - `permissionMode` 기본값은 `approve-all`입니다 (`adapter-utils/src/acpx-engine/constants.ts:3-4`).
  - bwrap 격리는 CLI 엔진에서만 지원합니다.
- **환경변수**: 자식 프로세스는 호스트 `process.env`를 물려받습니다. `PAPERCLIP_*`만 지워집니다 (6.3절).

### 5.4 토큰과 비용 파싱 (Phase 3 전에 꼭 알아야 할 것)

| 경로 | 토큰 | 비용 |
|---|---|---|
| Claude CLI | `modelUsage`를 씁니다. cache creation은 input에 합칩니다. | CLI가 주는 `total_cost_usd`를 그대로 씁니다. |
| Codex CLI | `turn.completed`의 usage를 씁니다. reasoning 토큰은 따로 집계하지 않습니다. | **항상 null입니다.** 서버가 rate card(5개 모델, API 과금만)로 추정합니다. **ChatGPT 구독은 비용이 매겨지지 않습니다.** |
| ACP(기본) | 런타임 누적값의 차이로 계산합니다. `cacheWriteTokens`가 없습니다. | 런타임이 비용을 주지 않으면 unpriced가 될 수 있습니다 **[추론]**. |

→ Phase 3에서 업무당 비용을 비교하려면, 쓸 엔진(ACP/CLI)과 과금 방식(API 키/구독)을 먼저 정해야 합니다. 그 조합에서 `cost_events.costCents`가 실제로 채워지는지도 확인해야 합니다.

### 5.5 paperclip-runner와 플러그인 어댑터
- `paperclip_runner` 어댑터의 `execute()`는 항상 실패합니다. 실제 실행은 heartbeat의 native 분기(`heartbeat/runtime-execution.ts:557-681`)가 맡습니다.
- 새 에이전트는 runner를 지원하는 플랫폼이면 자동으로 runner를 씁니다. **Windows에서는 legacy 어댑터를 씁니다.**
- 외부 플러그인 어댑터는 `POST /adapters/install`로 `npm install`을 실행합니다. 내장 type을 덮어쓸 수 있습니다.

### 5.6 작업별 모델 선택에 쓸 지점
- `issues.assigneeAdapterOverrides.adapterConfig`가 이슈 단위 override이고, 마지막에 병합됩니다 (`server/src/services/execution-workspace-policy.ts:407-486`).
- 어댑터는 `config.model`과 effort를 읽습니다. Claude는 `config.effort`, Codex는 `modelReasoningEffort`입니다.

---

## 6. 인증·권한·보안

### 6.1 배포 모드와 액터
- **local_trusted**
  - loopback에만 바인딩합니다.
  - 인증 헤더가 없는 요청은 `local-board` instance admin으로 처리합니다 (`server/src/middleware/auth.ts:281-291`).
  - 예외는 요청 프로세스가 에이전트 실행 트리에 속할 때뿐입니다. 이때는 액터를 `none`으로 내립니다.
- **authenticated**: 세션 쿠키 → board API key → agent API key → agent JWT 순서로 인증합니다.
- **에이전트 자격증명**
  - run마다 HS256 JWT를 발급해 `PAPERCLIP_API_KEY`로 넣습니다. TTL은 48시간입니다.
  - 장기 agent API key도 있고, 만료 컬럼이 없습니다.

### 6.2 인가
- 회사 스코프 검사는 라우트마다 `assertCompanyAccess` 같은 헬퍼를 직접 호출합니다(135개 파일, 약 807회). **한 곳만 빠뜨려도 구멍이 됩니다.**
- 에이전트 기본 권한이 넓습니다: `agents:configure`, `tools:manage_*`, `skills:create`, `tasks:assign` (`server/src/lib/agent-permissions.ts:4-20`).
- **프로젝트 단위 격리는 일부만 있습니다.**
  - private 프로젝트와 `project_access_members`
  - `low_trust_review` 프리셋의 `trustBoundary.projectIds`
  - 기본값인 open 프로젝트, 시크릿, 에이전트, 디스크는 회사 단위입니다.

### 6.3 에이전트 프로세스가 닿는 범위
- **env 상속** **[확인]**
  - `sanitizeInheritedPaperclipEnv`는 `PAPERCLIP_*`와 identity 키만 지웁니다 (`packages/adapter-utils/src/server-utils.ts:3651-3668`).
  - 서버 env에 `BETTER_AUTH_SECRET`, `DATABASE_URL`, `AWS_*`, `ANTHROPIC_API_KEY` 등이 있으면 그대로 에이전트에게 넘어갑니다.
- **JWT 서명 키**: `PAPERCLIP_AGENT_JWT_SECRET`이 없으면 `BETTER_AUTH_SECRET`을 씁니다 (`server/src/agent-auth-jwt.ts:41`). **[확인]**
- **CLI 권한 플래그**: Claude, Codex, Gemini, Cursor, Hermes 모두 기본으로 권한 우회 모드입니다.
- **샌드박스**: 기본으로 없습니다. bwrap은 opt-in이고 Linux 전용입니다.

### 6.4 시크릿
- AES-256-GCM이지만 **AAD가 없습니다.** 마스터 키 파일은 0600으로 만들지만 **Windows에서는 권한을 제한할 수 없습니다.**
- 평문 env 바인딩(`{type:"plain"}`)을 막는 strict mode는 authenticated 배포일 때만 기본으로 켜집니다 (`server/src/config.ts:192-196`).
- 그 밖에 평문인 곳: `environments.envVars`(company_id 없음), better-auth `account.accessToken`/`refreshToken`
- run 출력에서는 값 기반 redaction을 합니다. 에이전트는 바인딩된 시크릿의 평문을 API로 받을 수 있고, 이때 감사 기록이 남습니다.

### 6.5 승인, 감사, 프롬프트 인젝션
- **승인 유형**: hire_agent, approve_ceo_strategy, budget_override_required, request_board_approval. board만 결정할 수 있습니다. `requireBoardApprovalForNewAgents`의 기본값은 false입니다.
- **activity_log**
  - 라우트마다 `logActivity`를 수동으로 호출합니다(약 392곳). 해시 체인 같은 위변조 탐지는 없습니다.
  - board는 임의의 actor로 로그 행을 만들 수 있습니다 (`server/src/routes/activity.ts:97-105`).
  - 에이전트를 삭제하면 그 에이전트의 로그도 삭제됩니다 (`server/src/services/agent-deletion.ts:73-78`).
- **프롬프트 인젝션**
  - 툴 게이트웨이(MCP) 결과에만 정규식 4개짜리 가드를 적용합니다 (`server/src/services/tool-content-guards.ts:18-23`).
  - 이슈 댓글, 첨부, 채팅, 웹 본문은 구조적으로 격리하지 않습니다. 프롬프트에 "untrusted로 취급하라"는 문구만 있습니다.

### 6.6 위험 목록 (심각도 순)

| # | 심각도 | 내용 | 위치 | 수정 방향 |
|---|---|---|---|---|
| 1 | **high** | **Windows local_trusted에서 에이전트가 instance admin board 권한을 얻습니다.** 프로세스 검사기가 null이면 판별이 `unsupported`가 되고, 그래도 implicit board를 허용합니다. 에이전트가 헤더 없이 API를 부르기만 하면 승인 처리와 관리자 API를 쓸 수 있습니다. **지금 환경이 바로 이 경우입니다.** **[확인]** | `server/src/middleware/local-agent-process-boundary.ts:331-335, 436-438` | `unsupported`면 거부(fail-closed)하고 board key를 요구합니다. 또는 WSL2에서 실행합니다. |
| 2 | **high** | 서버 비밀이 에이전트 env로 상속됩니다. `BETTER_AUTH_SECRET`이 넘어가고 JWT 키가 이 값으로 대체되는 상황이면 JWT를 위조할 수 있습니다. **[확인]** | `packages/adapter-utils/src/server-utils.ts:3651-3668`, `server/src/agent-auth-jwt.ts:41` | 자식 env를 allowlist 방식으로 만들고, JWT secret을 분리해 필수로 합니다. |
| 3 | **high** | 샌드박스가 없고 권한 우회가 기본입니다. 에이전트가 같은 OS 사용자로 실행되므로 마스터 키 파일과 고정 DB 비밀번호(`paperclip/paperclip`)에 닿을 수 있습니다. 그러면 모든 인가를 우회하고, 시크릿 전체를 복호화하고, 감사 로그를 고칠 수 있습니다. **[확인]**(고정 비밀번호와 플래그) | `server/src/index.ts:667-668`, `claude-local/src/server/execute.ts:449`, `codex-local/src/index.ts:20` | DB 비밀번호를 무작위로 만들고, 키를 에이전트가 닿지 않는 곳으로 옮기고, 워크스페이스 scope를 기본값으로 합니다. |
| 4 | medium | run JWT가 run이 끝난 뒤에도 48시간 동안 유효합니다. 취소된 run도 GET은 계속 됩니다. | `server/src/middleware/auth.ts:464-474` | run 상태를 확인하고 TTL을 줄입니다. |
| 5 | medium | JWT legacy fallback이 기본으로 켜져 있습니다. 회사·인스턴스 격리가 무력화됩니다. | `server/src/agent-auth-jwt.ts:61, 205-208` | `DISABLE_LEGACY_FALLBACK`의 기본값을 true로 합니다. |
| 6 | medium | 감사 로그 무결성이 약합니다(임의 actor, 삭제 시 함께 삭제). | 6.5절 | actor는 서버가 결정하고, 로그는 append-only로, 삭제 대신 보존합니다. |
| 7 | medium | 에이전트 기본 권한이 넓고 신규 에이전트 승인이 꺼져 있습니다. | `server/src/lib/agent-permissions.ts:4-20` | grant를 줄이고 승인 기본값을 켭니다. |
| 8 | medium | 인젝션 방어가 툴 게이트웨이에만 있습니다. | `server/src/services/tool-content-guards.ts` | 댓글·채팅·첨부를 구분자로 감싸고 같은 가드를 통과시킵니다. |
| 9 | low | agent API key에 만료가 없습니다. AES-GCM에 AAD가 없습니다. github_credentials 토큰이 30일입니다. | 6.1, 6.4절 | 만료와 AAD를 추가합니다. |

---

## 7. 다음 Phase로 넘길 지점

### Phase 3 (벤치마크): 측정 지점은 이미 있습니다
- 업무당 토큰과 비용은 `cost_events`를 `issueId`(또는 부모 issue 트리) 기준으로 합산합니다. `usageKind`별로 나눠 보조 LLM 호출도 따로 셉니다.
- 프롬프트 크기 분해는 `onMeta.promptMetrics`(Claude `execute.ts:952-959`, Codex `execute.ts:1346-1354`)를 씁니다.
- 세션 재사용률은 `heartbeat_runs.usageJson.sessionReused`/`freshSession`으로 봅니다.
- 불필요한 깨우기는 `agent_wakeup_requests`의 `status`(skipped, coalesced)와 `coalescedCount`로, run 원인 분포는 `heartbeat_runs` + `wakeupRequestId` → `reason`으로 봅니다.
- **벤치마크 조건을 고정해야 합니다.** 생성 경로(UI/API)에 따라 skip 기본값이 다르고, 엔진(ACP/CLI)과 과금 방식에 따라 비용 기록 여부가 다릅니다.

### Phase 4 (경량화)

| 항목 | 지점 |
|---|---|
| GPT·Claude 이외 비활성화 | 먼저 `PAPERCLIP_ADAPTERS`(숨김만 됨)를 씁니다. 코드를 지운다면 5.1절의 등록 지점을 손봅니다. |
| CEO를 선택 사항으로 | `agents.reportsTo`, onboarding CEO 생성, `core-exec-team`의 `defaultInstall: true`, CEO 전용 skill 5개 |
| 프로젝트 단위 에이전트 | `agents`에 `projectId`가 없습니다. 활용할 수 있는 것은 `projects.leadAgentId`, `project_access_members`, `trustBoundary.projectIds` |
| 초기 상태 비우기 | `packages/teams-catalog/.../core-exec-team/TEAM.md`, built-in agent(`server/src/services/built-in-agents.ts:312-420`) |
| 불필요한 기능 후보 | `services/chat-channels`(214), `voice`(30), `public-mcp`(40), `connectors`(58), `google-workspace-rest-tools`(82), 샌드박스 provider 10종 |

### Phase 5 (핵심 엔진): 효과가 큰 순서
1. `skipTimerWhenNoActionableWork` 기본값을 true로 합니다 (`timer-policy.ts:65-70`, `routes/agents.ts:2238`, `skills/paperclip-board/SKILL.md:124,283`). 유휴 에이전트의 호출이 0이 됩니다.
2. 타이머 wake에 할 일 issue의 `issueId`를 실어 보냅니다 (`scheduling.ts:1415-1419`). issue lock 기준 병합이 적용되고, inbox 탐색과 fresh 세션이 사라집니다. 진행 중인 run이 있는 agent는 타이머 대상에서 뺍니다.
3. 프롬프트 다이어트
   - plan 본문을 revision hash로 비교해서 바뀌지 않았으면 생략합니다 (`task-markdown.ts:378-384`).
   - 정적 guidance는 system prompt에 한 번만 넣습니다.
   - skill manifest를 bundleKey에서 빼서, skill을 설치해도 resume이 깨지지 않게 합니다 (`claude-local/src/server/execute.ts:547-554`).
   - 이전 담당자가 같으면 `issue_assigned`도 resume합니다 (`run-state.ts:821`).
   - handoff, continuation, summary의 중복을 없앱니다.
4. SKILL.md(84KB)는 핵심 절차만 남기고 나머지를 `references/`로 옮깁니다.
5. 호출 상한
   - `maxDailyRuns`/`maxDailyCostCents`에 기본값을 둡니다.
   - `maxConcurrentRuns`를 20에서 1~2로 낮춥니다.
   - continuation 기본값을 2에서 1로 낮춥니다.
   - 댓글이 없을 때의 재시도 run은, resolver가 댓글을 만들었다면 생략합니다.
6. 순환 차단: issue별로 "agent가 쓴 댓글로 인한 wake가 연속 N회"이면 멈춥니다 (`queue.ts:5000-5130` 또는 `routes/issues.ts:20430-20483`).
7. 업무별 모델 선택: `assigneeAdapterOverrides.adapterConfig.model`/effort를 활용합니다(5.6절).
8. 취소와 재시도: `run-control.ts`, `retries.ts`는 이미 있습니다.

### Phase 6 (보안·신뢰성)
- 6.6절의 high 1~3을 먼저 처리합니다.
- 교차 검증과 근거 제공: 이번 분석 범위에서는 확인하지 않았습니다. 관련 테이블 `completion_contracts`와 `decisions`는 Phase 6 착수 때 따로 봐야 합니다.

---

## 8. 판단이 필요한 것

1. **upstream을 계속 따라갈지 여부.** 160만 줄 규모이고 upstream이 매우 활발합니다. Phase 4에서 코드를 크게 지우면 upstream 머지가 사실상 불가능해집니다.
   - (a) 설정과 기본값 위주로 바꾸고 diff를 작게 유지해 upstream을 계속 따라가거나
   - (b) 특정 커밋에서 갈라져 독자적으로 가는 것
   중 하나를 Phase 4 전에 정해야 합니다.
2. ~~**실행 환경: Windows native와 WSL2 중 무엇을 쓸지.**~~ **결정(2026-11-26): WSL2.** Windows에서는 runner, bwrap 샌드박스, 에이전트 프로세스 판별이 모두 동작하지 않고, 6.6절 #1이 그대로 적용되기 때문입니다. Phase 3 벤치마크와 이후 개발은 WSL2(Linux glibc)에서 합니다.
3. ~~**Phase 3 비용 기준.**~~ **결정(2026-11-26): Claude·Codex 모두 구독 로그인.** Codex(ChatGPT 구독)는 비용이 기록되지 않으므로 Phase 3 비교의 기본 지표는 **토큰 수**(input·cached·output)로 하고, 필요하면 rate card로 환산한 값을 참고치로 둡니다.

## 9. 확인하지 않은 것
- 라우트별 `assertCompanyAccess` 누락 여부 전수 조사, plugin 액터 인증, CSRF
- ACP 런타임(claude-agent-acp, codex-acp)이 실제로 비용을 보고하는지
- teams-catalog routine이 실제로 트리거를 만드는지, Claude가 SKILL.md 본문을 실제로 얼마나 자주 읽는지
- 4.3절의 "타이머 병렬 run" 추론
- 크기 수치는 파일 바이트 기준 추정이고, 실제 토큰은 Phase 3에서 측정합니다.
- **실측(2026-11-26, WSL Ubuntu, glibc 2.43):** 서버의 `GET /api/adapters`가 `claude_local`·`codex_local` 모두 `supportedRunners=["legacy"]`로 보고합니다. 5.5절의 "Linux에서는 새 에이전트가 runner를 쓴다"와 달리, 이 인스턴스에서는 runner 경로가 막혀 있고 기본 경로는 legacy ACP입니다. `test-environment`를 `runner=paperclip`으로 부르면 422 `agent_runner_unavailable`가 납니다. 원인(`server/src/services/agent-runner-selection.ts`의 `runnerAdaptersAvailable` 조건 중 무엇인지)은 아직 확인하지 않았고, Phase 3 전에 확인합니다.
