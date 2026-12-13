---
name: ask-lift
description: "Answer a question about the owner's store from the services connected in Lift (code, hosting, errors, payments, accounts, docs, website builder), reading them with the owner's own access and saying which service each answer came from. Use when the owner types /lift:ask-lift or asks something only their own tools can answer, such as \"what errors is the site throwing\", \"did the last deploy go out\", \"how much did we take yesterday\", \"which invoices are overdue\" or \"what's open in Jira\"."
argument-hint: "[question]"
---

# Ask Lift

Answer the owner's question about their store from the services they connected in Lift, with their own access, read-only.

## Workflow

1. **Find the right service.** Call `list_integrations`. Work out which connected services can answer the question (errors → Sentry, New Relic or Nightwatch; deploys → Vercel, Laravel Cloud or GitHub; money → Stripe or Xero; tasks and docs → Jira or Notion; the site itself → its website builder). If the service that could answer isn't connected, say which one would and give the `dashboard_url`. Don't ask for a token.

2. **Find the right tool.** Call `list_integration_tools` with `service` set to narrow the list. Pick the tool whose description fits, and read its `input_schema`.

3. **Ask it.** Call `call_integration_tool` with the tool's `name` and `arguments`. Start narrow (a date range, a project, a status) and widen only if the answer is empty. If a call fails, try once more with simpler arguments, then say the service didn't answer.

4. **Answer.** Lead with the direct answer in a sentence, then the detail that supports it. Name the service behind each fact. When the answer is a table, trend or comparison the owner may want to keep, and you can make artifacts, make one.

## Rules

- Lift only reads. If the question is really a request to change something, say what you'd change and where, and that Lift can't make the change yet.
- Never ask for, repeat or store a token, key or password.
- If two services disagree, show both and say which you'd trust and why.
