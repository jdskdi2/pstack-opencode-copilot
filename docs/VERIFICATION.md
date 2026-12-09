# 검증 기록 (Verification)

이 문서는 이 저장소(`jdskdi2/pstack-opencode-copilot`)가 OpenCode 2와 GitHub Copilot에서 **실제로 어디까지 동작하는지** 확인한 기록입니다. 결론만 적지 않고, 어떤 명령을 어떤 환경에서 실행해 무엇을 보았는지 순서대로 남겼습니다. 같은 검증을 다시 돌릴 수 있도록 재현 절차도 마지막에 있습니다.

검증 대상 커밋: `a013174` (main, 2026-12-09 푸시)
검증일: 2026-12-10 (KST)

## 한 줄 결론

| 런타임 | 결과 |
|---|---|
| OpenCode 2 | **끝까지 동작 확인** — 설치, 에이전트 4개, 스킬 69개, 라우팅 주입, 버그 수정 워크플로 1건, 서브에이전트 호출, 모델 시트 토글까지 실제 실행으로 확인 |
| GitHub Copilot | **설치·스킬까지 확인, 세션 실행은 인증 필요** — 마켓플레이스 추가와 플러그인 설치(스킬 69개)는 확인. 모델 세션과 훅 자동 실행은 이 환경에 Copilot 인증이 없어 확인하지 못함(훅 스크립트는 모의 입력으로 직접 실행해 출력 확인) |

## 검증 환경

| 항목 | 값 |
|---|---|
| 호스트 | Linux 6.12.118 x86_64 컨테이너, 4 vCPU, 메모리 약 3.8 GiB (`MemTotal: 4023796 kB`) |
| 배포판 | `/etc/os-release` 없음(최소 이미지). 셸은 `sh`/`dash` |
| Node.js | v20.18.1 — 시스템에 없어 `/workspace/.tools/node-v20.18.1-linux-x64`에 내려 받아 PATH에 추가 |
| OpenCode | `@opencode/cli@2.4.6` (`opencode v2.4.6`), 호환 확인용으로 `2.5.1`도 별도 설치 |
| OpenCode 모델 | `opencode/big-pickle` (OpenCode 무료 제공 모델). **인증 없이 동작** — API 키를 만들거나 쓰지 않았음 |
| Copilot CLI | `@github/copilot@1.0.92` (npm). Node가 PATH에 있어야 실행됨 |
| Copilot 인증 | 없음. 이 환경의 `GH_TOKEN`은 무효 토큰이었고, 토큰을 빼면 "No authentication information found"로 멈춤 |
| 격리 | 검증마다 빈 `HOME` 디렉터리를 만들어 사용(예: `home2`, `home3`). 사용자의 실제 설정을 건드리지 않음 |

> 비밀값은 이 문서에 없다. 인증이 필요한 지점은 "인증 필요"로만 적었다.

## 항목별 결과

| # | 항목 | 방법 | 결과 |
|---|---|---|---|
| a | 플러그인 설치 | 빈 HOME에서 `opencode plugin add 'github:jdskdi2/pstack-opencode-copilot#main'` | 통과 |
| b | 에이전트 4개 등록 | `opencode debug agents` 출력을 JSON으로 파싱해 `pstack:` 접두사만 추림 | 통과 |
| c | 스킬 69개 등록·ID 규칙 | 세션 요청의 `skill-guidance` 목록, `skill` 도구 호출, 스킬 69개 frontmatter 이름 대조 | 통과 |
| d | 루트 세션 라우팅 주입 | 나가는 모델 요청 본문을 캡처해 지침 문자열 확인 + 행동 관찰(작업 크기에 따른 분기) | 통과 |
| e | 실제 워크플로 1건 | 실패하는 테스트가 있는 임시 리포에서 "재현 → 원인 조사 → 수정 → 재검증" 실행 | 통과 |
| e2 | 서브에이전트 호출 | `subagent` 도구에 `pstack:poteto-agent`로 위임 | 통과 |
| f | 모델 시트 | `instructions` 배열 로딩, `session hook: off` 토글 | 통과 |
| g | Copilot 설치 | `copilot plugin marketplace add` → `copilot plugin install` → `copilot plugin list` / `copilot skill list` | 통과 |
| g2 | Copilot 세션·훅 자동 실행 | `copilot -p` 실행 | **미검증** — 인증 필요 |
| g3 | Copilot 훅 스크립트 | `SessionStart`·`PreToolUse` 스크립트를 모의 입력으로 직접 실행 | 통과(스크립트 단위) |
| h | OpenCode 2.5.1 호환 | 같은 설치·에이전트·라우팅을 2.5.1에서 반복 | 통과 |

---

## a. 플러그인 설치

```bash
export HOME=/workspace/work/pstack-verify/home2   # 빈 디렉터리
opencode plugin add 'github:jdskdi2/pstack-opencode-copilot#main'
```

출력:

```text
Plugin "github:jdskdi2/pstack-opencode-copilot#main" installed and added to /workspace/work/pstack-verify/home2/.config/opencode/opencode.json
```

설치 직후 설정 파일은 다음과 같이 바뀝니다.

```json
{
  "plugins": [
    "github:jdskdi2/pstack-opencode-copilot#main"
  ]
}
```

**`opencode plugin check`의 두 가지 출력(둘 다 실제로 관찰됨)**

- `plugin add` **직후**: `No package plugins found` — 서버가 아직 패키지를 로드하기 전입니다. 이 상태에서도 플러그인은 정상 설치되어 있습니다.
- 서버가 한 번 로드한 뒤: `Server` / `pstack a013174 (current)` — 설치된 커밋이 보입니다.

그래서 설치 성공 판정은 `plugin check`가 아니라 `debug agents`로 해야 합니다.

## b. 에이전트 4개 등록

```bash
opencode debug agents
```

전체 11개 중 `pstack:`로 시작하는 4개가 나옵니다(모두 `subagent` 모드).

```text
pstack:comment-sicko                                  subagent
pstack:poteto-agent                                   subagent
pstack:thermo-nuclear-code-quality-review-subagent    subagent
pstack:thermo-nuclear-review-subagent                 subagent
```

합격 기준: 4개 ID가 모두 보이고 `mode`가 `subagent`일 것. 통과.

## c. 스킬 69개 등록과 ID 규칙

OpenCode의 `/api/skill`은 **세션이 없으면 빈 목록**(`data: []`)을 돌려줍니다. 실제로 세션을 만든 직후에도 빈 배열이 돌아온 경우가 있었으므로, 이 엔드포인트만으로 "스킬이 없다"고 판단하면 안 됩니다. 대신 모델 요청에 실제로 들어간 `skill-guidance` 지침을 확인했습니다.

```bash
# 세션을 하나 만든 뒤, 그 세션의 요청 구성을 본다
opencode api get "/api/experimental/session/<sessionID>/context/raw"
```

`skill-guidance` 파트(20,442자)의 목록을 세어 보면:

```text
total 71
pstack 69
other  ['opencode', 'report']   # OpenCode 내장 스킬 2개
```

- `pstack-<디렉터리 이름>` 규칙: 69개 전부 일치.
- 69개 `SKILL.md`의 frontmatter `name:` 값과 디렉터리 이름을 전부 대조 → **불일치 0건, 중복 0건**.
- 실제 호출 확인: `skill` 도구에 `{"id":"pstack-poteto-mode"}`를 넣어 호출되면, OpenCode가 캐시된 설치 경로의 `SKILL.md`를 읽어 모델에 넘깁니다(워크플로 실행 로그에서 확인).

## d. 루트 세션 라우팅 지침 주입

플러그인은 루트 세션의 매 모델 스텝에 `hooks/session-start-opencode.md`를 시스템 지침으로 밀어 넣습니다. 이 주입이 실제 요청에 들어가는지 확인하려고, **일회용 캐시 사본**(`~/.cache/opencode/npm/.../plugins/pstack/opencode/index.js`)에만 `http.request` 훅을 임시로 붙여 나가는 요청 본문을 파일로 떨어뜨렸습니다. 확인 후 그 사본은 원본으로 되돌렸고, 저장소 파일은 건드리지 않았습니다.

관찰:

```text
# 요청 본문은 gzip이므로 풀어서 확인
EXTREMELY_IMPORTANT  True
pstack-poteto-mode   True
```

즉 시스템 프롬프트에 다음 문구가 실제로 들어갑니다.

```text
<EXTREMELY_IMPORTANT>
You have pstack.

Invoke the `pstack-poteto-mode` skill and follow its instructions when a task meets any of these:
...
```

행동으로도 확인했습니다(모델: `opencode/big-pickle`, 프롬프트에 `poteto-mode`를 **쓰지 않음**).

| 상황 | 첫 도구 호출 | 해석 |
|---|---|---|
| 여러 파일에 중복 로직, 원인 미상 | `skill {"id":"pstack-poteto-mode"}` | 지침대로 라우팅됨 |
| 한 파일 한 줄 수정, 원인이 명확 | 바로 `shell`/`edit` (스킬 호출 없음) | 지침의 "작은 작업은 직접" 예외와 일치 |
| 같은 여러 파일 작업 + 시트에 `session hook: off` | 스킬 호출 없음 | 토글이 실제로 먹음 |

합격 기준: (1) 요청 본문에 지침 문자열이 있을 것, (2) 큰 작업에서 `pstack-poteto-mode`가 선택될 것, (3) `off`에서 선택되지 않을 것. 모두 통과.

## e. 실제 워크플로 1건 (재현 → 원인 조사 → 수정 → 재검증)

임시 리포(`pstack-verify-fixture`)를 만들어 다음 버그를 심었습니다.

- `src/cart.js`의 `applyCoupon(total, percent)`가 `Math.floor(total - discount)`로 반올림을 버림.
- `test/cart.test.js`에 "가장 가까운 원 단위로 반올림" 테스트 추가: 19,995원에 10% → 기대 17,996원, 실제 17,995원.
- 실패 상태 커밋 `c2051b5`를 만든 뒤, 아래 프롬프트로 실행.

```bash
opencode run --format json --auto -m opencode/big-pickle \
  "poteto-mode로 이 저장소의 실패하는 테스트를 재현하고 원인을 조사한 뒤 최소 수정으로 고치고, 같은 테스트로 재검증해줘. 마지막에는 무엇을 확인했는지 증거와 함께 짧게 보고해."
```

모델이 실제로 한 일(도구 호출 순서 요지):

1. `skill {"id":"pstack-poteto-mode"}` → `SKILL.md`와 참조 문서 읽기
2. `todo.md`에 단계 목록 작성
3. `npm test` 실행 → 실패 재현
4. `node -e`로 19995·10% 계산을 찍어 원인(0.5원 나머지) 확인
5. `src/cart.js` 한 줄 수정: `Math.floor` → `Math.round`
6. `npm test` 재실행, 경계값(0%, 0원 등) 추가 확인, `git diff` 제시

실패·통과 증거(모델이 최종 보고에 그대로 인용):

```text
Failing evidence (before fix)
not ok 3 - applyCoupon rounds to the nearest won
  Expected values to be strictly equal:
  17995 !== 17996
# tests 4
# pass 3
# fail 1
EXIT:1

Passing evidence (after fix)
ok 3 - applyCoupon rounds to the nearest won
# tests 4
# pass 4
# fail 0
EXIT:0
```

최종 보고에는 "무엇이 깨졌는지 / 근본 원인 / 수정 / 어떻게 검증했는지 / 원문 출력"이 모두 들어갔고, 스킬의 원칙(`Fix Root Causes`, `Prove It Works`, `Sequence Work into Verifiable Units`)을 근거로 들었습니다. 합격 기준: 실패 재현 → 최소 수정 → 같은 명령으로 재검증 → 증거 인용. 통과.

## e2. 서브에이전트(`pstack:poteto-agent`) 호출

```bash
opencode run --format json --auto -m opencode/big-pickle \
  "pstack:poteto-agent 서브에이전트를 하나 띄워서 test/checkout.test.js가 왜 실패하는지 분석하고 후보 원인 2개와 확인 방법을 정리해 달라고 해줘. 네가 직접 분석하지 말고 서브에이전트 결과만 요약해."
```

관찰된 도구 호출:

```json
{"tool":"subagent","input":{"agent":"pstack:poteto-agent","description":"Analyze checkout test failure","prompt":"..."}}
```

자식 세션(`ses_...`)이 백그라운드로 떠서 테스트를 실제로 실행하고, 실패 값(`17995 !== 17996`)과 후보 원인 2개를 돌려줬습니다. 부모는 그 결과만 요약했습니다. 통과.

## f. 모델 시트

1) `instructions` 배열 로딩(OpenCode):

```json
{
  "plugins": ["github:jdskdi2/pstack-opencode-copilot#main"],
  "instructions": ["/workspace/work/pstack-opencode-copilot/templates/opencode-pstack-models.md"]
}
```

같은 세션의 `context/raw`에 지침 파트가 추가된 것을 확인했습니다.

```text
agents_local | /workspace/work/pstack-opencode-copilot/templates/opencode-pstack-models.md | 1898 chars | core/instructions
```

2) `session hook` 토글: `~/.config/opencode/pstack-models.md`에 `session hook: off` 한 줄을 넣고 서비스를 재시작하면, 같은 여러 파일 작업에서도 `pstack-poteto-mode`가 자동 선택되지 않았습니다. 줄을 지우면 다시 선택됩니다. 통과.

## g. GitHub Copilot

### g1. 설치 (인증 없이 가능)

```bash
copilot plugin marketplace add jdskdi2/pstack-opencode-copilot
# Marketplace "pstack-opencode-copilot" added successfully.

copilot plugin install pstack@pstack-opencode-copilot
# Plugin "pstack" installed successfully. Installed 69 skills.

copilot plugin list
# Installed plugins:
#   • pstack@pstack-opencode-copilot (v0.9.180)
```

설치 경로는 문서와 같습니다.

```text
${COPILOT_HOME:-~/.copilot}/installed-plugins/pstack-opencode-copilot/pstack
```

스킬 목록도 인증 없이 확인됩니다.

```bash
copilot skill list
```

`copilot`이 내는 스킬 71개 중 69개가 이 플러그인의 스킬이고, 나머지 2개(`customize-cloud-agent`, `github-pr-media`)는 Copilot 내장입니다.

### g2. 세션 실행 (미검증 — 인증 필요)

```bash
copilot -p "Say OK"
```

```text
Error: Authentication token found but could not be validated.
  Failed to fetch GitHub CLI user login (401): GitHub returned: Bad credentials
...
To authenticate, you can use any of the following methods:
  • Start 'copilot' and run the '/login' command
  • Set the COPILOT_GITHUB_TOKEN, GH_TOKEN, or GITHUB_TOKEN environment variable
  • Run 'gh auth login' to authenticate with the GitHub CLI
```

무효 토큰을 빼면 `No authentication information found`로 멈춥니다. 이 환경에는 Copilot 자격이 없어 **모델 세션·훅 자동 실행·슬래시 명령은 확인하지 못했습니다.** 인증은 사용자가 자기 계정으로 해야 하는 단계입니다(토큰을 만들거나 대신 로그인하지 않았습니다).

### g3. 훅 스크립트 (모의 입력으로 직접 실행)

설치된 플러그인 경로에서 `COPILOT_PLUGIN_ROOT`·`COPILOT_HOME`을 주고 스크립트를 직접 실행했습니다.

`SessionStart`(`hooks/session-start.sh copilot`) 출력:

```json
{"additionalContext":"<EXTREMELY_IMPORTANT>\nYou have pstack.\n\nInvoke the `pstack:poteto-mode` skill ..."}
```

`PreToolUse`(`hooks/pre-tool-use.sh`) 판정:

| 입력 | 출력 |
|---|---|
| `view` of 플러그인 내부 파일 | `{"permissionDecision":"allow"}` |
| `task` with `agent_type: pstack:poteto-agent`, 시트에 없는 모델 | `{"permissionDecision":"deny", ...}` (이유에 시트에 저장된 모델 목록을 명시) |
| 같은 호출, 시트에 저장된 모델 | 출력 없음(= 평소 권한 흐름) |
| 시트가 없을 때 | 출력 없음(= 평소 권한 흐름) |

즉 스크립트 로직은 의도대로 동작합니다. 다만 **Copilot CLI가 세션 시작 시 이 훅을 실제로 불러 실행하는지**는 g2의 인증 문제로 확인하지 못했습니다.

## h. OpenCode 2.5.1 호환

`@opencode/cli@2.5.1`(이 글 작성 시 최신)에서도 `plugin add` → `debug agents` 4개 → 같은 여러 파일 작업에서 `pstack-poteto-mode` 자동 선택까지 동일하게 동작했습니다. 문서의 기준 버전은 2.4.6이지만 2.5.x에서도 설치 경로가 깨지지 않습니다.

## 실패·미검증 항목과 후속

| 항목 | 상태 | 원인 | 후속 |
|---|---|---|---|
| Copilot 세션·훅 자동 실행 | 미검증 | Copilot 인증 없음 | 사용자가 `copilot` → `/login` 후 `copilot -p`로 확인. 확인되면 이 표를 갱신 |
| Copilot 앱(VS Code 등) 동작 | 미검증 | GUI 환경 없음 | CLI 확인 후 앱에서 `/skills list`, `/agent`로 확인 |
| Copilot Windows `--add-dir`·PowerShell 훅 | 미검증 | Windows 없음 | Windows 사용자 확인 필요 |
| `copilot -p` computer-use 캐시 이슈 | 미검증 | 세션 실행 자체가 안 됨 | 인증 후 재현 여부 확인 |
| OpenCode `opencode plugin check` | 확인 | 설치 직후와 로드 후 출력이 다름 | 문서에 두 상태를 모두 적음(이 문서 a절) |

## 재현 방법

```bash
# 0) 도구 준비 (Node가 없는 환경 기준)
#    Node 20.x 바이너리를 받아 PATH에 추가한 뒤
mkdir -p /tmp/pstack-tools && cd /tmp/pstack-tools
npm i @opencode/cli@2.4.6

# 1) 빈 HOME으로 격리
export HOME=/tmp/pstack-verify-home && mkdir -p "$HOME"
export PATH="/tmp/pstack-tools/node_modules/.bin:$PATH"

# 2) 설치와 등록 확인
opencode plugin add 'github:jdskdi2/pstack-opencode-copilot#main'
opencode debug agents            # pstack: 4개
opencode plugin check            # 직후에는 No package plugins found 일 수 있음

# 3) 라우팅·워크플로 (실패하는 테스트가 있는 아무 리포에서)
opencode run --format json --auto -m opencode/big-pickle \
  "테스트 하나가 실패하고 있어. 원인을 찾아서 고쳐줘. 수정은 최소로."
# 여러 파일/원인 미상 작업이면 첫 도구 호출이 skill {"id":"pstack-poteto-mode"} 인지 확인

# 4) 요청에 실제로 들어간 지침 확인
opencode api get "/api/experimental/session/<sessionID>/context/raw"

# 5) Copilot (설치까지만 인증 없이 가능)
npm i @github/copilot@1.0.92
copilot plugin marketplace add jdskdi2/pstack-opencode-copilot
copilot plugin install pstack@pstack-opencode-copilot
copilot skill list
copilot -p "Say OK"              # 인증이 없으면 여기서 멈춤
```

## 이 검증에서 쓰지 않은 것

- 결제, 계정 생성, 유료 모델 구독
- 토큰·비밀번호 생성 또는 출력
- 사용자의 실제 `~/.config/opencode`, `~/.copilot` 변경 (전부 별도 HOME에서 수행)
