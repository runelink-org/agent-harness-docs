# Agent Harnesses: Landscape and Proposal

## Landscape

### Hermes Agent

...

### OpenClaw

...

### Vercel Eve

...

### Amazon Infinity

...

### Temporal

...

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
