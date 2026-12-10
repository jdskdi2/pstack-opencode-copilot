# pstack 설치·설정 매뉴얼 (OpenCode 2 · GitHub Copilot)

이 문서는 이 저장소(`jdskdi2/pstack-opencode-copilot`)를 설치하고, 역할별 모델을 정하고, 막혔을 때 빠져나오는 절차를 순서대로 다룹니다.

- 대상: OpenCode **2.x** (2.4.6에서 검증, 2.5.1에서도 동작 확인), GitHub Copilot CLI (설치는 1.0.92에서 확인, 세션 실행은 인증 필요로 미검증)
- 원본/포팅: Lauren Tan(`cursor/plugins/pstack`, MIT) → Michael Denyer(`michael-denyer/pstack-claude`, MIT) → 이 저장소(재배포)
- 라이선스·출처: [`../LICENSE`](../LICENSE), [`../NOTICE.md`](../NOTICE.md)

> 표기 규칙: **확인됨** = 이 저장소의 파일 또는 원본 문서·소스에서 직접 확인한 내용. **미확인** = 확인하지 못했거나 버전에 따라 달라질 수 있는 내용.
>
> 실제 검증 명령과 출력은 [`VERIFICATION.md`](VERIFICATION.md)에, 패키지 구조는 [`BUILD.md`](BUILD.md)에, Cursor/Claude에서의 이관은 [`MIGRATION.md`](MIGRATION.md)에 있습니다.

---

## 0. 준비물

| 항목 | 확인 명령 | 비고 |
|---|---|---|
| OpenCode 2 | `opencode --version` | 2.x여야 합니다. 1.x는 플러그인 API가 다릅니다. |
| Bun | `bun --version` | OpenCode가 플러그인 패키지를 Bun으로 설치합니다. |
| Git | `git --version` | Git 패키지 설치에 사용합니다. |
| Copilot CLI | `copilot --version` | 1.0.92에서 마켓플레이스 추가·설치·스킬 로드 확인. Node.js가 PATH에 있어야 합니다. 세션 실행은 GitHub 인증 필요(미검증). |
| 모델 접근 | OpenCode: `opencode models` / Copilot: 세션의 `task` 도구 `model` enum | **실제로 열거되는 모델만** 시트에 적습니다. |

Windows에서는 Git Bash(또는 WSL)를 권장합니다. Copilot 훅은 PowerShell 어댑터도 제공하지만 일부 기능이 제한됩니다(2.4절).

---

## 1. OpenCode 2에 설치

### 방법 A — Git 패키지 (권장)

한 줄로 설치하고, 업데이트도 OpenCode가 따라갑니다.

```bash
opencode plugin add 'github:jdskdi2/pstack-opencode-copilot#main'
```

- `#main`은 브랜치를 따라갑니다. OpenCode는 시작 시 그리고 24시간마다 새 버전을 확인합니다.
- 커밋 해시로 고정하면 자동 전진하지 않습니다. 고정했다면 `opencode plugin update`로 갱신하세요.
- 설치 직후 `opencode plugin check`가 "no package plugins"라고 보고할 수 있습니다. **OpenCode 2.4.6에서 실제로 확인한 결과, 이때도 플러그인은 정상 로드되어 있었습니다.** 설치 성공은 아래 `opencode debug agents`로 확인하세요.
- `opencode plugin add`는 설정 파일에 `"plugins"`(복수) 항목을 자동으로 써 줍니다.

**플러그인이 등록하는 것 (확인됨)**

- 스킬: `pstack-<name>` ID (예: `pstack-poteto-mode`, `pstack-how`)
- 에이전트: `pstack:poteto-agent`, `pstack:comment-sicko`, 리뷰 서브에이전트 2개 — OpenCode 서브에이전트로 등록
- 라우팅: 루트 세션의 매 모델 스텝마다 poteto-mode 지침 주입(컴팩션 이후 포함)

**설치 확인 (확인됨)**

```bash
opencode debug agents
```

OpenCode 2.4.6에서 `github:jdskdi2/pstack-opencode-copilot#main`을 설치한 뒤, 이 명령에 4개의 pstack 에이전트가 보이는 것을 확인했습니다. 2.5.1에서도 같습니다.

```text
pstack:poteto-agent                                  subagent
pstack:comment-sicko                                 subagent
pstack:thermo-nuclear-review-subagent                subagent
pstack:thermo-nuclear-code-quality-review-subagent   subagent
```

스킬까지 보려면 실행 중인 세션에서 `skill` 도구로 `pstack-poteto-mode`를 불러 보는 것이 가장 확실합니다. `opencode api get /api/skill`은 **세션이 없으면 빈 목록**을 돌려주므로(실측) 이것만으로 미등록이라 판단하면 안 됩니다. 모델 요청에 실제로 들어간 목록은 `opencode api get "/api/experimental/session/<sessionID>/context/raw"`의 `skill-guidance` 파트에서 볼 수 있습니다. 같은 ID의 다른 스킬이 먼저 잡혀 있으면 그 스킬을 정리해야 합니다.

**제거**

```bash
opencode plugin remove 'github:jdskdi2/pstack-opencode-copilot#main'
```

정확한 스펙을 넣어야 합니다. 설정 파일에서 직접 지웠다면 OpenCode를 재시작하세요.

### 방법 B — 로컬 체크아웃 경로

인터넷 없이 쓰거나, 파일을 직접 고쳐 볼 때 사용합니다.

```bash
git clone https://github.com/jdskdi2/pstack-opencode-copilot.git
```

`~/.config/opencode/opencode.json`(또는 `opencode.jsonc`)의 `plugins`(복수) 배열에 **`plugins/pstack/opencode` 디렉터리의 절대 경로**를 추가합니다.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "/home/<user>/pstack-opencode-copilot/plugins/pstack/opencode"
  ]
}
```

- Windows 예: `"C:/Users/<name>/pstack-opencode-copilot/plugins/pstack/opencode"`
- 체크아웃을 `git pull`로 갱신한 뒤에도 OpenCode를 재시작해야 반영됩니다.
- 방법 A와 동시에 넣지 마세요. 같은 플러그인이 두 번 로드됩니다.

### 방법 C — 스킬만 설치 (라우팅 없음)

플러그인 로더를 쓰지 않고 스킬 폴더만 복사하는 방식입니다. **자동 라우팅·서브에이전트 등록·모델 시트 자동 주입이 없습니다.**

```bash
mkdir -p ~/.config/opencode/skills
cp -R plugins/pstack/skills/* ~/.config/opencode/skills/
```

- 작업마다 `poteto-mode`를 직접 호출해야 합니다.
- 서브에이전트 타입·모델 매핑은 직접 처리해야 합니다.
- OpenCode 버전에 따라 스킬 탐색 경로가 다를 수 있으니, 설치 후 `skill` 목록에서 개수가 맞는지 확인하세요. **(미확인: 버전별 탐색 경로)**
- 스킬만 쓰는 경우 모델 시트는 `~/.config/opencode/AGENTS.md`에 붙이거나 `instructions`에 넣어 읽게 합니다.

### 방법 비교

| | A. Git 패키지 | B. 로컬 경로 | C. 스킬만 |
|---|---|---|---|
| 자동 라우팅 | ✅ | ✅ | ❌ |
| 서브에이전트 자동 등록 | ✅ | ✅ | ❌ |
| 업데이트 | `plugin update` / 자동 | `git pull` + 재시작 | 직접 복사 |
| 오프라인 | ❌ | ✅ | ✅ |
| 권장 상황 | 일반 사용 | 플러그인 수정·검증 | 스킬 몇 개만 쓸 때 |

---

## 2. GitHub Copilot에 설치

Copilot CLI와 GitHub Copilot 앱은 같은 `~/.copilot` 디렉터리를 공유합니다. 한 번 설치하면 둘 다 사용합니다.

### 2.1 설치

```bash
copilot plugin marketplace add jdskdi2/pstack-opencode-copilot
copilot plugin install pstack@pstack-opencode-copilot
```

- 마켓플레이스 이름은 `marketplace.json`의 `name` 필드에서 옵니다(저장소 이름과 같게 두었습니다). 플러그인 이름은 `pstack`입니다.
- 설치 후 **새 세션**을 시작해야 훅이 로드됩니다.
- 로컬 체크아웃을 시험하려면 `copilot plugin marketplace add /absolute/path/to/pstack-opencode-copilot`처럼 경로를 넘깁니다. `copilot plugin marketplace add`는 로컬 디렉터리·Git URL·`owner/repo#ref`를 모두 받습니다.

### 2.2 설치 확인

```bash
copilot plugin list
```

설치 경로는 `${COPILOT_HOME:-~/.copilot}/installed-plugins/pstack-opencode-copilot/pstack`입니다(마켓플레이스 이름/플러그인 이름 순).

세션에서 다음을 확인합니다.

- 설치 직후에는 `copilot plugin list`에 `pstack@pstack-opencode-copilot (v0.9.180)`이 보입니다.
- `copilot skill list`에 이 플러그인의 스킬 69개가 나옵니다(인증 없이 확인 가능).
- 첫 메시지를 보내려면 GitHub Copilot 인증이 필요합니다. `copilot`을 실행해 `/login`을 하거나, `COPILOT_GITHUB_TOKEN`/`GH_TOKEN`/`GITHUB_TOKEN`을 설정합니다. 인증 없이 `copilot -p`를 실행하면 "Authentication token found but could not be validated" 또는 "No authentication information found"로 멈춥니다.
- 인증 후 첫 메시지를 보내면 라우팅 지침이 컨텍스트에 들어옵니다(훅은 첫 메시지 제출 후, 첫 모델 턴 전에 실행).
- `/pstack:poteto-mode` 같은 슬래시 명령이 보입니다.
- 모델 시트가 없으면 첫 역할 스킬이 `setup-pstack`을 실행합니다.

### 2.3 Copilot 앱

CLI와 같은 설치를 공유합니다. 앱에서도 라우팅·에이전트 디스패치·`session hook: off`가 동작하는 것으로 수동 점검되었습니다(원본 문서 기준).

- VS Code의 에이전트 창은 `pstack:poteto-agent` 타입을 거부합니다. 이때는 `general-purpose`로 보내고 프롬프트에서 `poteto-mode/SKILL.md`의 절대 경로를 읽게 하세요.

### 2.4 Windows: `--add-dir`

Copilot은 파일 접근을 워크스페이스와 임시 폴더로 제한합니다. 플러그인 내부 파일(플레이북·레퍼런스·스크립트)을 읽으려면 접근 승인이 필요합니다.

- **POSIX(훅 활성)**: `PreToolUse` 훅이 플러그인 내부 `view`와 등록 스크립트 실행을 자동 승인합니다. 별도 조치가 없습니다.
- **Windows**: `PreToolUse` 훅의 `powershell` 문자열은 `exit 0`이라 아무 결정도 하지 않습니다. 그래서 플러그인 내부 읽기에 경로 접근 요청이 뜨고, `task` 모델 검증도 동작하지 않습니다.
- **훅이 없는 설치(스킬만)** 또는 위 경우에는 세션을 열 때 `--add-dir`를 넘깁니다.

```bash
copilot --add-dir "$HOME/.copilot/installed-plugins/pstack-opencode-copilot/pstack"
```

세션 중에는 `/add-dir <경로>`로 추가할 수 있습니다. **(미확인: 앱 UI의 동등 명령)**

그룹 정책이 PowerShell 실행 정책을 강제하는 머신에서는 훅 어댑터가 `-ExecutionPolicy Bypass`로 실행되지 못해 라우팅 지침이 로드되지 않습니다. 이 정책 변경은 되돌리기 어려우므로 조직 정책 담당자와 상의하세요.

### 2.5 `copilot -p`(비대화형) 제약과 우회

> 이 절은 원본 문서에 근거한 내용이며, 이 저장소의 검증 환경에서는 인증이 없어 재현하지 못했습니다(미확인).

CLI 1.0.92에서 CLI가 computer-use 실험 배정을 캐시하면, `copilot -p` 세션은 플러그인 스킬을 하나도 나열하지 않고 `skill` 호출이 "Skill not found"를 반환한다고 알려져 있습니다. **대화형 세션·훅·에이전트는 영향이 없다고 합니다.**

우회 순서:

1. **대화형 세션을 쓴다.** 가장 확실합니다.
2. **캐시를 지우고 `-p`를 다시 실행한다.** 원본 스모크 테스트가 매 `-p` 전에 이 파일을 지웁니다.
   ```bash
   rm -f ~/.cache/copilot/exp-cache.json
   # macOS: rm -f ~/Library/Caches/copilot/exp-cache.json
   ```
3. **스킬 파일을 직접 읽게 한다.** `-p`에서도 훅과 에이전트는 살아 있으므로, 프롬프트에 `.../skills/poteto-mode/SKILL.md`의 절대 경로를 넣고 `--add-dir`로 플러그인 경로를 허용합니다.

> Windows의 캐시 파일 위치는 확인하지 못했습니다. `%LOCALAPPDATA%` 아래 copilot 캐시 디렉터리에서 `exp-cache.json`을 찾아 지우세요. **(미확인)**

---

## 3. 모델 시트 (`pstack-models.md`)

pstack의 각 스킬은 역할별 기본 모델을 이름으로 부릅니다. 모델 시트는 그 이름을 **내 계정에서 실제로 쓸 수 있는 모델 ID**로 바꿔 주는 파일입니다.

### 3.1 역할 목록 (확인됨)

| 역할 | 쓰이는 스킬 | 성격 |
|---|---|---|
| `feature, refactoring` | poteto-mode | 구현·리팩토링 작업자 |
| `bug-fix` | poteto-mode | 버그 수정 |
| `perf-issue` | poteto-mode | 성능 문제 |
| `hillclimb` | poteto-mode | 측정 기반 개선 |
| `judgment and prose` | poteto-mode | 판단·문장 |
| `strongest judgment` | poteto-mode | 가장 어려운 판단 |
| `arena runners` | arena | 후보를 경쟁시키는 실행자 목록 |
| `arena cross-judge pool` | arena | 교차 심사 후보 풀(1명만 심사) |
| `swarm workers` | swarm | 병렬 작업자 기본값 |
| `interrogate reviewers` | interrogate | 독립 리뷰어 목록 |
| `thermos reviewers` | thermos | 리뷰어 |
| `no-comments reviewer` | no-comments | 주석 제거 리뷰어 |

패널 역할(`arena runners`, `arena cross-judge pool`, `interrogate reviewers`)은 쉼표 목록이고, **한 항목당 서브에이전트 1개**가 돕니다. 목록 길이가 곧 병렬 수입니다.

### 3.2 OpenCode 2 시트

- 경로: `${XDG_CONFIG_HOME:-~/.config}/opencode/pstack-models.md`
- 로드: `opencode.json`(또는 `opencode.jsonc`)의 `instructions` 배열에 그 경로를 추가
- 플러그인은 이 파일에서 **`session hook` 줄만** 직접 읽습니다. 역할 줄은 에이전트가 지침으로 읽습니다.

```bash
mkdir -p ~/.config/opencode
cp templates/opencode-pstack-models.md ~/.config/opencode/pstack-models.md
```

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["github:jdskdi2/pstack-opencode-copilot#main"],
  "instructions": ["~/.config/opencode/pstack-models.md"]
}
```

작성 규칙:

- 모델 ID는 `providerID/modelID`입니다. Copilot 공급자면 `github-copilot/claude-sonnet-5.5`처럼 씁니다.
- 변형(variant)은 `providerID/modelID#high`처럼 ID에 붙입니다. **`models` 명령에 실제로 나온 변형만** 쓰세요.
- `inherit-parent`/`auto`는 부모 세션 모델을 상속합니다(`model` 생략).
- **effort 접미사(`@xhigh`)와 `default effort` 줄은 쓰지 않습니다.** OpenCode `subagent` 도구에 effort 필드가 없습니다.
- 패널에 서로 다른 공급자를 넣으면 진짜 교차 검증이 됩니다. 같은 공급자만 있으면 스킬이 "다양성 미확립"으로 보고합니다.

예시(값은 예시이며, 반드시 `opencode models`로 확인):

```markdown
feature, refactoring: github-copilot/claude-sonnet-5.5
bug-fix: github-copilot/claude-opus-5.5
perf-issue: github-copilot/claude-opus-5.5
hillclimb: github-copilot/claude-opus-5.5
judgment and prose: github-copilot/claude-opus-5.5
strongest judgment: github-copilot/claude-fable-5
arena runners: github-copilot/claude-opus-5.5, github-copilot/gpt-6.2-sol, github-copilot/gemini-3-pro
arena cross-judge pool: github-copilot/gpt-6.2-sol, github-copilot/gemini-3-pro, github-copilot/claude-opus-5.5
swarm workers: github-copilot/claude-sonnet-5.5
interrogate reviewers: github-copilot/claude-opus-5.5, github-copilot/gpt-6.2-sol, github-copilot/gemini-3-pro
thermos reviewers: github-copilot/claude-sonnet-5.5
no-comments reviewer: github-copilot/claude-sonnet-5.5

session hook: on
```

> 참고: 일부 OpenCode 설치기는 "OpenCode 2는 `instructions` 배열을 로드하지 않는다"는 전제로 전역 `AGENTS.md`에 시트를 넣습니다. 이 플러그인은 자체 문서대로 `instructions`를 씁니다. 시트가 안 먹는 것 같으면 5장의 해당 항목을 보세요.

### 3.3 Copilot 시트

- 경로: `${COPILOT_HOME:-~/.copilot}/pstack-models.md`
- 로드: `SessionStart` 훅이 시트를 검사하고 **유효한 역할 줄만** 세션 컨텍스트에 주입합니다. 그래서 파일을 파일 도구로 다시 읽지 마세요(경로 권한을 묻습니다).
- 형식: 모든 역할에 줄이 있어야 하고, 값은 `inherit-parent`, `auto`, 또는 `task model` enum의 ID(+선택 `@level`)입니다.

```bash
cp templates/copilot-pstack-models.md ~/.copilot/pstack-models.md
```

자동으로 만들려면 세션에서 `setup-pstack`을 실행합니다. 이 스킬은 `ask_user`로 티어·패널 슬롯을 하나씩 물어보고, **사용자가 고르지 않은 모델은 절대 쓰지 않습니다.** `ask_user`가 없는 `-p` 세션에서는 시트를 쓰지 않습니다.

검증:

```bash
sh plugins/pstack/skills/setup-pstack/scripts/check-sheet.sh ~/.copilot/pstack-models.md
# → sheet ok
```

`sheet invalid:`가 나오면 지적된 줄을 고쳐 파일 전체를 다시 씁니다.

규칙:

- `default effort: session`은 부모 세션의 effort를 따릅니다. 값이 없는 역할은 여기서 돕니다.
- 역할 값 뒤 `@xhigh`는 그 서브에이전트만 해당 effort로 돕니다(`low`, `medium`, `high`, `xhigh`, `max`).
- 패널이 한 벤더뿐이면 시트에 `panel vendors: any`를 넣어야 검사를 통과합니다. 가능하면 벤더를 섞으세요.
- 시트가 유효한 동안 `PreToolUse` 훅은 **시트에 없는 모델로 보내는 `pstack:*` `task` 호출을 거부**합니다. 거부되면 다른 모델로 재시도하지 말고 시트를 고치세요.

### 3.4 멀티벤더 교차 검증 예시 (`arena` / `interrogate`)

`arena`는 같은 문제를 여러 후보에게 풀게 하고, `interrogate`는 여러 리뷰어에게 서로 다른 시각으로 diff를 까게 합니다. **모델이 같은 벤더면 같은 실수를 공유**하므로, 벤더를 섞는 것이 핵심입니다.

Copilot 시트 예시:

```markdown
arena runners: claude-opus-5.5, gpt-6.2-sol, gemini-3-pro
arena cross-judge pool: gpt-6.2-sol, gemini-3-pro, claude-opus-5.5
interrogate reviewers: claude-opus-5.5, gpt-6.2-sol, gemini-3-pro
```

- `arena runners` 3개 → 후보 3개가 각각 구현합니다.
- `arena cross-judge pool`은 **1명만** 심사합니다. 부모와 **다른 벤더**의 값을 목록 순서대로 시도합니다. 그래서 선호 순서로 적습니다. `inherit-parent`/`auto` 항목은 심사에 쓰이지 않습니다.
- `interrogate reviewers` 3개 → 리뷰 3개. 같은 벤더끼리 겹치는 지적은 신뢰도가 낮습니다.

OpenCode 시트에서는 같은 취지를 `github-copilot/...` ID로 적되, effort 접미사는 뺍니다. OpenCode는 "사용자가 명시적으로 요청한 경우에만 다른 공급자를 쓰고, 아니면 상속하며 다양성 미확립을 보고"합니다.

### 3.5 `session hook: off` 토글

라우팅 지침이 자동으로 개입하는 게 싫으면 시트에 정확히 이 줄을 넣습니다.

```markdown
session hook: off
```

| 런타임 | 효과 |
|---|---|
| OpenCode 2 | 플러그인이 매 모델 스텝 주입을 멈춥니다(시트만 읽음). |
| Copilot | `SessionStart` 훅이 지침을 넣지 않습니다. |
| Claude Code/Codex/Muse 등 | `PSTACK_SESSION_HOOK=off` 환경변수도 함께 동작(해당 런타임이 훅에 변수를 넘길 때). |

- 줄이 없거나 `on`이면 라우팅이 켜집니다.
- 라우팅을 꺼도 **스킬을 직접 호출하면 그대로 동작**합니다.
- 시트를 잘못 건드려 라우팅이 안 되는 것처럼 보이면, 먼저 이 줄이 `off`인지 확인하세요.

---

## 4. 사용법 차이

| 하는 일 | OpenCode 2 | GitHub Copilot |
|---|---|---|
| 스킬 호출 | `skill` 도구, `pstack-poteto-mode` | `skill` 도구, `poteto-mode`(접두사 없음) |
| 사용자 명령 | 스킬 도구 호출 | `/pstack:poteto-mode` (원본 문서에 bare `/<skill>` 실패 언급, 미확인) |
| 에이전트 디스패치 | `subagent`(`agent`, `description`, `prompt`) | `task`(`agent_type`, `model`, `mode`, `name`, `prompt`) |
| 병렬 실행 | `subagent` N회 | 한 응답에 `task` N회 |
| 백그라운드 | `subagent`의 `background: true` + `sessionID` | `mode: "background"` + `read_agent`/`write_agent` |
| 모델 지정 | ID에 `#variant` (effort 필드 없음) | `task`의 `model` + `reasoning_effort` |
| 사람에게 질문 | `question` 도구 | `ask_user`(단일 선택) |
| 할 일 목록 | `todowrite` | 세션 DB의 `todos` 테이블 |
| 지침 파일 | `AGENTS.md` | `AGENTS.md`, `.github/copilot-instructions.md`, `~/.copilot/copilot-instructions.md` |

첫 요청 예시:

```text
poteto-mode로 결제 실패가 간헐적으로 나는 문제를 잡아줘. 재현부터 하고, 원인 조사하고, 고친 뒤 같은 케이스로 다시 검증해줘.
```

### 4.1 실전 요청 예시 — 영상에서 확인된 형태

같은 뜻이라도 문장을 어떻게 주느냐로 라우터가 고르는 플레이북이 달라집니다. 아래는 pstack 실제 사용을 보여주는 유튜브 영상(조회수 기준 충족 8편, 2026-12-10 확인)에서 화면에 나온 형태를 요약한 것입니다.

**버그 수정 — 재현과 검증을 문장에 넣는다**

```text
poteto-mode 이 PR에는 스크롤이 가만히 있어도 750ms마다 어긋나는 버그가 있어.
repro first, then fix and verify.
```

- 영상에서는 이 요청이 bug-fix 플레이북으로 라우팅되고, 실패를 먼저 재현하는 테스트를 쓴 뒤에야 수정이 시작됩니다. 완료 조건이 "검증됨"인지 "테스트 통과"인지에 따라 결과가 갈리므로, 같은 면에서 다시 보이는 것까지 요구하세요.

**야간 실행 — 권한과 탈출구를 함께 준다**

```text
i'm going to bed. land the stack even if ci flakes. i want everything merged by morning.
```

- "지금 자러 간다"(세션 오버라이드) + "아침까지 머지"(완료 조건) + "CI가 흔들려도"(예외 허용) 형태입니다. 되돌리는 비용이 큰 작업이라면 머지는 사람이 남겨 두세요(2.7절 `autopilot-stack`).

**기능 추가 — 설계 확정을 먼저 시킨다**

```text
poteto-mode 할 일에 마감일을 넣고 지난 항목은 빨간색으로 보이게 해줘.
완료 조건: 새로고침해도 유지되고, 어제 날짜 항목이 빨간색으로 보인다.
```

- 영상 사례에서는 상태를 `completed`·`overdue` 불리언으로 따로 저장하지 않고, 완료 여부와 마감일만 저장한 뒤 지남을 날짜로 계산했습니다. 바로 이 판단을 `architect`가 먼저 확정합니다.

**이해부터 — 고치기 전에 원인과 이유를 찾는다**

```text
how does the pagination state work in this screen?
why was it built this way? check the commits and the PR discussion.
```

- `how`는 런타임 흐름을 추적하고, `why`는 연결된 MCP·CLI(Notion, Linear, Slack, Sentry 등)와 커밋·PR 기록을 뒤집니다. 영상에서 이 단계를 건너뛰고 바로 고치면 에이전트가 읽지도 않은 코드를 추정해 "고쳤다"고 보고하는 장면이 나옵니다.

**OpenCode 2·Copilot에서 바꿔 쓸 때**

- 위 문장은 그대로 두어도 되지만 호출만 다릅니다(4장 상단 표). 예: Copilot은 `/pstack:poteto-mode …`, OpenCode는 `skill` 도구에 `pstack-poteto-mode`와 같은 요청을 전달합니다.
- 나머지 대상 목록이 준비되지 않았을 때는 프롬프트에 경로를 직접 적어 줍니다(`.../skills/poteto-mode/SKILL.md`). 서브에이전트가 `skill` 도구를 거부하는 경우가 있기 때문입니다(5장).

### 4.2 검증된 영상 출처

조회수 기준(한국 5만·해외 20만 이상)을 넘고, 실제 사용 화면을 보여주는 영상만 골랐습니다. 조회수는 2026-12-10 확인 값입니다.

| 영상 (게시일) | 채널 | 조회수 | URL |
|---|---|---|---|
| 요즘 자꾸 뜨는 pstack 어설프게 말고 제대로 파헤쳐 보기 (2026-10-23) | 김플립 - LLM 코딩 | 216,828회 | https://www.youtube.com/watch?v=u2oDdU6z4Bw |
| AI 코드 슬롭 안 만드는 법 (2026-11-15) | AgentOS | 303,534회 | https://www.youtube.com/watch?v=ueA116hO_ho |
| 실제 Cursor 개발에 쓰이는 고품질 코딩 스킬, /Pstack 사용법 (2026-10-16) | AI학과 민둥이 | 6.5만회 | https://www.youtube.com/watch?v=gAt_rRweR7Q |
| [한영자막] xAI GrokBot 워크숍 (2026-09-12) | Tech Bridge | 168,003회 | https://www.youtube.com/watch?v=jLKQp4SgGr0 |
| All Code Is Slop (Except Mine) — Lauren Tan (2026-11-14) | AI Engineer | 254만회 | https://www.youtube.com/watch?v=O_zcc6Xl12g |
| Pstack: How a Cursor Engineer Ships Code With AI (2026-10-15) | Eric Tech | 50만회 | https://www.youtube.com/watch?v=4wBVuj2an8E |
| Pocock vs Pstack vs Osmani: Which Skill Pack Wins? (2026-10-07) | Rob Shocks | 29만회 | https://www.youtube.com/watch?v=sU9MW8Ycq2M |
| Pstack Is Agent Overkill. Use It Anyway! (2026-09-08) | Rob Shocks | 21만회 | https://www.youtube.com/watch?v=lUhXa8GiXns |

영상별 상세(어떤 앱에 어떤 순서로 돌렸고 무엇이 틀렸는지)는 [pstack 매뉴얼 2.9절](https://github.com/jdskdi2/pickle-research/blob/main/pstack/pstack-manual-opencode-copilot.md)에 정리했습니다.

---

## 5. 트러블슈팅

| 증상 | 원인 | 대응 |
|---|---|---|
| OpenCode에서 스킬이 안 보임 | 플러그인 미로드, 중복 스킬 ID 충돌 | `opencode api get /api/skill`로 `pstack-*` 경로 확인. 충돌 스킬 제거 후 재시작. `~/.agents/skills`에 예전 pstack 링크가 있으면 이 체크아웃을 가리키는 링크만 지움 |
| 라우팅 지침이 안 들어옴 | 시트의 `session hook: off`, 또는 플러그인 미로드 | 시트 확인 → `on`으로. OpenCode는 재시작 |
| OpenCode에서 모델 시트가 안 먹음 | `instructions` 미등록, 경로 오타, 다른 설치기와 혼용 | `opencode.jsonc`의 `instructions`에 절대 경로 확인. 필요하면 `AGENTS.md`에도 붙임 |
| OpenCode에서 Copilot 모델이 0개 | 공급자 모델 필터(`model_picker_enabled: false`) 이슈 | `opencode models`로 목록 확인, 재로그인(`opencode auth login`), 그래도 비면 `auto`/`inherit-parent` 사용 |
| OpenCode 서브에이전트가 스킬을 못 읽음 | 서브에이전트는 `skill` 도구 거부 | 브리프에 `.../skills/poteto-mode/SKILL.md` 절대 경로를 넣음 |
| Copilot에서 스킬 목록이 잘려 보임 | 프롬프트 문자 예산 | 목록에 없어도 이름으로 로드됨. 그대로 호출 |
| Copilot이 플러그인 파일 읽기에 권한을 물음 | 워크스페이스 밖 경로 | `--add-dir <플러그인 경로>` 또는 세션 중 `/add-dir`. Windows는 훅이 승인하지 못함 |
| Copilot `task`가 모델을 거부 | 시트에 없는 모델 | 시트를 고치거나 `setup-pstack` 재실행. 다른 모델로 재시도 금지 |
| `copilot -p`에서 "Skill not found" | 1.0.92 computer-use 실험 캐시(원본 문서 근거, 미확인) | 대화형 세션 사용 또는 `exp-cache.json` 삭제(2.5절) |
| Copilot 라우팅 지침이 안 보임 | 다른 플러그인과 컨텍스트 병합 이슈, Windows 실행 정책 | `~/.copilot/copilot-instructions.md`에 상시 지침 추가, 실행 정책 확인 |
| `setup-pstack`이 시트를 안 씀 | `ask_user`가 없는 비대화형 세션 | 대화형 세션에서 다시 실행. 그 세션은 `inherit-parent`로 동작 |

---

## 6. 업데이트와 제거

**OpenCode**

```bash
opencode plugin update 'github:jdskdi2/pstack-opencode-copilot#main'
opencode plugin remove 'github:jdskdi2/pstack-opencode-copilot#main'
```

**Copilot**

```bash
copilot plugin update pstack
copilot plugin uninstall pstack
```

- `copilot plugin update pstack`은 이름으로 갱신합니다(`--all`은 전체).
- `copilot plugin uninstall pstack`은 설치를 제거합니다. 마켓플레이스까지 지우려면 먼저 플러그인을 지운 뒤 `copilot plugin marketplace remove pstack-opencode-copilot`을 실행합니다.
- 플러그인을 끄기만 하려면 `copilot plugin disable pstack`(다시 켜기: `copilot plugin enable pstack`).

제거 후에도 `~/.copilot/pstack-models.md`와 `~/.config/opencode/pstack-models.md`는 남습니다. 모델 선택을 지우고 싶으면 직접 삭제하세요.
