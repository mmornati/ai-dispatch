# AI Dispatch — Intelligent Agent Orchestration for OpenCode

[![GitHub](https://img.shields.io/badge/GitHub-mmornati/ai--dispatch-181717?logo=github)](https://github.com/mmornati/ai-dispatch)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Node](https://img.shields.io/badge/node-24+-339933?logo=node.js)](https://nodejs.org)
[![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-6C5CE7)](https://modelcontextprotocol.io)
[![OpenRouter](https://img.shields.io/badge/powered%20by-OpenRouter-FF6B6B)](https://openrouter.ai)

---

**Stop using a Ferrari to buy groceries.**

AI Dispatch is an **intelligent delegation engine** — an open-source MCP server that routes every developer task to the AI model best suited for it. Instead of forcing one monolithic model to handle everything, Dispatch uses a lightweight orchestrator to classify intent and dispatch work to specialist agents, each with its own model, prompt, and tool permissions.

> *"The future belongs not to the biggest model, but to the smartest delegation."*

---

## The Problem: Model Abundance Meets Choice Paralysis

In mid-2026, developers face a bewildering zoo of models — GPT-4.1, Claude 4 Sonnet, DeepSeek-V3, Gemini 2.5 Pro, Llama 4, Mistral Large 2, and dozens more. Each has unique strengths, price tags, and latency profiles. The natural reaction is choice paralysis.

The dirty secret? **No single model excels at everything.**

| Task | Best Model | Cost |
|------|-----------|------|
| Code review / bug detection | Claude Sonnet 4 | ~$3/M tokens |
| Documentation formatting | GPT-4o mini | ~$0.15/M tokens |
| Intent classification | DeepSeek V4 Flash | ~$0.09/M tokens |
| Creative writing | Claude Opus 4 | ~$15/M tokens |

Using a $15/M token flagship model to format a docstring is like using a Ferrari to pick up groceries. It's waste. And it's everywhere.

---

## The Solution: Intelligent Delegation

AI Dispatch solves this with a **lightweight orchestrator** that sits between the user and every AI model. It classifies the request, routes it to the right specialist agent, validates the output with a mirror auditor, and consolidates the result — all transparently.

```
┌──────────┐     ┌──────────────┐     ┌──────────────────┐
│   User   │────▶│ Orchestrator │────▶│   Agent Zoo      │
│ (OpenCode)│     │ (DeepSeek V4 │     │                  │
└──────────┘     │  Flash)      │     │  ┌────────────┐  │
                 │              │     │  │ Code Review│  │
                 │  Classifies  │     │  │ (Sonnet 4) │  │
                 │  intent and  │────▶│  └────────────┘  │
                 │  dispatches  │     │  ┌────────────┐  │
                 │  via MCP     │────▶│  │ Docs Sync  │  │
                 │              │     │  │(GPT-4o mini)│  │
                 │              │     │  └────────────┘  │
                 │              │     │  ┌────────────┐  │
                 │              │────▶│  │Incident    │  │
                 │              │     │  │Response    │  │
                 │              │     │  │(Sonnet 4)  │  │
                 │              │     │  └────────────┘  │
                 └──────────────┘     └──────────────────┘
                         │
                         ▼
                  ┌──────────────┐
                  │Mirror Auditor│
                  │ Validates    │
                  │ output,      │
                  │ retries if   │
                  │ needed       │
                  └──────────────┘
```

**The result?** 60–80% cost savings, 40–60% faster responses, and better quality — because every task gets the model it deserves.

---

## ✨ Key Features

### 🧠 Agent-Based Routing
Dispatch each task to a purpose-built agent. Every agent declares its own model, temperature, system prompt, tool permissions, and even an optional mirror auditor.

### 🔄 DAG Orchestration
Chain agents into multi-step workflows with explicit dependency ordering, parallel fan-out, and automatic cycle detection. One command triggers a cascade of specialized work.

### 🔍 Mirror Audit Protocol
The system doesn't just trust its output — it verifies it. Every agent can declare a mirror auditor that reviews the output and requests revisions if quality falls short. A closed-loop quality guarantee.

### 🗄️ Shared Knowledge Base
A filesystem-based state layer (`_kb/`) with inbox, outbox, context, and session directories. Every agent reads from and writes to a shared space — no fragile context passing.

### 🔌 MCP Native
Built on the Model Context Protocol. Integrates natively with OpenCode, VS Code Agent mode, Copilot, and any MCP-compatible client. Both stdio (local) and SSE (remote) transports.

### ⚡ Event-Driven CI/CD
Trigger agent workflows from GitHub Actions or any CI system. Push a PR, and Dispatch automatically runs code review, documentation sync, and more — no human needed.

### 📊 Real-Time Dashboard
Built-in web dashboard at `localhost:3101/dashboard` showing live task status, KB browsing, agent registry, and DAG run history.

---

## 🚀 Quick Start

### Prerequisites
- Node.js 24+
- [OpenCode](https://opencode.ai) installed
- An [OpenRouter API key](https://openrouter.ai/keys)

### 1. Clone & Install

```bash
git clone https://github.com/mmornati/ai-dispatch.git
cd ai-dispatch
cd packages/mcp-orchestrator
npm install && npm run build
cd ../..
```

### 2. Add Your API Key

```bash
cp .env.example .env
# Edit .env → set OPENROUTER_API_KEY=sk-or-...
```

### 3. Launch OpenCode

```bash
opencode
```

The orchestrator loads automatically. Ask it anything — it'll route your request to the right specialist.

### 4. Open the Dashboard

```
open http://localhost:3101/dashboard
```

Watch tasks flow through the system in real time.

---

## 🧩 Available Agents

| Agent | Model | When to Use |
|-------|-------|-------------|
| **`code-review`** | `claude-sonnet-4` | PR code review, security audit, bug detection |
| **`code-review-auditor`** | `claude-sonnet-4` | Mirror validation of review quality |
| **`docs-sync`** | `gpt-4o-mini` | Documentation updates, changelog generation |
| **`incident-response`** | `claude-sonnet-4` | Production incident triage, root cause analysis |
| **`meeting-prep`** | `gpt-4o-mini` | Meeting briefings, agenda generation |
| **`onboarding`** | `gpt-4o-mini` | Personalized developer onboarding plans |
| **`system-builder`** | `claude-sonnet-4` | Create new agent configs (dogfooding) |

Each agent is defined in a single `.agent.md` file with YAML frontmatter. Adding a new agent is as simple as creating a new file.

---

## 🔁 How It Works: A Code Review Walkthrough

When you ask for a code review, here's exactly what happens:

1. **Orchestrator classifies** (DeepSeek V4 Flash, ~$0.09/M tokens) — identifies `domain = "code review"`, dispatches to `code-review` agent
2. **Code review runs** (Claude Sonnet 4, ~$3/M tokens) — analyzes diff, produces structured report with severity levels
3. **Mirror audits** (Claude Sonnet 4) — validates completeness, catches missed issues
4. **Retry if needed** — if mirror says "needs revision," the agent retries with audit feedback
5. **Consolidation** — orchestrator reads the final report from `_kb/outbox/` and presents it

**Cost breakdown:** Orchestrator routing = ~$0.00009. Code review + audit = ~$0.006. Total for a high-quality, audited review? **Less than a penny.**

---

## 📊 Real-World Impact

| Metric | Without Dispatch | With Dispatch |
|--------|-----------------|---------------|
| **Cost per 1M tokens** | $12 (single flagship model) | **$3.70** (blended routing) |
| **Simple task latency** | 3–5 seconds | **< 2 seconds** |
| **Code review quality** | Good | **Audited + retry loop** |
| **New agent setup** | Days | **Minutes** (new `.agent.md`) |

*Based on blended usage: 70% cheap models + 30% premium models. Source: arXiv:2311.10466 confirms 50–80% cost reduction with <2% quality degradation.*

---

## 🏗️ Project Structure

```
ai-dispatch/
├── agents/                        # Agent definitions (.agent.md)
│   ├── code-review.agent.md
│   ├── code-review-auditor.agent.md
│   ├── docs-sync.agent.md
│   ├── incident-response.agent.md
│   ├── meeting-prep.agent.md
│   ├── onboarding.agent.md
│   └── system-builder.agent.md
├── packages/
│   └── mcp-orchestrator/          # The MCP server (TypeScript)
│       ├── src/
│       │   ├── server.ts          # MCP server + task handler
│       │   ├── tools/             # 8 MCP tool definitions
│       │   ├── queue/             # Task queue + persistence
│       │   ├── dag/               # DAG executor + scheduler
│       │   ├── mirror/            # Mirror executor + retry handler
│       │   ├── loader/            # Agent config loader
│       │   ├── kb/                # Knowledge base filesystem
│       │   ├── delegation/        # Agent sub-delegation
│       │   ├── auth/              # JWT/OAuth2 auth (SSE)
│       │   ├── ci/                # Event-triggered runner
│       │   ├── llm/               # LLM provider (OpenRouter)
│       │   └── dashboard/         # Built-in web dashboard
│       └── tsconfig.json
├── _kb/                           # Knowledge base (runtime data)
│   ├── inbox/
│   ├── outbox/
│   ├── context/
│   └── sessions/
├── opencode.json                  # OpenCode configuration
└── docs/                          # Documentation site (VitePress)
```

---

## 🧠 Model Tiering Strategy

AI Dispatch implements a three-tier model strategy that balances cost, quality, and speed:

| Tier | Model(s) | Used For | Cost/M tokens |
|------|----------|----------|--------------|
| 🟢 **Routing** | DeepSeek V4 Flash | Intent classification, tool orchestration | ~$0.09 |
| 🔵 **Premium** | Claude Sonnet 4, Opus 4.8 | Code review, incident response, mirror audit | ~$3–15 |
| ⚪ **Economy** | GPT-4o mini | Documentation, onboarding, meeting prep | ~$0.15 |

Every agent declares its tier in its `.agent.md` config. The system doesn't guess — it's explicit, configurable, and transparent.

---

## 🔬 Read More

- **[The AI Orchestrator blog post](https://blog.mornati.net/the-ai-orchestrator-why-intelligent-delegation-is-the-missing-piece-in-your-ai-toolchain)** — The philosophy and data behind intelligent delegation
- **[Architecture deep dive](ARCHITECTURE.md)** — Component architecture, data flow, state management
- **[Documentation site](docs/)** — Full guides for agents, DAGs, mirror protocol, and more

---

## 🙌 Contributing

AI Dispatch is a reference implementation of the intelligent delegation pattern. It's meant to be studied, forked, and extended.

- **Add an agent** — Create a new `agents/*.agent.md` file
- **Add a tool** — Add a handler in `packages/mcp-orchestrator/src/tools/`
- **Improve routing** — Tweak the orchestrator prompt in `.opencode/prompts/orchestrator.txt`

---

## 📄 License

MIT — do what you want, just credit the idea.

---

*Built with ❤️ by [Marco Mornati](https://blog.mornati.net) — because the best model is the right model for the job.*
