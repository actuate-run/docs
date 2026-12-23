---
title: Let an agent build actuators
description: Connect Claude or another MCP client to the Actuate builder. It writes an actuator from a conversation and proposes it, and nothing runs until you review and approve it in the dashboard.
---

The builder is an MCP server for agents that write actuators. You say what you need, the agent writes the code and proposes a deploy, and you approve it in the dashboard. You need no Node.js and no terminal.

The agent can't deploy. An agent that could would also be able to remove its own limits and approval steps, so its sign-in only ever gets as far as a proposal.

## Connect it

Add this URL to your MCP client and sign in when it asks:

```text
https://api.actuate.run/build/mcp
```

In Claude, on the web or in the desktop app, add it as a custom connector. In Claude Code:

```bash
claude mcp add --transport http actuate-builder https://api.actuate.run/build/mcp
```

Then run `/mcp` in Claude Code, pick `actuate-builder` and choose **Authenticate**. The sign-in page says what you are allowing: the agent can read your actuators' names, descriptions and source code, and propose deploys. It can't approve anything, start or read runs, change settings, or see your tables, secrets and tokens.

This connection is separate from [the one that runs your tools](/docs/guides/connect-your-agent/). Neither works in place of the other, so in the end you connect two things: the builder, and what it built. Claude's free plan allows one custom connector at a time. There, swap the builder for your tools once they are deployed, or use a paid Claude plan or Claude Code (which needs a paid plan or a Console account). Revoke it under API tokens in Settings, where it is marked **builder**.

## Ask for something

> Make me a tool that creates discount codes. Up to 20% off is fine, anything more needs my approval.

The agent reads a short guide, writes the file, checks it, and sends it to you with a link such as `https://app.actuate.run/deploys/dep_...`. Proposals also show on the dashboard's Actuators page.

## Review it

The page shows:

- **What the agent says it does.** The agent wrote this. The rest of the page is what the code really does.
- **What it can do** outside its own database: the providers it uses, each host it can call, and its schedule. For a new version, what it can newly reach is marked.
- **Its approval steps.** If a new version has fewer than the live one, the page says so in red.
- **The code**, as a diff when the live version was also built here. Versions deployed with the CLI have no source to compare with.

**Approve and deploy** (for a new version, **Approve and replace** with the live version's number) makes it live. **Reject** tells the agent no, and it can read your note, so say what to change. Proposals expire after 7 days, and a newer one for the same actuator replaces the one that was waiting.

What you approve is what runs. Actuate compiles the bundle from the source on the page, and refuses the approval if the actuator changed after you opened it, or if the code no longer describes itself as it did when you reviewed it. Code with invisible or text-direction characters, which can make it read differently from how it runs, is refused before it reaches you.

:::caution[Read before you approve]
The checks catch replay mistakes and disguised text. They don't judge intent. Read the code as you would a pull request from someone you don't know, above all when it handles money, messages customers or calls a new host.
:::

If the actuator needs a provider you haven't set up, or a plan you aren't on (payments and LLMs need Maker), the page says so, and you can approve once that is sorted. Values for its configuration, including secrets, are yours to fill in afterwards, on the actuator's Config tab.

## Limits

- One file of at most 60,000 characters that imports only `@actuate/sdk`. For npm packages, use [the CLI](/docs/getting-started/quickstart/).
- Types aren't checked and tests don't run. When the agent has a terminal, the CLI is the better way: `npx actuate check`, `npx actuate test`, then `npx actuate deploy`. That last command deploys at once, without this review, with whatever account the CLI is signed in to.
- At most 20 proposals can wait at a time.
- A proposal and its approval each count as a deploy against your plan's [deploy budget](/docs/reference/limits/#deploy-budget).

## The tools

| Tool | What it does |
| --- | --- |
| `actuate_guide` | How to write an actuator, with an example |
| `actuate_list_actuators` | Your actuators: name, description, version, status |
| `actuate_get_source` | The source of a version built here |
| `actuate_check` | Syntax, replay safety and the rules above, by line |
| `actuate_propose_deploy` | Sends the source and a summary to you, and returns the review link |
| `actuate_get_deploy` | What you decided, your note, and the MCP URL once it is live |
