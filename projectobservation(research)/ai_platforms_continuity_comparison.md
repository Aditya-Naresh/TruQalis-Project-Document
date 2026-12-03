# Cross-Platform AI Agent Continuity & Prompt Assembly: Engineering Reference

## Summary

Across major AI coding agents and platforms—**Anthropic (Claude Code & Messages API)**, **OpenAI (Codex CLI & Responses API)**, **Cursor / Grok Build (`cursor.com/docs` → `docs.grok.com/build`)**, and **Google Antigravity IDE**—conversation continuity follows a shared architectural pattern: local CLI/IDE clients persist transcripts on disk (JSONL or SQLite) and resend accumulated context on each turn, while raw model APIs are stateless by default unless opt-in server-side state (`previous_response_id`, Conversations API, or Message Threads) is used. Every platform implements automatic **context compaction** (via `/compact` or token-threshold triggers) that summarizes older turns into a checkpoint while re-injecting core rules, active plans, and recent context. For cross-session **memory**, platforms diverge: Antigravity IDE and Claude Messages API avoid automatic conversational memory in favor of explicit rules/skills or client-managed tools, whereas Claude Code (`MEMORY.md`), Codex CLI (`memories_v2`), and Grok Terminal UI (`/remember`, `/memory`) provide built-in persistent memory files. Nearly all platforms have converged on the **`SKILL.md` progressive disclosure pattern**—exposing only skill metadata (`name`, `description`, path) in the initial prompt within a strict token budget (e.g., 2% of context window or 20,000 tokens) and loading full instructions on demand. Similarly, **MCP (Model Context Protocol)** has standardized around `stdio` and Streamable HTTP transports, with platforms increasingly deferring large tool schemas via on-demand search or lazy loading (`ToolSearch` in Claude Code, `tool_search` in OpenAI Responses API, and `call_mcp_tool` in Antigravity IDE). Finally, while exact internal prompt templates remain proprietary, all platforms assemble turns in a consistent layered order: system instructions, tool declarations, rules/memory/skill indexes, compacted or recent history, and the current user message.

---

## Cross-Platform Quick Comparison

| Dimension | Anthropic (Claude Code / API) | OpenAI (Codex CLI / Responses API) | Cursor (`docs.grok.com/build`) | Google Antigravity IDE |
| :--- | :--- | :--- | :--- | :--- |
| **Local Session Storage** | `.jsonl` under `~/.claude/projects/...` `[documented]` | `~/.codex/history.jsonl` `[documented]` | Local indexed store; `~/.grok` `[documented]` | SQLite + `transcript.jsonl` under `~/.gemini/antigravity-ide/` `[documented]` |
| **Compaction / Context Limit** | Auto-compact (`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`) & `/compact`; API `compact_20260112` `[documented]` | `model_auto_compact_token_limit` & `/compact`; API `context_management` `[documented]` | Auto-summarize ("Summarized conversation"); `grok` 85% threshold & `/compact` `[documented]` | Auto-compact & `/compact`; `Checkpoint buffer` `[documented]` |
| **Persistent Cross-Session Memory** | Claude Code: `MEMORY.md` (first 200 lines / 25 KB); API: client `memory_20250818` tool `[documented]` | Codex CLI: `memories_v2/` (off by default); API: none `[documented]` | Agents Window: `@Chats` search only; `grok` TUI: `/remember`, `/memory`, `/dream` `[documented]` | No auto memory; explicit Rules/Skills (`/learn`) & Knowledge items `[documented]` |
| **Skills / Progressive Disclosure** | `SKILL.md` (2% ctx / 16k char budget; on-demand body) `[documented]` | `SKILL.md` (2% ctx / 8k char budget; on-demand body) `[documented]` | `SKILL.md` (descriptions in system ctx; on-demand body) `[documented]` | `SKILL.md` (20k token shared budget; on-demand body) `[documented]` |
| **MCP Schema Loading** | Startup load, or `ToolSearch` deferral (>10% ctx) `[documented]` | Startup (`tool_input_schema_max_bytes` 5KB), or API `tool_search` `[documented]` | Context load; `<server>__<tool>` namespacing `[documented]` | Lazy by default (`call_mcp_tool` + disk JSON); optional `eager: true` `[documented]` |

---

## 1. Chat Continuity

| Platform | Feature / Behavior | Source | Confidence |
| :--- | :--- | :--- | :--- |
| **Claude Code** | Saves `.jsonl` transcripts per project under `~/.claude/projects/...`. Supports `--continue`, `--resume`, `--fork-session`, `/rewind`, `/clear`. Auto-compacts (`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`) or `/compact [focus]`: clears older tool outputs first, then summarizes earlier turns while re-injecting `CLAUDE.md`, unscoped `.claude/rules/`, `MEMORY.md`, skill descriptions, active plan, git status, up to 5 recent files (5k tokens each), and invoked skill bodies (5k/skill, 25k total). | `code.claude.com/docs/en/sessions`, `/context-window`, `/how-claude-code-works` | `[documented]` |
| **Claude Platform API** | Stateless `messages` array by default. Optional **Message Threads (beta)** (`5m`/`1h` TTL), server-side **Compaction** (`compact_20260112` generates a `compaction` block and drops prior messages), and **Context Editing** (`clear_tool_uses_20250919`, `clear_thinking_20251015`). | `platform.claude.com/docs/en/build-with-claude/working-with-messages`, `/compaction`, `/context-editing`, `/message-threads` | `[documented]` |
| **OpenAI Responses API** | Stateless `input` array by default. Stateful options: `previous_response_id`, **Conversations API**, and **WebSocket mode**. **Compaction** (`context_management: [{ type: "compaction", compact_threshold }]` or `POST /responses/compact`) produces an opaque encrypted `compaction` item replacing prior turns. | `developers.openai.com/api/docs/guides/conversation-state`, `/compaction` | `[documented]` |
| **OpenAI Codex CLI** | Saves `~/.codex/history.jsonl` (`[history] persistence`, `max_bytes`). Supports `resume`, `fork`, `archive`, `delete`, `/compact`, `/clear`. Auto-compacts via `model_auto_compact_token_limit`, `model_post_turn_compact_threshold_percent`, and `remote_compaction` (`v2` vs local). | `learn.chatgpt.com/docs/config-file/config-reference`, `/developer-commands` | `[documented]` |
| **Cursor / Grok Build** | **Agents Window**: local indexed storage with **Conversation Search**, chat forking, **Side Chats** (`/side`, `/btw`), file **Checkpoints** (files only), and automatic compression into "Summarized conversation" when context fills. Switching modes starts a fresh context. **Terminal UI (`grok`)**: saves under `~/.grok`, supports `--resume`, `--continue`, `/fork`, `/rewind`, `/compact`, and `auto_compact_threshold_percent` (default 85%). | `docs.grok.com/build/agents-window/help/ai-features/side-chats`, `/conversation-search`, `/learn/context`, `/features/sessions`, `/settings/reference` | `[documented]` |
| **Google Antigravity IDE** | Local SQLite + `transcript.jsonl` under `~/.gemini/antigravity-ide/` (unlimited retention by default; auto-resumes on restart). Auto-compacts or `/compact [msg]` into a structured continuation summary + deterministic snapshots, tracked in `Checkpoint buffer`. | `antigravity.google/docs/commands/compact/`, `/cli/commands/context/`, `/changelog/` | `[documented]` |

---

## 2. Memory

| Platform | Feature / Behavior | Source | Confidence |
| :--- | :--- | :--- | :--- |
| **Claude Code** | **Auto Memory** stored per project at `~/.claude/projects/<project>/memory/` (`MEMORY.md` + topic `.md` files, shared across git worktrees). First **200 lines or 25 KB** of `MEMORY.md` load at session start; topic files load on demand. View/edit/toggle via `/memory`, direct file edits, or `autoMemoryEnabled`. | `code.claude.com/docs/en/memory` | `[documented]` |
| **Claude Platform API** | No built-in cross-session memory on Messages API; provides client-side **Memory Tool** (`memory_20250818`) with `view`, `create`, `str_replace`, `insert`, `delete`, `rename` against `/memories`. | `platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool` | `[documented]` |
| **OpenAI Responses API** | No cross-session user-memory subsystem; only per-conversation/response state. | `developers.openai.com/api/docs/guides/conversation-state` | `[documented]` |
| **OpenAI Codex CLI** | **Codex Memories** (off by default; `[features] memories = true`) stored in `$CODEX_HOME/memories_v2/`. Background extraction runs after idle period (`min_rollout_idle_hours`: 6h) with secret redaction. Injected when `memories.use_memories = true`; managed via `/memories` or `config.toml`. | `learn.chatgpt.com/docs/customization/memories`, `/config-file/config-reference` | `[documented]` |
| **Cursor / Grok Build** | **Agents Window**: no dedicated auto-memory documented (`/agents-window/memory` is 404); relies on `@Chats` Conversation Search and Rules. **Terminal UI (`grok`)**: documents `/remember`, `/memory`, `/flush`, `/dream`, and `grok memory clear` (`[memory] enabled = true`), though internal schema/injection format is not documented (`/features/memory` is 404). **Agent SDK**: `memoryHook()` appends to `memory/journal.jsonl`. | `docs.grok.com/build/modes-and-commands`, `/settings/reference`, `/cli/reference`, `/agent-sdk/reference/memory.md` | `[documented]` / `[unknown]` |
| **Google Antigravity IDE** | No automatic conversational memory across sessions. Persistent knowledge uses Rules/Skills (`/learn` → `learning_proposal.md` → disk on approval), Knowledge items in `~/.gemini/antigravity-ide/` (lifecycle undocumented), and `@Conversation` mentions. | `antigravity.google/docs/commands/learn/`, `/rules/`, `/at-mentions/` | `[documented]` / `[unknown]` |

---

## 3. Skills & Reusable Instructions

| Platform | Feature / Behavior | Source | Confidence |
| :--- | :--- | :--- | :--- |
| **Claude Code** | **Rules**: `CLAUDE.md` (Managed, Project, Local, User) walked up from `cwd` at launch, with nested subdirectory `CLAUDE.md` and `paths:`-scoped `.claude/rules/*.md` loaded on demand. **Skills (`SKILL.md`)**: progressive disclosure—metadata (`name` + `description`, 2% ctx / 16k char budget) loaded at start; full `SKILL.md` and `scripts/`/`references/` loaded on demand. | `code.claude.com/docs/en/memory`, `/skills` | `[documented]` |
| **Claude Platform API** | **Agent Skills** use a 3-level progressive disclosure model: Level 1 (YAML metadata in system prompt), Level 2 (full `SKILL.md` read on demand), Level 3 (bundled files/scripts read on demand). | `platform.claude.com/docs/en/agents-and-tools/agent-skills-overview` | `[documented]` |
| **OpenAI Codex CLI & Responses API** | **Codex `AGENTS.md`**: concatenated root-down once at startup (`project_doc_max_bytes`: 32 KiB). **Skills (`SKILL.md`)**: progressive disclosure—`name`, `description`, path in initial context (2% ctx / 8k char fallback, up to 10k tokens); full body & scripts loaded on demand. Responses API `skills` tool works with `container`/`shell`. | `learn.chatgpt.com/docs/agent-configuration/agents-md`, `/skills-and-plugins`, `developers.openai.com/api/docs/guides/tools-skills` | `[documented]` |
| **Cursor / Grok Build** | **Agents Window**: Team → Project (`.cursor/rules/*.mdc` with `alwaysApply`, `globs`, `description`, or manual `@rule`) → User Rules + `AGENTS.md`/`CLAUDE.md`. **Skills (`SKILL.md`)**: recursive discovery across `.agents/skills/`, `.cursor/skills/`, `~/.cursor/skills/`, `.claude/skills/`, `.codex/skills/` with progressive disclosure. **`grok` TUI**: loads `AGENTS.md`/`CLAUDE.md`/`*.md` rules in full. | `docs.grok.com/build/agents-window/rules`, `/skills`, `/features/project-rules`, `/features/skills-plugins-marketplaces` | `[documented]` |
| **Google Antigravity IDE** | **Rules**: `AGENTS.md`/`GEMINI.md` and `always_on` rules in full (24 KB/file, 20k token budget); `model_decision`, `glob`, `manual`. **Skills (`SKILL.md`)**: progressive disclosure sharing a 20k token budget with subagents, workflows, and MCP tools; 24 KB preloaded body limit. | `antigravity.google/docs/rules/`, `/skills/`, `/customization-discovery/` | `[documented]` |

---

## 4. MCP Tools

| Platform | Feature / Behavior | Source | Confidence |
| :--- | :--- | :--- | :--- |
| **Claude Code** | Supports `http` (Streamable HTTP), `sse` (deprecated), `stdio` in `~/.claude.json`, `.mcp.json`, `managed-mcp.json`. Schemas load at startup unless **MCP Tool Search** (`ENABLE_TOOL_SEARCH=auto`) defers them when >10% of context, exposing `ToolSearch`. Output capped by `MAX_MCP_OUTPUT_TOKENS` (25k default). | `code.claude.com/docs/en/mcp` | `[documented]` |
| **Claude Platform API** | **MCP Connector** accepts remote `http`/`sse` `mcp_servers` & `mcp_toolset` in API requests; Anthropic fetches definitions and executes calls server-side, returning `mcp_tool_use` / `mcp_tool_result` blocks. | `platform.claude.com/docs/en/agents-and-tools/mcp-connector` | `[documented]` |
| **OpenAI Codex CLI & Responses API** | **Codex CLI**: `stdio` & Streamable HTTP (`~/.codex/config.toml`, `.codex/config.toml`); reads server `instructions`, compacts schemas >5,000 bytes, bounds output by `tool_output_token_limit`. **Responses API**: remote Streamable HTTP / SSE (`type: "mcp"`) or Secure MCP Tunnel; supports `defer_loading: true` + `tool_search`. | `learn.chatgpt.com/docs/extend/mcp?surface=cli`, `developers.openai.com/api/docs/guides/tools-connectors-mcp`, `/tools-tool-search` | `[documented]` |
| **Cursor / Grok Build** | **Agents Window**: `stdio`, `sse`, Streamable HTTP, and MCP Apps in `.cursor/mcp.json` / `~/.cursor/mcp.json`; schemas add input tokens to context. **`grok` TUI**: `config.toml` + `.cursor/mcp.json`/`.mcp.json`, tools namespaced `<server>__<tool>`. | `docs.grok.com/build/agents-window/mcp`, `/help/customization/mcp`, `/features/mcp-servers` | `[documented]` |
| **Google Antigravity IDE** | `stdio` & Streamable HTTP in `mcp_config.json` (legacy HTTP+SSE unsupported in App/CLI/IDE). **Lazy by default**: schemas written to disk, prompt lists `Eager`/`Lazy` names, agent calls `call_mcp_tool`. **Eager** (`eager: true`): registered as `mcp_<server>_<tool>`. Supports `PostToolUse` `overwriteResult` and MCP Apps (`ui://`). | `antigravity.google/docs/mcp/`, `/mcp-apps/`, `/hooks/`, [mcp_config.schema.json](file:///d:/Antigravity%20IDE/resources/app/extensions/antigravity/schemas/mcp_config.schema.json) | `[documented]` |

---

## 5. Prompt Assembly

| Platform | Feature / Behavior | Source | Confidence |
| :--- | :--- | :--- | :--- |
| **Claude Platform API** | Prompt-caching docs explicitly specify request prefix evaluation order: **`tools` → `system` → `messages`**. | `platform.claude.com/docs/en/build-with-claude/prompt-caching` | `[documented]` |
| **Claude Code** | Initial context holds system prompt, built-in tools, MCP schemas (or `ToolSearch` stub), skill descriptions, `CLAUDE.md` hierarchy, unscoped rules, and `MEMORY.md`, followed by turns, tool results, and on-demand nested rules/skills. Exact internal system-prompt subsection order is undocumented. | `code.claude.com/docs/en/context-window`, `/how-claude-code-works` | `[documented]` / `[unknown]` |
| **OpenAI Responses API** | Role priority: `developer` > `user` > `assistant`. Prompt-caching docs specify rendered prefix: **OpenAI hidden system instructions → `developer` messages → tool definitions → conversation history** (on GPT-6.2+, top-level `instructions` is appended after `input`). | `developers.openai.com/api/docs/guides/text`, `/prompt-caching` | `[documented]` |
| **OpenAI Codex CLI** | `AGENTS.md` concatenated root-down at startup alongside skill metadata, memories (if enabled), MCP instructions/schemas, and user prompt (inspectable via `codex debug prompt-input`). Exact byte-level ordering of internal blocks is undocumented. | `learn.chatgpt.com/docs/agent-configuration/agents-md`, `/config-file/config-reference` | `[documented]` / `[unknown]` |
| **Cursor / Grok Build** | **Agents Window** Context Ring documents categories in order: **System prompt → Tools → Rules → Skills → MCP → Subagents → Summarized conversation → Conversation**. Exact wire role mapping (`system`/`developer`/`user`) is undocumented (except Agent SDK `instructions.md` noting local uses `system` vs cloud uses first `user` message). | `docs.grok.com/build/agents-window/agent/prompting`, `/agent-sdk/reference/instructions.md` | `[documented]` / `[unknown]` |
| **Google Antigravity IDE** | Shares one context window across system prompt, built-in tools, eager MCP declarations, MCP directory/lists, `always_on` rules, progressive-disclosure indexes, compacted/recent history + hook `injectSteps`, and current user turn. Exact byte-level concatenation order is undocumented. | `antigravity.google/docs/learn/context-and-tokens/`, `/cli/commands/context/`, `/rules/`, `/mcp/` | `[documented]` / `[inferred]` |

---

## Open Questions Not Answered by Public Documentation

1. **Exact Default Auto-Compaction Thresholds & Prompts:** Claude Code (when `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` is unset) and Antigravity IDE (when `AGY_CLI_AUTO_COMPACT_OVERRIDE` is unset) do not publish their exact per-model trigger percentages or internal summarization prompt templates.
2. **Internal System Prompt Subsection Ordering:** Neither Claude Code, Codex CLI, Cursor/Grok Build, nor Antigravity IDE publishes the exact byte-level template separating built-in system instructions, rules, memories, skill indexes, and MCP server instructions.
3. **Cursor / Grok Build Memory & On-Disk Transcripts:** `/agents-window/memory` and `/features/memory` return 404, leaving the internal memory file schema, extraction triggers, and prompt-injection format for `grok` TUI undocumented, along with Agents Window's on-disk transcript schema and MCP schema deferral thresholds.
4. **Antigravity Knowledge Items & Gated Docs:** `antigravity.google/docs/knowledge/` returns 404, and `ai.google.dev/gemini-api/docs/antigravity-agent` is gated behind Google sign-in.

---

## Illustrative Generic JSON Payload (Not Any Platform's Actual Wire Format)

> [!NOTE]
> The JSON below is **purely illustrative** to show how the common elements across these platforms map into a generic LLM API request. It does **not** represent the exact wire format of Anthropic, OpenAI, Cursor/Grok, or Google Antigravity.

```json
{
  "model": "frontier-coding-model",
  "tools": [
    { "name": "read_file", "description": "Read a workspace file", "parameters": { "type": "object", "properties": { "path": { "type": "string" } } } },
    { "name": "tool_search_or_call_mcp", "description": "Fetch deferred tool schemas or invoke lazy MCP tools", "parameters": { "type": "object", "properties": { "query": { "type": "string" } } } }
  ],
  "system": {
    "built_in_instructions": "Platform system prompt & environment context...",
    "project_rules": [
      "Root AGENTS.md / CLAUDE.md / alwaysApply .mdc rules..."
    ],
    "persistent_memory": [
      "First 200 lines of MEMORY.md or Codex memories_v2 summary (if enabled)..."
    ],
    "progressive_disclosure_indexes": {
      "skills": [
        { "name": "db-migrate", "path": ".agents/skills/db-migrate/SKILL.md", "description": "Safe database migration workflow." }
      ],
      "mcp_catalog": {
        "github": { "eager": ["get_issue"], "deferred_or_lazy": ["create_pull_request"] }
      }
    }
  },
  "messages": [
    {
      "role": "user",
      "content": "[Compaction Checkpoint Summary]\nSummary of earlier turns, completed file edits, and active plan..."
    },
    {
      "role": "user",
      "content": "Recent verbatim user turn..."
    },
    {
      "role": "assistant",
      "content": [
        { "type": "tool_use", "name": "read_file", "input": { "path": ".agents/skills/db-migrate/SKILL.md" } }
      ]
    },
    {
      "role": "user",
      "content": [
        { "type": "tool_result", "content": "# db-migrate full SKILL.md instructions loaded on demand..." }
      ]
    },
    {
      "role": "user",
      "content": "[On-demand @-mentioned files / path-scoped rules]\nCurrent user prompt: Run the migration check."
    }
  ]
}
```
