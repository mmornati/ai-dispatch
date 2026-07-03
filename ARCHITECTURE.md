# Architecture Guide

This document provides a deep-dive into the AI Dispatch architecture — the components, data flows, state machines, and design decisions that power intelligent agent orchestration.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Component Architecture](#2-component-architecture)
3. [Request Lifecycle: Prompt to Result](#3-request-lifecycle-prompt-to-result)
4. [Agent System](#4-agent-system)
5. [Task Queue & State Machine](#5-task-queue--state-machine)
6. [DAG Orchestration](#6-dag-orchestration)
7. [Mirror Protocol & Quality Assurance](#7-mirror-protocol--quality-assurance)
8. [Knowledge Base](#8-knowledge-base)
9. [Transport Layer](#9-transport-layer)
10. [Authentication (SSE Mode)](#10-authentication-sse-mode)
11. [CI/CD Integration](#11-cicd-integration)
12. [Dashboard](#12-dashboard)
13. [Design Decisions](#13-design-decisions)

---

## 1. System Overview

AI Dispatch is an **MCP server** that provides task orchestration, agent routing, and knowledge management services. It is written in TypeScript (Node 24, ESM) and uses the `@modelcontextprotocol/sdk` to expose its capabilities.

**The core premise is simple but powerful:** Instead of a single AI agent handling all requests, a lightweight orchestrator classifies each request and dispatches it to the specialist agent best suited for the job. Each specialist agent has its own model, system prompt, temperature, tool permissions, and optional quality auditor.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     MCP Orchestrator Server                              │
│                                                                          │
│  ┌────────────────┐   ┌──────────────┐   ┌────────────────────────┐    │
│  │  Agent Loader   │   │  LLM Provider│   │    Knowledge Base       │    │
│  │  (.agent.md)    │   │  (OpenRouter)│   │    (_kb/ filesystem)   │    │
│  └────────────────┘   └──────────────┘   └────────────────────────┘    │
│                                                                          │
│  ┌────────────────┐   ┌──────────────┐   ┌────────────────────────┐    │
│  │   Task Queue    │   │  DAG Runner   │   │   Mirror Executor      │    │
│  │  (queue/*)      │   │  (dag/*)      │   │   (mirror/*)           │    │
│  └────────────────┘   └──────────────┘   └────────────────────────┘    │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    Sub Delegator (delegation/)                     │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    8 MCP Tools (tools/*)                          │   │
│  │  agent/run  │  agent/delegate  │  task/status  │  task/list       │   │
│  │  kb/read    │  kb/write        │  kb/list      │  kb/search       │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  Auth (optional, SSE only)                                       │   │
│  │  Authenticator │  JWT/OAuth2 Middleware                          │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Component Architecture

### 2.1 Core Components

| Component | Location | Responsibility |
|-----------|----------|----------------|
| **`MCPOrchestratorServer`** | `src/server.ts` | Main server class. Owns all subsystems, sets up MCP handlers (`ListToolsRequestSchema`, `CallToolRequestSchema`), manages lifecycle (start/stop). |
| **`AgentLoader`** | `src/loader/agent-loader.ts` | Discovers and parses agent config files from `agents/*.agent.md`. Uses YAML frontmatter parsing + Zod validation. Caches results. |
| **`LLMProvider`** | `src/llm/provider.ts` | Thin wrapper around the OpenRouter API. Sends chat completion requests with configurable model, temperature, system prompt, and user message. |
| **`TaskQueue`** | `src/queue/task-queue.ts` | In-memory task queue with strict state machine. Processes tasks concurrently, supports `waitForCompletion`, retry logic, and progress metadata. |
| **`DAGRunner`** | `src/dag/runner.ts` | Validates and executes Directed Acyclic Graphs of tasks. Delegates to `DAGExecutor` for the execution loop. |
| **`MirrorExecutor`** | `src/mirror/mirror-executor.ts` | Runs a mirror/auditor agent against a completed task's output. Parses the auditor's JSON response. |
| **`RetryHandler`** | `src/mirror/retry-handler.ts` | Orchestrates the mirror-retry loop: run mirror, check status, re-enqueue with feedback if needed. |
| **`SubDelegator`** | `src/delegation/sub-delegator.ts` | Enables in-flight agents to delegate sub-tasks to other agents. Enforces max recursion depth. |
| **`KnowledgeBase`** | `src/kb/layout.ts` | Filesystem-based key-value store. Path-traversal protected. Subdirectories: `inbox/`, `outbox/`, `context/`, `sessions/`. |
| **`EventTriggerRunner`** | `src/ci/trigger-runner.ts` | Matches incoming events against agent trigger definitions and executes matching agents/DAGs. |

### 2.2 MCP Tools

The server exposes 8 MCP tools, each implemented in `src/tools/*.ts`:

| Tool | Input | Description |
|------|-------|-------------|
| `agent/run` | `{ agent, input, dag? }` | Run an agent or DAG workflow. Creates a task and returns its ID. |
| `agent/delegate` | `{ agent, input, parentTaskId? }` | Sub-delegate a task from one agent to another (for in-flight delegation). |
| `task/status` | `{ taskId }` | Poll task state, progress, mirror status, and output. |
| `task/list` | `{ status?, dagRunId? }` | List all tasks, optionally filtered. |
| `kb/read` | `{ path }` | Read a file from the knowledge base. |
| `kb/write` | `{ path, content }` | Write a file to the knowledge base. |
| `kb/list` | `{ path? }` | List directory contents in the KB. |
| `kb/search` | `{ pattern, path? }` | Full-text search within the KB. |

---

## 3. Request Lifecycle: Prompt to Result

This is the complete path a single request takes through the system.

### Phase 1: User Prompt

```
User types: "Review this PR for security issues"
  │
  ▼
OpenCode (or any MCP client)
```

### Phase 2: Orchestrator Classification

The user's prompt is sent to the **orchestrator agent** — a special agent designated as `default_agent` in `opencode.json`. The orchestrator runs on a cheap, fast model (DeepSeek V4 Flash) and uses the system prompt in `.opencode/prompts/orchestrator.txt` to:

1. Understand the request domain (code review, docs, incident, etc.)
2. Choose a mode — single agent, DAG, or delegation
3. Call `agent/run` via MCP

### Phase 3: MCP Server Receives the Tool Call

```
MCP Call: agent/run({ agent: "code-review", input: { diff: "..." } })
  │
  ▼
MCPOrchestratorServer.CallToolRequestSchema handler
  │
  ├─ Single agent path ─────────────────────┐
  │                                         │
  ▼                                         ▼
RunAgentTool handler               DAG path (if dag[] provided)
  │                                         │
  └─ AgentLoader.getAgent("code-review")    └─ DAGRunner.validateDAG()
     │                                          DAGRunner.runDAG()
     └─ TaskQueue.enqueue({                     DAGExecutor.execute()
           agentName, input                       │
        })                                      tick() loop
        │                                        ├─ getReadyNodes()
        ▼                                        └─ executeNode()
     Task{ id, status: "queued" }                    │
        │                                            ├─ TaskQueue.enqueue()
        ▼                                            ├─ waitForCompletion()
     { taskId, status } returned                     └─ RetryHandler.runWithMirror()
        │                                            │
        ▼                                            └─ DAGRun{ status, nodeStatuses }
OpenCode polls task/status(taskId)
```

### Phase 4: Task Execution

The `TaskQueue` processes the task asynchronously:

```
processNext()
  │
  └─ runTask(task)
       │
       ├─ updateStatus("running")
       │
       ├─ handleTask()
       │    │
       │    ├─ AgentLoader.getAgent("code-review")
       │    │     → Returns AgentConfig{ model, tools, mirror, ... }
       │    │
       │    ├─ LLMProvider.chat({
       │    │     model: "anthropic/claude-sonnet-4",
       │    │     systemPrompt: "Reviews pull requests for...",
       │    │     userMessage: "Can you review this code..."
       │    │   })
       │    │     → POST https://openrouter.ai/api/v1/chat/completions
       │    │     → Returns { content, model }
       │    │
       │    ├─ kb.write("outbox/code-review-{id}.md", content)
       │    │
       │    └─ Mirror audit (if mirror configured)
       │         ├─ LLMProvider.chat({ model, systemPrompt, userMessage })
       │         │     → Parses { status, feedback }
       │         └─ task.mirrorStatus = result
       │
       └─ updateStatus("completed")
```

### Phase 5: Result Consolidation

```
OpenCode receives task completion
  │
  ├─ kb/read("outbox/code-review-{id}.md")
  │     → Returns the structured review report
  │
  └─ Presents result to user
```

---

## 4. Agent System

### 4.1 Agent Configuration Format

Agents are defined in `agents/*.agent.md` as Markdown files with YAML frontmatter:

```yaml
---
name: code-review
model:
  id: anthropic/claude-sonnet-4
  provider: openrouter
  params:
    temperature: 0.3
tools:
  - kb/read
  - kb/write
  - kb/search
  - agent/delegate
permissions:
  filesystem:
    - agents/
    - _kb/
mirror: code-review-auditor
trigger:
  event: github:pull_request.opened
maxRetries: 2
---
# Code Review Agent

Reviews pull requests for code quality, security, and style.
```

**The markdown body IS the system prompt.** This is a deliberate design choice — it keeps the agent's behavior definition alongside its configuration, making it easy to understand and modify.

### 4.2 Frontmatter Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | ✓ | Unique agent identifier |
| `model.id` | `string` | ✓ | Model identifier (e.g. `anthropic/claude-sonnet-4`) |
| `model.provider` | `string` | | Provider name (e.g. `openrouter`) |
| `model.params` | `object` | | Model parameters like `temperature` |
| `tools` | `string[]` | | Allowed tool names |
| `permissions.filesystem` | `string[]` | | Allowed filesystem paths |
| `permissions.network` | `boolean` | | Network access flag |
| `mirror` | `string` | | Name of the mirror/auditor agent |
| `trigger.event` | `string` | | CI/CD event trigger (e.g. `github:pull_request.opened`) |
| `trigger.filter` | `string` | | Event filter (e.g. `action=opened`) |
| `maxRetries` | `number` | | Max mirror retry count (default 2) |

### 4.3 Agent Discovery & Loading

The `AgentLoader` follows this process:

```
AgentLoader
  │
  ├─ discoverAgentFiles()
  │     └─ fs.readdir("agents/") → filter *.agent.md
  │
  ├─ loadSingle(filePath)
  │     ├─ fs.readFile(filePath, "utf-8")
  │     ├─ parseFrontmatter(content)
  │     │     └─ /^---\n([\s\S]*?)\n---\n([\s\S]*)$/
  │     │     → { attributes (YAML), body (Markdown) }
  │     ├─ AgentConfigSchema.parse(attributes)
  │     │     └─ Zod schema validation
  │     └─ config.description = body
  │
  └─ cache.set(name, config)
```

The Zod schema (`src/schemas/agent-config.ts`) validates every field. If validation fails — for example, `name` is missing or `model.id` is empty — the agent is skipped with a console error.

### 4.4 Model Tiering Strategy

Every agent declares its own model. The system uses three tiers:

| Tier | Models | Cost/M tokens | Agent Examples |
|------|--------|--------------|----------------|
| **Routing** | `deepseek/deepseek-v4-flash` | ~$0.09 | Orchestrator |
| **Premium** | `anthropic/claude-sonnet-4`, `anthropic/claude-opus-4.8` | ~$3–15 | `code-review`, `incident-response`, `system-builder`, `code-review-auditor` |
| **Economy** | `openai/gpt-4o-mini` | ~$0.15 | `docs-sync`, `onboarding`, `meeting-prep` |

This is configured declaratively in each `.agent.md` file — not hardcoded. Adding a new model tier means adding a new ID to `.agent.md` and the `opencode.json` provider config.

### 4.5 Output Convention

Every agent writes its LLM output to `_kb/outbox/{agent-name}-{task-id}.md`. This predictable path lets the orchestrator and other agents locate results without tracking state:

| Agent | Output Path |
|-------|-------------|
| `code-review` | `_kb/outbox/code-review-{task-id}.md` |
| `code-review-auditor` | `_kb/outbox/code-review-auditor-{task-id}.md` |
| `docs-sync` | `_kb/outbox/docs-sync-{task-id}.md` |
| `incident-response` | `_kb/outbox/incident-response-{task-id}.md` |
| `meeting-prep` | `_kb/outbox/meeting-prep-{task-id}.md` |
| `onboarding` | `_kb/outbox/onboarding-{task-id}.md` |
| `system-builder` | `_kb/outbox/system-builder-{task-id}.md` |

---

## 5. Task Queue & State Machine

### 5.1 Task Lifecycle

Every task follows a strict state machine with valid transitions:

```
                  ┌──────────┐
                  │  queued   │
                  └────┬─────┘
                       │
                  ┌────▼─────┐         ┌───────────┐
                  │ running   │◀────────│  failed   │ (retry)
                  └────┬─────┘         └───────────┘
                       │
              ┌────────┼────────┐
              ▼        ▼        ▼
        ┌────────┐ ┌────────┐ ┌────────┐
        │completed│ │ failed  │ │cancelled│
        └────────┘ └────────┘ └────────┘
```

**Valid transitions** (defined in `VALID_TRANSITIONS`):
- `queued → running │ cancelled`
- `running → completed │ failed │ cancelled`
- `completed → (terminal)`
- `failed → queued` (retry only)
- `cancelled → (terminal)`

### 5.2 Task Data Model

```typescript
interface Task {
  id: string;           // UUID v4
  agentName: string;    // Agent to execute
  input: unknown;       // Task payload
  output?: unknown;     // LLM result
  status: TaskStatus;   // queued | running | completed | failed | cancelled
  error?: string;       // Error message if failed
  createdAt: number;
  updatedAt: number;
  startedAt?: number;
  completedAt?: number;
  parentTaskId?: string;       // For delegation chains
  dagRunId?: string;           // For DAG workflows
  mirrorStatus?: "pending" | "pass" | "fail" | "needs-revision";
  retryCount: number;          // Current retry attempt
  maxRetries: number;          // Max retries (default 2)
  progress?: string;           // Human-readable progress message
}
```

### 5.3 Concurrency Model

The `TaskQueue` processes all queued tasks **concurrently** via `Promise.all`. Key behaviors:

- **First-in, first-processing**: Tasks are collected on each tick and dispatched in parallel
- **No concurrency limit**: All queued tasks run simultaneously (suitable for local/CI use)
- **Waiters**: `waitForCompletion()` uses a callback registry — not polling — for efficient notification
- **Retry on failure**: If `handleTask()` throws, the task is re-queued up to `maxRetries` times

### 5.4 Persistence

By default, tasks live in memory (`InMemoryPersistence`). The system also ships with SQLite support (`better-sqlite3`) via a persistence interface for durable task storage.

---

## 6. DAG Orchestration

### 6.1 DAG Data Model

A DAG is a Directed Acyclic Graph of tasks with explicit dependency ordering:

```typescript
interface DAGNode {
  id: string;
  agent: string;
  input?: string;           // Template: can reference other node outputs
  continueOnError: boolean; // If true, failure doesn't block downstream
  dependsOn: string[];      // Parent node IDs
}

interface DAGDefinition {
  id: string;
  name?: string;
  nodes: Map<string, DAGNode>;
  entryPoints: string[];    // Nodes with no dependencies
}
```

### 6.2 DAG Execution Algorithm

The `DAGExecutor` implements a **topological execution** loop:

```
function execute(dag):
  run = { status: "running", nodeStatuses: { pending... } }

  while true:
    ready = getReadyNodes(dag, run)
    // A node is "ready" when:
    //   1. Its status is "pending"
    //   2. All its dependencies are "completed" (or "skipped"/"failed" with continueOnError)

    if ready is empty:
      if all nodes are terminal:
        run.status = hasHardFailure ? "failed" : "completed"
        return run
      else:
        return // wait for completion callbacks

    execute all ready nodes in parallel
    wait for all to complete
```

### 6.3 Cycle Detection

The system performs **topological sort** with cycle detection before execution begins:

```
topologicalSort(dag):
  for each node:
    visit(node)

  function visit(nodeId):
    if visiting(nodeId): throw CycleDetected
    if visited(nodeId): return

    mark visiting
    for dep in node.dependsOn: visit(dep)
    unmark visiting
    mark visited
    add to order
```

This guarantees that only valid DAGs are executed.

### 6.4 DAG Execution with Mirror Protocol

When a DAG runs and the agent has a mirror configured, the execution path includes quality assurance:

```
executeNode(dag, run, nodeId):
  task = enqueue({ agentName: node.agent, input })
  task = waitForCompletion(task.id)

  if retryHandler:
    task = retryHandler.runWithMirror(task)
    // Internally:
    //   1. MirrorExecutor.executeMirror(task) → { status, feedback }
    //   2. If needs-revision: re-enqueue with _mirrorFeedback
    //   3. Up to maxRetries times

  nodeStatuses.set(nodeId,
    task.status === "completed" ? "completed" : "failed"
  )
```

### 6.5 DAG Session Persistence

Every DAG run is persisted to the knowledge base for traceability:

```
_kb/sessions/{dag-id}/definition.json
  └─ { name, steps, dependencies }
```

This enables post-hoc analysis, debugging, and audit trails.

---

## 7. Mirror Protocol & Quality Assurance

The Mirror Protocol is a **closed-loop quality gate** built into the execution pipeline. It ensures that every agent output meets a quality threshold before being accepted.

### 7.1 Architecture

```
                  ┌─────────────┐
                  │  Primary    │
                  │  Agent      │
                  └──────┬──────┘
                         │ output
                         ▼
                  ┌─────────────┐
                  │  Mirror     │
                  │  Auditor    │
                  └──────┬──────┘
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
            pass    needs-revision  fail
              │          │          │
              │          ▼          │
              │   Retry primary     │
              │   with feedback     │
              │          │          │
              └──────────┘          │
                             Mark task failed
```

### 7.2 Mirror Input/Output Contract

The mirror agent receives a bundle of the primary task's input and output:

```json
{
  "type": "audit",
  "primaryAgent": "code-review",
  "primaryInput": { "diff": "..." },
  "primaryOutput": { "output": "...", "model": "...", "agentName": "code-review" }
}
```

The mirror agent must respond with a JSON object:

```json
{ "status": "pass", "feedback": "Audit passed. All issues correctly identified." }
```

Three status values are recognized:

| Status | Meaning | Action |
|--------|---------|--------|
| `pass` | Output meets quality bar | Accept |
| `needs-revision` | Minor issues found | Retry primary with feedback |
| `fail` | Major issues or unusable output | Mark task as failed |

### 7.3 Retry Loop with Feedback

When a mirror returns `needs-revision`, the `RetryHandler`:

1. Re-enqueues the task with `_mirrorFeedback` appended to the input
2. Sets `_retryAttempt` so the agent can adapt its behavior
3. Waits for completion and runs the mirror again
4. Repeats up to `maxRetries` times

This creates a **feedback-driven improvement loop** — the agent learns from the auditor's critique on each iteration.

### 7.4 Inline vs. DAG Mirror

The system supports two mirror execution modes:

- **Inline** (single agent tasks): The mirror runs synchronously in `handleTask()` after the primary LLM call completes.
- **DAG** (multi-step workflows): The mirror runs via `DAGExecutor.executeNode()` → `RetryHandler.runWithMirror()`, which re-enqueues the task if needed.

---

## 8. Knowledge Base

### 8.1 Directory Layout

```
_kb/
├── inbox/         # Input payloads for agents
├── outbox/        # Agent outputs (reviews, docs, plans)
├── context/       # Persistent shared state
└── sessions/      # Per-workflow scratch space (DAG definitions)
```

### 8.2 API

The `KnowledgeBase` class provides CRUD + search operations:

```typescript
class KnowledgeBase {
  // Ensure default directories exist
  async ensureDirs(): Promise<void>

  // Read a file, returns null if not found
  async read(relativePath: string): Promise<string | null>

  // Write a file, creating parent directories
  async write(relativePath: string, content: string): Promise<string>

  // List directory contents (with trailing / for subdirectories)
  async list(relativePath?: string): Promise<string[]>

  // Full-text search through file contents and names
  async search(pattern: string, relativePath?: string): Promise<string[]>
}
```

### 8.3 Security

Path traversal attacks are blocked at the filesystem layer:

```typescript
const fullPath = path.join(this.root, relativePath);
const resolved = path.resolve(fullPath);
if (!resolved.startsWith(path.resolve(this.root))) {
  throw new Error("Path traversal detected");
}
```

This guarantee means agents can only read/write within `_kb/` (and any explicitly permitted paths configured in their permissions).

---

## 9. Transport Layer

The server supports two transport modes via the Model Context Protocol SDK.

### 9.1 stdio (Default)

```
Flag:  --transport stdio
Port:  N/A (stdin/stdout)
Usage: OpenCode integration — runs as child process
```

The server communicates with the MCP client over standard input/output. This is ideal for local development where the orchestrator is launched as a subprocess of OpenCode.

```
OpenCode ──stdin──▶ MCP Server
          ◀──stdout──
```

### 9.2 SSE (Server-Sent Events)

```
Flag:  --transport sse --port 3100
Usage: Remote access, multi-client scenarios
```

The server runs an HTTP server that exposes:
- `GET /sse` — SSE endpoint for real-time communication
- `POST /message` — Client-to-server messages
- `.well-known/oauth-authorization-server` — OAuth2 metadata discovery

---

## 10. Authentication (SSE Mode)

Auth is **optional** and only active in SSE mode.

### 10.1 Configuration

```bash
node dist/index.js --transport sse --port 3100 \
  --auth-enabled \
  --auth-issuer https://your-issuer \
  --auth-audience your-audience \
  --auth-jwks-url https://your-jwks-url \
  --auth-secret-key your-secret
```

### 10.2 Components

| Component | File | Responsibility |
|-----------|------|----------------|
| `Authenticator` | `src/auth/authenticator.ts` | JWT validation, OAuth2 flow, token introspection |
| `SSEAuthMiddleware` | `src/auth/middleware.ts` | Request pre-processing: extract and verify `Authorization` header |
| `OAuthMetadataEndpoint` | `src/auth/middleware.ts` | Serves `/.well-known/oauth-authorization-server` for OAuth2 discovery |

---

## 11. CI/CD Integration

The `EventTriggerRunner` (`src/ci/trigger-runner.ts`) enables event-driven automation.

### 11.1 How It Works

```typescript
class EventTriggerRunner {
  async handleEvent(eventType: string, payload?: Record<string, unknown>): void {
    // Load all agents
    // Filter agents matching the event type
    // For each match:
    //   If agent has a DAG → execute DAG
    //   Otherwise → execute single agent task
  }
}
```

### 11.2 Agent Trigger Configuration

Agents declare event triggers in their frontmatter:

```yaml
trigger:
  event: github:pull_request.opened
  filter: action=opened
```

When the CI system fires an event (e.g., via a GitHub webhook or CLI script), the `EventTriggerRunner` matches it against all agent triggers and executes the matching workflows.

### 11.3 Example: Automated PR Review

1. Developer opens a PR on GitHub
2. GitHub Action sends event to the MCP server
3. `EventTriggerRunner.handleEvent("github:pull_request.opened")`
4. Matches `code-review` agent (which has `trigger.event = "github:pull_request.opened"`)
5. Executes the agent — code review report is written to `_kb/outbox/`
6. PR gets an automated review comment

---

## 12. Dashboard

The built-in dashboard provides real-time visibility into the orchestrator's state.

### 12.1 Access

```
http://localhost:3101/dashboard
```

(Configurable via `--dashboard-port` flag.)

### 12.2 API Endpoints

The dashboard backend (`src/dashboard/api.ts`) exposes:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/health` | GET | Server health check |
| `/api/tasks` | GET | List tasks (with optional `status` and `dagRunId` filters) |
| `/api/tasks/counts` | GET | Task counts by status |
| `/api/tasks/recent` | GET | Last 20 tasks sorted by creation time |
| `/api/agents` | GET | All loaded agents with their configs |
| `/api/kb` | GET | Knowledge base directory tree |
| `/api/kb/read?path=` | GET | Read a KB file |
| `/api/dag-runs` | GET | List all DAG runs with their definitions |

---

## 13. Design Decisions

### Why MCP? Why Not a Custom Protocol?

The Model Context Protocol is an open standard adopted by OpenCode, VS Code Agent mode, Copilot, and others. Building on MCP means AI Dispatch works with any MCP-compatible client without adapter code.

### Why Filesystem-Based Knowledge Base Instead of a Database?

Filesystem-based state (the `_kb/` directory) provides:
- **Zero-infrastructure operation** — no database setup needed
- **Direct inspectability** — developers can open files in their editor
- **Git compatibility** — outputs can be versioned
- **Simplicity** — the orchestrator's role is routing, not data management

For production-scale persistence, the SQLite adapter provides durability without adding operational complexity.

### Why In-Memory Task Queue?

The in-memory queue is appropriate for the orchestrator's use case:
- **Single-process deployment** — the server runs as a local MCP server
- **Short-lived tasks** — most AI tasks complete in seconds
- **Crash-on-failure** — if the server restarts, tasks are re-dispatched

### Why Agent Config in Markdown Frontmatter?

The `.agent.md` format keeps configuration and system prompt in one file:
- **Self-documenting** — the file is both config and documentation
- **Editor-friendly** — Markdown renders well in any editor
- **Source-control friendly** — diffs show changes to prompts and config together
- **Extensible** — adding new frontmatter fields doesn't break the body parsing

### Why Mirror Protocol Instead of Human Review?

The mirror protocol is an automated quality gate, not a replacement for human review. It catches:
- **Omission errors** — missed critical issues
- **Severity misassignment** — false positives or downgraded risks
- **Formatting issues** — unstructured or unactionable output

The key insight: an auditor agent costs the same as a primary agent, but catches different errors. Two models checking each other produces higher reliability than one model alone.

### Why DeepSeek V4 Flash as the Orchestrator?

The orchestrator's role is **routing, not reasoning**. It needs to:
- Classify intent (a small number of well-defined domains)
- Choose the right MCP tool
- Pass arguments correctly
- Read and display results

DeepSeek V4 Flash handles this perfectly at ~$0.09/M tokens — roughly 130x cheaper than Claude Opus 4. Using a flagship model for routing would waste 99% of its capability and increase cost by two orders of magnitude.
