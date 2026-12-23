---
title: Templates
description: Start from a first-party actuator template. There are agent tools such as refunds, approvals and escalations, and automations such as deposit reminders and daily reports.
---

First-party templates are in a public repository, [github.com/actuate-run/templates](https://github.com/actuate-run/templates). Each template is one folder with an `actuator.ts`, a `README.md` and a `.env.example`.

Start a project from one by name:

```bash
npm create actuate my-bot -- --template deposit-reminder
# or, in a project where @actuate/cli is already installed
npx actuate init my-bot --template deposit-reminder
```

With `npm create`, put `--` before `--template`. Without it, npm keeps the flag for itself and the template name never reaches `create-actuate`.

This downloads the template's files into `my-bot/` and adds the usual `package.json`, `tsconfig.json` and `.gitignore`. Then run `npm install` and `npx actuate dev`, as in the [Quickstart](/docs/getting-started/quickstart/). Use `--ref <branch-or-tag>` with either command to pin a version of the templates repository.

Most templates ship an `actuate.config.json` with example values (an approver's chat ID, a support address). Replace them before you deploy. Locally, messages to those addresses only appear in the terminal.

## Agent tools

These are small tools an AI agent calls over MCP. The model decides *what* should happen; the actuator decides *how*, with caps, approvals and an audit row the model cannot change. See [Deterministic agent tools](/docs/guides/agent-tools/) for the pattern.

| Template | What it does | Uses |
| --- | --- | --- |
| `refund-order` | Refunds an order once per order, with the amount capped in code, manager approval above a threshold, and an audit row | `waitForApproval` |
| `approve-deploy` | A person approves a commit, then the actuator starts your GitHub deploy workflow. The agent never holds the token | `waitForApproval`, `http` |
| `approve-message` | A person approves, edits or rejects the agent's draft before anything is sent | `waitForApproval` |
| `fix-record` | Changes one allowed field on one Supabase row after a person sees the old and new value. The agent never holds the database key | `waitForApproval`, `http` |
| `pack-when-paid` | Holds a bank-transfer order until the boss confirms the money is in the account, then tells the packers. Its README has a Google Form that starts it | `waitForApproval` |
| `escalate-to-human` | Opens a ticket, asks a person, and returns their answer or a clear timeout | `waitForInput` |
| `lead-intake` | Saves a lead, follows up on day 1 and day 3, stops when they reply | `waitForEvent` |
| `schedule-follow-up` | Sends a message at a validated future time unless the customer replies first | `waitForEvent({ until })` |
| `order-status` | Looks up an order, read-only, in the actuator's own SQLite, scoped to the customer's email | `ctx.db` |

## Automations

These are actuators that webhooks and cron schedules start.

| Template | What it does | Capabilities |
| --- | --- | --- |
| `deposit-reminder` | Holds a booking, sends a deposit payment link, reminds if unpaid, confirms on payment. [Your first actuator](/docs/getting-started/first-actuator/) builds a similar bot step by step | payment, messaging |
| `support-escalation` | Triages support messages with an LLM, and caps refunds in code, with an approval gate above a threshold | llm, messaging, payment |
| `payment-reconciler` | Records each payment webhook once in SQLite, however often it is sent, and flags amounts that don't match | messaging (optional) |
| `github-release-telegram` | Posts a Telegram message when a GitHub release is published | messaging |
| `daily-report` | Collects events during the day and sends a morning summary on a cron | messaging |
| `find-missing-orders` | Finds WooCommerce orders that never reached Airtable every morning, and adds them after a person says yes | http |

`approve-deploy`, `escalate-to-human`, `fix-record`, `pack-when-paid` and `find-missing-orders` deploy on the free Sandbox plan with nothing to set up: approvals and questions go to your account's email. The last three start with made-up data or no packing group, so you can try them before you connect anything. `order-status` and `payment-reconciler` need no provider either (`payment-reconciler` sends its alerts once you add one). The other templates that declare only `messaging` deploy there too, with a Telegram bot or a [custom webhook](/docs/guides/custom-webhook/) as the messaging provider and up to 50 messages a day: `github-release-telegram`, `daily-report`, `approve-message`, `schedule-follow-up` and `lead-intake`. `lead-intake` emails the lead, so it needs an email provider (Resend, on Maker) or a custom webhook that sends the email. On the Sandbox, a run waits at most 7 days, so a `schedule-follow-up` send time further ahead fails the run when its wait starts; set its `maxDaysAhead` to 7 there. `deposit-reminder`, `refund-order` and `support-escalation` declare `payment` (and `support-escalation` also `llm`), so deploying them needs Maker. All of them run under `actuate dev` with no Actuate account; `support-escalation` also needs an LLM key of yours in `.dev.vars`.

Read each template's README for the configuration and credentials it needs. `.env.example` lists the variables.

## Contributing a template

Templates are ordinary actuators. A good one:

- passes `actuate check` with no errors;
- has a default for every `ConfigSchema` field, or an example value in `actuate.config.json`, so it runs under `actuate dev` as is;
- keeps credentials out of the code and lists them in `.env.example`;
- explains in its README what it does, what it needs, and how to test it locally.

Open a pull request against [actuate-run/templates](https://github.com/actuate-run/templates) with a new folder named in lowercase with hyphens.
