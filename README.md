# 🔬 Deep Research: OpenClaw's Agent Loop

*A comprehensive technical analysis of how OpenClaw processes agent runs*

---

## Executive Summary

OpenClaw's **agent loop** is the core runtime that transforms user messages into AI-powered actions. It represents a complete "real" run of an agent: from intake → context assembly → model inference → tool execution → streaming replies → persistence. This document provides a deep dive into the architecture, components, and lifecycle of the OpenClaw agent loop.

---

## 1. Architecture Overview

### 1.1 What is the Agent Loop?

The agent loop is OpenClaw's **authoritative path** that turns a message into actions while maintaining session state consistency. It's a single, serialized run per session that emits lifecycle and stream events as the model thinks, calls tools, and streams output.

### 1.2 Entry Points

| Entry Point | Description |
|-------------|-------------|
| **Gateway RPC** | `agent` and `agent.wait` calls |
| **CLI** | `agent` command |

### 1.3 High-Level Flow

```
┌─────────────────┐
│  User Message   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────┐
│  1. Validate & Resolve  │
│     (session, params)   │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  2. Queue & Serialize   │
│     (per-session lane)  │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  3. Load Context        │
│     (skills, bootstrap) │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  4. Build System Prompt │
│     (compact sections)  │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  5. Model Inference     │
│     (pi-agent-core)     │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  6. Tool Execution      │
│     (if needed)         │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  7. Stream Reply        │
│     (assistant deltas)  │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  8. Persist & Emit      │
│     (lifecycle events)  │
└─────────────────────────┘
```

---

## 2. Core Components

### 2.1 Agent RPC Layer

| Function | Purpose |
|----------|---------|
| `agent` RPC | Validates params, resolves session, persists metadata, returns `{ runId, acceptedAt }` immediately |
| `agentCommand` | Runs the agent: resolves model, loads skills, calls `runEmbeddedPiAgent` |
| `agent.wait` | Waits for lifecycle end/error using `waitForAgentJob` |

### 2.2 Queue & Concurrency System

**Serialization Strategy:**
- Runs are **serialized per session key** (session lane)
- Optional global lane for cross-session coordination
- Prevents tool/session races
- Keeps session history consistent

**Queue Modes:**
| Mode | Behavior |
|------|----------|
| `collect` | Batches messages, sends as single turn |
| `steer` | Injects into current run after tool call |
| `followup` | Holds until current turn ends |

### 2.3 Embedded Pi Agent Runtime

The `runEmbeddedPiAgent` function is the heart of the loop:

1. **Serializes runs** via per-session + global queues
2. **Resolves model** + auth profile
3. **Builds pi session** with context
4. **Subscribes to pi events** and streams deltas
5. **Enforces timeout** → aborts if exceeded
6. **Returns payloads** + usage metadata

### 2.4 Event Streaming Bridge

`subscribeEmbeddedPiSession` bridges pi-agent-core events to OpenClaw streams:

| Event Type | Stream | Description |
|------------|--------|-------------|
| Tool events | `tool` | Tool start/update/end |
| Assistant deltas | `assistant` | Streaming text output |
| Lifecycle | `lifecycle` | `start`, `end`, `error` phases |

---

## 3. Context Assembly

### 3.1 System Prompt Structure

OpenClaw builds a **compact, sectioned system prompt** with:

| Section | Content |
|---------|---------|
| **Tooling** | Current tool list + descriptions |
| **Safety** | Guardrail reminders |
| **Skills** | Available skills (loaded on demand) |
| **Self-Update** | `config.apply` and `update.run` instructions |
| **Workspace** | Working directory path |
| **Documentation** | Local docs path + public mirror |
| **Bootstrap Files** | Injected workspace context |
| **Sandbox** | (if enabled) Runtime info |
| **Date/Time** | User timezone |
| **Runtime** | Host, OS, model, thinking level |
| **Reasoning** | Visibility toggle hints |

### 3.2 Bootstrap File Injection

**Files injected into every turn:**
- `AGENTS.md` — Operating instructions
- `SOUL.md` — Persona and boundaries
- `TOOLS.md` — Tool conventions
- `IDENTITY.md` — Agent name/emoji
- `USER.md` — User profile
- `HEARTBEAT.md` — Checklist (if exists)
- `BOOTSTRAP.md` — One-time ritual (if new)

**Limits:**
- Per-file: `agents.defaults.bootstrapMaxChars` (default: 20,000)
- Total: `agents.defaults.bootstrapTotalMaxChars` (default: 150,000)

**Sub-agent difference:** Only `AGENTS.md` + `TOOLS.md` injected

### 3.3 Prompt Modes

| Mode | Use Case | Omitted Sections |
|------|----------|------------------|
| `full` | Default main agent | None |
| `minimal` | Sub-agents | Skills, Memory, Self-Update, Aliases, User Identity, Reply Tags, Messaging, Silent Replies, Heartbeats |
| `none` | Special cases | All except base identity |

---

## 4. Session Management

### 4.1 Session Key Structure

```
agent:<agentId>:<mainKey>                    # Direct chat (default: main)
agent:<agentId>:dm:<peerId>                  # Per-peer isolation
agent:<agentId>:<channel>:dm:<peerId>        # Per-channel-peer
agent:<agentId>:<channel>:group:<id>         # Group chats
agent:<agentId>:<channel>:channel:<id>       # Channels
```

### 4.2 DM Scope Options

| Scope | Behavior | Use Case |
|-------|----------|----------|
| `main` | All DMs share main session | Single-user setup |
| `per-peer` | Isolate by sender ID | Multi-user, single channel |
| `per-channel-peer` | Isolate by channel + sender | Multi-user, multi-channel |
| `per-account-channel-peer` | Most granular | Multi-account inboxes |

**Security Warning:** Default `main` mode can leak context between users in multi-user setups!

### 4.3 Session Lifecycle

**Reset Policies:**
- **Daily reset:** Default 4:00 AM local time
- **Idle reset:** Sliding window (configurable minutes)
- **Whichever expires first** triggers new session

**Reset Triggers:**
- `/new` — Fresh session, accepts model parameter
- `/reset` — Same as /new
- Manual: Delete store key or JSONL file

### 4.4 Where State Lives

| Location | Content |
|----------|---------|
| Store file | `~/.openclaw/agents/<agentId>/sessions/sessions.json` |
| Transcripts | `~/.openclaw/agents/<agentId>/sessions/<SessionId>.jsonl` |

---

## 5. Tool Execution Flow

### 5.1 Tool Event Lifecycle

```
Tool Start
    │
    ├──► Tool Execution (async)
    │       │
    │       ├──► Tool Updates (progress)
    │       │
    │       └──► Tool Result
    │
    └──► Tool End
```

### 5.2 Tool Result Handling

- Results are **sanitized** for size before emitting
- Image payloads are processed
- Messaging tool sends tracked to suppress duplicates
- `NO_REPLY` token filtered from outgoing payloads

### 5.3 Steering During Tool Execution

In `steer` queue mode:
1. Queue checked **after each tool call**
2. If queued message present:
   - Remaining tool calls skipped
   - Error result injected: "Skipped due to queued user message"
   - Queued message injected before next assistant response

---

## 6. Streaming & Output

### 6.1 Streaming Types

| Stream | Content |
|--------|---------|
| `assistant` | Text deltas from model |
| `tool` | Tool execution events |
| `lifecycle` | Run start/end/error |
| `compaction` | Context compaction events |

### 6.2 Block Streaming

**Off by default** (`agents.defaults.blockStreamingDefault: "off"`)

When enabled:
- Emits completed assistant blocks as they finish
- Boundary: `text_end` (default) or `message_end`
- Chunk size: 800-1200 chars (paragraph breaks preferred)
- Coalesce: Idle-based merging to reduce spam

**Requirements:** Non-Telegram channels need explicit `*.blockStreaming: true`

### 6.3 Reply Shaping

Final payloads assembled from:
1. Assistant text (+ optional reasoning)
2. Inline tool summaries (if verbose + allowed)
3. Assistant error text (if model errors)

**Suppressions:**
- `NO_REPLY` → Silent
- Duplicate messaging tool sends → Removed
- No renderable payloads + tool error → Fallback error reply

---

## 7. Context Management

### 7.1 Compaction

**When:** Session nears/exceeds context window

**What:** Summarizes older conversation into compact entry

**Result:**
- Compaction summary + recent messages used for future requests
- Persists in JSONL history
- May retry original request with compacted context

**Configuration:**
```json5
{
  agents: {
    defaults: {
      compaction: {
        mode: "safeguard", // or "default"
        reserveTokensFloor: 24000,
        memoryFlush: {
          enabled: true,
          softThresholdTokens: 6000,
        }
      }
    }
  }
}
```

### 7.2 Session Pruning

**Different from compaction:**
- Trims old **tool results only**
- **In-memory only** (not persisted)
- Per-request basis

### 7.3 Memory Flush

Before auto-compaction:
1. Silent memory flush turn runs
2. Model reminded to write durable notes to disk
3. Only runs when workspace is writable

---

## 8. Hook Points

### 8.1 Internal Hooks (Gateway)

| Hook | When | Use Case |
|------|------|----------|
| `agent:bootstrap` | Building bootstrap files | Add/remove context files |
| Command hooks | `/new`, `/reset`, `/stop` | Custom command handling |

### 8.2 Plugin Hooks (Agent + Gateway)

| Hook | Timing |
|------|--------|
| `before_model_resolve` | Pre-session, no messages |
| `before_prompt_build` | After session load, with messages |
| `before_agent_start` | Legacy compatibility |
| `agent_end` | After completion |
| `before_compaction` / `after_compaction` | Compaction cycles |
| `before_tool_call` / `after_tool_call` | Tool interception |
| `tool_result_persist` | Transform before transcript write |
| `message_received` / `message_sending` / `message_sent` | Message lifecycle |
| `session_start` / `session_end` | Session boundaries |
| `gateway_start` / `gateway_stop` | Gateway lifecycle |

---

## 9. Timeout & Error Handling

### 9.1 Timeouts

| Timeout | Default | Description |
|---------|---------|-------------|
| `agent.wait` | 30s | Wait for lifecycle end |
| Agent runtime | 600s | Enforced abort timer |

### 9.2 Early Termination

| Cause | Behavior |
|-------|----------|
| Agent timeout | Abort signal sent |
| AbortSignal | Immediate cancel |
| Gateway disconnect | RPC timeout |
| `agent.wait` timeout | Wait-only, doesn't stop agent |

### 9.3 Error Handling

- Lifecycle `error` phase emitted
- Error details in announce payload
- Tool errors may trigger fallback replies

---

## 10. Key Insights

### 10.1 Design Principles

1. **Serialized per-session:** Prevents races, ensures consistency
2. **Event-driven:** Clear separation of concerns via streams
3. **Compact prompts:** Fixed sections, size limits, truncation
4. **Pluggable:** Hooks at every major lifecycle point
5. **Resilient:** Compaction, retries, graceful degradation

### 10.2 Performance Considerations

| Factor | Impact |
|--------|--------|
| Bootstrap file size | Direct token cost per turn |
| Session history length | Compaction frequency |
| Tool result size | Pruning effectiveness |
| Block streaming | Perceived responsiveness |
| Queue mode | Message latency vs batching |

### 10.3 Security Model

- **Soft:** System prompt guardrails (advisory)
- **Hard:** Tool policy, exec approvals, sandboxing, channel allowlists
- **Isolation:** Per-session lanes, optional sandbox workspaces

---

## 11. Configuration Summary

### 11.1 Key Settings

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      bootstrapMaxChars: 20000,
      bootstrapTotalMaxChars: 150000,
      timeoutSeconds: 600,
      blockStreamingDefault: "off",
      blockStreamingBreak: "text_end",
      compaction: {
        mode: "safeguard",
        reserveTokensFloor: 24000
      }
    }
  },
  session: {
    dmScope: "main", // or "per-channel-peer" for security
    reset: {
      mode: "daily",
      atHour: 4,
      idleMinutes: 120
    }
  }
}
```

### 11.2 Useful Commands

| Command | Purpose |
|---------|---------|
| `/status` | Check reachability, context usage, toggles |
| `/context list` | See system prompt contributors |
| `/context detail` | Full context breakdown |
| `/compact` | Force compaction |
| `/new` | Fresh session |
| `/stop` | Abort current run |
| `openclaw sessions --json` | List all sessions |

---

## 12. Conclusion

OpenClaw's agent loop is a **sophisticated, production-ready runtime** that balances:

- **Consistency** through per-session serialization
- **Flexibility** via pluggable hooks and modes
- **Efficiency** with compact prompts and intelligent compaction
- **Observability** through comprehensive event streams

Understanding this loop is essential for:
- Optimizing token usage
- Building custom plugins
- Debugging session issues
- Scaling multi-agent deployments

---

*Research conducted: February 22, 2026*  
*Sources: docs.openclaw.ai*  
*Compiled by: Beaver 🦫*
