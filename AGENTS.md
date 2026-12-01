# AGENTS.md

<One line: what this repository is, and what it is not.>

Read this file first in every session. Keep changes atomic and reviewable.

## Commands

```bash
uv sync                      # setup
uv run just check            # lint, format check and tests; CI runs the same
uv run just fmt              # format and fix lint in place
uv run just test -k <name>   # one test
```

Add repository-specific recipes to the `Justfile` and list them here, so agents and
humans run the same commands.

## Development Process (mandatory)

1. **Spec first**: Non-trivial work starts with a short spec in `specs/` or linked issue. Confirm understanding before coding.
2. **Plan**: Write a short plan (steps + verification points) before large changes.
3. **Small changes**: Prefer atomic, reviewable slices. One intent per commit/PR.
4. **Verify**: Run relevant checks and show evidence. Do not claim success without output.
5. **Review**: Independent review before merge. No self-merge of agent-written code.
6. **Document**: Update docs or add ADR when conventions or architecture change.

## Boundaries

**Ask first**
- New dependencies, data schema / format changes, or external service integrations.
- Changes to simulation physics, asset standards, quality gates, or CI.
- Anything under `infra/`, secrets, or production configs.

**Never**
- Commit secrets or credentials.
- Edit generated files by hand.
- Force-push or merge without explicit human approval.
- Invent file paths, API behavior, or test results.

## Skills

Prefer a skill when the task matches. A skill is a folder,
`.agents/skills/<name>/SKILL.md` (Codex reads it there); `.claude/skills` links to the
same folder for Claude Code. List this repository's skills here:

- `asset-pipeline`: CAD / USD / SimReady conversion and validation (example; delete
  it if this repository does no asset work).
- NVIDIA official skills (Isaac Sim, Omniverse CAD-to-SimReady, etc.) are encouraged when relevant.

## Code & Style

- Prefer existing patterns over new abstractions.
- Small, focused changes. No speculative features.
- Comments explain *why*, not *what*.
- Keep this file short; move details to `docs/` and link them.
