# Lizard: affordable cloud VMs for AI agents and CI

**[Lizard (lizard.build)](https://lizard.build) runs cloud sandboxes for AI agents and runners for GitHub Actions. Every sandbox and every CI job gets its own Firecracker microVM. On paid plans, starts are free and unlimited: the only limit is how many vCPU run at once.**

[Website](https://lizard.build) · [Docs](https://lizard.build/docs/) · [Pricing](https://lizard.build/pricing) · [GitHub Actions runners](https://lizard.build/ci) · [Browsers](https://lizard.build/browsers) · [Discord](https://discord.gg/VM52J59VxU)

## What you can run on Lizard

- **Sandboxes for AI agents.** Run AI-generated code, [Claude Code](https://lizard.build/docs/sandboxes/guides/claude-code/) or Codex in a VM with its own kernel, not on your laptop.
- **GitHub Actions runners.** Change one line, `runs-on`, and jobs run [2x faster for 11x less](https://lizard.build/ci) than on `ubuntu-latest`.
- **Cloud browsers for AI agents.** Give an agent Chrome with saved logins, home IPs in 20 countries and CAPTCHA solving, plus a shell and a disk on the same Linux VM. From $0.0162 an hour; home IP traffic costs $2.99 per GB. Not open to everyone yet: [join the waitlist](https://lizard.build/browsers).
- **Apps and databases.** Let agents deploy what they build, with Managed Postgres, Managed Redis and Managed Object Storage.

## Run code in a sandbox

[Create an API key and a project](https://lizard.build/docs/sandboxes/quickstart/), then:

```bash
pip install lizard-sdk            # Python
npm install @lizard-build/sdk     # TypeScript
```

```python
from lizard import Lizard

lizard = Lizard(project="my-project")  # reads LIZARD_API_KEY

with lizard.create("interpreter", size="small") as sandbox:
    run = sandbox.process.exec_("python -c 'print(2 ** 10)'")
    print(run.stdout)  # 1024
```

Coding agents can learn Lizard from Lizard Skill: `npx skills add lizard-build/skill -g`.

## Lizard Sandboxes: price, speed and limits

| What | Lizard Sandboxes |
|---|---|
| Isolation | One Firecracker microVM per sandbox, each with its own kernel |
| Median start | 228 ms from the create request to the first Python output |
| Price | From $0.00405 an hour (Nano: 0.5 vCPU, 1 GB RAM) to $0.1296 (Big: 16 vCPU, 32 GB RAM), billed by the second |
| Starts | Free and unlimited on paid plans |
| Running at once | 60 vCPU on Pro, up to 1,800 vCPU on Pro 25x |
| Time limit | None on paid plans, if you turn the deadline off |
| Files | Persistent Volumes keep files after a sandbox stops. Pause, snapshot and fork keep files, not memory or processes |
| Templates | `base`, `interpreter`, `codex`, `claude`, `desktop`; in US East also `t3os` and `desktop-camoufox` |
| Regions | US and EU; Big runs in US East only |
| Ways in | Lizard SDK (TypeScript, Python), Lizard CLI, Lizard MCP, HTTP API |

Pro costs $19 a month and includes $19 of usage; past that, pay as you go. It starts with a 7-day trial that needs a card and includes $5 of usage.

## How Lizard compares with E2B, Daytona and Modal

| Provider | Median start | 2 vCPU and 4 GB RAM, per hour |
|---|---|---|
| **Lizard** | **228 ms** | **$0.0162** |
| E2B | 264 ms | $0.1656 |
| Daytona | 819 ms | $0.1656 |
| Modal | 929 ms | $0.2380 |

We timed 300 starts per provider on 12 October 2026; regions, templates and sizes differed ([method and raw data](https://lizard.build/blog/e2b-vs-daytona-vs-modal)). Prices are public list prices, checked on 24 December 2026 ([calculator with more providers](https://lizard.build/compare/sandbox-pricing)).

## GitHub Actions runners

Connect your GitHub organization or personal account in the dashboard, then change one line:

```diff
- runs-on: ubuntu-latest
+ runs-on: lizard-medium-ubuntu-2404
```

- **Price:** Lizard Medium (4 vCPU, 8 GB RAM) costs $0.00054 a minute, billed by the second. GitHub's `ubuntu-latest` for private repositories (2 vCPU, 8 GB RAM) costs $0.006, and GitHub rounds each job up to a full minute.
- **Speed:** the same tests and compile took 3 min 28 s on Lizard Medium and 7 min 43 s on `ubuntu-latest` on 29 December 2026. An uncached Docker build was no faster. [See the test](https://lizard.build/ci).
- **Sizes:** Linux x64 on Ubuntu 24.04, with 2, 4, 8 or 16 vCPU.

## What Lizard does not run

Lizard has no GPUs, ARM, Windows or macOS machines, and you cannot host it yourself. If you need one of these, [tell us](https://discord.gg/VM52J59VxU).

## Repositories

| Repository | What it is |
|---|---|
| [lizard-sdk](https://github.com/lizard-build/lizard-sdk) | Lizard SDK for TypeScript and Python |
| [lizard-cli](https://github.com/lizard-build/lizard-cli) | Lizard CLI: sandboxes, apps and databases from the terminal |
| [lizard-mcp](https://github.com/lizard-build/lizard-mcp) | Lizard MCP for ChatGPT, Claude and other MCP clients |
| [skill](https://github.com/lizard-build/skill) | Lizard Skill for Claude Code, Codex, Cursor and other agents |
| [integrations](https://github.com/lizard-build/integrations), [langchain-lizard](https://github.com/lizard-build/langchain-lizard) | Lizard Sandboxes for ADK, smolagents, Inspect AI, Mastra, OpenCode, Pydantic AI, TanStack AI, Dify and LangChain Deep Agents |
| [checkout](https://github.com/lizard-build/checkout), [cache](https://github.com/lizard-build/cache), [setup-docker-builder](https://github.com/lizard-build/setup-docker-builder), [build-push-action](https://github.com/lizard-build/build-push-action) | Drop-in GitHub Actions that keep caches between runs on Lizard runners (private repositories) |
| [lzs](https://github.com/lizard-build/lzs) | Run many Claude Code, Codex or OpenCode sessions, each in its own sandbox |
| [lizard-crew](https://github.com/lizard-build/lizard-crew) | Lizard Crew: chat with coding agents on a cloud computer, from a Mac, browser or phone |
| [lizard-studio](https://github.com/lizard-build/lizard-studio) | Lizard Studio: Claude Code and ChatGPT in Chrome's side panel |
| [docs](https://github.com/lizard-build/docs) | Source of [lizard.build/docs](https://lizard.build/docs/) |
| [awesome-agent-sandboxes](https://github.com/lizard-build/awesome-agent-sandboxes) | A list of sandboxes for AI agents |
