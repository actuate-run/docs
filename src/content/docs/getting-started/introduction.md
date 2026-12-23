---
title: Introduction
description: What an actuator is, and why Actuate exists.
---

Actuate is a hosted runtime for small, stateful TypeScript scripts. Each script is an **actuator**. An actuator is one TypeScript file, and it gets:

- a durable step engine, whose finished steps never run again, survive restarts and can be retried safely;
- free sleeps and waits, so a run can pause for three days or until a webhook arrives, with no process running and nothing billed;
- its own SQLite database, queried with parameterised SQL;
- a hosted MCP endpoint and OpenAPI document, so an AI agent can call it as a strict, schema-validated tool.

You deploy it with `actuate deploy`. There is no proprietary workflow format. The file is standard TypeScript, it diffs in Git, and it runs in a V8 isolate.

```ts title="actuator.ts"
import { defineActuator, z } from "@actuate/sdk";

export default defineActuator({
  name: "hello",
  description: "Greets someone, waits a day, then follows up.",
  input: z.object({ name: z.string() }),
  async run(ctx, input) {
    await ctx.step.do("greet", () => ctx.log.info(`Hello, ${input.name}!`));
    await ctx.step.sleep("1 day"); // hibernates: no memory, no cost
    await ctx.step.do("follow-up", () => ctx.log.info(`Still there, ${input.name}?`));
  },
});
```

## The problem

Writing a 150-line script is now close to free. Running twenty of them reliably for a year is not. A booking bot, an invoice reconciler or a webhook handler needs state, retries, a 48-hour wait and a database, and the usual places to run one each have a cost:

- **A VPS or container per script.** It means idle RAM, OS patching, and a monthly bill whether the script runs or not. A three-day wait between two steps means a process or cron job that has to survive restarts.
- **A no-code workflow tool.** The logic lives in proprietary JSON that diffs badly in Git, and relational queries and custom code are painful.
- **Letting an LLM agent run the process itself.** Models are good at understanding intent and bad at deterministic multi-step execution. An agent running a payment follow-up loop risks hallucinated parameters, double charges and leaked keys.

With Actuate, a single TypeScript file is the whole deployment. The platform handles state and retries, the script sleeps for free, and an agent can call it as a tool whose arguments the platform validates before any code runs.

## What it is good at

Three patterns come up often:

- **Things that must not happen twice.** Examples are charging, refunding, posting and inserting. [`ctx.step.do`](/docs/concepts/steps-and-replay/) makes a retry safe without you writing an idempotency table.
- **Things that wait.** A run waits hours or days between two steps. [`sleep` and `waitForEvent`](/docs/concepts/sleeping-and-waiting/) cost nothing while waiting, so a 14-day drip is as cheap as a one-shot webhook.
- **Things that need a person.** Examples are money above a threshold and a message to a customer. [`waitForApproval`](/docs/concepts/approvals/) pauses the run until someone clicks a signed link.

For agent builders, this combination is what matters. The model decides *that* a refund is warranted, and an actuator decides *how* it happens. See [Deterministic agent tools](/docs/guides/agent-tools/).

## Hosted and open source

The SDK (`@actuate/sdk`), the step engine (`@actuate/runtime`), the CLI (`@actuate/cli`) and the starter (`create-actuate`) are open source in [github.com/actuate-run/actuate](https://github.com/actuate-run/actuate). `actuate dev` runs the same engine on your machine, and you can [self-host an actuator on workerd](/docs/guides/self-hosting/). The hosted platform adds multi-tenancy, the MCP endpoint with OAuth sign-in for MCP clients, the dashboard, managed providers and quotas, [alerts](/docs/guides/alerts/), [version pinning, retry and rollback](/docs/guides/retry-and-rollback/), and [per-agent analytics and limits](/docs/concepts/agents/). You sign in to it with Google, GitHub or your email address. The CLI uses a full API token, agents use run-only tokens or sign in through their MCP client, and billing goes through Stripe.

## Next

- [Quickstart](/docs/getting-started/quickstart/)
- [Your first actuator](/docs/getting-started/first-actuator/)
