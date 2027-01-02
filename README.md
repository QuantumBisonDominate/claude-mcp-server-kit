# Claude Mcp Agent Skills

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-QuantumBisonDominate%2Fclaude-mcp-agent-skills-0A66C2?logo=github)](https://skills.sh/QuantumBisonDominate/claude-mcp-agent-skills)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/QuantumBisonDominate/claude-mcp-agent-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/QuantumBisonDominate/claude-mcp-agent-skills)

Production-ready AI coding agent skills for **Claude Mcp Agent Skills** (`mcp`, `claude-code`, `cursor-rules`, `openai`, `langchain`, `rag`, `prompt-engineering`, `agent-skills`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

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

## Included Skills (8)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`mcp`](./skills/mcp/SKILL.md)** | Model Context Protocol | [`check-mcp.mjs`](./skills/mcp/scripts/check-mcp.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@mcp -y` | Production Model Context Protocol (MCP) client and transport patterns covering capability negotiation, stdio/Stream... |
| 2 | **[`claude-code`](./skills/claude-code/SKILL.md)** | AI Coding Agents | [`check-claude-code.mjs`](./skills/claude-code/scripts/check-claude-code.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@claude-code -y` | Production Claude Code repository engineering covering concise hierarchical CLAUDE.md playbooks, least-privilege .c... |
| 3 | **[`cursor-rules`](./skills/cursor-rules/SKILL.md)** | AI Coding IDEs | [`check-cursor-rules.mjs`](./skills/cursor-rules/scripts/check-cursor-rules.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@cursor-rules -y` | Production Cursor Rules engineering covering `.cursor/rules/*.mdc` frontmatter schemas, glob specificity, global ru... |
| 4 | **[`openai`](./skills/openai/SKILL.md)** | Frontier Model Providers | [`check-openai.mjs`](./skills/openai/scripts/check-openai.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@openai -y` | Production OpenAI API architecture using the official Responses API, strict JSON Schema / Zod Structured Outputs, r... |
| 5 | **[`langchain`](./skills/langchain/SKILL.md)** | LLM SDKs & Frameworks | [`check-langchain.mjs`](./skills/langchain/scripts/check-langchain.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@langchain -y` | Production LangChain Core (LCEL) architecture covering composable Runnable pipelines, `with_structured_output(inclu... |
| 6 | **[`rag`](./skills/rag/SKILL.md)** | Retrieval & Agent Patterns | [`check-rag.mjs`](./skills/rag/scripts/check-rag.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@rag -y` | Production Retrieval-Augmented Generation (RAG) architecture covering structure-aware chunking, tenant ACL pre-filt... |
| 7 | **[`prompt-engineering`](./skills/prompt-engineering/SKILL.md)** | AI Engineering Core | [`check-prompt-engineering.mjs`](./skills/prompt-engineering/scripts/check-prompt-engineering.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@prompt-engineering -y` | Production LLM engineering patterns covering golden evaluation datasets, exact schema conformance grading, grounded... |
| 8 | **[`agent-skills`](./skills/agent-skills/SKILL.md)** | Agent Ecosystems | [`check-agent-skills.mjs`](./skills/agent-skills/scripts/check-agent-skills.mjs) | `npx -y skills add QuantumBisonDominate/claude-mcp-agent-skills@agent-skills -y` | Production Agent Skills authoring and packaging patterns covering strict SKILL.md YAML frontmatter, progressive dis... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/mcp/scripts/check-mcp.mjs --json
node skills/mcp/scripts/check-mcp.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
