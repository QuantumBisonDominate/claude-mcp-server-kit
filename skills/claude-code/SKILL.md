---
name: claude-code
description: "Production Claude Code workspace convention engineering covering concise hierarchical CLAUDE.md documentation, canonical local build/test commands, scoped module guides, and read-only claude --print dry-run verification. Includes bundled read-only workspace baseline inspector (`node .agents/skills/claude-code/scripts/check-claude-code.mjs --json`)."
license: MIT
metadata:
  category: "AI Coding Agents"
  version: "2.4.5"
---

# Claude Code

Production Claude Code workspace convention engineering covering concise hierarchical CLAUDE.md documentation, canonical local build/test commands, scoped module guides, and read-only claude --print dry-run verification.

## Mandatory Step 1 — Run Workspace Baseline Inspector First

**CRITICAL PREREQUISITE:** Before generating, reviewing, or modifying any code with this skill, you MUST execute the bundled read-only diagnostic script (`scripts/check-claude-code.mjs --json`) via your Shell/Bash tool to load the live workspace AST, compiler, and dependency baseline JSON:

```console
node .agents/skills/claude-code/scripts/check-claude-code.mjs --json
```

1. **Mandatory Baseline Scan (Do Not Skip)**: Run `node .agents/skills/claude-code/scripts/check-claude-code.mjs --json` from the workspace root first (or if installed globally/per-agent under `~/.agents/skills/claude-code`, `~/.claude/skills/claude-code`, `.cursor/skills/claude-code/scripts/check-claude-code.mjs`, or `.claude/skills/claude-code/scripts/check-claude-code.mjs`, execute `node "<skill-folder-path>/scripts/check-claude-code.mjs" --json` relative to this `SKILL.md` file) and parse `detectedPackages`, `configsFound`, `gates`, and `recommendations` before proposing changes.
2. **Apply Architecture Rules**: Implement composable changes aligned with the JSON baseline report and the reference patterns below.
3. **Post-Edit Verification**: Run `node .agents/skills/claude-code/scripts/check-claude-code.mjs --strict` to verify all baseline gates pass before finalizing.

## When to Use

Apply this skill when working on tasks involving:

- Authoring concise repository-level `CLAUDE.md` and subdirectory override documentation with exact build/test commands
- Structuring workspace architecture maps, coding invariants, and module boundaries for Claude Code sessions
- Verifying `CLAUDE.md` instruction clarity locally using read-only `claude --print` dry-run prompt checks
- Eliminating stale instructions, duplicated style prose, and undocumented scripts from repository convention docs

## Architecture & Implementation Rules

### 1. Concise Hierarchical `CLAUDE.md` & Canonical Workspace Conventions
- Keep root `CLAUDE.md` under 120 lines containing strictly high-signal facts: exact package manager, build/lint/test commands, repository map, and non-negotiable engineering invariants — moving verbose subsystem notes into nested directory `CLAUDE.md` files.
- Document exact local verification commands (`npm run typecheck`, `npm test`, `pytest -q`, `cargo test`) alongside expected exit behavior so sessions run reproducible checks without guesswork.
- Define clear directory ownership and module import boundaries in `CLAUDE.md` so changes stay confined to the intended package without introducing circular dependencies.

### 2. Read-Only `claude --print` Dry-Run Verification & Doc Freshness
- Validate `CLAUDE.md` instruction clarity locally with read-only `claude --print` dry-run queries (for example confirming which test command covers a package) without modifying workspace files or agent runtime configuration.
- Keep every command listed in `CLAUDE.md` grounded in checked-in `package.json`, `Makefile`, or `pyproject.toml` scripts, updating the guide whenever scripts or directory layouts change.
- Document sensitive local path hygiene (keeping `.env*`, private keys, and local build caches untracked in `.gitignore`) directly inside the repository convention checklist.

### 3. Reference Pattern (`CLAUDE.md`)

```markdown
# Repository Engineering Guide (`CLAUDE.md`)

## Workspace Overview

- Runtime: Node.js 22 LTS (`pnpm@9` via Corepack) with strict TypeScript (`strict: true`).
- Monorepo layout:
  - `packages/domain/` — Pure business logic and Zod boundary schemas (zero I/O imports).
  - `packages/api/` — HTTP handlers, typed repositories, and integration suites.
  - `packages/api/CLAUDE.md` — Nested conventions for route contracts and SQL migrations.

## Canonical Commands

Run all verification commands locally from the repository root:

~~~bash
npm run typecheck        # tsc --noEmit across all workspace packages
npm run lint             # ESLint + formatting verification (read-only check)
npm test                 # Deterministic Vitest unit and contract test suite
~~~

## Architecture Boundaries

- Keep `packages/domain/` strictly pure: never import HTTP frameworks, database clients, or `process.env` directly.
- Validate all external payloads at handler boundaries before calling domain services.
- Keep root `CLAUDE.md` concise (< 120 lines); place package-specific invariants in nested `CLAUDE.md` files.

## Workspace Hygiene

- Keep `.env*`, private key material (`*.pem`, `*.key`), and build artifacts listed in `.gitignore`.
- Never commit live credentials, machine-specific paths, or skipped test cases.

## Read-Only Dry-Run Verification

Verify instruction clarity locally without editing files:

~~~bash
claude --print --max-turns 1 "Summarize the canonical typecheck and test commands defined in CLAUDE.md."
~~~
```

## Claude Code Workspace & Architecture Baseline Check (Baseline CLI)

When implementing, refactoring, or auditing Claude Code modules, run the bundled zero-dependency, read-only workspace inspector (`node:fs`/`node:path` only, no `npm install` required) first to inspect `CLAUDE.md`, `package.json`, `pyproject.toml`, target `*.md` files, and Claude Code architectural gates (`canonicalBuildAndTestCommands`, `architectureBoundariesAndNestedOverrides`, `readOnlyClaudePrintDryRunVerification`, `noCommittedSecretsInClaudeMdHygiene`) in one pass instead of manual file-by-file probing:

```console
node .agents/skills/claude-code/scripts/check-claude-code.mjs --json
```

*(If this skill was loaded from `.cursor/skills/claude-code`, `.claude/skills/claude-code`, `.windsurf/skills/claude-code`, or `skills/claude-code`, replace `.agents/skills/claude-code` with that skill directory path when running from the workspace root.)*

| Flag | Description |
| :--- | :--- |
| `--json` | Emit structured JSON workspace diagnostics with exit code `0` (`claudeMdConventionsReady`, `targetFilesFound`, `canonicalBuildAndTestCommands`, `architectureBoundariesAndNestedOverrides`, `readOnlyClaudePrintDryRunVerification`, `noCommittedSecretsInClaudeMdHygiene`, `strictPassed`, `recommendations`) |
| `--strict` | Exit with code 1 if `claudeMdConventionsReady`, `targetFilesFound`, `canonicalBuildAndTestCommands`, `architectureBoundariesAndNestedOverrides`, `readOnlyClaudePrintDryRunVerification`, or `noCommittedSecretsInClaudeMdHygiene` fail (supported alone or combined with `--json` / `--schema`) |
| `--schema` | Print resolved Claude Code manifest inventory, matched files per gate, and anti-pattern diagnostics |
| `--cwd <dir>` | Inspect a target workspace directory instead of the current working directory |

## Implementation Workflow

1. **Baseline Workspace Scan**: Run `node .agents/skills/claude-code/scripts/check-claude-code.mjs --json` from the workspace root first to capture active manifests, target file inventory, and baseline gate status in one read-only pass. Inspect root and nested `CLAUDE.md` convention files alongside `package.json`/`pyproject.toml` scripts before updating repository documentation.
2. Implement composable changes following `references/architecture-rules.md`.
3. Add or update deterministic tests covering nominal paths, boundary conditions, and failure states.
4. **Post-Edit Verification**: Run `node .agents/skills/claude-code/scripts/check-claude-code.mjs --strict` to verify workspace baseline invariants and walk through `references/verification-checklist.md` before finalizing.

## Additional References

- [Architecture Rules](./references/architecture-rules.md)
- [Verification Checklist](./references/verification-checklist.md)
