# pstack model configuration

Per-role model choices for pstack skills on GitHub Copilot. Copy this file to
`${COPILOT_HOME:-~/.copilot}/pstack-models.md`. The SessionStart hook checks it and injects
the role lines into each session, so never read the sheet back with a file tool.

- Every role keeps its line. Delete a line only if you want the skill's built-in default.
- `inherit-parent` or `auto` runs that role on the parent session's model (the `task` call
  omits `model`).
- A model may carry a reasoning effort, as in `gpt-6.2-sol @xhigh`
  (levels: low, medium, high, xhigh, max), which the `task` call passes as `reasoning_effort`.
- Model IDs must be exactly as the `task` tool's `model` enum lists them. **Check them in a
  session before saving.** The values below are examples, not endorsements.
- Panel roles take a comma-separated list; each entry runs one subagent. Use models from
  different vendors so their blind spots differ. If the whole panel is one vendor, add
  `panel vendors: any` after the `session hook` line.
- `session hook: off` stops the routing mandate; any other value keeps it on.

feature, refactoring: claude-sonnet-5.5
bug-fix: gpt-6.2-sol
perf-issue: gpt-6.2-sol
hillclimb: gpt-6.2-sol
judgment and prose: gpt-6.2-sol
strongest judgment: claude-opus-5.5
arena runners: claude-opus-5.5, gpt-6.2-sol, gemini-3-pro
arena cross-judge pool: gpt-6.2-sol, gemini-3-pro, claude-opus-5.5
swarm workers: claude-sonnet-5.5
interrogate reviewers: claude-opus-5.5, gpt-6.2-sol, gemini-3-pro
thermos reviewers: claude-sonnet-5.5
no-comments reviewer: claude-sonnet-5.5

default effort: session
session hook: on
