# Claude Mcp Server Kit

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-QuantumBisonDominate%2Fclaude-mcp-server-kit-0A66C2?logo=github)](https://skills.sh/QuantumBisonDominate/claude-mcp-server-kit)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/QuantumBisonDominate/claude-mcp-server-kit)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/QuantumBisonDominate/claude-mcp-server-kit)

Production-ready AI coding agent skills for **Claude Mcp Server Kit** (`mcp`, `mcp-server`, `mcp-kit`, `claude`, `claude-code`, `anthropic`, `claude-agent-kit`, `agent-skills`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add QuantumBisonDominate/claude-mcp-server-kit@mcp -y && node .agents/skills/mcp/scripts/check-mcp.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add QuantumBisonDominate/claude-mcp-server-kit -y && node .agents/skills/mcp/scripts/check-mcp.mjs --json
npx -y skills add QuantumBisonDominate/claude-mcp-server-kit --skill mcp --skill mcp-server -y && node .agents/skills/mcp/scripts/check-mcp.mjs --json
```

## Included Skills (8)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`mcp`](./skills/mcp/SKILL.md)** | Model Context Protocol | [`check-mcp.mjs`](./skills/mcp/scripts/check-mcp.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-server-kit@mcp -y && node .agents/skills/mcp/scripts/check-mcp.mjs --json` | Production Model Context Protocol (MCP) client and transport patterns covering capability negotiation, stdio/Stream... |
| 2 | **[`mcp-server`](./skills/mcp-server/SKILL.md)** | Model Context Protocol | [`check-mcp-server.mjs`](./skills/mcp-server/scripts/check-mcp-server.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-server-kit@mcp-server -y && node .agents/skills/mcp-server/scripts/check-mcp-server.mjs --json` | Production MCP server implementation covering `McpServer` tool/resource registration, strict Zod input validation, ... |
| 3 | **[`mcp-kit`](./skills/mcp-kit/SKILL.md)** | Model Context Protocol (MCP) | [`check-mcp-kit.mjs`](./skills/mcp-kit/scripts/check-mcp-kit.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-server-kit@mcp-kit -y && node .agents/skills/mcp-kit/scripts/check-mcp-kit.mjs --json` | Production Model Context Protocol (MCP) server kit implementing strict Zod tool contracts, symlink-safe workspace p... |
| 4 | **[`claude`](./skills/claude/SKILL.md)** | Frontier Model Providers | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-server-kit@claude -y && node .agents/skills/claude/scripts/check-claude.mjs --json` | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking b... |
| 5 | **[`claude-code`](./skills/claude-code/SKILL.md)** | AI Coding Agents | [`check-claude-code.mjs`](./skills/claude-code/scripts/check-claude-code.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-server-kit@claude-code -y && node .agents/skills/claude-code/scripts/check-claude-code.mjs --json` | Production Claude Code repository engineering covering concise hierarchical CLAUDE.md playbooks, least-privilege .c... |
| 6 | **[`anthropic`](./skills/anthropic/SKILL.md)** | Frontier Model Providers | [`check-anthropic.mjs`](./skills/anthropic/scripts/check-anthropic.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-server-kit@anthropic -y && node .agents/skills/anthropic/scripts/check-anthropic.mjs --json` | Production Anthropic Messages API integration in TypeScript covering pinned Claude model snapshots, ephemeral promp... |
| 7 | **[`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md)** | AI Agents & Tool Use | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-server-kit@claude-agent-kit -y && node .agents/skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --json` | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral pr... |
| 8 | **[`agent-skills`](./skills/agent-skills/SKILL.md)** | Agent Ecosystems | [`check-agent-skills.mjs`](./skills/agent-skills/scripts/check-agent-skills.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-server-kit@agent-skills -y && node .agents/skills/agent-skills/scripts/check-agent-skills.mjs --json` | Production Agent Skills authoring and packaging patterns covering strict SKILL.md YAML frontmatter, progressive dis... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/mcp/scripts/check-mcp.mjs --json
node skills/mcp/scripts/check-mcp.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
