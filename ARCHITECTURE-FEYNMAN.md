# OpenClaw Architecture: A Feynman-Style Breakdown

> **Goal**: Understand OpenClaw deeply enough to rebuild the core patterns on LangChain/LangGraph.
> This document explains the system as if you were teaching it to a smart friend over coffee.

---

## The One-Sentence Summary

**OpenClaw is a persistent, always-on AI gateway that sits between messaging platforms (WhatsApp, Discord, Slack, etc.) and LLM providers (Anthropic, OpenAI, Google), routing conversations through an agentic loop with tools, memory, and plugins.**

Think of it as: **Message Bus + Agent Runtime + Memory System + Plugin Framework**, packaged as a daemon you run on your own machine.

---

## Part 1: The Mental Model (The "Napkin Sketch")

```
  [WhatsApp]  [Telegram]  [Discord]  [Slack]  [Signal]  ...
       \          |          |         |        /
        \         |          |         |       /
         v        v          v         v      v
    ┌─────────────────────────────────────────────┐
    │           CHANNEL ADAPTERS                   │
    │  (normalize all messages to one format)       │
    └───────────────────┬─────────────────────────┘
                        │
                        v
    ┌─────────────────────────────────────────────┐
    │         ROUTING + SESSION RESOLUTION          │
    │  (which agent? which conversation? which      │
    │   session key for persistence?)               │
    └───────────────────┬─────────────────────────┘
                        │
                        v
    ┌─────────────────────────────────────────────┐
    │            THE AGENT LOOP                     │
    │                                               │
    │  System Prompt + Tools + Memory + History     │
    │         │                                     │
    │         v                                     │
    │  ┌─────────────┐    ┌──────────────┐         │
    │  │  LLM Call    │───>│  Tool Calls  │──┐      │
    │  │  (stream)    │<───│  (exec, read │  │      │
    │  │              │    │   write, etc)│  │      │
    │  └──────┬───────┘    └─────────────┘  │      │
    │         │                    ^          │      │
    │         │                    └──────────┘      │
    │         v              (loop until done)       │
    │   [Final Response]                            │
    └───────────────────┬─────────────────────────┘
                        │
                        v
    ┌─────────────────────────────────────────────┐
    │         REPLY PIPELINE                        │
    │  (chunk, format, deduplicate, deliver)         │
    └───────────────────┬─────────────────────────┘
                        │
                        v
    [Back to the user's chat platform]
```

That's the whole thing. Everything else is just making each of these boxes robust, extensible, and production-ready.

---

## Part 2: The Six Core Architectural Layers

### Layer 1: The Gateway (The "Always-On Server")

**What it is**: A WebSocket + HTTP server that runs as a daemon (launchd/systemd service).

**Why it matters**: Unlike a chatbot that boots per-request, OpenClaw runs continuously. It maintains persistent connections to all your messaging platforms simultaneously.

**How it works**:

```
openclaw gateway run
    └─> runGatewayLoop()        # Infinite restart loop
        └─> startGatewayServer()  # One server lifecycle
            ├── HTTP server (Express)
            ├── WebSocket server (ws)
            ├── Channel connections (Telegram bot, Discord bot, etc.)
            ├── Plugin system init
            ├── Cron scheduler
            ├── mDNS discovery (Bonjour)
            └── Config hot-reload watcher
```

**Key design choice**: The gateway uses an infinite restart loop. If anything crashes, it gracefully drains active conversations (30s timeout), closes connections (5s timeout), and restarts. This is why it feels "always on" — it self-heals.

**WebSocket protocol**: Clients (your phone app, web UI, CLI) connect via WebSocket with a challenge-response handshake:
1. Server sends nonce
2. Client proves identity (device key + signature + token)
3. Server grants scoped access (admin/read/write)
4. All further communication is request/response frames + event broadcasts

**LangGraph equivalent**: This is your **deployment layer**. In LangGraph, you'd use LangServe or a custom FastAPI server. The key insight is: you need a persistent process, not serverless functions, because you're maintaining channel connections and state.

---

### Layer 2: Channel Adapters (The "Universal Inbox")

**What it is**: A plugin-based abstraction that makes every messaging platform look the same to the agent.

**The problem it solves**: A Telegram message looks nothing like a Discord message looks nothing like a Slack message. Different APIs, different formats, different capabilities. The agent shouldn't care.

**The abstraction — `ChannelPlugin` interface**:

```typescript
// Every channel implements this contract:
{
  id: "telegram",
  capabilities: { reactions: true, threads: true, media: true, ... },

  // Composable adapters (implement only what you support):
  config:     /* how to configure this channel */,
  outbound:   /* how to send messages */,
  messaging:  /* how to receive messages */,
  threading:  /* how threads work */,
  actions:    /* reactions, buttons, etc. */,
  // ... 15+ optional adapter interfaces
}
```

**The normalization — `MsgContext`**: Every inbound message gets normalized to one structure:

```typescript
MsgContext = {
  Body: "hey, what's the weather?",      // The message
  SenderName: "Alice",                    // Who sent it
  ChatType: "group",                      // DM, group, or channel
  OriginatingChannel: "telegram",         // Which platform
  MediaPaths: [...],                      // Attached files
  ReplyToBody: "...",                     // Quoted message
  WasMentioned: true,                     // Did they @mention the bot?
  // ... 30+ normalized fields
}
```

**Outbound is also adapted**: Each channel has a chunker (Telegram: 4000 chars as HTML, Discord: 2000 chars, Slack: 4000 chars) and formatting rules. The agent just says "send this text" — the adapter handles the rest.

**LangGraph equivalent**: You'd build a set of **input/output adapters**. The pattern is:
1. Platform SDK listener -> normalize to common schema -> feed to graph
2. Graph output -> format for platform -> platform SDK sender

This is essentially the **Adapter Pattern** from GoF, applied to messaging.

---

### Layer 3: Routing + Session Management (The "Switchboard")

**What it is**: The system that decides: *which agent handles this message?* and *which conversation does it belong to?*

**Why this is subtle**: Consider:
- Alice DMs the bot on Telegram → Session A
- Alice messages in a Telegram group → Session B (different context!)
- Bob messages in the same group → Same Session B (shared group context)
- Alice DMs the bot on Discord → Session A or Session C? (configurable!)

**Session keys encode all this**:

```
agent:default:main                              # All DMs collapsed
agent:default:telegram:direct:alice123          # Per-person DM
agent:default:discord:group:server456           # Group session
agent:default:telegram:group:chat789:thread:t1  # Thread session
```

**Routing bindings** determine which agent handles which conversation. Resolution order (most specific wins):

1. Exact peer match (this specific user → this agent)
2. Parent peer (thread inherits from channel)
3. Guild + roles (Discord: users with "admin" role → admin agent)
4. Guild/team match
5. Account match
6. Channel match
7. Default agent

**LangGraph equivalent**: This maps to **thread_id** in LangGraph's checkpointer. The session key IS the thread_id. You'd build a routing function that maps `(channel, sender, chat_type, group_id)` → `thread_id`. The binding system is essentially a priority-ordered rule engine.

---

### Layer 4: The Agent Loop (The "Brain")

**What it is**: The core agentic reasoning cycle — the thing that actually makes it an AI assistant.

**This is the most important layer for your LangGraph rebuild.**

#### Step-by-step flow:

```
1. runEmbeddedPiAgent(prompt, sessionId, ...)
   │
2. ├── Resolve model (claude-opus-4-6, gpt-4, gemini, etc.)
   ├── Resolve auth (API key rotation with failover)
   ├── Load session history (JSONL transcript)
   │
3. ├── Build system prompt:
   │   ├── Identity section ("You are OpenClaw, a personal AI assistant...")
   │   ├── Skills section (available CLI utilities)
   │   ├── Memory section (how to search/recall)
   │   ├── Tools section (available functions)
   │   ├── Workspace files (SOUL.md, IDENTITY.md, USER.md, etc.)
   │   ├── Runtime info (OS, timezone, current time)
   │   └── Channel-specific hints
   │
4. ├── Create tools array:
   │   ├── Built-in: read, write, edit, exec/bash
   │   ├── OpenClaw: memory_search, sessions_send, sessions_spawn
   │   ├── Channel tools: send_telegram, send_discord, etc.
   │   ├── Plugin tools: voice-call, image-gen, etc.
   │   └── Apply tool policies (owner-only, group restrictions, allowlists)
   │
5. ├── Create agent session (SDK)
   │   └── streamFn = wrapped LLM API call with:
   │       ├── Temperature, maxTokens config
   │       ├── Cache retention (Anthropic prompt caching)
   │       ├── Provider-specific fixes (Gemini turn ordering, etc.)
   │       └── Diagnostic logging
   │
6. └── session.prompt(message, { images })
       │
       │  ┌──────── THE LOOP ────────┐
       │  │                          │
       v  v                          │
   [LLM generates]                   │
       │                             │
       ├── Text delta ──> stream to user (real-time)
       │                             │
       ├── Tool call request         │
       │   ├── Execute tool          │
       │   ├── Run plugin hooks (before_tool_call, after_tool_call)
       │   ├── Feed result back      │
       │   └── LLM thinks again ─────┘
       │
       └── Done (no more tool calls)
            │
            v
       [Final response assembled]
       [Session transcript updated]
       [Token usage tracked]
```

#### The key insight: **It's a ReAct loop**

The agent loop is fundamentally:
1. **Observe**: Receive user message + context
2. **Think**: LLM reasons (optionally with `<think>` tags for chain-of-thought)
3. **Act**: Call tools (read files, execute commands, send messages, search memory)
4. **Observe**: Get tool results
5. **Repeat** steps 2-4 until done
6. **Respond**: Final text to user

This is exactly the **ReAct pattern** that LangGraph is built for.

#### Error recovery and failover:

```
If LLM call fails:
├── Auth error? → Try next API key profile
├── Rate limited? → Cooldown + retry with backoff
├── Context overflow? → Compact (summarize history) + retry (up to 3x)
├── Thinking too expensive? → Downgrade thinking level (high→medium→low→off)
└── All profiles exhausted? → Try fallback model
```

**LangGraph equivalent**: This maps directly to a **StateGraph** with:
- A `call_model` node
- A `call_tools` node
- A conditional edge: "if tool calls → call_tools → call_model, else → END"
- Error handling via fallback chains in the model node

---

### Layer 5: Memory System (The "Long-Term Brain")

**What it is**: A three-layer memory architecture that gives the agent recall across conversations.

#### Layer A: In-Memory History (Short-term)

```
Map<sessionKey, HistoryEntry[]>  (max 50 messages, LRU eviction at 1000 keys)
```

Fast, volatile. Used for building immediate context. Lost on restart.

#### Layer B: Session Transcripts (Persistent)

```
~/.openclaw/agents/<agentId>/sessions/<sessionId>.jsonl

Each line: {"type": "message", "message": {"role": "user"|"assistant", "content": "..."}}
```

This is the conversation log. Survives restarts. Loaded on session resume.

#### Layer C: Vector Memory (Semantic Search)

```
~/.openclaw/agents/<agentId>/.memories/db  (SQLite)

Tables:
  chunks     → text fragments from memory files + sessions
  chunks_vec → float32 embeddings (via sqlite-vec extension)
  chunks_fts → FTS5 full-text search index
```

How search works:
```
Query: "What did we discuss about the deployment?"
    │
    ├──> Embed query (OpenAI/Gemini/Voyage/local GGUF model)
    │    └──> Cosine similarity search via sqlite-vec
    │
    ├──> Keyword search via FTS5 (BM25 scoring)
    │
    └──> Hybrid merge (weighted combination of both)
         └──> Top-K results returned to agent
```

Memory sources:
- `memory/YYYY-MM-DD.md` — daily notes (auto-written by agent)
- `MEMORY.md` — curated long-term memory
- Session transcripts — indexed for recall

#### Context Window Management (The Critical Trick)

The context window is finite. OpenClaw handles this with a two-phase strategy:

**Phase 1: Memory Flush** (pre-compaction)
When context is ~80% full, trigger a silent agentic turn: "Write down anything important before I compress the history." The agent saves key facts to memory files.

**Phase 2: Compaction**
When context is full, summarize the old messages into a compact summary. Keep recent messages intact. Increment `compactionCount`.

```
Before: [msg1, msg2, ..., msg47, msg48, msg49, msg50]
After:  [SUMMARY of msg1-40, msg41, msg42, ..., msg50]
```

**LangGraph equivalent**:
- Layer A → Built into LangGraph's state (messages list)
- Layer B → LangGraph's **checkpointer** (SqliteSaver, PostgresSaver)
- Layer C → A **retrieval node** using FAISS/Chroma/Pinecone + an embedding model
- Compaction → A **summarize_messages** node triggered by token count threshold

---

### Layer 6: Plugin + Skills System (The "Extension Points")

**What it is**: Two complementary extension mechanisms.

#### Plugins (Runtime Code Extensions)

Plugins are TypeScript modules that register capabilities at startup:

```typescript
export default function register(api) {
  api.registerTool(myTool);           // LLM-callable function
  api.registerChannel(myChannel);      // New messaging platform
  api.registerHook("before_tool_call", handler);  // Lifecycle hook
  api.registerService(myService);      // Background daemon
  api.registerHttpRoute(myRoute);      // Custom HTTP endpoint
}
```

Discovery cascade: Bundled → Global (~/.openclaw/extensions/) → Workspace → Config paths

The **hook system** provides 16 lifecycle events:
```
before_agent_start → llm_input → before_tool_call → after_tool_call →
llm_output → agent_end → message_sending → message_sent → ...
```

Hooks can **modify** (inject context), **block** (prevent tool execution), or **observe** (logging/analytics).

#### Skills (External CLI Utilities)

Skills are packaged CLI tools (Python scripts, Go binaries, etc.) with metadata:

```yaml
# skills/image-gen/SKILL.md
---
name: openai-image-gen
requires:
  bins: ["python3"]
  env: ["OPENAI_API_KEY"]
---
## Run
python3 {baseDir}/scripts/gen.py
```

Skills are auto-discovered, eligibility-checked (are requirements met?), and their descriptions are injected into the system prompt so the LLM knows they exist.

**LangGraph equivalent**:
- Plugins → **Custom tools** registered with the agent
- Hooks → **Middleware/callbacks** in LangChain (on_llm_start, on_tool_end, etc.)
- Skills → Tools that shell out to external processes (subprocess tool pattern)

---

## Part 3: The Message Lifecycle (End-to-End Walkthrough)

Let's trace a single message from receipt to response:

```
1. USER: Types "Remind me about my 3pm meeting" in Telegram group

2. TELEGRAM BOT SDK: Receives update via long-polling
   └─> Telegram monitor catches the message event

3. DEBOUNCER: Waits 2000ms for more messages from same user
   └─> No more messages, flushes the batch (1 message)

4. MENTION GATE: Was the bot @mentioned? Is this a DM?
   └─> Yes, bot was mentioned. Proceed.

5. NORMALIZATION: Build MsgContext:
   {
     Body: "Remind me about my 3pm meeting",
     SenderName: "Alice",
     ChatType: "group",
     OriginatingChannel: "telegram",
     WasMentioned: true,
     MessageSid: "tg:12345",
     ...
   }

6. ROUTING: Resolve agent route
   └─> Match: binding.channel("telegram") → agent "default"
   └─> Session key: "agent:default:telegram:group:chat789"

7. SESSION LOAD:
   └─> Load transcript from ~/.openclaw/.../sessions/abc123.jsonl
   └─> Last 50 messages in context

8. MEMORY SEARCH (automatic, pre-agent):
   └─> Query embeddings for "meeting", "3pm", "remind"
   └─> Found: "User has standup at 3pm on weekdays" (from MEMORY.md)

9. SYSTEM PROMPT BUILD:
   └─> Identity + Skills + Memory results + Tools + Workspace files + Time

10. AGENT LOOP:
    └─> LLM receives: system prompt + history + "Remind me about my 3pm meeting"
    └─> LLM thinks: "User wants a reminder. I should use the cron tool."
    └─> LLM calls tool: cron_schedule({ time: "14:55", message: "Meeting in 5 min!" })
    └─> Tool result: { ok: true, jobId: "cron_abc" }
    └─> LLM responds: "Done! I'll remind you at 2:55 PM, 5 minutes before your 3 PM meeting."

11. REPLY PIPELINE:
    └─> Deduplicate (not a duplicate)
    └─> Format for Telegram (markdown → HTML, chunk if >4000 chars)
    └─> Send via Telegram Bot API

12. TRANSCRIPT UPDATE:
    └─> Append user message + assistant response to session JSONL

13. SESSION STORE UPDATE:
    └─> Update token counts, timestamps in sessions.json
```

---

## Part 4: Mapping to LangChain/LangGraph

Here's how each OpenClaw component maps to the LangChain ecosystem:

### Architecture Mapping Table

| OpenClaw Component | LangGraph/LangChain Equivalent | Notes |
|---|---|---|
| **Gateway server** | FastAPI + LangServe | You need a persistent process, not serverless |
| **Channel adapters** | Custom input/output handlers | Build adapters for each platform SDK |
| **Message normalization** | Pydantic models (HumanMessage subclass) | Standardize all inputs to one schema |
| **Routing/sessions** | `thread_id` in checkpointer | Map (channel, sender, group) → thread_id |
| **Agent loop** | `StateGraph` with ReAct pattern | `call_model` → conditional → `call_tools` → loop |
| **System prompt** | `ChatPromptTemplate` with dynamic sections | Build prompt from sections at runtime |
| **Tool definitions** | `@tool` decorated functions | Register with `ToolNode` |
| **Tool policies** | Custom `ToolNode` with permission checks | Filter tools per-session based on rules |
| **Provider abstraction** | `init_chat_model()` or `ChatAnthropic/ChatOpenAI` | LangChain already abstracts this |
| **Auth failover** | `with_fallbacks()` on model | Chain multiple providers |
| **Session transcripts** | `SqliteSaver` / `PostgresSaver` checkpointer | Built-in to LangGraph |
| **Vector memory** | `FAISS` / `Chroma` + `OpenAIEmbeddings` | Standard RAG pattern |
| **Compaction** | Custom `summarize_messages` node | Trigger when token count > threshold |
| **Memory flush** | Pre-compaction node in graph | "Save important facts" before summarizing |
| **Plugins/hooks** | LangChain callbacks + custom tool registration | `on_llm_start`, `on_tool_end`, etc. |
| **Skills** | `ShellTool` / `subprocess` tools | External process execution |
| **Block streaming** | `astream_events()` | Real-time token streaming |
| **Debouncing** | Custom middleware before graph invocation | Collect messages for N ms before processing |
| **Broadcast/events** | WebSocket push from server | Notify connected clients of state changes |

### Suggested LangGraph Architecture

```python
from langgraph.graph import StateGraph, MessagesState, START, END
from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.prebuilt import ToolNode

# 1. Define your state
class AgentState(MessagesState):
    session_key: str
    channel: str
    sender: str
    memory_context: list[str]  # Retrieved memories
    tool_results: list[dict]

# 2. Build the graph
graph = StateGraph(AgentState)

# Nodes
graph.add_node("retrieve_memory", retrieve_memory_node)
graph.add_node("build_prompt", build_dynamic_prompt_node)
graph.add_node("call_model", call_model_node)
graph.add_node("call_tools", ToolNode(tools=[...]))
graph.add_node("check_compaction", check_compaction_node)
graph.add_node("compact_history", compact_history_node)
graph.add_node("format_reply", format_reply_node)

# Edges
graph.add_edge(START, "retrieve_memory")
graph.add_edge("retrieve_memory", "build_prompt")
graph.add_edge("build_prompt", "check_compaction")
graph.add_conditional_edges("check_compaction",
    lambda s: "compact" if needs_compaction(s) else "call_model",
    {"compact": "compact_history", "call_model": "call_model"})
graph.add_edge("compact_history", "call_model")
graph.add_conditional_edges("call_model",
    lambda s: "call_tools" if has_tool_calls(s) else "format_reply",
    {"call_tools": "call_tools", "format_reply": "format_reply"})
graph.add_edge("call_tools", "call_model")  # Loop back
graph.add_edge("format_reply", END)

# 3. Compile with checkpointer (persistence)
checkpointer = SqliteSaver.from_conn_string("sqlite:///sessions.db")
app = graph.compile(checkpointer=checkpointer)

# 4. Invoke per-message
result = app.invoke(
    {"messages": [HumanMessage(content="Remind me about my 3pm meeting")]},
    config={"configurable": {"thread_id": session_key}}
)
```

### The Channel Adapter Layer (Wraps the Graph)

```python
# Pseudocode for the server layer
class ChannelRouter:
    def __init__(self, graph):
        self.graph = graph
        self.adapters = {
            "telegram": TelegramAdapter(),
            "discord": DiscordAdapter(),
            "slack": SlackAdapter(),
        }

    async def handle_message(self, raw_message, channel: str):
        # 1. Normalize
        adapter = self.adapters[channel]
        normalized = adapter.normalize(raw_message)

        # 2. Route to session
        session_key = self.resolve_session_key(normalized)

        # 3. Run graph
        result = await self.graph.ainvoke(
            {"messages": [HumanMessage(content=normalized.body)]},
            config={"configurable": {"thread_id": session_key}}
        )

        # 4. Format and deliver
        response_text = result["messages"][-1].content
        await adapter.send(normalized.chat_id, response_text)
```

---

## Part 5: Why It Works So Well (The Secret Sauce)

After reading ~500K tokens of this codebase, here are the patterns that make OpenClaw exceptional:

### 1. The Gateway Pattern (Not Serverless)
Running as a persistent daemon means: persistent WebSocket connections, no cold starts, real-time streaming, cron jobs, and channel monitoring. **Most AI assistants are request/response. OpenClaw is event-driven and always listening.**

### 2. Aggressive Context Management
The memory flush → compaction pipeline is brilliant. Before the context window fills up, the agent proactively saves important facts to persistent memory files. Then it compacts. This means the agent can have infinitely long conversations without losing critical information.

### 3. Universal Channel Abstraction Without Losing Fidelity
The adapter pattern normalizes inputs but preserves channel-specific features (Telegram buttons, Discord embeds, Slack threads). The agent can use channel-specific tools when available, but falls back gracefully.

### 4. Defensive Session Architecture
Session keys encode enough context (agent + channel + chat type + peer) to keep conversations isolated. A group chat on Discord is a completely different session from a DM on Telegram, even with the same user.

### 5. Production Error Recovery
The auth profile failover, thinking level downgrade, overflow compaction retries, and model fallback chains mean the system almost never fails visibly to the user. If Claude is rate-limited, try OpenAI. If context overflows, compact and retry. If thinking is too expensive, downgrade.

### 6. Plugin Hooks at Every Lifecycle Point
16 hook events (before_agent_start, llm_input, before_tool_call, after_tool_call, message_sending, etc.) mean you can intercept and modify behavior at any point without touching core code. This is what makes it extensible without being fragile.

### 7. Streaming-First Architecture
Everything streams: LLM responses stream token-by-token to the user, tool executions emit progress events, the block reply pipeline coalesces rapid updates. The user sees the agent "typing" in real-time, which feels natural.

---

## Part 6: What to Build First (Priority Order for LangGraph Rebuild)

If you're rebuilding this on LangGraph, here's the order I'd tackle it:

### Phase 1: Core Agent Loop (Week 1)
- [ ] StateGraph with ReAct pattern (call_model ↔ call_tools)
- [ ] System prompt builder (modular sections)
- [ ] Basic tools (exec, read, write, web search)
- [ ] SQLite checkpointer for session persistence
- [ ] Single channel adapter (pick Telegram or Discord)

### Phase 2: Memory + Context Management (Week 2)
- [ ] Vector store integration (FAISS or Chroma)
- [ ] Embedding pipeline for memory files
- [ ] Hybrid search (vector + keyword)
- [ ] Compaction node (summarize old messages when context fills)
- [ ] Memory flush node (save facts pre-compaction)

### Phase 3: Multi-Channel + Routing (Week 3)
- [ ] Channel adapter interface (normalize + format)
- [ ] Second and third channel adapters
- [ ] Session key routing (channel + sender + group → thread_id)
- [ ] Debouncing middleware

### Phase 4: Production Hardening (Week 4)
- [ ] Provider failover (Anthropic → OpenAI → Google)
- [ ] Auth profile rotation
- [ ] Streaming to clients (WebSocket or SSE)
- [ ] Error recovery (compaction retries, thinking downgrade)
- [ ] Gateway daemon with restart loop

### Phase 5: Extensibility (Week 5+)
- [ ] Plugin/hook system (callback-based)
- [ ] Skills framework (external CLI tools)
- [ ] Tool policy engine (per-session tool filtering)
- [ ] Cron/scheduled tasks
- [ ] Multi-agent routing (different agents for different contexts)

---

## Appendix: Key File Reference

| Concern | Key Files | What to Study |
|---|---|---|
| Gateway lifecycle | `src/cli/gateway-cli/run-loop.ts`, `src/gateway/server.impl.ts` | Restart loop, service init |
| WebSocket protocol | `src/gateway/server/ws-connection/message-handler.ts` | Auth flow, request routing |
| Agent orchestration | `src/agents/pi-embedded-runner/run.ts` | The main agent loop |
| Agent attempt | `src/agents/pi-embedded-runner/run/attempt.ts` | Session creation, LLM call |
| Streaming subscription | `src/agents/pi-embedded-subscribe.ts` | Event handler dispatch |
| System prompt | `src/agents/system-prompt.ts` | Dynamic prompt construction |
| Tool definitions | `src/agents/pi-tools.ts` | Tool creation pipeline |
| Tool policies | `src/agents/pi-tools.policy.ts` | Access control |
| Channel plugin interface | `src/channels/plugins/types.plugin.ts` | The adapter contract |
| Channel registry | `src/channels/registry.ts` | All channels listed |
| Outbound delivery | `src/channels/plugins/outbound/*.ts` | Per-channel formatters |
| Routing | `src/routing/resolve-route.ts` | Agent + session resolution |
| Session keys | `src/routing/session-key.ts` | Key construction |
| Session store | `src/config/sessions/store.ts` | Persistence + caching |
| Memory manager | `src/memory/manager.ts` | SQLite + vector search |
| Memory search | `src/memory/manager-search.ts` | Hybrid search algorithm |
| Memory sync | `src/memory/manager-sync-ops.ts` | File watching + indexing |
| Embeddings | `src/memory/embeddings.ts` | Provider abstraction |
| Compaction | `src/agents/compaction.ts` | Context summarization |
| Context guard | `src/agents/context-window-guard.ts` | Token limit enforcement |
| Plugin loader | `src/plugins/loader.ts` | Plugin loading lifecycle |
| Plugin registry | `src/plugins/registry.ts` | Registration API |
| Hook runner | `src/plugins/hook-runner-global.ts` | Hook execution |
| Skills | `src/agents/skills.ts` | Skill discovery + loading |
| Inbound dispatch | `src/auto-reply/dispatch.ts` | Message processing entry |
| Reply pipeline | `src/auto-reply/reply/block-reply-pipeline.ts` | Streaming + dedup |
| Debouncer | `src/auto-reply/inbound-debounce.ts` | Message batching |
| Error failover | `src/agents/failover-error.ts` | Error classification |
| Auth profiles | `src/agents/model-auth.ts` | API key management |
| Retry utility | `src/infra/retry.ts` | Exponential backoff |
| Agent events | `src/infra/agent-events.ts` | Pub-sub for agent runs |
| Broadcast | `src/gateway/server-broadcast.ts` | WebSocket event push |
