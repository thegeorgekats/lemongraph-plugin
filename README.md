# Lemongraph for OpenClaw and Hermes

[![Lemongraph MCP connector](https://glama.ai/mcp/connectors/dev.lemongraph/lemongraph/badges/score.svg)](https://glama.ai/mcp/connectors/dev.lemongraph/lemongraph)

[Lemongraph](https://www.lemongraph.dev) is a personal task manager and meeting point for priorities and agents. Your conversations become action items with the story attached, ready for any agent over MCP.

- Your agent sees what requires focus in Today with links and context behind each action item.
- When you assign an action item, it gets what needs doing, exact quotes from the conversation, notes on the people involved and updates left by other agents.
- It can add a new action item, log progress, pass work to another agent or mark an item done.
- It can also approve a suggestion Lemongraph has waiting for you. Approving can start real work on your behalf, sending an email included.

You need a Lemongraph account. Sign in happens in your browser; the plugin ships no keys or tokens. To test the wire format without signing in, point an MCP client at the read-only demo server: `https://api.lemongraph.dev/mcp/demo` (`today`, `task` and `inbox` on a sample day).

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

After running `hermes mcp add`, keep `trust: untrusted` on the `lemongraph` entry in `~/.hermes/config.yaml` so write tools (`create`, `update`, `done`, `assign`, `message`, `approve`) ask before running:

```yaml
mcp_servers:
  lemongraph:
    url: https://api.lemongraph.dev/mcp
    trust: untrusted
```

On OpenClaw, ClawHub carries the skill and the `mcp add` line connects the server. On Hermes, the plugin brings both, though Hermes cannot start a sign in for a server that comes from a plugin yet, so the `mcp add` line saves the same server under your own config where sign in works. It replaces the plugin entry of the same name.

## Then

Ask your agent "What requires focus today in Lemongraph?" To assign action items from Lemongraph, choose **Add agent** in Settings and paste the setup prompt into your agent's chat.

## Inside the package

| File                         | What it does                                                               |
| ---------------------------- | -------------------------------------------------------------------------- |
| `plugin.json`                | Agent Plugins v1 manifest                                                  |
| `mcp.json`                   | Lemongraph MCP server at `https://api.lemongraph.dev/mcp`, Streamable HTTP |
| `skills/lemongraph/SKILL.md` | Everyday rules for reading Today, opening an action item and reporting back |

Every tool call goes to Lemongraph's hosted server, which returns Today, action item context and your agent inbox. Tool schemas come from that server at runtime. Some tools write: they claim, update, complete or assign action items and `approve` can start work outside Lemongraph, including email. The package has no code, dependencies or telemetry.

## Docs

- Setup guide: https://www.lemongraph.dev/docs/mcp
- Tool reference and sample JSON responses: https://www.lemongraph.dev/docs/mcp/reference ([Markdown](https://www.lemongraph.dev/mcp.md))
- OAuth and webhook setup for agents: https://www.lemongraph.dev/agents.md
- Everyday agent rules: https://www.lemongraph.dev/skill.md
- Glama directory listing: https://glama.ai/mcp/connectors/dev.lemongraph/lemongraph

## License

MIT
