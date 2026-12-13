# Lift

AI agents that run your online store, in Claude. Connect your Lift account and Claude can read the tools your store runs on with your own access, read-only.

## Install

In Claude Code:

```
/plugin install lift --marketplace brideo/lift-plugin
```

In Claude Desktop, Cowork or claude.ai, add the marketplace `brideo/lift-plugin` under **Customize › Plugins** and install **Lift**.

## Skills

| Command | What it does |
| --- | --- |
| `/lift:onboard` | Checks the connector, shows what's connected and walks you through connecting the rest, then gives a first look at the store. |
| `/lift:daily-brief` | A brief on the store from everything connected: what broke, what came in, what changed and what to do today, as a report you can keep. |
| `/lift:ask-lift` | Answers a question about the store from your connected tools, saying where each answer came from. |

You don't have to type the commands: say "set up Lift", "how is the store doing?" or ask a question about the store, and Claude picks the right skill.

## The connector

The plugin's connector is Lift's MCP server at `https://lift-dev.upturnstudio.com.au/mcp`. It signs in with your Lift account (OAuth), and gives Claude three tools:

- `list_integrations`: what Lift can connect and what you've connected.
- `list_integration_tools`: the read-only tools of your connected services.
- `call_integration_tool`: run one of them.

Connect services on your [Lift dashboard](https://lift-dev.upturnstudio.com.au/dashboard). Lift never asks for a token in chat.
