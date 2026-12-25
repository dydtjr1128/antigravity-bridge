---
name: review
description: Use when Codex should ask the Antigravity agy CLI for an independent ordinary read-only code review, second-pass review, or sanity check. Trigger on requests such as ask Antigravity to review, run agy review, get an Antigravity pass, use Antigravity Bridge review, or compare Antigravity findings against Codex findings.
---

# Antigravity Review

Use the local `agy` executable as an external reviewer. Treat Antigravity output as advisory and verify findings against the repository before editing or reporting them as true.

## Execution and Time Policy

Do not execute project code or validation commands unless the user explicitly and directly requests that execution. This includes tests, builds, package managers, scripts, servers, applications, CI, deployment, release, and workflow automation. A review or investigation request alone is not permission to execute them.
Read-only repository inspection commands required to obtain the requested scope are allowed, including `git diff`, `git status`, `git show`, `git log`, `git blame`, and `git ls-files`.
When the scope is current uncommitted work, include staged, unstaged, and untracked files; enumerate them with read-only Git inspection before reviewing only those changes.
Do not use shell commands for any other purpose, and do not run commands that modify files, the index, refs, configuration, or other repository state.
Complete one bounded pass within the helper-selected timeout, including any explicit `--print-timeout` override.
Do not retry, add reviewers, expand the scope, or switch to a deeper model automatically.
If the available time or evidence is insufficient, return the supported findings and state the remaining gap.
Start with the exact diff or named files in scope and inspect only directly relevant dependencies needed to support a concrete finding.
Do not perform repository-wide discovery, recursively follow references, or pursue speculative context.
Once a finding has enough static evidence, report it; if evidence remains insufficient, state the uncertainty and remaining gap instead of continuing to investigate.

Use static file and line inspection only by default. `setup` remains available as an explicit diagnostic command, but run it or otherwise validate the `agy` executable only when the user explicitly requests executable validation.

## Model Selection

- Use `gemini-helium-medium` by default for ordinary reviews.
- Use `gemini-helium-high` only when the user explicitly requests that model.
- Use `--deep` for `gemini-4-neon-xhigh` only when the user explicitly requests a deeper review. Neon requires an eligible Antigravity plan.
- Use Claude or an additional provider only with explicit user intent. In Antigravity, `sonnet` and `opus` select Claude 5.5 at Medium effort.

Honor an explicit model and effort with `--model`. For example, `"Gemini Neon (High)"` and `neon-high` request the same model. Claude 5.5 shortcuts accept `-low`, `-medium` and `-high`. Use Orchestrator only when the user explicitly requests the planner and executor workflow.

## Review Prompt

Use this shape and preserve the user's scope:

```text
You are an independent code reviewer.
Scope: <exact diff, branch, files, or user-provided scope>
Do not edit files.
Do not execute project code or validation commands unless the user explicitly and directly requests that execution. This includes tests, builds, package managers, scripts, servers, applications, CI, deployment, release, and workflow automation. A review or investigation request alone is not permission to execute them.
Read-only repository inspection commands required to obtain the requested scope are allowed, including `git diff`, `git status`, `git show`, `git log`, `git blame`, and `git ls-files`.
Do not use shell commands for any other purpose, and do not run commands that modify files, the index, refs, configuration, or other repository state.
Complete one bounded pass within the helper-selected timeout, including any explicit `--print-timeout` override.
Do not retry, add reviewers, expand the scope, or switch to a deeper model automatically.
If the available time or evidence is insufficient, return the supported findings and state the remaining gap.
Start with the exact diff or named files in scope and inspect only directly relevant dependencies needed to support a concrete finding.
Do not perform repository-wide discovery, recursively follow references, or pursue speculative context.
Once a finding has enough static evidence, report it; if evidence remains insufficient, state the uncertainty and remaining gap instead of continuing to investigate.
Use static file and line inspection only to ground findings.
Prioritize correctness bugs, behavioral regressions, security risks, and missing tests.
Return findings first, ordered by severity, with file/line references.
If there are no actionable findings, say that clearly and mention residual test gaps.
```

## Preferred Helper

Prefer the bundled helper over hand-rolled `agy` calls:

```powershell
node .\scripts\antigravity-bridge.mjs review --scope "all current uncommitted changes, including staged, unstaged, and untracked files"
```

Useful options:

- `--model gemini-helium-medium` for the default ordinary review model.
- `--deep` for `gemini-4-neon-xhigh` only when the user explicitly requests a deeper review.
- `--scope "<scope>"` to preserve the user's exact target.
- `--dry-run` to inspect the generated prompt without calling `agy`.

The helper stores prompt, stdout, stderr, Antigravity log, metadata, and markdown result under `.codex/antigravity-bridge/`.

The default hard limit is `15m0s` for review, adversarial review and rescue. Neon XHigh gets `45m0s` with `--deep` or an explicit model selection. Use `--print-timeout <duration>` only for a user-requested override. It replaces the limit in both the process and provider prompt.

## Result Handling

Preserve Antigravity's findings, evidence boundaries, uncertainty notes, and file/line references. Verify claims with static file and line inspection before reporting them as true. Discard unsupported findings even when they sound plausible. Do not retry a failed run or add another reviewer or provider without explicit user intent. After presenting review findings, stop and obtain explicit user intent before fixing any issue.
