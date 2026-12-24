# Agent Harnesses: Landscape and Proposal

## Landscape

| | Codex / Claude Code | OpenClaw / Hermes Agent | Grok Bot | DeepSeek Harness | Vercel Eve | LangGraph + Deep Agents | Cloudflare Agents SDK | Amazon Infinity | Ours (proposed) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Type | Coding agent | Assistant | Hosted assistant | Plugin harness | Framework | Framework | Hosted runtime | Runtime | Assistant + runtime |
| Shared memory | ❌ | ➖ | ✅ | ➖ | ✅ | ✅ | ✅ | ❌ | ✅ |
| Memory search | ❌ | ✅ | ? | ? | ➖ | ✅ | ➖ | ❌ | ✅ |
| Crash recovery | ❌ | ❌ | ? | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Fast active agents | ✅ | ✅ | ? | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ |
| Cheap idle agents | ❌ | ❌ | ❌ | ? | ✅ | ✅ | ✅ | ✅ | ✅ |

✅ supported, ➖ partial, ❌ not provided, ? unknown.

### Codex / Claude Code

OpenAI's and Anthropic's coding agents, run from a terminal, an IDE, or the cloud. Memory is project and user Markdown files, with approval modes and command sandboxes. Their hosted APIs, OpenAI's Agents API and Claude Managed Agents, add durable sessions and hosted memory.

### OpenClaw / Hermes Agent

Self-hosted personal assistants with local Markdown memory, searchable by keyword (Hermes) or by meaning and keyword (OpenClaw). Hermes can add hosted memory providers, and both can run commands locally or in sandboxes such as Docker. OpenClaw's docs note that command approvals are not a per-user authorization boundary.

### Grok Bot

A hosted, always-on assistant from xAI (now SpaceXAI) that works on a cloud computer, in beta since August 2026. All bots on an account share one computer, and its docs warn against treating separate bots as a security boundary.

### DeepSeek Harness

DeepSeek's open-source harness, in public preview, where every part is a plugin, including sessions, sandboxes, memory, and permissions.

### Vercel Eve

A framework where each agent is a directory of files. Sessions run as durable workflows that checkpoint every step and can wait for approval without holding compute, built around Vercel's platform services.

### LangGraph + Deep Agents

The most widely used agent framework, with Deep Agents as its ready-made harness. It checkpoints state at every step, keeps long-term memory in a shared store, and runs commands through sandbox providers.

### Cloudflare Agents SDK

Each agent runs as its own small stateful service on Cloudflare's platform, staying in memory while active and hibernating when idle. Crash-recoverable steps and sandboxed code execution are built in.

### Amazon Infinity

An early research runtime in Rust from AWS and UC Berkeley's Hydro project. It saves and suspends an agent at every tool call, using about 100 KB per idle agent. The "75,000 agents on a Raspberry Pi" pitch is extrapolated from 8 GB of memory, not measured on a Pi.

## Problems

### Application-level problems

#### Machine-bound memory

Agent memory lives in local files, tied to one machine and hard to share.

#### Authorization limitations

Permission concerns limit agents around sensitive data and actions in live systems.

### Performance problems

#### Information retrieval inefficiencies

Agents search long histories poorly, so context fills with irrelevant or missing information.

#### Inefficient durability

Executions are either fast but fragile in memory, or durable but costly to persist.

#### Environment scalability

Environment compute grows costlier relative to inference as inference cheapens and agents multiply.

## Proposal

### Unified memory through Runelink

Use one system, Runelink, for tool server (MCP), agent-to-agent, and agent-to-user messaging, as well as information retrieval and events. Memory lives on the agent's Runelink host instead of local files, so it is reachable from any machine and shareable through ordinary permissions.

This also simplifies authorization. Agents can cite a user's message to another agent as proof of approval, and can configure themselves and other agents with Runelink's built-in permissions. For example, a simple gatekeeper agent with no execution environment could hold sensitive information and share it only with approved requests.

### Efficient durability

Keep execution state in memory while resources are available, and offload it to persistent storage when they aren't. Active agents get real-time latency with minimal persistence overhead, while idle agents cost little beyond their stored state, aiming for Infinity's pitch of 75,000 agents on a Raspberry Pi with the same harness. Crash recovery reuses the same reload path, so interrupted executions and tool calls can resume.

### Scalable environments

1. **Separate and configurable:** Run environments in tool servers outside the harness process, with configurable levels of virtualization.
2. **Fewer environments:** Move common tasks such as information retrieval to harness-native tools built on Runelink, which need no persistent execution environment.

Together, these let an agent use Runelink for search and persistence, and reach for a lightweight virtual environment such as Just Bash only for transient work like file analysis and conversion.

...
