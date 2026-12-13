---
name: daily-brief
description: "A day-to-day brief on the owner's online store from every service connected in Lift: what broke (errors, failed deploys), what came in (payments, refunds, invoices), what changed, and the few things worth doing today, as an artifact they can keep and share. Use when the owner types /lift:daily-brief or asks \"how is the store doing\", \"what happened overnight\", \"morning report\", \"store health\", \"anything I should know about today\" or \"make me a dashboard of the store\"."
argument-hint: "[today | this week | a date]"
---

# Lift daily brief

A short, skimmable brief on the owner's store from every service connected in Lift. It answers four questions: what broke, what came in, what changed, and what's worth doing today.

## Workflow

1. **Work out the period.** Default to the last 24 hours. If the owner passed one (`/lift:daily-brief this week`, a date), use that, and compare with the period before where a service gives you both.

2. **See what's connected.** Call `list_integrations`, then `list_integration_tools`. If no service with tools is connected, say so in one line, give the `dashboard_url` and suggest `/lift:onboard`. Stop there.

3. **Gather, one service at a time.** For each connected service, call the read-only tools that answer the brief's questions for the period. Typical picks:
   - **Errors** (Sentry, New Relic, Nightwatch): new and rising issues, how many users they hit.
   - **Hosting and code** (Vercel, Laravel Cloud, Cloudflare, GitHub): deploys and whether they succeeded, open pull requests, traffic or cache changes.
   - **Money** (Stripe, Xero): payments, refunds, disputes, failed payments, overdue invoices.
   - **Website** (Wix, Webflow, Framer, WordPress.com): pages or products changed, stats where offered.
   - **Work** (Jira, Notion): what's due or blocked.
   Read each tool's `input_schema` and pass only arguments it asks for. If a call fails, note "couldn't reach <service>" and carry on.

4. **Write the brief.** Lead with a one-line verdict ("Quiet night: one new error, takings up 12%"). Then up to four short sections, skipping any with nothing in them:
   - **Needs attention**: what broke or is at risk, most serious first.
   - **Money**: what came in and went out against the previous period.
   - **Changes**: deploys, content and settings that changed.
   - **Today**: at most three things worth doing, each with why and where.
   Every number names its service. Don't pad: a quiet day is a short brief.

5. **Make it something they can keep.** If you can make artifacts, build the brief as a one-page dashboard: the verdict at the top, a few stat tiles (errors, takings, deploys), then the sections. Otherwise write it as Markdown.

6. **Offer a follow-up.** Ask whether they want to dig into any item (the **ask-lift** skill) or have this brief every morning, if their Claude can schedule tasks.

## Rules

- Lift only reads. Suggest changes; never claim to have made one.
- Never ask for or repeat a token, key or password.
- Don't guess numbers a service didn't give you.
