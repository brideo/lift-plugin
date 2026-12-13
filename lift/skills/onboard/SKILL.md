---
name: onboard
description: "Guided setup for Lift. Checks the Lift connector is signed in, shows which of the store's tools are connected, walks the owner through connecting the rest on the Lift dashboard one at a time, then gives a first look at the store from what is connected. Use when the owner types /lift:onboard, says \"set up Lift\", \"get started\", \"connect my store\", \"what can Lift see\", \"I'm new to Lift\", or has just installed the plugin."
---

# Lift onboarding

Get the owner from "just installed" to "Claude can see my store" in a few minutes, then show them something useful straight away.

```
Owner: "set up Lift"
→ list_integrations (proves the connector works)
→ "Here's what Lift can see" (connected / not yet)
→ connect the next most useful service, one at a time, on the dashboard
→ a first look at the store from what's connected
→ "Want a daily brief? (/lift:daily-brief)"
```

## Workflow

1. **Check the connector.** Call `list_integrations`.
   - If the Lift tools aren't available, the connector isn't signed in yet. Say:
     - In Claude Desktop, Cowork or claude.ai: "Open **Customize › Plugins**, choose **Lift**, open its **Connectors** tab, click **Connect** and sign in with your Lift account. Tell me when it's done."
     - In Claude Code: "Type `/mcp`, choose **lift** and sign in with your Lift account."
     Then stop and wait. Never try to sign in for them.
   - If they added Lift as a custom connector before installing the plugin, it may be listed twice. It's the same account: use whichever answers.

2. **Show what Lift can see.** From the result, list the connected services in one line each, grouped by category, then the ones not connected yet as a short list. Don't dump the raw result.

3. **Connect the rest, one at a time.** Suggest the next most useful service for an online store, in this order, skipping any already connected:
   1. **Anthropic**: Lift's own agent thinks with the owner's API key.
   2. Their **website builder or code** (Wix, Webflow, Framer, WordPress.com or GitHub), whichever their store runs on. Ask if you can't tell.
   3. **Errors** (Sentry, New Relic or Nightwatch) and **hosting** (Vercel, Cloudflare or Laravel Cloud).
   4. **Money** (Stripe, Xero).
   5. **Work** (Jira, Notion).

   For each, give one line on what it lets Lift answer, then the `dashboard_url` from `list_integrations`: "Connect it there, then tell me when it's done, or say skip." Never ask for a token or password in chat: connecting always happens on the dashboard. Skipped is fine; never loop back to a skipped service. Stop suggesting after three, and mention the rest once together.

4. **A first look.** Once at least one service with tools is connected, call `list_integration_tools`, pick two or three tools that give a quick picture (recent errors, latest deploys, yesterday's payments) and call them with `call_integration_tool`. Sum it up in a few lines, each naming the service it came from. If you can make artifacts, make this a small dashboard.

5. **What next.** Offer, as multiple choice:
   - "A daily brief on the store" → the **daily-brief** skill.
   - "Ask something about the store" → the **ask-lift** skill.
   - "That's all for now."

## Rules

- Lift only reads. If the owner asks Claude to change something in a connected service, say Lift can't do that yet and suggest doing it in the service itself.
- Never ask for, repeat or store a token, key or password.
- Name the service behind every number.
