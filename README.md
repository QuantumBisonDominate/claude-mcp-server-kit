# Claude Mcp Agent Skills

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-QuantumBisonDominate%2Fclaude-mcp-agent-skills-0A66C2?logo=github)](https://skills.sh/QuantumBisonDominate/claude-mcp-agent-skills)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/QuantumBisonDominate/claude-mcp-agent-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/QuantumBisonDominate/claude-mcp-agent-skills)

Production-ready AI coding agent skills for **Claude Mcp Agent Skills** (`mcp`, `mcp-server`, `claude`, `anthropic`, `cursor-rules`, `openai`, `langchain`, `rag`, `agent-skills`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@mcp -y
node .agents/skills/mcp/scripts/check-mcp.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills -y
node .agents/skills/mcp/scripts/check-mcp.mjs --json
```

## Included Skills (9)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`mcp`](./skills/mcp/SKILL.md)** | Model Context Protocol | [`check-mcp.mjs`](./skills/mcp/scripts/check-mcp.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@mcp -y` | Production Model Context Protocol (MCP) client and transport patterns covering capability negotiation, stdio/Stream... |
| 2 | **[`mcp-server`](./skills/mcp-server/SKILL.md)** | Model Context Protocol | [`check-mcp-server.mjs`](./skills/mcp-server/scripts/check-mcp-server.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@mcp-server -y` | Production MCP server implementation covering `McpServer` tool/resource registration, strict Zod input validation, ... |
| 3 | **[`claude`](./skills/claude/SKILL.md)** | Frontier Model Providers | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@claude -y` | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking b... |
| 4 | **[`anthropic`](./skills/anthropic/SKILL.md)** | Frontier Model Providers | [`check-anthropic.mjs`](./skills/anthropic/scripts/check-anthropic.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@anthropic -y` | Production Anthropic Messages API integration in TypeScript covering pinned Claude model snapshots, ephemeral promp... |
| 5 | **[`cursor-rules`](./skills/cursor-rules/SKILL.md)** | AI Coding IDEs | [`check-cursor-rules.mjs`](./skills/cursor-rules/scripts/check-cursor-rules.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@cursor-rules -y` | Production Cursor Rules engineering covering `.cursor/rules/*.mdc` frontmatter schemas, glob specificity, global ru... |
| 6 | **[`openai`](./skills/openai/SKILL.md)** | Frontier Model Providers | [`check-openai.mjs`](./skills/openai/scripts/check-openai.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@openai -y` | Production OpenAI API architecture using the official Responses API, strict JSON Schema / Zod Structured Outputs, r... |
| 7 | **[`langchain`](./skills/langchain/SKILL.md)** | LLM SDKs & Frameworks | [`check-langchain.mjs`](./skills/langchain/scripts/check-langchain.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@langchain -y` | Production LangChain Core (LCEL) architecture covering composable Runnable pipelines, `with_structured_output(inclu... |
| 8 | **[`rag`](./skills/rag/SKILL.md)** | Retrieval & Agent Patterns | [`check-rag.mjs`](./skills/rag/scripts/check-rag.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@rag -y` | Production Retrieval-Augmented Generation (RAG) architecture covering structure-aware chunking, tenant ACL pre-filt... |
| 9 | **[`agent-skills`](./skills/agent-skills/SKILL.md)** | Agent Ecosystems | [`check-agent-skills.mjs`](./skills/agent-skills/scripts/check-agent-skills.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@agent-skills -y` | Production Agent Skills authoring and packaging patterns covering strict SKILL.md YAML frontmatter, progressive dis... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/mcp/scripts/check-mcp.mjs --json
node skills/mcp/scripts/check-mcp.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
