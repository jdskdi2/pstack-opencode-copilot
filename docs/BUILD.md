# 이 패키지를 어떻게 만들었나 (Build)

이 문서는 `jdskdi2/pstack-opencode-copilot`이 **어떤 파일로 어떻게 구성되어 있는지** 설명합니다. 설치 매뉴얼이 아니라, 코드를 읽거나 고치려는 사람을 위한 안내입니다. 실제 파일에서 가져온 코드와 경로만 적었습니다.

- 기준 커밋: `a013174`
- 상위 프로젝트: `michael-denyer/pstack-claude` v0.9.180 (`dd13d7a`), 그 원본은 Lauren Tan의 Cursor 스택
- 이 저장소의 일: 스킬 본문을 고치지 않고, **OpenCode 2와 GitHub Copilot에서 설치·실행되도록 포장**하고 문서·템플릿을 더한 것

## 1. 리포 레이아웃

```text
.
├── package.json                       # OpenCode 2 진입점: exports["./server"]
├── README.md
├── NOTICE.md                          # 출처·기준 리비전
├── LICENSE
├── docs/
│   ├── SETUP.md                       # 설치·설정 매뉴얼
│   ├── VERIFICATION.md                # 실제 검증 기록
│   ├── BUILD.md                       # 이 문서
│   └── MIGRATION.md                   # Cursor/Claude → OpenCode 2 · Copilot 이관
├── templates/
│   ├── opencode.jsonc                 # OpenCode 설정 예시(plugins + instructions)
│   ├── opencode-pstack-models.md      # OpenCode 역할별 모델 시트
│   └── copilot-pstack-models.md       # Copilot 역할별 모델 시트
├── .github/plugin/
│   ├── marketplace.json               # Copilot 마켓플레이스 카탈로그(우선 탐색)
│   └── …                              # (플러그인 쪽 매니페스트는 아래)
├── .claude-plugin/
│   └── marketplace.json               # 같은 카탈로그의 폴백 위치
└── plugins/pstack/
    ├── .github/plugin/plugin.json     # Copilot 플러그인 매니페스트(hooks 지정)
    ├── .claude-plugin/plugin.json     # 메타데이터만 있는 Claude 형식 매니페스트
    ├── package.json                   # 플러그인 번들 메타데이터
    ├── opencode/index.js              # OpenCode 2 서버 플러그인
    ├── skills/                        # 스킬 69개(공용)
    ├── agents/                        # 서브에이전트 정의 4개
    ├── hooks/                         # Copilot 훅 스크립트·지침, 세션 지침 MD
    ├── lib/model-sheet.mjs            # 모델 시트 파서(무의존성)
    └── models.json                    # 역할 정의 원본
```

루트 `package.json`은 **빌드 산출물이 아니라 진입점 선언**입니다.

```json
{
  "name": "pstack-opencode-copilot",
  "version": "0.9.180",
  "private": true,
  "exports": {
    "./server": "./plugins/pstack/opencode/index.js"
  }
}
```

`opencode plugin add 'github:...'`가 이 패키지를 git으로 받아 설치하고, `exports["./server"]`가 가리키는 파일을 서버 플러그인으로 로드합니다. **빌드 스텝이 없는 이유**는 세 가지입니다.

1. 코드가 순수 JS(`.js`, `.mjs`)이고 TypeScript 컴파일이 필요 없습니다.
2. 의존성이 없습니다(모델 시트 파서도 Node 내장 모듈만 씀).
3. OpenCode가 GitHub 저장소를 그대로 설치하므로, 저장소에 있는 파일이 곧 배포물입니다.

## 2. OpenCode 2 서버 플러그인

파일: `plugins/pstack/opencode/index.js`

### 2.1 스킬 등록 — `pstack-<name>` ID

```js
const root = dirname(dirname(fileURLToPath(import.meta.url)));
const skillsDir = join(root, "skills");

function readSkills() {
  return readdirSync(skillsDir, { withFileTypes: true })
    .filter((entry) => entry.isDirectory())
    .map((entry) => {
      const path = join(skillsDir, entry.name, "SKILL.md");
      const { metadata, body } = readFrontmatter(path);
      return {
        id: `pstack-${entry.name}`,
        name: metadata.name,
        description: metadata.description,
        path,
        content: body,
      };
    });
}
```

핵심은 **ID 규칙**입니다. 디렉터리 이름 앞에 `pstack-`를 붙여 `pstack-poteto-mode` 같은 ID를 만듭니다. 이렇게 하는 이유는 OpenCode에 이미 같은 이름의 스킬이 있어도 충돌하지 않게 하고, 모델이 "이건 pstack 스킬"임을 ID만 보고 알 수 있게 하기 위해서입니다.

등록은 `ctx.skill.transform`으로 합니다. 이미 같은 ID가 있으면 건드리지 않습니다(사용자의 다른 플러그인·파일 스킬이 우선).

```js
await ctx.skill.transform((editor) => {
  for (const skill of skills) if (!editor.get(skill.id)) editor.add(skill);
});
```

### 2.2 서브에이전트 등록 — `pstack:` 이름 유지

```js
function readAgents() {
  return readdirSync(agentsDir)
    .filter((name) => name.endsWith(".md"))
    .map((name) => {
      const { metadata, body } = readFrontmatter(join(agentsDir, name));
      return { id: `pstack:${metadata.name}`, description: metadata.description, system: body };
    });
}
```

스킬 본문은 서브에이전트를 부를 때 Claude Code 이름(`pstack:poteto-agent`)을 그대로 씁니다. 그래서 **에이전트 ID를 Claude 이름과 똑같이** 등록합니다. 스킬 본문을 고치지 않아도 되게 하려는 선택입니다.

```js
await ctx.agent?.transform((editor) => {
  for (const agent of agents) {
    if (editor.get(agent.id)) continue;
    editor.update(agent.id, (entry) => {
      entry.mode = "subagent";
      entry.description = agent.description;
      entry.system = agent.system;
      entry.permissions.push({ action: "question", resource: "*", effect: "deny" });
    });
  }
});
```

- `editor.update`는 없는 ID면 새로 만들고, 있으면 그 에이전트를 고칩니다. 여기서는 없을 때만 만듭니다.
- `mode: "subagent"`로 내려야 메인 에이전트 목록에 뜨지 않고 `subagent` 도구로만 불립니다.
- `question` 권한을 막는 이유: OpenCode의 기본 서브에이전트도 사용자에게 질문할 수 없기 때문입니다. Claude 서브에이전트와 같은 제약을 맞춘 것입니다.

### 2.3 루트 세션 라우팅 주입

```js
const mandate = readFileSync(join(root, "hooks", "session-start-opencode.md"), "utf8");

await ctx.session.hook("context", async (event) => {
  const session = await ctx.session.get({ sessionID: event.sessionID });
  if (session.parentID || !hookEnabled()) return;

  const installed = new Map(
    (await ctx.skill.list()).data.map((skill) => [skill.id, skill.path])
  );
  if (skills.some((skill) => installed.get(skill.id) !== skill.path)) return;

  event.system.push({ type: "text", text: mandate });
});
```

- `context` 훅은 **모델 요청 직전**마다 돕니다. 도구를 쓰고 이어지는 스텝에도 다시 들어갑니다.
- `session.parentID`가 있으면(= 서브에이전트 세션) 주입하지 않습니다. 라우팅은 루트에서만 의미가 있습니다.
- 스킬이 전부 등록되어 있지 않으면 주입하지 않습니다. 지침이 "없는 스킬을 불러라"라고 말하는 상황을 막습니다.
- `hookEnabled()`는 `~/.config/opencode/pstack-models.md`에서 `session hook: off` 줄을 찾습니다(`lib/model-sheet.mjs`). 파일이 없거나 줄이 없으면 켜진 상태입니다.

에이전트 등록을 **맨 마지막**에 두는 것도 의도입니다. 에이전트 변환이 실패해도 라우팅 훅은 살아 있게 하려는 순서입니다(코드 주석에 적혀 있음).

## 3. GitHub Copilot 플러그인

### 3.1 매니페스트와 카탈로그

Copilot은 레거시 형식에서 `plugin.json`을 다음 순서로 찾습니다: `.plugin/plugin.json` → `plugin.json` → `.github/plugin/plugin.json` → `.claude-plugin/plugin.json`. 이 저장소는 앞의 두 개가 없으므로 **`.github/plugin/plugin.json`**이 선택됩니다.

```json
{
  "name": "pstack",
  "displayName": "pstack (OpenCode 2 + GitHub Copilot)",
  "version": "0.9.180",
  "hooks": "hooks/copilot-hooks.json"
}
```

`hooks` 필드가 Copilot용 훅 파일을 가리킵니다. `.claude-plugin/plugin.json`에는 같은 메타데이터만 있고 `hooks` 필드가 없습니다(Claude 형식 폴백용).

마켓플레이스 카탈로그는 두 곳에 있습니다. Copilot은 `.github/plugin/marketplace.json`을 먼저 봅니다.

```json
{
  "name": "pstack-opencode-copilot",
  "plugins": [
    { "name": "pstack", "source": "./plugins/pstack", "version": "0.9.180" }
  ]
}
```

`name`이 곧 `copilot plugin install pstack@pstack-opencode-copilot`의 `@` 뒤 이름입니다.

### 3.2 훅 구성

파일: `plugins/pstack/hooks/copilot-hooks.json`

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume|clear|compact",
        "hooks": [
          {
            "type": "command",
            "command": "sh \"${COPILOT_PLUGIN_ROOT}/hooks/session-start.sh\" copilot",
            "powershell": "powershell.exe -NoProfile -ExecutionPolicy Bypass -File \"$env:COPILOT_PLUGIN_ROOT/hooks/session-start.ps1\" copilot"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "view|task|bash",
        "hooks": [
          {
            "type": "command",
            "command": "sh \"${COPILOT_PLUGIN_ROOT}/hooks/pre-tool-use.sh\"",
            "powershell": "exit 0",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

- `SessionStart`: 세션이 시작·재개·clear·compact될 때 라우팅 지침을 넣습니다. Copilot은 이 훅의 stdout을 **JSON 한 객체**로 읽으므로 `{"additionalContext": "..."}`를 출력합니다.
- `PreToolUse`: `view`·`task`·`bash` 호출 전에 끼어들어 (1) 플러그인 내부 파일 읽기를 자동 승인하고, (2) 저장되지 않은 모델로 `pstack:*` 에이전트를 부르는 호출을 거부합니다.
- `command`는 Copilot에서 크로스 플랫폼 폴백 필드입니다(Unix에서 `bash` 대신 사용). `powershell`이 있으면 Windows에서는 그쪽이 우선합니다. `timeout`은 `timeoutSec`의 별칭입니다.
- Windows에서 `powershell: "exit 0"`인 이유: PowerShell 훅 어댑터를 쓰지 않을 때 아무 판정도 하지 않고 평소 권한 흐름으로 넘기기 위해서입니다.

### 3.3 훅 스크립트가 하는 일

**`hooks/session-start.sh`** — 런타임 이름(`claude`, `copilot`, `codex`, …)을 인자로 받아 해당 런타임의 모델 시트 경로를 고르고, 시트를 검사한 뒤 지침을 출력합니다. Copilot 분기만 보면:

```sh
copilot)
  sheet="${COPILOT_HOME:-$HOME/.copilot}/pstack-models.md"
  reader="${COPILOT_PLUGIN_ROOT}/skills/setup-pstack/scripts/read-sheet.sh"
  ;;
```

이후 `awk` 세 개(`json.awk` + `sheet.awk` + `copilot-context.awk`)를 이어 붙여 JSON을 만듭니다.

- 시트가 유효하면: 지침 본문 + 검사를 통과한 역할 줄만 컨텍스트에 넣습니다.
- 시트가 없거나 깨졌으면: 지침 + `setup-pstack` 안내를 넣습니다.
- `session hook: off`면: 지침 없이 시트의 역할 줄만 넣습니다.

**`hooks/copilot-context.awk`** — 지침 본문의 `</EXTREMELY_IMPORTANT>` 앞에 Copilot 전용 노트(스킬 이름이 `pstack:` 접두사인 점 등)를 끼워 넣고, `sheet.awk`가 검증한 역할 줄만 덧붙입니다. 시트 원문을 그대로 넣지 않는 이유는, 시트에 사용자가 쓴 다른 문장이 지침으로 새어 들어가지 않게 하기 위해서입니다.

**`hooks/pre-tool-use.sh` + `pre-tool-use.awk`** — stdin으로 들어온 호출 1건을 판정합니다.

```sh
out=$(LC_ALL=C PSTACK_ROOT="${COPILOT_PLUGIN_ROOT%/}" PSTACK_REAL_ROOT="$(cd "$COPILOT_PLUGIN_ROOT" && pwd -P)" \
  PSTACK_SHEET="${COPILOT_HOME:-$HOME/.copilot}/pstack-models.md" \
  PSTACK_SHEET_READER="${COPILOT_PLUGIN_ROOT}/skills/setup-pstack/scripts/read-sheet.sh" \
  awk -f "${COPILOT_PLUGIN_ROOT}/hooks/json.awk" \
  -f "${COPILOT_PLUGIN_ROOT}/skills/setup-pstack/scripts/sheet.awk" \
  -f "${COPILOT_PLUGIN_ROOT}/hooks/script-contracts.awk" \
  -f "${COPILOT_PLUGIN_ROOT}/hooks/pre-tool-use.awk") || out=
[ -z "$out" ] || printf '%s\n' "$out"
exit 0
```

- Copilot은 훅이 0이 아닌 종료 코드를 내면 호출을 거부합니다. 그래서 실패해도 항상 `exit 0`으로 끝내고, 판정이 없으면 아무것도 출력하지 않습니다.
- `view`/`Read`: 플러그인 설치 경로 아래 파일이면 `allow`.
- `task`/`Agent`: `pstack:` 에이전트 + `model`이 있을 때만 검사합니다. 시트가 유효하고 그 모델이 저장되어 있으면 통과, 아니면 `deny`와 이유를 출력합니다.
- 그 밖의 호출: 출력 없음(평소 권한 흐름).

### 3.4 모델 시트와 경로 규약

| 런타임 | 시트 경로 | 로드 방식 |
|---|---|---|
| OpenCode 2 | `${XDG_CONFIG_HOME:-~/.config}/opencode/pstack-models.md` | `opencode.json`의 `instructions` 배열 + 플러그인이 `session hook` 줄만 직접 읽음 |
| Copilot | `${COPILOT_HOME:-~/.copilot}/pstack-models.md` | `SessionStart` 훅이 검사해 역할 줄을 컨텍스트에 주입 |

Copilot에서 시트를 파일 도구로 다시 읽지 말라는 안내가 있는 이유는, 시트가 플러그인/워크스페이스 밖이라 경로 접근 권한을 묻기 때문입니다. 훅이 이미 읽어서 넣어 줍니다.

## 4. 스킬 69개를 옮길 때 지킨 규칙

| 규칙 | 내용 | 확인 |
|---|---|---|
| 본문 무수정 | `SKILL.md` 본문과 참조 문서를 고치지 않음 | 이 리포 커밋 이력에서 초기 임포트(`219d207`) 이후 `skills/`·`agents/`를 건드린 커밋 없음 |
| ID 규칙 | OpenCode에서만 `pstack-<디렉터리>` 접두사. Copilot은 접두사 없이 이름 그대로 | `skill-guidance` 69개, `copilot skill list` 69개 |
| frontmatter 보존 | `name`·`description`을 그대로 사용. 디렉터리 이름과 `name`이 같아야 ID가 어긋나지 않음 | 69개 전수 대조, 불일치 0 |
| 에이전트 이름 보존 | `pstack:poteto-agent` 등 Claude 이름 유지 | `debug agents` 4개 |
| 경로 참조 | 런타임별 경로는 각 런타임의 참조 문서(`skills/poteto-mode/references/opencode-tools.md` 등)가 담당 | 파일 존재 확인 |

**실제로 손댄 파일**(상위 `pstack-claude` 0.9.184와 비교)

- 루트 `package.json`: 이 저장소용으로 새로 작성(`exports["./server"]`, `private`, `pi`/`omp` 설정 제거)
- `.github/plugin/marketplace.json`: 새로 추가(마켓플레이스 이름·소스 경로)
- `.claude-plugin/marketplace.json`: 이름·owner·source를 이 저장소 기준으로 수정
- `plugins/pstack/.github/plugin/plugin.json`, `.claude-plugin/plugin.json`: 이름·홈페이지·키워드·설명 수정
- `plugins/pstack/opencode/index.js`: 스킬 등록 루프를 한 줄로 정리한 것 외 동작 변화 없음
- `plugins/pstack/package.json`: 설명·라이선스 필드 추가
- `plugins/pstack/hooks/session-start.ps1`: `catch` 블록 표기 정리(동작 동일)
- `docs/`, `templates/`, `README.md`, `NOTICE.md`: 이 저장소에서 새로 작성

> 비교는 상위 저장소의 현재 HEAD(0.9.184)로 했습니다. NOTICE에 적힌 기준 리비전 `dd13d7a`는 이 환경에서 받지 못해(원격에 해당 ref 없음) 파일 단위로 대조하지 못했습니다. 그래서 위 목록은 "0.9.184와 다른 파일"이지 "0.9.180에서 손댄 파일"의 완전한 목록은 아닙니다. 0.9.180 → 0.9.184 사이에 업스트림이 스킬·참조 문서를 갱신했기 때문에 `skills/` 아래에도 차이가 납니다.

## 5. 배포와 버전 관리

- **버전 핀**: `0.9.180`, 상위 `dd13d7a`. `NOTICE.md`에 적혀 있습니다.
- **출처 표기**: `LICENSE`에 Lauren Tan과 Michael Denyer의 저작권 고지를 모두 남기고, `NOTICE.md`에 원본·포팅 URL과 기준 리비전을 적습니다. 스킬 본문을 고치지 않았다는 사실도 여기에 적습니다.
- **설치 단위**: 저장소 루트가 곧 패키지입니다. `opencode plugin add`는 `#main` 브랜치를 따라가고, OpenCode가 시작 시·24시간마다 새 커밋을 확인합니다.
- **업스트림 재동기화 절차**(권장):
  1. 상위 저장소를 받아 `plugins/pstack/skills`, `agents`, `hooks`, `lib`, `models.json`을 비교한다.
  2. 스킬·에이전트·훅 스크립트는 **그대로** 복사한다.
  3. `plugins/pstack/opencode/index.js`는 상위와 diff해 이 저장소의 한 줄 정리만 다시 적용한다.
  4. 매니페스트의 `version`을 올리고 `NOTICE.md`의 기준 리비전을 갱신한다.
  5. `docs/VERIFICATION.md`의 재현 절차로 설치·에이전트·라우팅을 다시 확인한다.
  6. 검증한 커밋을 `docs/VERIFICATION.md` 맨 위에 적는다.

## 6. 읽는 순서

처음 보는 사람에게 권하는 순서입니다.

1. `README.md` — 무엇을 설치하는지, 검증 범위가 어디까지인지
2. `docs/SETUP.md` 1~2장 — OpenCode/Copilot 설치 명령
3. `plugins/pstack/opencode/index.js` — 이 패키지의 핵심 40줄(스킬·에이전트·라우팅)
4. `plugins/pstack/hooks/session-start-opencode.md` — 모델에게 실제로 주입되는 문구
5. `plugins/pstack/hooks/copilot-hooks.json` + `hooks/pre-tool-use.sh` — Copilot 쪽 진입점
6. `plugins/pstack/skills/poteto-mode/SKILL.md` — 워크플로가 어떻게 갈라지는지
7. `docs/MIGRATION.md` — 왜 이런 선택을 했는지(before/after)
8. `docs/VERIFICATION.md` — 무엇이 실제로 확인됐고 무엇이 안 됐는지
