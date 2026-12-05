# Repo Readiness Report
**Repo:** fstalign (`revdotcom/fstalign`)
**Audited:** 2026-12-05
**Based on:** AI in EPD Module 3 - Repo Readiness Checklist
**Audit version:** v4.0-gha (GitHub Actions scheduled audit)

## Summary
- **Overall readiness:** Early
- **Score:** 4 ✅ / 7 🟡 / 12 ❌ / 1 🔗 / 2 ➖ (of 26)
- **Stack detected:** C++14, CMake, OpenFST, ICU, CLI11, Catch2 (vendored submodules), Docker, GitHub Actions

### Top 3 Next Actions
1. Add a `.claude/` directory with a `settings.json` (pre-approved build/test/clang-format commands, no dangerous perms) plus hooks that run `clang-format` on edited files and handle common friction (e.g. submodule init check).
2. Add `.claude/skills/` with SKILL.md files (build/test, add-a-test-case, skill-creator), and an `.mcp.json` for relevant tool integrations.
3. Add PR guardrails and faster feedback in CI: a clang-format lint job, a CODEOWNERS file, an agentic review workflow (e.g. `claude.yml`), and an `.env.example` documenting `OPENFST_ROOT`.

## Tier 1 - Foundation
| # | Item | Status | Evidence / Notes |
|---|------|--------|------------------|
| 1 | AGENTS.md / CLAUDE.md exists and is substantive | ✅ | `CLAUDE.md` (~120 lines) covers architecture pipeline, build/test/lint commands, layout, conventions. "Current focus" section is empty. |
| 2 | Best practices per-language checked into repo | 🟡 | `CLAUDE.md` Code style (Google C++ style, clang-format, clang-tidy/cppcheck) and `.clang-format`; no dedicated best-practices doc, and clang-tidy/cppcheck configs not present. |
| 3 | Architecture + operational surface documented | ✅ | `CLAUDE.md` architecture, dependencies, config table; `docs/Usage.md`, `docs/NLP-Format.md`, `docs/Synonyms-Format.md`, `docs/json_log_schema.json`. |
| 4 | Database schema reference | ➖ | No database; CLI tool. |
| 5 | CONTRIBUTING.md or equivalent | ✅ | `CONTRIBUTING.md` covers issues, Gitflow PR process, licensing. Generic; no build/style specifics. |
| 6 | .env.example or equivalent | 🟡 | No `.env.example`; the only env var (`OPENFST_ROOT`) is documented in `CLAUDE.md` and README. |
| 7 | settings.json with pre-approved permissions | ❌ | No `.claude/` directory. |
| 8 | Skills directory with SKILL.md files | ❌ | No `.claude/skills/`. |
| 9 | "Skill creator" skill | ❌ | None. |
| 10 | Hooks for deterministic checks | ❌ | No Claude hooks; no pre-commit config (`.clang-format` exists but is not enforced by hooks). |
| 11 | Hooks for common agent friction | ❌ | None. |
| 12 | Tool call telemetry configured | ❌ | None found. |

## Tier 2 - DX & Speed
| # | Item | Status | Evidence / Notes |
|---|------|--------|------------------|
| 13 | Single-command local dev setup documented | 🟡 | `CLAUDE.md`/README give submodule init + cmake build steps, but they need a preinstalled OpenFST (`OPENFST_ROOT`); Docker build is the closest single command. No Makefile/devcontainer. |
| 14 | Fast linting (<30s) | 🟡 | `clang-format --dry-run --Werror` documented and should be fast, but not run in CI; clang-tidy/cppcheck are mentioned with no config. Timing not verified. |
| 15 | Fast formatting (<20s) | 🟡 | `.clang-format` (Google style) present; no format script, hook, or CI check. Timing not verified. |
| 16 | Fast type-checking (<45s) | ➖ | Compiled C++; type checking is part of the build. No separate typecheck step. |
| 17 | Reliable tests | ✅ | Catch2 tests in `test/` (`fstalign_Test.cc`, `compose-tests.cc`, `fast-d-tests.cc`) with extensive `test/data`; CI runs `make test` in `.github/workflows/CI.yml`. |
| 18 | Fast CI | 🟡 | `CI.yml` builds the full Docker image (including OpenFST) on every push, with no visible caching and an old `actions/checkout@v2`. Duration not measurable from files. |

## Tier 3 - Advanced
| # | Item | Status | Evidence / Notes |
|---|------|--------|------------------|
| 19 | Branch previews | ❌ | None; CLI library with no deployable preview. |
| 20 | Skills marketplace | ❌ | None. |
| 21 | Specs as code | 🟡 | Format specs in `docs/` and a machine-readable `docs/json_log_schema.json`; no spec-driven workflow or validation in CI. |
| 22 | MCP server configs | ❌ | No `.mcp.json`. |
| 23 | Agentic code review | ❌ | Workflows present: `CI.yml`, `deploy.yml`, `copyright-update.yml`, stale-prs/branches, links check; no claude/coderabbit review. |
| 24 | Deterministic PR guardrails | ❌ | No CODEOWNERS, PR template, or lint/format gate in CI. CI triggers on push only (not `pull_request`). Branch protection can't be judged from files. |
| 25 | Agents in the cloud | ❌ | No cloud-agent workflows or config. |
| 26 | Slack + issue tracker integration | 🔗 | Commit message prefix (`AI-884`) suggests a Jira link, but the integration is configured outside the repo. |
