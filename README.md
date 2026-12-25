# Antigravity Bridge

Use the Antigravity `agy` CLI from Codex for external code review, adversarial review, and rescue-style investigation.

This plugin is for Codex users who want a convenient way to ask the local Antigravity CLI for an independent pass without leaving the repository they are already working in.

## What You Get

- `$review` for a normal read-only Antigravity review.
- `$adversarial-review` for a challenge review that pressure-tests the implementation approach, design choices, assumptions, and failure modes.
- `$rescue` for Antigravity-assisted investigation, debugging, fix planning, or an explicitly requested constrained fix.

## Requirements

- Antigravity CLI installed and available as `agy`.
- A working Antigravity login or keyring auth.
- Codex with local plugin support.

When the user explicitly requests executable validation, check readiness with:

```powershell
agy --version
node .\scripts\antigravity-bridge.mjs setup --json
```

`setup` is an explicit diagnostic command, not an automatic review preflight. `agy --print` can exit 0 while printing no stdout. The helper accepts only non-empty stdout from the current invocation. Empty stdout is a failed result even with exit code 0; global transcripts are never used because they cannot be reliably attributed to this run.

## Install

Clone the plugin into your personal Codex plugin folder:

```powershell
mkdir $HOME\plugins -Force
git clone https://github.com/dydtjr1128/antigravity-bridge.git $HOME\plugins\antigravity-bridge
```

Add it to your personal Codex marketplace at `~/.agents/plugins/marketplace.json`. If you already have a personal marketplace file, add this object to its `plugins` array:

```json
{
  "name": "antigravity-bridge",
  "source": {
    "source": "local",
    "path": "./plugins/antigravity-bridge"
  },
  "policy": {
    "installation": "AVAILABLE",
    "authentication": "ON_INSTALL"
  },
  "category": "Productivity"
}
```

If you do not have a personal marketplace file yet, create one:

```json
{
  "name": "personal",
  "interface": {
    "displayName": "Personal"
  },
  "plugins": [
    {
      "name": "antigravity-bridge",
      "source": {
        "source": "local",
        "path": "./plugins/antigravity-bridge"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Productivity"
    }
  ]
}
```

Install the plugin:

```powershell
codex plugin add antigravity-bridge@personal
```

Then start a new Codex thread so the plugin skills are loaded.

If you explicitly want to validate the executable after installation, run the setup check:

```powershell
node $HOME\plugins\antigravity-bridge\scripts\antigravity-bridge.mjs setup
```

The setup check verifies that the local Antigravity CLI is installed and able to return a non-empty final response. Ordinary review requests do not imply permission to run this diagnostic.

After installation, Codex should expose these skills:

```text
$review
$adversarial-review
$rescue
```

One simple first run is:

```text
Use $review to ask Antigravity to review my local changes.
```

## Usage

Antigravity Bridge includes a small companion script inspired by the helper-runtime pattern in `openai/codex-plugin-cc`.

```powershell
node .\scripts\antigravity-bridge.mjs setup
node .\scripts\antigravity-bridge.mjs review --scope "all current uncommitted changes, including staged, unstaged, and untracked files"
node .\scripts\antigravity-bridge.mjs adversarial-review --scope "all current uncommitted changes, including staged, unstaged, and untracked files"
node .\scripts\antigravity-bridge.mjs rescue --scope "the failing parser test"
```

The helper normalizes model names, stores prompts/logs/results, and keeps reviewer prompts consistent.

The maximum wait is `25m0s` for `review` and `rescue`, or `45m0s` for `adversarial-review` and any run with `--deep`. The helper returns as soon as agy finishes. Choosing a model with `--model` keeps the time limit for the selected command. Use `--print-timeout <duration>` to override the deadline in the agy command, the process hard limit and the provider prompt. For example, `review --print-timeout 30m0s` allows thirty minutes for one attempt. A timed-out run fails without a retry, preserves any partial stdout, and records `timeout` and `timedOut` in its metadata.

Setup uses one one-minute deadline across version and smoke probes; `--print-timeout` overrides it. A failed version probe or exhausted budget skips smoke. Unknown options, unsupported setup options, and conflicting `--deep` / `--model` are rejected before execution.

## Model Selection

| Antigravity Bridge command | Model |
| --- | --- |
| `review`, `rescue`, `setup` | Gemini Helium Medium (`gemini-helium-medium`) |
| `adversarial-review` | Gemini Helium High (`gemini-helium-high`) |
| Explicit `--deep` | Gemini Neon XHigh (`gemini-4-neon-xhigh`) |

Helium is available on all plans. Neon and Carbon require an eligible plan. If Neon is unavailable, you can explicitly choose `--model helium-xhigh`. The bridge never switches models automatically. Check `agy models` for your account or see [Google's model catalog](https://antigravity.google/docs/models/) and [headless CLI model IDs](https://antigravity.google/docs/cli/headless/).

Use `--model` with an ID from `agy models`, a quoted display name or a shortcut. For example, `"Gemini Neon (High)"` and `neon-high` both select `gemini-4-neon-high`. Use Orchestrator only when the user explicitly requests that planner and executor workflow.

| Antigravity shortcut | Model | Default effort | Available suffixes |
| --- | --- | --- | --- |
| `helium`, `flash` | Gemini Helium | Medium | `-low`, `-medium`, `-high`, `-xhigh` |
| `hydrogen`, `neon` | Gemini Hydrogen, Gemini Neon respectively | Medium | `-low`, `-medium`, `-high`, `-xhigh` |
| `carbon`, `pro` | Gemini Carbon | Medium for `carbon`, High for `pro` | `-low`, `-medium`, `-high` |
| `sonnet`, `opus` | Claude Sonnet 5.5, Claude Opus 5.5 respectively | Medium | `-low`, `-medium`, `-high` |

Explicit versioned Flash aliases retain their original models. To inspect the requested model and timeout locally, add `--dry-run --json` to a review or rescue command. This does not check account access.

Select Claude models or any additional provider only when the user explicitly requests them.

When the user explicitly requests model executable validation, smoke-test the selected model with the setup command.

```powershell
node .\scripts\antigravity-bridge.mjs setup --model gemini-helium-medium --json
```

## Safety Rules

Antigravity Bridge treats `agy` output as advisory. Codex should verify findings locally before acting on them.

Review and adversarial-review runs are read-only. All three modes enforce this contract:

Do not execute project code or validation commands unless the user explicitly and directly requests that execution. This includes tests, builds, package managers, scripts, servers, applications, CI, deployment, release, and workflow automation. A review or investigation request alone is not permission to execute them.
Read-only repository inspection commands required to obtain the requested scope are allowed, including `git diff`, `git status`, `git show`, `git log`, `git blame`, and `git ls-files`. Shell commands must not be used for any other purpose or modify files, the index, refs, configuration, or other repository state.
Complete one bounded pass within the helper-selected timeout, including any explicit `--print-timeout` override.
Do not retry, add reviewers, expand the scope, or switch to a deeper model automatically.
If the available time or evidence is insufficient, return the supported findings and state the remaining gap.

Use static file and line inspection only by default. `--deep`, retries, executable validation, fixes, and additional providers all require explicit user intent.

## Output Handling

The helper captures output under:

```text
.codex/antigravity-bridge/
```

For normal runs it writes:

- generated prompt;
- raw stdout and stderr;
- Antigravity CLI log file;
- markdown result from the current invocation stdout;
- result metadata with success and timeout outcomes; legacy conversation and transcript fields remain null.

## Repository Layout

```text
.codex-plugin/
  plugin.json
skills/
  review/
  adversarial-review/
  rescue/
prompts/
  review.md
  adversarial-review.md
  rescue.md
scripts/
  antigravity-bridge.mjs
```

## License

Licensed under the Apache License, Version 2.0. See `LICENSE` for the full terms.
