# Lizard

**[Lizard](https://lizard.build) is a cloud for AI agents: Lizard Sandboxes to run the code they write, and a platform to deploy the apps they build.**

Lizard Sandboxes are Firecracker microVMs, each with its own kernel. In a test on 2026-10-12 (300 runs, `base` template, Small size), the median time from creating a sandbox to its first Python output was **228 ms** (p95 310 ms), the lowest against E2B, Daytona and Modal ([benchmark](https://lizard.build/#sandbox-benchmarks)). Sandboxes start at **$0.00405 per hour** (Nano: 0.5 vCPU, 1 GB RAM); the Small size (2 vCPU, 4 GB RAM) costs **$0.0162 per hour**. Both are billed by the second. The templates are `base`, `interpreter`, `codex`, `claude`, `t3os`, `desktop` and `desktop-camoufox`. Sandboxes run in the **US and EU**; `t3os` and `desktop-camoufox` run in US East only. Pause, snapshot and fork keep files only: memory and processes are not kept, and a resumed, restored or forked sandbox boots fresh from those files.

| | |
|---|---|
| Website | [lizard.build](https://lizard.build) |
| Sandbox docs | [lizard.build/docs/sandboxes](https://lizard.build/docs/sandboxes) |
| Pricing | [lizard.build/pricing](https://lizard.build/pricing) |

## Start

```bash
npm i @lizard-build/sdk     # TypeScript
pip install lizard-sdk      # Python
```

## Repositories

- [lizard-sdk](https://github.com/lizard-build/lizard-sdk): SDK for TypeScript and Python
- [lizard-cli](https://github.com/lizard-build/lizard-cli): `lizard` command line
- [lizard-mcp](https://github.com/lizard-build/lizard-mcp): MCP server for ChatGPT, Claude and other MCP clients
- [skill](https://github.com/lizard-build/skill): agent skill for Claude Code, Cursor, Codex and others
- [integrations](https://github.com/lizard-build/integrations) and [langchain-lizard](https://github.com/lizard-build/langchain-lizard): ADK, smolagents, Inspect AI, Mastra, LangChain
- [docs](https://github.com/lizard-build/docs): source of lizard.build/docs
- [awesome-agent-sandboxes](https://github.com/lizard-build/awesome-agent-sandboxes): sandboxing options for AI agents
