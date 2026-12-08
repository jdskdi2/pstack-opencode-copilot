# pstack model configuration — OpenCode 2

Per-role model choices for pstack skills on OpenCode 2. Copy this file to
`${XDG_CONFIG_HOME:-~/.config}/opencode/pstack-models.md`, then add that path to the
`instructions` array in `opencode.jsonc`. The plugin itself reads only the
`session hook` line; the role lines are read by the agent from the instructions entry.

- A value of `inherit-parent` or `auto` runs that role on the parent session's model
  (the `subagent` call omits `model`).
- OpenCode model IDs are `providerID/modelID`; a variant goes in the ID as
  `providerID/modelID#variant`. **Check every ID with the `models` command before saving.**
- OpenCode's `subagent` tool has no effort field. Do not add `@level` suffixes or a
  `default effort` line here.
- Panel roles take a comma-separated list; every entry gets its own subagent, so the
  list length sets the fan-out.
- The example values below use the GitHub Copilot provider (`github-copilot/`). Replace
  them with the models your own account lists.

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
