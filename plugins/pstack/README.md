# pstack plugin bundle (OpenCode 2 + GitHub Copilot)

This directory is the plugin itself. Install instructions, model sheets, and troubleshooting live in the repository root:

- [`../../README.md`](../../README.md) — 개요·빠른 시작
- [`../../docs/SETUP.md`](../../docs/SETUP.md) — 단계별 설치 매뉴얼

What is here:

- `skills/` — 69 shared skills (`poteto-mode` router, 24 principles, playbooks, task skills)
- `agents/` — `pstack:poteto-agent`, `pstack:comment-sicko`, and two review subagents
- `opencode/index.js` — OpenCode 2 server plugin entry (exported as `./server` from the repository root)
- `hooks/` — Copilot `SessionStart` and `PreToolUse` hooks, with the routing instructions
- `lib/model-sheet.mjs` — zero-dependency model sheet decoder
- `models.json` — role definitions the skills are generated from

Data handling: pstack has no server and no telemetry. Anything its skills ask the agent to read, session transcripts included, goes to the user's model provider. Scripts run locally, and PR tools use the user's GitHub CLI login.

License: MIT. Original pstack by Lauren Tan (poteto); port by Michael Denyer. See [`../../LICENSE`](../../LICENSE) and [`../../NOTICE.md`](../../NOTICE.md).
