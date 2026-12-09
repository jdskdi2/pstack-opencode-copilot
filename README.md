# pstack — OpenCode 2 · GitHub Copilot 세팅 리포지토리

[pstack](https://github.com/cursor/plugins/tree/main/pstack)은 코드를 더 적게, 더 검증된 형태로 쓰도록 강제하는 에이전트 스킬 스택입니다. 이 저장소는 pstack을 **OpenCode 2**와 **GitHub Copilot(CLI·앱)** 에서 바로 설치해 쓸 수 있도록 정리한 배포본입니다.

- 원본: Lauren Tan(poteto)의 Cursor 스킬 스택 — MIT
- 포팅: Michael Denyer의 [`pstack-claude`](https://github.com/michael-denyer/pstack-claude) (v0.9.180, `dd13d7a`) — MIT
- 이 저장소: 위 포팅 중 **OpenCode 2 플러그인 + Copilot 플러그인**만 담고, 설치 문서·모델 시트 템플릿을 더한 재배포본

스킬 본문은 수정하지 않았습니다. 라이선스와 출처는 [`LICENSE`](LICENSE), [`NOTICE.md`](NOTICE.md)에 있습니다.

## 무엇이 들어 있나

| 구성 | 내용 |
|---|---|
| 스킬 69개 | 라우터 `poteto-mode`(플레이북 22개), 원칙 24개, 작업 스킬 44개(`architect`, `arena`, `interrogate`, `tdd`, `unslop`, `fix-ci`, `reflect` …) |
| 에이전트 4개 | `pstack:poteto-agent`, `pstack:comment-sicko`, 리뷰 서브에이전트 2개 |
| OpenCode 2 서버 플러그인 | 스킬을 `pstack-<name>` ID로 등록, 에이전트를 서브에이전트로 등록, 루트 세션마다 라우팅 지침 주입 |
| Copilot 플러그인 | `SessionStart` 라우팅 훅 + `PreToolUse` 파일 접근·모델 검증 훅 |
| 모델 시트 템플릿 | `templates/opencode-pstack-models.md`, `templates/copilot-pstack-models.md` |

`poteto-mode`에게 목표를 말하면 알맞은 워크플로를 고릅니다. 버그는 재현 → 원인 조사 → 수정 → 재검증 순으로, 기능은 설계 → 분해 → 위임 → 독립 리뷰 순으로 진행하고, 무엇을 확인했는지 증거와 함께 보고합니다.

**검증 범위(2026-12-10):** OpenCode 2.4.6에서 설치·에이전트 4개·스킬 69개·라우팅·버그 수정 워크플로 1건·서브에이전트 호출·모델 시트까지 실제 실행으로 확인했습니다. GitHub Copilot은 설치와 스킬 69개 로드까지 확인했고, 세션 실행·훅 자동 실행은 인증이 없어 확인하지 못했습니다. 항목별 명령과 출력은 **[docs/VERIFICATION.md](docs/VERIFICATION.md)** 에 있습니다.

## 빠른 시작 — OpenCode 2

**요구 사항:** OpenCode **2.x** (1.x 미지원), Bun(플러그인 로더에 포함), Git

```bash
opencode plugin add 'github:jdskdi2/pstack-opencode-copilot#main'
```

설치 후 OpenCode를 재시작하고 새 세션에서 확인합니다.

```bash
opencode debug agents          # pstack:poteto-agent 등 4개가 보여야 합니다
```

`opencode plugin check`가 "no package plugins"라고 보고해도, `debug agents`에 4개가 보이면 정상입니다(OpenCode 2.4.6에서 확인).

모델 시트를 붙이려면:

```bash
mkdir -p ~/.config/opencode
cp templates/opencode-pstack-models.md ~/.config/opencode/pstack-models.md
# ~/.config/opencode/opencode.json (또는 opencode.jsonc) 의 instructions 배열에
#   "~/.config/opencode/pstack-models.md"
# 를 추가 (예시: templates/opencode.jsonc)
```

자세한 절차와 대안(로컬 체크아웃, 스킬만 설치)은 **[docs/SETUP.md](docs/SETUP.md)** 의 1장을 보세요.

## 빠른 시작 — GitHub Copilot

**요구 사항:** Node.js가 PATH에 있어야 합니다(CLI가 npm 패키지입니다). 이 저장소는 Copilot CLI **1.0.92**에서 마켓플레이스 추가·설치·스킬 69개 로드까지 확인했습니다. CLI와 Copilot 앱은 `~/.copilot`을 공유합니다. 세션 실행에는 GitHub Copilot 인증이 필요합니다(`copilot` → `/login`).

```bash
copilot plugin marketplace add jdskdi2/pstack-opencode-copilot
copilot plugin install pstack@pstack-opencode-copilot
```

새 세션을 시작하면 라우팅 훅이 동작합니다. pstack은 Copilot 기본 모델을 넣지 않으므로, 역할 모델이 필요한 첫 스킬이 `setup-pstack`을 실행해 계정에 열린 모델 중에서 고르게 합니다. 직접 시트를 쓰려면:

```bash
cp templates/copilot-pstack-models.md ~/.copilot/pstack-models.md
```

자세한 절차, Windows `--add-dir`, `copilot -p` 우회는 **[docs/SETUP.md](docs/SETUP.md)** 의 2장을 보세요.

## 쓰는 법

| | OpenCode 2 | GitHub Copilot |
|---|---|---|
| 스킬 호출 | `skill` 도구에 `pstack-poteto-mode` 같은 ID | `skill` 도구에 접두사 없는 이름(`poteto-mode`) |
| 사용자 슬래시 명령 | 해당 없음(스킬 도구로 호출) | `/pstack:poteto-mode` |
| 서브에이전트 | `subagent` + `pstack:poteto-agent` | `task` + `pstack:poteto-agent` (VS Code 에이전트 창은 `general-purpose`로 우회) |
| 자동 라우팅 | 루트 세션의 매 모델 스텝 | 세션 시작 시 훅이 지침 주입 |

예시:

```text
poteto-mode로 페이지를 바꿀 때 검색 필터가 초기화되는 버그를 고쳐줘.
```

## 문서

| 문서 | 내용 |
|---|---|
| [docs/SETUP.md](docs/SETUP.md) | 단계별 설치·설정·트러블슈팅 매뉴얼 |
| [docs/VERIFICATION.md](docs/VERIFICATION.md) | 무엇을 어떤 명령으로 검증했고 무엇이 안 됐는지(검증 기록) |
| [docs/BUILD.md](docs/BUILD.md) | 이 패키지의 구조와 구현, 배포·재동기화 방법 |
| [docs/MIGRATION.md](docs/MIGRATION.md) | Cursor/Claude → OpenCode 2 · Copilot 이관 대응표와 함정 |

## 저장소 구조

```text
.
├── README.md                     ← 이 문서
├── docs/SETUP.md                 ← 단계별 설치·설정·트러블슈팅 매뉴얼
├── templates/
│   ├── opencode.jsonc            ← OpenCode 설정 예시(plugins + instructions)
│   ├── opencode-pstack-models.md ← OpenCode 역할별 모델 시트
│   └── copilot-pstack-models.md  ← Copilot 역할별 모델 시트
├── package.json                  ← OpenCode 2 진입점: exports["./server"]
├── .github/plugin/marketplace.json  ← Copilot 마켓플레이스 카탈로그(우선 탐색 경로)
├── .claude-plugin/marketplace.json ← 같은 카탈로그의 폴백 위치(Claude 형식)
└── plugins/pstack/
    ├── .github/plugin/plugin.json  ← Copilot 플러그인 매니페스트(hooks 포함)
    ├── opencode/index.js           ← OpenCode 2 서버 플러그인
    ├── skills/                     ← 스킬 69개(공용)
    ├── agents/                     ← 서브에이전트 정의 4개
    ├── hooks/                      ← Copilot 훅 스크립트·지침
    ├── lib/                        ← 모델 시트 파서
    └── models.json                 ← 역할 정의 원본
```

## 검증 범위

| 항목 | 결과 |
|---|---|
| OpenCode 2.4.6에서 `opencode plugin add 'github:jdskdi2/pstack-opencode-copilot#main'` | 설치 성공, `opencode debug agents`에 pstack 에이전트 4개 등록 확인 |
| 플러그인 로직(스킬 69개·에이전트 4개 등록, `session hook` 토글) | OpenCode 2.4.6의 로더로 직접 로드해 확인 |
| OpenCode 2.4.6·2.5.1 실제 워크플로 | 실패하는 테스트가 있는 임시 리포에서 재현 → 수정 → 재검증 완료, `pstack:poteto-agent` 서브에이전트 호출 확인 |
| OpenCode 라우팅 지침 주입 | 나가는 모델 요청 본문에서 지침 문자열 확인. 큰 작업에서 `pstack-poteto-mode` 자동 선택, 작은 작업에서는 선택 안 함 |
| Copilot `SessionStart`·`PreToolUse` 훅 스크립트 | 설치된 플러그인에서 모의 입력으로 직접 실행해 `additionalContext`·`allow`/`deny` 출력 확인 |
| Copilot CLI 1.0.92 설치 | `copilot plugin marketplace add` → `install` → `Installed 69 skills`, `copilot skill list`로 확인 |
| Copilot 세션·훅 자동 실행 | **미실시** — 이 작업 환경에 Copilot 인증이 없습니다. `copilot -p`는 인증 오류로 멈춥니다. |

## 주요 제약 (요약)

- **OpenCode 1은 지원하지 않습니다.** OpenCode 2의 `plugins`(복수) 키와 `./server` export를 씁니다.
- **OpenCode에는 effort 필드가 없습니다.** 모델 변형은 `providerID/modelID#variant`로만 지정합니다.
- **OpenCode 서브에이전트는 `skill` 도구를 쓸 수 없습니다.** 브리프에 `poteto-mode/SKILL.md` 절대 경로를 넣어 읽게 합니다.
- **Copilot은 플러그인 파일 접근을 워크스페이스로 제한합니다.** POSIX에서는 `PreToolUse` 훅이 플러그인 내부 읽기를 승인하지만, 훅이 없거나 Windows에서는 `--add-dir <플러그인 경로>`가 필요할 수 있습니다.
- **Copilot CLI 1.0.92의 `copilot -p`**: computer-use 실험 배정이 캐시되면 비대화형 세션에서 플러그인 스킬이 로드되지 않는다는 보고가 원본 문서에 있습니다. 이 저장소에서는 인증 문제로 재현하지 못했습니다(미확인). 대화형 세션을 쓰거나 캐시 파일(`~/.cache/copilot/exp-cache.json`, macOS는 `~/Library/Caches/copilot/exp-cache.json`)을 지우면 다시 로드된다고 알려져 있습니다.
- **스킬 목록 잘림(Copilot)**: 큰 플러그인의 스킬은 프롬프트에 일부만 나열되지만, 목록에 없어도 이름으로 로드됩니다.
- **모델 시트 검증**: Copilot은 `skills/setup-pstack/scripts/check-sheet.sh`로 시트를 검사합니다. 저장된 모델이 아닌 `pstack:*` 에이전트 호출은 거부됩니다.

전체 목록과 대응 방법은 [docs/SETUP.md](docs/SETUP.md) 5장에 정리했습니다.

## 라이선스와 출처

MIT License. Copyright (c) 2026 Lauren Tan, Copyright (c) 2026 Michael Denyer.

- 원본: <https://github.com/cursor/plugins/tree/main/pstack> (Lauren Tan, MIT)
- 포팅: <https://github.com/michael-denyer/pstack-claude> (Michael Denyer, MIT)
- 이 저장소는 위 프로젝트의 재배포본으로, 원저작자의 보증이나 지원을 받지 않습니다.

pstack에는 서버나 텔레메트리가 없습니다. 스킬이 읽으라고 지시한 파일(세션 트랜스크립트 포함)은 사용자의 모델 제공자에게 전송되며, 스크립트는 로컬에서 실행됩니다.
