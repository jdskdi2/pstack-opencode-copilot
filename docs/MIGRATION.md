# Cursor/Claude → OpenCode 2 · Copilot 이관 (Migration)

이 문서는 pstack이 **Cursor용으로 쓰이던 것**을 OpenCode 2와 GitHub Copilot에서 쓰도록 옮길 때 무엇이 어떻게 달라지는지 정리합니다. "그냥 복사하면 어디서 깨지는지"를 파일 단위로 보여 주고, 이 저장소가 실제로 한 선택을 근거와 함께 적었습니다.

- 원본: Lauren Tan의 Cursor 스택 (`cursor/plugins/pstack`)
- 중간 포팅: Michael Denyer의 `pstack-claude` (Claude Code 비롯 여러 하네스)
- 이 저장소: 그중 **OpenCode 2 + GitHub Copilot**만 남겨 재배포 (v0.9.180, `dd13d7a` 기준)

> 표기: **확인** = 이 저장소 파일 또는 실제 실행으로 확인. **미확인** = 문서·코드에만 근거가 있고 이 환경에서 실행해 보지 못함.

## 1. 한눈에 보는 대응표

| 개념 | Cursor / Claude | OpenCode 2 | GitHub Copilot |
|---|---|---|---|
| 스킬 정의 파일 | `SKILL.md` + frontmatter | 같음(공용) | 같음(공용) |
| 스킬 ID | 디렉터리 이름 그대로 | `pstack-<디렉터리>` (`pstack-poteto-mode`) | 접두사 없음(`poteto-mode`) |
| 스킬 호출 | `Skill` 도구 / `/스킬이름` | `skill` 도구 + `pstack-...` ID | `skill` 도구 + 이름, 사용자 명령은 `/pstack:poteto-mode` |
| 슬래시 명령 | `/poteto-mode` | 없음(스킬 도구로 호출) | `/pstack:poteto-mode` |
| 서브에이전트 | `Agent` + `subagent_type: pstack:poteto-agent` | `subagent` + `agent: pstack:poteto-agent` | `task` + `agent_type: pstack:poteto-agent` |
| 파일 읽기/셸 | `Read` / `Bash` | `read` / `shell` | `view` / `bash` |
| 사람에게 질문 | `AskUserQuestion` | `question` 도구 | `ask_user` |
| 할 일 목록 | `TodoWrite` | `todowrite` | 세션 DB의 `todos` |
| 세션 시작 지침 | `SessionStart` 훅 | `ctx.session.hook("context")` (매 모델 스텝) | `SessionStart` 훅(첫 메시지 제출 후, 첫 모델 턴 전) |
| 도구 실행 전 검사 | `PreToolUse` 훅 | (해당 없음 — 권한은 `ctx.permission`) | `PreToolUse` 훅 |
| 모델 지정 | 별칭(`opus`, `sonnet` 등) | `providerID/modelID` (+`#variant`) | `task` 도구의 `model` enum + `reasoning_effort` |
| 모델 시트 | `~/.claude/pstack-models.md` | `~/.config/opencode/pstack-models.md` | `~/.copilot/pstack-models.md` |
| 플러그인 매니페스트 | `.claude-plugin/plugin.json` | 루트 `package.json`의 `exports["./server"]` | `.github/plugin/plugin.json` (+ `.claude-plugin/` 폴백) |
| 마켓플레이스 | `.claude-plugin/marketplace.json` | (없음 — git 패키지로 설치) | `.github/plugin/marketplace.json` (폴백 `.claude-plugin/`) |
| 설치 명령 | `/plugin` 등 | `opencode plugin add 'github:owner/repo#main'` | `copilot plugin marketplace add owner/repo` → `copilot plugin install pstack@repo` |
| 설치 경로 | `~/.claude/plugins/...` | `~/.cache/opencode/npm/git-.../node_modules/<pkg>` | `~/.copilot/installed-plugins/<marketplace>/<plugin>` |
| 전역 설정 | `~/.claude/settings.json` | `~/.config/opencode/opencode.json(c)` | `~/.copilot/settings.json` |
| 지침 파일 | `CLAUDE.md` | `AGENTS.md` | `AGENTS.md`, `.github/copilot-instructions.md`, `~/.copilot/copilot-instructions.md` |

## 2. Cursor 전용이라 OpenCode에서 "그냥은 안 붙는" 부분

이 저장소가 실제로 손댄 지점입니다. 스킬 본문은 그대로 두고 **포장**만 바꿨습니다.

### 2.1 플러그인 로더가 다르다

Cursor/Claude는 플러그인 디렉터리와 매니페스트를 읽지만, OpenCode 2는 **패키지의 `exports["./server"]`**를 서버 플러그인 진입점으로 씁니다. 루트 `package.json`이 없으면 `opencode plugin add`가 로드할 파일을 찾지 못합니다.

```json
// 이 저장소 루트 package.json (before: 플러그인 매니페스트만 있었음)
{
  "name": "pstack-opencode-copilot",
  "private": true,
  "exports": { "./server": "./plugins/pstack/opencode/index.js" }
}
```

### 2.2 훅 이벤트 이름과 실행 지점이 다르다

| | Cursor/Claude | OpenCode 2 |
|---|---|---|
| 세션 시작 | `SessionStart` 훅 1회 | `context` 훅이 **매 모델 요청**마다 |
| 지침 넣는 방법 | stdout으로 컨텍스트 출력 | `event.system.push({ type: "text", text })` |
| 서브에이전트 세션 | 별도 컨텍스트 | 같은 훅이 불리므로 `session.parentID`로 걸러야 함 |

그래서 OpenCode 어댑터에는 "루트 세션일 때만, 스킬이 전부 등록됐을 때만 주입"이라는 조건이 붙습니다. Claude의 훅 파일을 그대로 가져오면 (1) 이벤트가 없어서 실행되지 않고, (2) 설령 실행돼도 출력 형식이 달라 컨텍스트에 들어가지 않습니다.

### 2.3 스킬 ID 규칙이 다르다

- OpenCode: 같은 이름의 스킬이 여럿 있을 수 있어 **`pstack-` 접두사**를 붙입니다.
- Copilot: 접두사 없이 `SKILL.md`의 `name`을 씁니다. 대신 사용자 슬래시 명령은 `/pstack:poteto-mode`처럼 플러그인 이름이 붙습니다.

그래서 같은 `SKILL.md`를 두 런타임이 서로 다른 ID로 부릅니다. 스킬 본문 안의 "`pstack:how`를 불러라" 같은 문장은 그대로 두고, 각 런타임의 참조 문서가 번역합니다.

```text
# skills/poteto-mode/references/opencode-tools.md (발췌)
OpenCode 2 loads the native pstack plugin, which registers each skill as `pstack-<name>`.
Invoke `pstack:how` as `pstack-how` with the `skill` tool ...
Map `Read` to `read`, `Bash` to `shell`, and the `Skill` tool to `skill`.
```

### 2.4 모델 참조 방식이 다르다

Cursor/Claude는 `opus`, `sonnet` 같은 별칭을 씁니다. OpenCode는 `providerID/modelID`만 받고, **effort 필드가 없습니다**(변형은 `#variant`). Copilot은 `task` 도구의 `model` enum에 있는 ID만 받습니다.

```markdown
# OpenCode 시트 (templates/opencode-pstack-models.md)
feature, refactoring: github-copilot/claude-sonnet-5.5
bug-fix: github-copilot/claude-opus-5.5
session hook: on
```

```markdown
# Copilot 시트 (templates/copilot-pstack-models.md)
feature, refactoring: claude-sonnet-5.5
bug-fix: gpt-6.2-sol
default effort: session
session hook: on
```

- OpenCode: `@xhigh` 같은 effort 접미사를 쓰지 않습니다.
- Copilot: `@xhigh`와 `default effort:`를 씁니다.
- 두 시트 모두 "계정에서 실제로 열거되는 모델만" 적어야 합니다. 예시 값은 예시일 뿐입니다.

### 2.5 경로 규약이 다르다

| 무엇 | Cursor/Claude | OpenCode 2 | Copilot |
|---|---|---|---|
| 설정 디렉터리 | `~/.claude` | `${XDG_CONFIG_HOME:-~/.config}/opencode` | `${COPILOT_HOME:-~/.copilot}` |
| 플러그인 설치 위치 | `~/.claude/plugins/...` | `~/.cache/opencode/npm/git-<repo>-<hash>/<ts>/node_modules/<pkg>` | `~/.copilot/installed-plugins/<marketplace>/<plugin>` |
| 플러그인 루트 변수 | `${CLAUDE_PLUGIN_ROOT}` | (없음 — `import.meta.url` 기준 상대 경로) | `${COPILOT_PLUGIN_ROOT}` (별칭 `CLAUDE_PLUGIN_ROOT`, `PLUGIN_ROOT`) |
| 세션 기록 | `~/.claude/projects/` | OpenCode DB(`~/.local/share/opencode/opencode.db`) | `~/.copilot/sessions` 계열 |

OpenCode 플러그인은 설치 위치가 매번 달라지므로, 코드에서 `import.meta.url`로 자기 위치를 구해 `skills/`·`hooks/`를 찾습니다. Copilot 훅은 CLI가 넣어 주는 `COPILOT_PLUGIN_ROOT`를 씁니다.

## 3. 그대로 가져온 것 / 다시 쓴 것 / 버린 것

### 그대로 (파일 복사)

| 파일 | 이유 |
|---|---|
| `plugins/pstack/skills/**` (69개) | 워크플로·원칙의 본체. 런타임과 무관 |
| `plugins/pstack/agents/*.md` (4개) | 시스템 프롬프트. 이름을 유지해야 스킬이 부르는 이름과 맞음 |
| `plugins/pstack/hooks/*.awk`, `*.sh`, `*.ps1`, `session-start-*.md` | 여러 런타임이 공유하는 훅 구현 |
| `plugins/pstack/lib/model-sheet.mjs` | 의존성 없는 시트 파서(OpenCode 플러그인이 직접 import) |
| `plugins/pstack/models.json` | 역할 정의 원본 |

### 다시 쓴 것

| 파일 | before → after | 이유 |
|---|---|---|
| 루트 `package.json` | `pi`/`omp` 설정·peerDependencies 제거, `exports["./server"]` 유지, `private: true` | 이 리포는 OpenCode 2 서버 플러그인만 배포 |
| `.github/plugin/marketplace.json` | 새로 추가(이름 `pstack-opencode-copilot`, 소스 `./plugins/pstack`) | Copilot 마켓플레이스 이름이 설치 명령의 `@` 뒤 이름이 됨 |
| `.claude-plugin/marketplace.json` | 이름·owner·source를 이 저장소 기준으로 | Copilot이 `.github`를 못 읽을 때의 폴백 |
| `plugins/pstack/.github/plugin/plugin.json` | `displayName`·`description`·`homepage`·`repository`·`keywords` 수정, `hooks` 필드 유지 | 이 저장소의 정체성 표시 + Copilot 훅 연결 |
| `plugins/pstack/.claude-plugin/plugin.json` | 같은 메타데이터 수정(`hooks` 없음) | Claude 형식 폴백용 |
| `plugins/pstack/opencode/index.js` | 스킬 등록 루프를 한 줄로 정리 | 동작 변화 없음(가독성) |
| `docs/`, `templates/`, `README.md`, `NOTICE.md` | 새로 작성 | 설치·검증·이관 문서 |

### 버린 것

| 대상 | 이유 |
|---|---|
| `pi/`, `omp/`, `vibe/`, `grok/` 어댑터 | 이 저장소는 OpenCode 2 + Copilot만 대상 |
| `.antigravity-plugin/`, `.codex-plugin/`, `.grok-plugin/`, `.muse-plugin/` | 다른 하네스용 매니페스트 |
| 루트 `hooks.json`(Antigravity용) | OpenCode/Copilot은 쓰지 않음 |
| `kimi.plugin.json` | Kimi 전용 |

> 버린 것은 **파일만**입니다. 여러 런타임이 공유하던 `hooks/session-start.sh` 안의 분기(`claude`, `codex`, `agy`, `muse`, `vibe`, `copilot`)는 그대로 남겨 두었습니다. 나중에 다른 런타임을 다시 붙일 때 스크립트를 안 고쳐도 되게 하려는 것입니다.

## 4. 검증에서 드러난 차이

| 차이 | 확인 방법 | 결론 |
|---|---|---|
| OpenCode는 라우팅 지침을 **매 모델 스텝** 주입 | 나가는 요청 본문 캡처 | `context` 훅이 매번 돈다는 문서 설명과 일치. 요청마다 지침이 들어감 |
| 스킬 목록은 **세션이 있을 때만** 조회됨 | `/api/skill`을 세션 전후로 호출 | 세션 없으면 `data: []`. "스킬이 없다"는 뜻이 아님 |
| 작은 작업은 라우팅되지 않음 | 한 파일 한 줄 수정 프롬프트 | 지침의 예외 조항대로 스킬을 부르지 않음(버그 아님) |
| 모델 시트는 `instructions`로 로드 | `context/raw`에 `agents_local` 파트(1,898자) | OpenCode 2.4.6에서 실제로 로드됨 |
| Copilot은 설치만으로 스킬 69개 노출 | `copilot skill list` | 인증 없이 확인 가능 |
| Copilot 훅은 스크립트 단위로는 정상 | 모의 입력으로 직접 실행 | `additionalContext` JSON, `allow`/`deny` 판정 모두 의도대로 |

## 5. 함정 목록

1. **플러그인 로더 차이** — 매니페스트만 옮기고 `exports["./server"]`를 빠뜨리면 OpenCode가 조용히 로드하지 않습니다. `opencode debug agents`로 확인하세요.
2. **훅 이벤트 이름** — `SessionStart`를 OpenCode에 그대로 두면 실행되지 않습니다. OpenCode는 `session.hook("context")`입니다.
3. **서브에이전트 세션에도 지침이 들어감** — `session.parentID`를 확인하지 않으면 자식 세션에도 라우팅 지침이 들어가 토큰을 낭비합니다.
4. **스킬 ID 충돌** — `pstack-` 접두사가 없으면 동명 스킬과 충돌해 `ctx.skill.transform`에서 무시될 수 있습니다.
5. **effort 필드** — OpenCode `subagent`에는 effort 필드가 없습니다. `@xhigh`를 ID에 붙이면 모델을 못 찾습니다.
6. **모델 ID 추측** — `opencode models`/Copilot `task` enum에 실제로 나온 ID만 시트에 적어야 합니다. 예시 값을 그대로 쓰면 `pstack:*` 호출이 거부됩니다(Copilot).
7. **`opencode plugin check` 오탐** — 설치 직후 `No package plugins found`가 나옵니다. 설치는 정상일 수 있으니 `debug agents`로 판정하세요.
8. **`/api/skill` 빈 목록** — 세션이 없으면 빈 배열입니다. 스킬 확인은 실제 호출이나 요청의 `skill-guidance`로 하세요.
9. **Copilot 경로 샌드박스** — 플러그인 내부 파일 읽기는 `PreToolUse` 훅이 승인하거나 `--add-dir`가 필요합니다. Windows에서는 훅이 승인하지 못합니다.
10. **Copilot 플러그인 매니페스트 탐색 순서** — `.plugin/` → `plugin.json` → `.github/plugin/` → `.claude-plugin/` 순입니다. 루트에 `plugin.json`을 두면 `.github` 쪽 `hooks` 설정이 무시됩니다.
11. **Copilot `command` vs `bash`** — `command`는 크로스 플랫폼 폴백입니다. Windows 전용 동작이 필요하면 `powershell`을 따로 적어야 합니다.
12. **Copilot 인증** — 설치·스킬 목록은 인증 없이 되지만, 세션 실행은 GitHub 인증이 필요합니다. `GH_TOKEN`이 무효면 "token found but could not be validated"로 멈춥니다.

## 6. 이 저장소를 다른 런타임으로 다시 넓히려면

1. 상위 `pstack-claude`에서 해당 런타임 디렉터리(`pi/`, `omp/` 등)와 매니페스트를 가져옵니다.
2. 루트 `package.json`에 그 런타임의 설정 블록을 다시 넣습니다.
3. `hooks/session-start.sh`의 분기는 이미 있으므로 그대로 씁니다.
4. 매니페스트의 `name`/`homepage`를 이 저장소 기준으로 바꿉니다.
5. `docs/VERIFICATION.md`의 재현 절차로 그 런타임 항목을 추가 검증합니다.
