# Lemongraph for OpenClaw and Hermes

[Lemongraph](https://www.lemongraph.dev) keeps your daily plan and the context behind each task. This plugin connects your agent to it: the Lemongraph MCP server plus a skill that shows the agent how to work through your plan.

With it, your agent can:

- read today's plan in the order Lemongraph set
- get a task's background: description, comments, commitments, people and dependencies
- take a task you assign it, log progress and close it when done
- create, update and complete tasks, or hand one to another agent
- approve a suggestion Lemongraph has waiting for you, when you ask

You need a Lemongraph account. Sign in happens in your browser; the plugin ships no keys or tokens.

## OpenClaw

```bash
openclaw skills install lemongraph
openclaw mcp add lemongraph --url https://api.lemongraph.dev/mcp --transport streamable-http --auth oauth
openclaw mcp login lemongraph
```

## Hermes

```bash
hermes plugins install lemongraph
hermes mcp add lemongraph --url https://api.lemongraph.dev/mcp --auth oauth
```

On OpenClaw, ClawHub carries the skill and the `mcp add` line connects the server. On Hermes, the plugin brings both, but Hermes can't start a sign in for a server that comes from a plugin yet, so the `mcp add` line saves the same server under your own config, where sign in works. It replaces the plugin's entry of the same name.

## Then

Ask your agent "What should I focus on today in Lemongraph?" To have Lemongraph send it tasks, choose Add agent in Lemongraph and paste the prompt it gives you into your agent's chat.

## What's inside

| File                          | What it does                                                    |
| ----------------------------- | --------------------------------------------------------------- |
| `plugin.json`                 | Agent Plugins v1 manifest                                       |
| `mcp.json`                    | Lemongraph MCP server at `https://api.lemongraph.dev/mcp`, Streamable HTTP |
| `skills/lemongraph/SKILL.md`  | How to read the plan, take a task and report on it              |

Every tool call goes to Lemongraph's hosted server, which returns your plan and task context. The tool list comes from that server at runtime. Some tools write: they start, update, complete or assign tasks, and `approve_card` can start work outside Lemongraph, including email. The package has no code, dependencies or telemetry.

Setup and troubleshooting: https://www.lemongraph.dev/docs/mcp

## License

MIT
