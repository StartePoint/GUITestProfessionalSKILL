# Contributing

Thanks for improving **GUI Test Professional** (an Agent Skill, not a runtime test runner).

## Scope

- Keep the skill focused on **writing and running** GUI automation against a user-provided SUT repo.
- Prefer executable outcomes over process paperwork.
- Do not bake in a single vertical domain as the default model.
- Do not instruct agents to write into the SUT repo unless the user allows it.
- Risk grading (P0/P1/P2) must stay strict; do not weaken §0 without discussion.

## How to change the skill

1. Edit files under `skills/gui-test-professional/`.
2. Keep `SKILL.md` as the entrypoint; put detail in `reference-*.md`.
3. Update `examples.md` if user-facing prompts or anti-patterns change.
4. Add a short note to `CHANGELOG.md`.
5. Reinstall locally to verify discovery, e.g.  
   `gh skill install . gui-test-professional --from-local --agent cursor --scope user --force`

## Pull requests

- Describe **why** the change helps agents execute better tests.
- Call out any behavior change to report layout, safety, or Risk rules.
- Keep primary skill docs in Chinese unless a file is intentionally English (e.g. this CONTRIBUTING).

## License

By contributing, you agree that your contributions are licensed under the Apache License 2.0.
