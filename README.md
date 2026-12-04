# GUI Test Professional Skill

<p align="center">
  <b>English</b> | <a href="./README_zh.md">简体中文</a>
</p>

**Agent Skill** for executing GUI test automation against a system under test — a **source repo**, or a **black-box** entry (website URL / compiled binary / installer). Not a standalone test framework binary.

Skill instructions under `skills/gui-test-professional/` are primarily in Chinese. This README is the English summary.

When the skill runs, it always writes a Chinese **`目录说明.md`** (directory index). Other report files default to **English** unless the user asks for Chinese.

## Install

```bash
# Cursor (user scope)
gh skill install StartePoint/GUITestProfessionalSKILL gui-test-professional --agent cursor --scope user

# Claude Code
gh skill install StartePoint/GUITestProfessionalSKILL gui-test-professional --agent claude-code --scope user

# Codex
gh skill install StartePoint/GUITestProfessionalSKILL gui-test-professional --agent codex --scope user
```

Or clone this repo and point your agent at `skills/gui-test-professional/`.

Manual copy (examples):

- Cursor: `~/.cursor/skills/gui-test-professional/`
- Claude Code: `~/.claude/skills/gui-test-professional/`
- Codex: `~/.agents/skills/gui-test-professional/` or `$CODEX_HOME/skills/`

## What it does

- Detects GUI surface and test stack from a **SUT repo** or **runtime** (URL / desktop binary); no hard-coded default platform.
- Inventories **business flows**, features, and controls (strict P0/P1/P2; optional L1–L3), from source and/or runtime exploration; **writes and runs** E2E + UI tests with **interaction / verification** split and typed oracles.
- Optional: map natural-language scenarios into durable automated flows (not one-off click agents).
- Optional suites: negative, roles, recovery, concurrency, compat reruns, user-specified **stress** and **soak**.
- Records run results and gaps; report directory is **user-confirmed** (does not write into the SUT repo unless allowed).
- Always emits Chinese `目录说明.md`; report bodies default to English unless requested otherwise.
- Optional: value triage, flaky diagnosis, self-healing review.

## Safety

Stress, soak, process-kill / fault injection, and bulk seeding can harm environments or data.

- Use **isolated test environments** only — never production.
- List planned risky actions and get **explicit approval** before running them.
- Prefer disposable data; stop if the machine or a production connection is at risk.

## License

Copyright 2026 StartePoint  
Licensed under the Apache License, Version 2.0 — see [LICENSE](LICENSE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Notable changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Skill layout

```
skills/gui-test-professional/
├── SKILL.md
├── reference-detection.md
├── reference-coverage.md
├── reference-automation-suites.md
├── reference-stress.md
├── reference-verification.md
├── reference-blackbox.md
├── reference-governance.md
└── examples.md
```
