# Embodied AI Agent Template

Starting point for an embodied AI / Physical AI repository: Python with uv and just,
CI that really checks, and the files coding agents (Claude Code, Codex, Cursor) read
first.

## Quick start

1. Create a repository from this template (GitHub: "Use this template").
2. Rename the package: the `template/` folder, `name` and `packages` in
   `pyproject.toml`, and the import in `tests/test_smoke.py`. Then run `uv lock`.
3. Replace the first line of [AGENTS.md](AGENTS.md) with what this repository is.
4. Check that everything is green:

   ```bash
   uv sync
   uv run just check
   ```

5. Keep the example skill only if this repository does asset work.

`uv sync` installs `just` as a dev dependency, so `uv run just <recipe>` works
without a system install.

## Structure

```
AGENTS.md                       agent entry point, read first (CLAUDE.md points here)
Justfile                        every command: setup, lint, fmt, test, check
pyproject.toml, uv.lock         dependencies (uv) and tool settings (ruff, pytest)
template/                       the package; rename it
tests/                          pytest; test_repo_layout.py checks doc links and skills
docs/
  dev-process.md                workflow
  adr/                          architecture decision records
specs/                          feature and data specs
.agents/skills/<name>/SKILL.md  team skills (Codex reads this folder)
.claude/skills                  symlink to .agents/skills (Claude Code reads this one)
.github/workflows/ci.yml        runs `just check` on every push and PR
```

## Philosophy

- Maximize useful AI assistance; keep agent context small and accurate.
- One command list: what you run locally is what CI runs.
- Small, verified, reviewed changes. Evidence before "done".

Rules: [AGENTS.md](AGENTS.md) and [docs/dev-process.md](docs/dev-process.md).
