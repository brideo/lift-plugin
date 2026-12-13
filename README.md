<p align="center">
  <img src="lift/.claude-plugin/icon.png" alt="Lift" width="96" height="96">
</p>

<h1 align="center">Lift for Claude</h1>

<p align="center">
  The Claude plugin for <a href="https://lift-dev.upturnstudio.com.au">Lift</a>: AI agents that run your online store.
</p>

---

[Lift](https://lift-dev.upturnstudio.com.au) connects the tools your store runs on (code, hosting, errors, payments, accounts, docs and your website builder) and reads them with your own access. This plugin brings Lift into Claude, so Claude can check on the store, answer questions from those tools and turn what it finds into reports and dashboards you can keep and share.

Lift only reads. It never changes anything in the services you connect.

## Set up

### Claude Desktop, Cowork or claude.ai

1. Open **Customize › Plugins**, click **Add**, then **Add marketplace**, and paste:
   ```
   brideo/lift-plugin
   ```
2. Install **Lift**.
3. Open the plugin's **Connectors** tab, click **Connect** and sign in with your [Lift account](https://lift-dev.upturnstudio.com.au/login).
4. In a new chat, say **"set up Lift"**.

### Claude Code

```
/plugin install lift --marketplace brideo/lift-plugin
```

On Claude Code older than 2.1.275, add the marketplace first: `/plugin marketplace add brideo/lift-plugin`, then `/plugin install lift@lift`.

Then type `/mcp`, choose **lift**, sign in with your Lift account, and type `/lift:onboard`.

### Just the connector

To use Lift without the skills, add it as a custom connector instead:

- **Claude Desktop or claude.ai:** **Settings › Connectors › Add custom connector**, with the URL `https://lift-dev.upturnstudio.com.au/mcp`.
- **Claude Code:** `claude mcp add --transport http lift https://lift-dev.upturnstudio.com.au/mcp`

## What's inside

See the [plugin's README](lift/README.md) for its skills.

---

This repository is generated from the Lift app. Changes made here by hand are overwritten on the next release.
