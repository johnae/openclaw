---
summary: "Comprehensive technical architecture guide for OpenClaw contributors"
read_when:
  - Understanding the codebase structure
  - Contributing to OpenClaw
  - Building plugins or extensions
title: "Developer Architecture Guide"
---

# Developer Architecture Guide

Last updated: 2026-02-03

This document provides a comprehensive technical overview of OpenClaw's architecture for developers who wish to contribute to the project.

## Table of Contents

1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Core Architecture](#core-architecture)
4. [Gateway System](#gateway-system)
5. [Agent System](#agent-system)
6. [Channel System](#channel-system)
7. [CLI Architecture](#cli-architecture)
8. [Plugin System](#plugin-system)
9. [Configuration System](#configuration-system)
10. [Data Flow](#data-flow)
11. [Build System](#build-system)
12. [Testing](#testing)

---

## Overview

OpenClaw is a personal AI assistant platform that:

- Provides a unified messaging interface across multiple channels (WhatsApp, Telegram, Slack, Discord, Signal, iMessage, Google Chat, Microsoft Teams, and 20+ extensions)
- Supports multi-modal interaction (text, voice, images)
- Features an embeddable Canvas for rich UI interactions
- Includes a Gateway control plane that manages channels, agents, and routing
- Works on macOS, Linux, Windows (WSL2), iOS, and Android
- Integrates with multiple AI models (Claude, OpenAI, Google Gemini, and more)

**Tech Stack:**
- Language: TypeScript (ESM)
- Runtime: Node.js 22+
- Package Manager: pnpm
- Build: tsdown (transpilation), Vite (UI), Vitest (testing)
- Linting: oxlint, oxfmt

---

## Project Structure

```
openclaw/
├── src/                    # Core source code
│   ├── cli/               # CLI wiring and command registration
│   ├── commands/          # CLI command implementations
│   ├── gateway/           # Gateway server and protocol
│   ├── agents/            # Agent system and AI integration
│   ├── channels/          # Channel abstraction layer
│   ├── routing/           # Message routing logic
│   ├── config/            # Configuration loading and validation
│   ├── plugins/           # Plugin loader and registry
│   ├── plugin-sdk/        # SDK for plugin development
│   ├── infra/             # Infrastructure utilities
│   ├── auto-reply/        # Message dispatch and delivery
│   ├── telegram/          # Telegram channel implementation
│   ├── discord/           # Discord channel implementation
│   ├── slack/             # Slack channel implementation
│   ├── signal/            # Signal channel implementation
│   ├── imessage/          # iMessage channel implementation
│   ├── web/               # WhatsApp web implementation
│   ├── media/             # Media processing
│   ├── terminal/          # Terminal UI utilities
│   └── index.ts           # Main API exports
├── apps/                   # Native applications
│   ├── ios/               # iOS app (SwiftUI)
│   ├── android/           # Android app (Kotlin)
│   ├── macos/             # macOS app (SwiftUI)
│   └── shared/            # Shared Swift code (OpenClawKit)
├── extensions/            # Plugin packages (30+)
│   ├── telegram/          # Telegram plugin wrapper
│   ├── discord/           # Discord plugin wrapper
│   ├── matrix/            # Matrix channel
│   ├── msteams/           # Microsoft Teams
│   └── ...                # Many more
├── ui/                    # Web dashboard (Vite + Lit)
├── docs/                  # Documentation (Mintlify)
├── skills/                # Built-in skill definitions
├── scripts/               # Build and utility scripts
└── dist/                  # Built output
```

### Key Entry Points

| Entry Point | File | Purpose |
|-------------|------|---------|
| CLI | `src/entry.ts` | Main CLI entry, respawns with NODE_OPTIONS |
| API | `src/index.ts` | Library exports for plugins |
| Plugin SDK | `src/plugin-sdk/index.ts` | Types and utilities for plugin development |
| Gateway | `src/gateway/server.impl.ts` | Gateway server initialization |

---

## Core Architecture

OpenClaw follows a **hub-and-spoke architecture** with the Gateway as the central control plane:

```
                    ┌──────────────────┐
                    │   Gateway        │
                    │   (WebSocket)    │
                    └────────┬─────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
    ┌────▼────┐        ┌─────▼─────┐       ┌─────▼─────┐
    │ Channels │        │  Agents   │       │  Clients  │
    │          │        │           │       │           │
    │ Telegram │        │ Pi Agent  │       │ macOS App │
    │ Discord  │        │ Framework │       │ CLI       │
    │ Slack    │        │           │       │ Web UI    │
    │ WhatsApp │        │ Models:   │       │ iOS/Android│
    │ Signal   │        │ - Claude  │       └───────────┘
    │ iMessage │        │ - GPT-4   │
    │ ...      │        │ - Gemini  │
    └──────────┘        └───────────┘
```

### Core Modules

| Module | Location | Responsibility |
|--------|----------|----------------|
| Gateway | `src/gateway/` | WebSocket server, RPC protocol, auth, broadcasting |
| Agents | `src/agents/` | AI model integration, session management, tool execution |
| Channels | `src/channels/` | Channel abstraction, plugin loading, routing |
| Config | `src/config/` | Configuration loading, validation, defaults |
| CLI | `src/cli/` | Command registration, lazy loading, DI |
| Routing | `src/routing/` | Message routing, agent binding resolution |
| Auto-reply | `src/auto-reply/` | Inbound dispatch, response delivery |

---

## Gateway System

The Gateway is the central hub that manages all channel connections, client connections, and message routing.

### Server Architecture

```
src/gateway/
├── server.impl.ts         # Main server initialization (680 LOC)
├── server.ts              # Exports
├── client.ts              # GatewayClient class for CLI/apps (441 LOC)
├── protocol/              # Protocol definitions
│   ├── index.ts           # Validators and exports
│   └── schema/            # TypeBox schemas
├── server-methods/        # RPC method handlers
│   ├── types.ts           # GatewayRequestContext
│   ├── chat.ts            # chat.send, chat.history, chat.abort
│   ├── send.ts            # Message delivery
│   ├── channels.ts        # Channel status and management
│   ├── nodes.ts           # Remote node control
│   ├── sessions.ts        # Session management
│   └── ...                # Health, cron, devices, etc.
├── server-channels.ts     # Channel lifecycle manager
├── server-chat.ts         # Chat state tracking
├── server-broadcast.ts    # Event distribution
├── server-http.ts         # HTTP endpoints (Hono)
├── auth.ts                # Authentication and device tokens
└── server/
    └── ws-connection/     # WebSocket handling
        └── message-handler.ts  # Core message parsing (976 LOC)
```

### Protocol

The Gateway uses a frame-based RPC protocol over WebSocket:

**Frame Types:**
```typescript
// Request (client → server)
{ type: "req", id: string, method: string, params: object }

// Response (server → client)
{ type: "res", id: string, ok: boolean, payload?: object, error?: { code, message } }

// Event (server → clients, broadcast)
{ type: "event", event: string, payload: object, seq: number }
```

**Key Methods:**
- `connect` - Initial handshake with auth
- `chat.send` - Submit message to agent
- `send` - Deliver message to channel
- `channels.status` - Get channel health
- `agent` - Trigger agent execution
- `sessions.list/patch/delete` - Session management

### Connection Flow

```
Client                           Gateway
  |                                |
  |---- ws connect --------------->|
  |<--- connect.challenge ---------|
  |---- req:connect {auth} ------->|
  |<--- res:ok {presence,health} --|
  |                                |
  |<--- event:presence ------------|
  |<--- event:tick ----------------|
  |                                |
  |---- req:chat.send ------------>|
  |<--- res:ack {runId} -----------|
  |<--- event:agent (streaming) ---|
  |<--- res:chat.send (final) -----|
```

### Authentication

Two authentication modes:

1. **Token/Password**: Configure `gateway.auth.token` or `gateway.auth.password`
2. **Device Pairing**: Ed25519 keypairs with challenge-response signing

Device pairing flow:
1. New device connects with public key
2. Gateway broadcasts pairing request
3. Operator approves via Control UI
4. Gateway issues device token for future connects

---

## Agent System

The agent system integrates with AI models and manages conversation sessions.

### Architecture

```
src/agents/
├── pi-embedded-runner/
│   ├── run.ts             # Main agent entry point
│   ├── model.ts           # Model resolution
│   ├── attempt.ts         # Execution attempt with retry
│   └── compact.ts         # History compaction
├── pi-embedded-subscribe.ts  # Streaming and events
├── system-prompt.ts       # Prompt construction
├── pi-tools.ts            # Tool creation and policies
├── agent-scope.ts         # Agent config resolution
├── session.ts             # Session resolution
├── model-selection.ts     # Model selection and fallback
├── model-auth.ts          # Auth profile rotation
└── tools/                 # Individual tool implementations
    ├── message-tool.ts    # Send messages to channels
    ├── sessions-send-tool.ts   # Inter-session messaging
    ├── sessions-spawn-tool.ts  # Subagent spawning
    ├── gateway-tool.ts    # Gateway management
    └── ...
```

### Agent Execution Flow

```typescript
// Entry point: runEmbeddedPiAgent()
async function runEmbeddedPiAgent(params) {
  // 1. Session lane isolation (prevents concurrent runs)
  // 2. Model resolution from config
  // 3. Auth profile selection/rotation
  // 4. Workspace loading (SOUL.md, TOOLS.md, etc.)
  // 5. System prompt construction
  // 6. Tool setup with policies
  // 7. Attempt loop with streaming
  // 8. Session persistence
}
```

### Model Support

Providers abstracted through `@mariozechner/pi-ai` library:

| Provider | Models | Features |
|----------|--------|----------|
| Anthropic | Claude Opus, Sonnet | Reasoning, vision |
| OpenAI | GPT-4, GPT-4 Turbo | Vision, function calling |
| Google | Gemini 2.0, Pro | Thinking, vision |
| AWS Bedrock | Claude via Bedrock | Enterprise deployment |
| Local | Ollama, LM Studio | Self-hosted |

**Failover Chain:**
```typescript
{
  model: {
    primary: "anthropic/claude-opus-4-5",
    fallbacks: ["openai/gpt-4", "google/gemini-2.0"]
  }
}
```

### System Prompt Construction

The prompt is built from multiple sources:

```typescript
buildAgentSystemPrompt({
  workspaceDir,        // SOUL.md, IDENTITY.md, USER.md
  skillsPrompt,        // Dynamic skills from workspace
  extraSystemPrompt,   // Config-supplied custom prompt
  toolNames,           // Available tools list
  runtimeInfo: {
    agentId, model, provider,
    capabilities: ["vision", "reasoning"],
    channelActions: ["react", "edit"]
  },
  sandboxInfo: {
    enabled, workspaceDir, browserBridgeUrl
  }
})
```

### Session Management

Sessions persist conversation history:

```
~/.openclaw/sessions/
├── agent:<agentId>/
│   ├── sessions.json      # Session metadata
│   └── <sessionId>.jsonl  # Transcript (JSONL format)
```

**Session Key Format:** `agent/<agentId>/<channel>/dm/<senderId>`

**Transcript Format (JSONL):**
```json
{"type":"session","version":"1","id":"uuid","timestamp":"ISO8601"}
{"type":"message","id":"msg1","message":{"role":"user","content":[...]}}
{"type":"message","id":"msg2","message":{"role":"assistant","content":[...]}}
```

---

## Channel System

The channel system provides a unified abstraction for messaging platforms.

### Architecture

```
src/channels/
├── plugins/
│   ├── types.plugin.ts    # ChannelPlugin contract
│   ├── types.core.ts      # Core types (capabilities, meta)
│   ├── types.adapters.ts  # Adapter interfaces
│   └── index.ts           # Plugin loading
├── dock.ts                # Lightweight metadata (no heavy imports)
├── registry.ts            # Channel enumeration
├── allowlist-match.ts     # Allowlist matching logic
├── command-gating.ts      # Command authorization
└── mention-gating.ts      # Group mention requirements
```

### ChannelPlugin Interface

Each channel implements the `ChannelPlugin` contract:

```typescript
interface ChannelPlugin {
  id: ChannelId;
  meta: ChannelMeta;          // UI metadata (label, icon, docs)
  capabilities: Capabilities; // Supported features

  config: {
    listAccountIds(): string[];
    isEnabled(accountId): boolean;
    isConfigured(accountId): boolean;
  };

  gateway: {
    startAccount(opts): Promise<void>;
    stopAccount(accountId): Promise<void>;
  };

  adapters: {
    outbound: OutboundAdapter;    // Message delivery
    security: SecurityAdapter;    // DM policies, allowlists
    setup: SetupAdapter;          // Channel-specific setup
    // ... more adapters
  };
}
```

### Built-in Channels

| Channel | Location | SDK |
|---------|----------|-----|
| Telegram | `src/telegram/`, `extensions/telegram/` | Grammy |
| Discord | `src/discord/`, `extensions/discord/` | discord.js |
| Slack | `src/slack/`, `extensions/slack/` | @slack/bolt |
| WhatsApp | `src/web/` | Baileys |
| Signal | `src/signal/` | signal-cli |
| iMessage | `src/imessage/` | AppleScript |
| Google Chat | `extensions/googlechat/` | Google API |

### Message Routing

Routing determines which agent handles each message:

```typescript
// src/routing/resolve-route.ts
resolveAgentRoute({
  cfg, channel, accountId, peer, guildId, teamId
})

// Binding match priority:
// 1. binding.peer (specific conversation)
// 2. binding.peer.parent (thread parent)
// 3. binding.guild (Discord server)
// 4. binding.team (Slack/Teams workspace)
// 5. binding.account (account-level)
// 6. binding.channel (channel wildcard)
// 7. Default agent
```

### Security Layers

1. **DM Policy**: `"pairing"` | `"allowlist"` | `"open"`
2. **Allowlist**: Per-channel sender allowlist
3. **Command Gating**: Per-group command authorization
4. **Mention Gating**: Require @mention in groups
5. **Tool Policy**: Per-group tool access control

---

## CLI Architecture

The CLI uses Commander.js with lazy loading for fast startup.

### Structure

```
src/cli/
├── program/
│   ├── build-program.ts      # Main program builder
│   ├── register.subclis.ts   # Lazy loading registration
│   ├── command-registry.ts   # Command registry
│   ├── register.agent.ts     # Agent commands
│   ├── register.message.ts   # Message commands
│   └── ...
├── run-main.ts               # CLI entry point
├── deps.ts                   # Dependency injection
├── route.ts                  # Fast-path routing
└── argv.ts                   # Argument parsing utilities
```

### Lazy Loading

Commands load on-demand for fast CLI startup:

```typescript
// Stage 1: Register placeholder
program.command("gateway")
  .allowUnknownOption(true)
  .action(async () => {
    // Stage 2: Load actual module on first use
    removeCommand(program, placeholder);
    await import("../gateway-cli/register.js");
    await program.parseAsync(argv);
  });
```

**SubCLI Groups (26 total):**
`acp`, `gateway`, `daemon`, `logs`, `system`, `models`, `approvals`, `nodes`, `devices`, `node`, `sandbox`, `tui`, `cron`, `dns`, `docs`, `hooks`, `webhooks`, `pairing`, `plugins`, `channels`, `directory`, `security`, `skills`, `update`, `completion`

### Dependency Injection

Commands receive injected dependencies for testability:

```typescript
// src/cli/deps.ts
export type CliDeps = {
  sendMessageWhatsApp: typeof sendMessageWhatsApp;
  sendMessageTelegram: typeof sendMessageTelegram;
  // ... per-channel send functions
};

// Usage in command
await agentCliCommand(opts, runtime, deps);

// Testing with mocks
await agentCommand(opts, testRuntime, mockDeps);
```

### Gateway Integration

Two execution modes:

1. **Local Mode** (`--local`): Run embedded agent directly
2. **Gateway Mode** (default): RPC to running gateway server

```typescript
// Gateway RPC call
await callGateway({
  method: "chat.send",
  params: { sessionId, messages, agentId }
});
```

---

## Plugin System

Extensions are npm workspace packages that register capabilities at runtime.

### Plugin Structure

```
extensions/<plugin-name>/
├── package.json           # Plugin metadata and deps
├── src/
│   ├── index.ts          # Entry point with register()
│   └── plugin.ts         # Plugin implementation
└── dist/                 # Built output
```

### Plugin API

```typescript
// Plugin entry point
export function register(api: OpenClawPluginApi) {
  // Register a channel
  api.registerChannel({ plugin: myChannelPlugin });

  // Register tools for agents
  api.register(myTool, { description: "My tool" });

  // Register lifecycle hooks
  api.registerHook(["before_agent_start"], handler);

  // Register CLI commands
  api.registerCli(cliRegistrar);

  // Register gateway RPC methods
  api.registerGatewayMethod("myMethod", handler);

  // Register HTTP endpoints
  api.registerHttpRoute("/my-webhook", handler);

  // Register LLM providers
  api.registerProvider(myProvider);
}
```

### Plugin Loading

```typescript
// src/plugins/loader.ts
// Three-stage loading:
// 1. Discovery: Find plugins in bundled/global/workspace/config locations
// 2. Loading: Use Jiti to import plugin modules
// 3. Registration: Call register() to populate registry
```

### Available Extension Types

- **Channels**: Matrix, Teams, Mattermost, Nextcloud, LINE, Zalo, Nostr, Tlon, BlueBubbles
- **Providers**: Google Antigravity, QWen Portal, Minimax Portal
- **Services**: Voice Call, Twitch Chat, LLM Task, Diagnostics
- **Memory**: LanceDB integration, memory-core

---

## Configuration System

Configuration is loaded from YAML/JSON5 with validation.

### Loading Pipeline

```
config.json5
    │
    ▼ JSON5.parse()
    │
    ▼ resolveConfigIncludes()  ($include expansion)
    │
    ▼ resolveConfigEnvVars()   (${VAR} substitution)
    │
    ▼ validateConfigWithPlugins()  (Zod schema)
    │
    ▼ applyDefaults()
    │
    ▼ normalizeConfigPaths()
    │
    ▼ OpenClawConfig
```

### Configuration Path

Default: `~/.openclaw/config.json5`

Override via `OPENCLAW_CONFIG` environment variable.

### Key Configuration Sections

```typescript
interface OpenClawConfig {
  agents: {
    list: Agent[];           // Agent definitions
    defaults: AgentDefaults; // Shared defaults
  };

  bindings: Binding[];       // Agent-to-channel routing

  session: {
    store: string;           // Session storage path
    dmScope: "main" | "per-peer";
  };

  channels: {
    telegram?: TelegramConfig;
    discord?: DiscordConfig;
    // ... per-channel config
  };

  tools: {
    exec: { allow: string[]; deny: string[] };
    // ... per-tool config
  };

  gateway: {
    port: number;
    bind: string;
    auth: { token?: string; password?: string };
  };

  skills: string[];
  hooks: HookConfig;
}
```

### Schema Validation

Uses Zod for runtime validation:

```typescript
// src/config/zod-schema.ts
const AgentSchema = z.object({
  id: z.string(),
  name: z.string().optional(),
  workspace: z.string().optional(),
  model: ModelConfigSchema.optional(),
  // ...
});

const OpenClawSchema = z.object({
  agents: AgentsSchema,
  bindings: z.array(BindingSchema),
  // ...
});
```

---

## Data Flow

### Inbound Message Flow

```
┌─────────────┐
│  Telegram   │ (or any channel)
│   Update    │
└──────┬──────┘
       │
       ▼
┌──────────────────────────────────────┐
│ buildTelegramMessageContext()        │
│ - Download media                     │
│ - Parse text/caption                 │
│ - Extract sender info                │
└──────┬───────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────┐
│ dispatchTelegramMessage()            │
│ - Check allowlist                    │
│ - Apply mention filter               │
│ - Debounce fragments                 │
└──────┬───────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────┐
│ resolveAgentRoute()                  │
│ - Match bindings                     │
│ - Determine agent ID                 │
│ - Build session key                  │
└──────┬───────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────┐
│ Load Session                         │
│ - SessionEntry from disk             │
│ - Transcript (JSONL)                 │
└──────┬───────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────┐
│ dispatchInboundMessage()             │
│ - Build system prompt                │
│ - Apply skill filters                │
│ - Call agent API                     │
└──────┬───────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────┐
│ Agent Response (streaming)           │
│ - Handle tool calls                  │
│ - Format text                        │
│ - Update draft/preview               │
└──────┬───────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────┐
│ updateSessionStore()                 │
│ - Append to transcript               │
│ - Update metadata                    │
└──────┬───────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────┐
│ deliverReplies()                     │
│ - Chunk text (platform limits)       │
│ - Add buttons/reactions              │
│ - Send via channel adapter           │
└──────────────────────────────────────┘
```

### Key Data Structures

**MsgContext** - Normalized inbound message:
```typescript
{
  Body: string;           // Message text
  From: string;           // Sender ID
  To: string;             // Target ID
  SessionKey: string;     // Session identifier
  Provider: string;       // Channel type
  MediaUrls: string[];    // Attached media
  CommandAuthorized: boolean;
}
```

**SessionEntry** - Session metadata:
```typescript
{
  sessionId: string;
  channel: string;
  thinkingLevel: string;
  modelOverride: string;
  inputTokens: number;
  outputTokens: number;
  deliveryContext: DeliveryContext;
}
```

---

## Build System

### Build Commands

```bash
pnpm install          # Install dependencies
pnpm build            # Transpile TypeScript
pnpm check            # Type-check + lint + format
pnpm test             # Run tests (Vitest)
pnpm test:coverage    # Run with coverage
pnpm ui:build         # Build web dashboard
```

### Build Pipeline

```
tsdown                 # Transpile src/**/*.ts → dist/**/*.js
    │
    ▼
copy-canvas-a2ui       # Copy bundled Canvas
    │
    ▼
copy-hook-metadata     # Compile hook definitions
    │
    ▼
write-build-info       # Generate build metadata
```

### Development Workflow

```bash
# Run CLI directly (no build needed)
pnpm openclaw <command>

# Or via tsx
pnpm dev

# Watch mode for tests
pnpm test:watch
```

---

## Testing

### Framework

- **Test Runner**: Vitest
- **Coverage**: V8 with 70% threshold
- **Naming**: `*.test.ts` (unit), `*.e2e.test.ts` (integration), `*.live.test.ts` (requires API keys)

### Running Tests

```bash
pnpm test                    # Fast parallel unit tests
pnpm test:coverage           # With coverage report
pnpm test:e2e                # Integration tests
pnpm test:live               # Live API tests (OPENCLAW_LIVE_TEST=1)
pnpm test:docker:all         # Full Docker suite
```

### Test Organization

Tests are colocated with source files:
```
src/
├── config/
│   ├── io.ts
│   └── io.test.ts
├── gateway/
│   ├── client.ts
│   └── client.test.ts
```

---

## Contributing Guidelines

### Code Style

- TypeScript (ESM) with strict typing
- Avoid `any`; prefer explicit types
- Use oxlint/oxfmt for formatting
- Keep files under ~700 LOC
- Add comments for non-obvious logic

### Commits

- Use `scripts/committer "<msg>" <files>` for scoped commits
- Follow conventional commit format
- Group related changes; avoid bundling unrelated work

### Pull Requests

- Summarize scope and testing performed
- Note user-facing changes
- Add changelog entry with PR number
- Thank contributors

### Adding New Channels

1. Create extension in `extensions/<channel>/`
2. Implement `ChannelPlugin` interface
3. Add channel docs in `docs/channels/`
4. Update UI surfaces (macOS, web, mobile)
5. Add to `.github/labeler.yml`

### Adding New Tools

1. Create tool in `src/agents/tools/`
2. Define TypeBox schema for inputs
3. Implement handler function
4. Add tool policy configuration
5. Document in workspace TOOLS.md

---

## Key Files Reference

| Purpose | Path |
|---------|------|
| CLI entry | `src/entry.ts` |
| Gateway server | `src/gateway/server.impl.ts` |
| Agent runner | `src/agents/pi-embedded-runner/run.ts` |
| System prompt | `src/agents/system-prompt.ts` |
| Channel plugins | `src/channels/plugins/index.ts` |
| Routing | `src/routing/resolve-route.ts` |
| Config loading | `src/config/io.ts` |
| Config schema | `src/config/zod-schema.ts` |
| Plugin loader | `src/plugins/loader.ts` |
| Session storage | `src/config/sessions/store.ts` |
| Message dispatch | `src/auto-reply/dispatch.ts` |

---

## Further Reading

- [Gateway Protocol](/gateway/protocol)
- [Pairing](/start/pairing)
- [Security](/gateway/security)
- [Plugin Development](/plugins/development)
- [Channel Routing](/concepts/channel-routing)
- [Session Management](/concepts/session)
