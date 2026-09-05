# Model Context Protocol (MCP) Servers & Claude Tooling Patterns

Model Context Protocol (MCP) Servers & Claude Tooling Patterns — curated by Quantum Bison Dominate (@QuantumBisonDominate) covering mcp, mcp-server, mcp-kit, claude.

- **Repository**: `QuantumBisonDominate/claude-mcp-server-kit`
- **Skills**: 8 domain-native Agent Skills
- **Stacks**: Claude Code Architecture (`CLAUDE.md`, `.claude/settings.json` & Hook Scripts) (1), Node.js ESM / Agent Skills Specification (SKILL.md & Progressive Disclosure) (1), Python / Anthropic SDK (`anthropic`) Extended Thinking & Tool Loop (1), TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets (1), TypeScript / Anthropic SDK (`@anthropic-ai/sdk`) Messages API (1), TypeScript / MCP SDK Server, Zod Tool Contracts, Stdio Hygiene & Root Containment (1), TypeScript / MCP Server (`@modelcontextprotocol/sdk/server/mcp.js` & Zod) (1), TypeScript / Model Context Protocol Client (`@modelcontextprotocol/sdk`) (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add QuantumBisonDominate/claude-mcp-server-kit
```

List available skills or install specific skills selectively:

```bash
npx skills add QuantumBisonDominate/claude-mcp-server-kit --list
npx skills add QuantumBisonDominate/claude-mcp-server-kit --skill mcp
npx skills add QuantumBisonDominate/claude-mcp-server-kit --skill mcp --skill mcp-server
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`mcp`](./skills/mcp/SKILL.md) | MCP | Model Context Protocol | TypeScript / Model Context Protocol Client (`@modelcontextprotocol/sdk`) | [`check-mcp.mjs`](./skills/mcp/scripts/check-mcp.mjs) | `npx skills add QuantumBisonDominate/claude-mcp-server-kit --skill mcp` |
| 2 | [`mcp-server`](./skills/mcp-server/SKILL.md) | MCP Server | Model Context Protocol | TypeScript / MCP Server (`@modelcontextprotocol/sdk/server/mcp.js` & Zod) | [`check-mcp-server.mjs`](./skills/mcp-server/scripts/check-mcp-server.mjs) | `npx skills add QuantumBisonDominate/claude-mcp-server-kit --skill mcp-server` |
| 3 | [`mcp-kit`](./skills/mcp-kit/SKILL.md) | MCP Kit | Model Context Protocol (MCP) | TypeScript / MCP SDK Server, Zod Tool Contracts, Stdio Hygiene & Root Containment | [`check-mcp-kit.mjs`](./skills/mcp-kit/scripts/check-mcp-kit.mjs) | `npx skills add QuantumBisonDominate/claude-mcp-server-kit --skill mcp-kit` |
| 4 | [`claude`](./skills/claude/SKILL.md) | Claude | Frontier Model Providers | Python / Anthropic SDK (`anthropic`) Extended Thinking & Tool Loop | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx skills add QuantumBisonDominate/claude-mcp-server-kit --skill claude` |
| 5 | [`claude-code`](./skills/claude-code/SKILL.md) | Claude Code | AI Coding Agents | Claude Code Architecture (`CLAUDE.md`, `.claude/settings.json` & Hook Scripts) | [`check-claude-code.mjs`](./skills/claude-code/scripts/check-claude-code.mjs) | `npx skills add QuantumBisonDominate/claude-mcp-server-kit --skill claude-code` |
| 6 | [`anthropic`](./skills/anthropic/SKILL.md) | Anthropic | Frontier Model Providers | TypeScript / Anthropic SDK (`@anthropic-ai/sdk`) Messages API | [`check-anthropic.mjs`](./skills/anthropic/scripts/check-anthropic.mjs) | `npx skills add QuantumBisonDominate/claude-mcp-server-kit --skill anthropic` |
| 7 | [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Claude Agent Kit | AI Agents & Tool Use | TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx skills add QuantumBisonDominate/claude-mcp-server-kit --skill claude-agent-kit` |
| 8 | [`agent-skills`](./skills/agent-skills/SKILL.md) | Agent Skills | Agent Ecosystems | Node.js ESM / Agent Skills Specification (SKILL.md & Progressive Disclosure) | [`check-agent-skills.mjs`](./skills/agent-skills/scripts/check-agent-skills.mjs) | `npx skills add QuantumBisonDominate/claude-mcp-server-kit --skill agent-skills` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`mcp`](./skills/mcp/SKILL.md) | Production Model Context Protocol (MCP) client and transport patterns covering capability negotiation, stdio/Streamable HTTP lifecycle teardown, tool-schema allowlisting, per-call timeouts, and result validation. | [Architecture](./skills/mcp/references/architecture-rules.md) · [Checklist](./skills/mcp/references/verification-checklist.md) |
| [`mcp-server`](./skills/mcp-server/SKILL.md) | Production MCP server implementation covering `McpServer` tool/resource registration, strict Zod input validation, tool behavior annotations, symlink-safe workspace jails, and pure stderr logging over stdio. | [Architecture](./skills/mcp-server/references/architecture-rules.md) · [Checklist](./skills/mcp-server/references/verification-checklist.md) |
| [`mcp-kit`](./skills/mcp-kit/SKILL.md) | Production Model Context Protocol (MCP) server kit implementing strict Zod tool contracts, symlink-safe workspace path confinement, structured `isError` responses, and clean stdio JSON-RPC framing. | [Architecture](./skills/mcp-kit/references/architecture-rules.md) · [Checklist](./skills/mcp-kit/references/verification-checklist.md) |
| [`claude`](./skills/claude/SKILL.md) | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking blocks across tool turns, bounded tool loops, and typed usage telemetry. | [Architecture](./skills/claude/references/architecture-rules.md) · [Checklist](./skills/claude/references/verification-checklist.md) |
| [`claude-code`](./skills/claude-code/SKILL.md) | Production Claude Code repository engineering covering concise hierarchical CLAUDE.md playbooks, least-privilege .claude/settings.json permission allowlists, deterministic PreToolUse hooks, and subagent isolation. | [Architecture](./skills/claude-code/references/architecture-rules.md) · [Checklist](./skills/claude-code/references/verification-checklist.md) |
| [`anthropic`](./skills/anthropic/SKILL.md) | Production Anthropic Messages API integration in TypeScript covering pinned Claude model snapshots, ephemeral prompt caching, strict tool-choice structured extraction, stop_reason handling, and abort budgets. | [Architecture](./skills/anthropic/references/architecture-rules.md) · [Checklist](./skills/anthropic/references/verification-checklist.md) |
| [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral prompt caching, strict tool allowlists, and token/iteration circuit breakers. | [Architecture](./skills/claude-agent-kit/references/architecture-rules.md) · [Checklist](./skills/claude-agent-kit/references/verification-checklist.md) |
| [`agent-skills`](./skills/agent-skills/SKILL.md) | Production Agent Skills authoring and packaging patterns covering strict SKILL.md YAML frontmatter, progressive disclosure budgets, symlink-safe references, and deterministic CLI validators. | [Architecture](./skills/agent-skills/references/architecture-rules.md) · [Checklist](./skills/agent-skills/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
claude-mcp-server-kit/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── mcp/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-mcp.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/mcp/scripts/check-mcp.mjs
node skills/mcp/scripts/check-mcp.mjs --json --cwd .
node skills/mcp/scripts/check-mcp.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Quantum Bison Dominate. See [LICENSE](./LICENSE).
