# Claude Mcp Agent Skills

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-QuantumBisonDominate%2Fclaude-mcp-agent-skills-0A66C2?logo=github)](https://skills.sh/QuantumBisonDominate/claude-mcp-agent-skills)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/QuantumBisonDominate/claude-mcp-agent-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/QuantumBisonDominate/claude-mcp-agent-skills)

Production-ready AI coding agent skills for **Claude Mcp Agent Skills** (`agent-skills`, `anthropic`, `claude`, `claude-agent-kit`, `claude-code`, `cursor-rules`, `langchain`, `mcp`, `mcp-kit`, `mcp-server`, `openai`, `prompt-engineering`, `rag`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@agent-skills -y
node .agents/skills/agent-skills/scripts/check-agent-skills.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills -y
node .agents/skills/agent-skills/scripts/check-agent-skills.mjs --json
```

## Included Skills (13)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`agent-skills`](./skills/agent-skills/SKILL.md)** | Agent Ecosystems | [`check-agent-skills.mjs`](./skills/agent-skills/scripts/check-agent-skills.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@agent-skills -y` | Production Agent Skills authoring and packaging patterns covering strict SKILL.md YAML frontmatter, progressive dis... |
| 2 | **[`anthropic`](./skills/anthropic/SKILL.md)** | Frontier Model Providers | [`check-anthropic.mjs`](./skills/anthropic/scripts/check-anthropic.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@anthropic -y` | Production Anthropic Messages API integration in TypeScript covering pinned Claude model snapshots, ephemeral promp... |
| 3 | **[`claude`](./skills/claude/SKILL.md)** | Frontier Model Providers | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@claude -y` | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking b... |
| 4 | **[`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md)** | AI Agents & Tool Use | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@claude-agent-kit -y` | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral pr... |
| 5 | **[`claude-code`](./skills/claude-code/SKILL.md)** | AI Coding Agents | [`check-claude-code.mjs`](./skills/claude-code/scripts/check-claude-code.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@claude-code -y` | Production Claude Code workspace convention engineering covering concise hierarchical CLAUDE.md documentation, cano... |
| 6 | **[`cursor-rules`](./skills/cursor-rules/SKILL.md)** | AI Coding IDEs | [`check-cursor-rules.mjs`](./skills/cursor-rules/scripts/check-cursor-rules.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@cursor-rules -y` | Production Cursor Rules engineering covering `.cursor/rules/*.mdc` frontmatter schemas, glob specificity, global ru... |
| 7 | **[`langchain`](./skills/langchain/SKILL.md)** | LLM SDKs & Frameworks | [`check-langchain.mjs`](./skills/langchain/scripts/check-langchain.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@langchain -y` | Production LangChain Core (LCEL) architecture covering composable Runnable pipelines, `with_structured_output(inclu... |
| 8 | **[`mcp`](./skills/mcp/SKILL.md)** | Model Context Protocol | [`check-mcp.mjs`](./skills/mcp/scripts/check-mcp.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@mcp -y` | Production Model Context Protocol (MCP) client and transport patterns covering capability negotiation, stdio/Stream... |
| 9 | **[`mcp-kit`](./skills/mcp-kit/SKILL.md)** | Model Context Protocol (MCP) | [`check-mcp-kit.mjs`](./skills/mcp-kit/scripts/check-mcp-kit.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@mcp-kit -y` | Production Model Context Protocol (MCP) server kit implementing strict Zod tool contracts, symlink-safe workspace p... |
| 10 | **[`mcp-server`](./skills/mcp-server/SKILL.md)** | Model Context Protocol | [`check-mcp-server.mjs`](./skills/mcp-server/scripts/check-mcp-server.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@mcp-server -y` | Production MCP server implementation covering `McpServer` tool/resource registration, strict Zod input validation, ... |
| 11 | **[`openai`](./skills/openai/SKILL.md)** | Frontier Model Providers | [`check-openai.mjs`](./skills/openai/scripts/check-openai.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@openai -y` | Production OpenAI API architecture using the official Responses API, strict JSON Schema / Zod Structured Outputs, r... |
| 12 | **[`prompt-engineering`](./skills/prompt-engineering/SKILL.md)** | AI Engineering Core | [`check-prompt-engineering.mjs`](./skills/prompt-engineering/scripts/check-prompt-engineering.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@prompt-engineering -y` | Production LLM engineering patterns covering golden evaluation datasets, exact schema conformance grading, grounded... |
| 13 | **[`rag`](./skills/rag/SKILL.md)** | Retrieval & Agent Patterns | [`check-rag.mjs`](./skills/rag/scripts/check-rag.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@rag -y` | Production Retrieval-Augmented Generation (RAG) architecture covering structure-aware chunking, tenant ACL pre-filt... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/agent-skills/scripts/check-agent-skills.mjs --json
node skills/agent-skills/scripts/check-agent-skills.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
