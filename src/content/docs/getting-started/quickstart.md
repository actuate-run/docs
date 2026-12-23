---
title: Quickstart
description: Create an actuator, run it locally, watch it sleep and wake, and deploy it.
---

You need Node.js 22.13 or later, and no account until you deploy.

## Try it in two minutes

This makes a tool that changes one field on a customer's record, after you say yes. It starts with a made-up customer, number 812, so there is nothing to set up.

```bash
npm create actuate my-bot -- --template fix-record
cd my-bot
npm install
npx actuate dev
```

The first `--` matters: without it, npm keeps `--template` for itself. In a second terminal, give the tool to Claude Code (or any MCP client on your computer that takes a URL):

```bash
claude mcp add --transport http fix_customer_record http://localhost:8787/mcp
```

Then ask: *Customer 812 paid by bank transfer, move them to pro.* Claude calls the tool, and is told that a person has to decide. The question appears in the `actuate dev` terminal, where the hosted platform would email it to you:

```text
Customer 812, plan:
free → pro

Paid by bank transfer

Approve: http://localhost:8787/approve?token=...
Reject: http://localhost:8787/approve?token=...
```

Open the first link and click **Approve**. You can stop `actuate dev` and start it again before you do: the run is still waiting. `npx actuate logs --local` lists the run, and `curl 'localhost:8787/tables/changes?format=csv'` shows what it changed, with the old value:

```text
run_id,customer,field,old,new,reason,note,at
run_01a2a38830c68a9c069411f49ac0,812,plan,free,pro,Paid by bank transfer,,1798039956916
```

To point it at your own Supabase table, see the README in the project. The rest of this page writes a smaller tool from the start and explains each part.

## 1. Create a project

Stop the first one if it is still running, then, in another folder:

```bash
npm create actuate hello-bot
cd hello-bot
npm install
```

This writes a `hello` starter:

```text
hello-bot/
├─ actuator.ts           your actuator
├─ actuator.test.ts      its tests, run by npx actuate test
├─ AGENTS.md             instructions for your coding agent
├─ actuate.config.json   operator configuration, {} to start
├─ package.json          @actuate/sdk, @actuate/cli, typescript, and the dev, test, check and deploy scripts
├─ tsconfig.json
└─ .gitignore
```

`actuator.ts` greets someone, sleeps, then follows up:

```ts title="actuator.ts"
import { defineActuator, z } from "@actuate/sdk";

export const ConfigSchema = z.object({
  greeting: z.string().default("Hello"),
  followUpAfter: z.enum(["10 seconds", "1 hour", "1 day"]).default("10 seconds"),
});

export const InputSchema = z.object({
  name: z.string().min(1).describe("Who to greet"),
});

export default defineActuator({
  name: "hello",
  description: "Greets someone, waits, then follows up. A starting point for your own actuator.",
  config: ConfigSchema,
  input: InputSchema,
  // For MCP clients: this tool adds a row and sends nothing outside, so it isn't destructive.
  hints: { destructive: false, openWorld: false },
  async run(ctx, input, config) {
    await ctx.db.migrate([
      "CREATE TABLE greetings (run_id TEXT PRIMARY KEY, name TEXT NOT NULL, greeted_at TEXT NOT NULL)",
    ]);

    const greetedAt = await ctx.step.do("greet", async () => {
      const at = new Date().toISOString();
      await ctx.db.sql`INSERT INTO greetings (run_id, name, greeted_at) VALUES (${ctx.runId}, ${input.name}, ${at})`;
      ctx.log.info(`${config.greeting}, ${input.name}!`);
      return at;
    });

    // The run hibernates here. Nothing runs, and nothing is billed, until it wakes.
    await ctx.step.sleep(config.followUpAfter);

    await ctx.step.do("follow-up", () => ctx.log.info(`Still there, ${input.name}?`));
    return { greetedAt };
  },
});
```

`deposit-reminder`, `refund-order` and `support-escalation` take payments, so deploying them needs the Maker plan. The other templates deploy on the free Sandbox, and all of them run locally without an account. See [Templates](/docs/guides/templates/).

## 2. Run it locally

```bash
npx actuate dev
```

`actuate dev` lints the file, bundles it, and runs it on a local `workerd` with a real SQLite-backed Durable Object at `http://localhost:8787`. It rebuilds when you save. It prints messages and payment links to the terminal instead of sending them. It also applies the hosted platform's [guards](/docs/reference/cli/#guards-in-actuate-dev) for your plan (the free Sandbox until you log in), so code that would fail once deployed fails here first. One exception: until you log in or pass `--plan`, the Sandbox is only assumed, so an actuator that takes payments or calls an LLM still runs locally. `actuate dev` warns at startup that the Sandbox would refuse to deploy it.

## 3. Start a run

In a second terminal:

```bash
npx actuate run '{"name":"Aina"}' --local
```

It prints where the run got to after its first pass:

```text
run_01a1a2e8442f42a93c45c688b5b1  WAITING  api  2026-11-03T19:34:53.231Z
  1 pass · 12 rows written · 12 rows read
  step  COMPLETED        greet
  step  SLEEPING         sleep#1  until 2026-11-03T19:35:03.244Z
  2026-11-03T19:34:53.238Z  info  Hello, Aina!

Next
  sleeps until 2026-11-03T19:35:03.244Z (step "sleep#1")

Logs: npx actuate logs run_01a1a2e8442f42a93c45c688b5b1 --local
```

`WAITING` means the run reached `ctx.step.sleep` and hibernated. The `dev` terminal shows `Hello, Aina!`. The second line is what the run has cost so far: one pass, and the rows it wrote and read in its SQLite database, journal included. Add `--json` for the run record, as the [runtime HTTP API](/docs/reference/runtime-http/#the-run-record) returns it.

Actuate validates the input before any code runs. Try `npx actuate run '{"name":""}' --local`:

```text
✗ 400: Invalid input
  name: Too small: expected string to have >=1 characters
```

## 4. Watch it wake

Ten seconds later the Durable Object alarm fires, `run` replays from the top, the `greet` step returns its stored result without running again, and execution continues past the sleep. The terminal shows `Still there, Aina?`.

```bash
npx actuate logs --local            # recent runs
npx actuate logs <runId> --local    # one run's steps and logs
```

```text
run_01a1a2e8442f42a93c45c688b5b1  COMPLETED  api  2026-11-03T19:34:53.231Z
  2 passes · 16 rows written · 20 rows read
  step  COMPLETED        greet
  step  COMPLETED        sleep#1
  step  COMPLETED        follow-up
  2026-11-03T19:34:53.238Z  info  Hello, Aina!
  2026-11-03T19:35:03.248Z  info  Still there, Aina?
  output {"greetedAt":"2026-11-03T19:34:53.237Z"}
```

Waking up cost a second pass and four more rows written. Rows and passes are what the [plan limits](/docs/reference/limits/#plans) count. For scale: the Sandbox's 250,000 rows written a month come to 250 for each of its 1,000 runs, and a run like this one uses well under 20. See [what a typical run costs](/docs/reference/limits/#what-a-typical-run-costs).

The row the run wrote is in its own database:

```bash
curl localhost:8787/tables/greetings
curl 'localhost:8787/tables/greetings?format=csv'
```

## 5. Give it to an agent

`actuate dev` serves the actuator as an MCP tool, with no account or token. In Claude Code, for example:

```bash
claude mcp add --transport http hello http://localhost:8787/mcp
```

Ask it to greet someone. The agent sees one tool, `hello`, with your `InputSchema` as its arguments. The call returns while the run sleeps, with a `runId`; the agent gets the result later from the second tool, `actuate_get_run`. Any MCP client on your machine that takes a URL works. Requires `@actuate/cli` 0.8 or later.

## 6. Test it

```bash
npx actuate test
```

```text
Platform guards: Sandbox plan (the default: not logged in), unless a test passes testActuator(actuator, { plan }). Pass --plan maker or agency, or run `npx actuate login`, to use your plan.
✔ greets, sleeps, then follows up (22.038606ms)
✔ refuses an empty name before any code runs (2.950972ms)
ℹ tests 2
ℹ pass 2
ℹ fail 0
```

`actuator.test.ts` runs the same run in-process, with a clock it moves itself, so the ten-second sleep takes no time:

```ts title="actuator.test.ts"
test("greets, sleeps, then follows up", async () => {
  const t = testActuator(actuator);
  const run = await t.start({ name: "Aina" });
  assert.equal(run.status, "WAITING"); // asleep until the follow-up

  await t.advance("10 seconds"); // the test clock: no real waiting
  assert.equal(t.run(run.runId).status, "COMPLETED");
  assert.deepEqual(t.rows("greetings").map((r) => r.name), ["Aina"]);
  // A budget: fails if a change makes this run cost more passes or rows.
  assert.deepEqual(t.usage(run.runId).passes, 2);
  assert.ok(t.usage(run.runId).rowsWritten <= 20);
});
```

See [unit tests with testActuator](/docs/guides/best-practices/#unit-tests-with-testactuator) for the rest of what a test can do.

## 7. Deploy

```bash
npx actuate login     # opens the dashboard: check the code and allow it
npx actuate deploy
```

`login` shows a code and opens the dashboard, where you sign in and allow it. That works over SSH too, because the page can be open on any computer. See [`actuate login`](/docs/reference/cli/#actuate-login) for using a token instead.

Before it uploads anything, `deploy` runs [`actuate check`](/docs/reference/cli/#actuate-check) and the platform's [deploy checks](/docs/reference/cli/#the-deploy-checks) for your plan, and stops on errors. Nothing is uploaded then, so no deploy is used; an upload the platform refuses would count against your [deploy budget](/docs/reference/limits/#deploy-budget). Then it bundles `actuator.ts`, sends `actuate.config.json` as the configuration, and prints the actuator's webhook, MCP, OpenAPI and dashboard URLs. To see what a deploy would send, and run the checks without deploying, use `npx actuate deploy --dry-run`. If something doesn't work, `npx actuate doctor` checks Node, the project, providers and your login.

The free Sandbox plan deploys this `hello` actuator as it is. It also deploys actuators that declare `messaging`, sent through a Telegram bot or a custom webhook, up to 50 messages a day. Actuators that declare `payment` or `llm` need the Maker plan; on Sandbox, the deploy checks stop them with `The Sandbox plan cannot use payment. Upgrade to Maker for payment providers.`

Start a run on the deployed actuator:

```bash
npx actuate run '{"name":"Aina"}'
npx actuate logs
```

## Next

- [Your first actuator](/docs/getting-started/first-actuator/) adds payments, events and reminders.
- [Steps and replay](/docs/concepts/steps-and-replay/) explains the one rule you need to know.
- [Write efficient actuators](/docs/guides/best-practices/) covers patterns that save limits, and how to test before you deploy.
