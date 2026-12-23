---
title: Deterministic agent tools
description: Let the model decide that something should happen, and let an actuator decide how it happens.
---

Language models are good at understanding intent and bad at deterministic, multi-step execution. An agent that runs a refund itself (looks up the order, works out the amount, calls the payment API, records it) can hallucinate a parameter, call the API twice on a retry, or be talked into skipping a check.

The fix is to split the job. The model decides *that* something should happen, and an actuator decides *how* it happens.

The model decides that a customer deserves a refund. An actuator, exposed to the model as an [MCP tool](/docs/concepts/mcp-and-openapi/), carries it out with the amount cap, the approval gate and the audit row enforced in code the model cannot change.

## What the actuator gives you

| Risk with an agent acting directly | What the actuator enforces |
| --- | --- |
| Hallucinated or malformed arguments | The InputSchema is the tool's argument schema, and the gateway rejects bad arguments before any code runs |
| Acting twice when the agent or network retries | A retried tool call with the same [idempotency key](/docs/concepts/mcp-and-openapi/#idempotent-receipts), or with the same values in the actuator's [key fields](/docs/concepts/mcp-and-openapi/#key-fields), returns the first run's receipt; a finished `ctx.step.do` never runs again |
| Exceeding a limit | Caps live in `config` and in code, not in a prompt. On the platform you can also cap how often each agent may run a tool, with [agent limits](/docs/concepts/agents/#limits) |
| Acting without sign-off | `ctx.step.waitForApproval` pauses until a person clicks |
| No record of what happened | Every run has a step journal, and you write audit rows to SQLite |
| Leaked keys | Credentials stay in providers; the model never sees them |

## Example: a refund tool

```ts title="actuator.ts"
import { defineActuator, z } from "@actuate/sdk";

export const ConfigSchema = z.object({
  maxRefundRM: z.number().default(500),
  approvalAboveRM: z.number().default(100),
  managerChatId: z.string().default("123456789"),
});

export const InputSchema = z.object({
  orderId: z.string().describe("The order to refund, e.g. ORD-1042"),
  amount: z.number().positive().describe("Refund amount in RM"),
  reason: z.enum(["damaged", "late", "wrong_item", "other"]).describe("Why the customer is owed a refund"),
});

export default defineActuator({
  name: "refund_order",
  description:
    "Refund part or all of a paid order. Refunds above the approval threshold wait for a manager. " +
    "Returns the outcome. Safe to retry.",
  config: ConfigSchema,
  input: InputSchema,
  // A retried call for the same order returns the first call's run, even without a key.
  idempotencyKey: ["orderId"],
  output: z.object({
    status: z.enum(["REFUNDED", "REJECTED", "NOT_FOUND", "OVER_LIMIT"]),
    refundId: z.string().optional(),
  }),
  capabilities: ["payment", "messaging"],
  async run(ctx, input, config) {
    await ctx.db.migrate([
      "CREATE TABLE orders (id TEXT PRIMARY KEY, bill_id TEXT NOT NULL, amount REAL NOT NULL)",
      "CREATE TABLE refunds (run_id TEXT PRIMARY KEY, order_id TEXT, amount REAL, reason TEXT, status TEXT, refund_id TEXT)",
    ]);

    // Hard cap, in code.
    if (input.amount > config.maxRefundRM) return { status: "OVER_LIMIT" as const };

    // The order and the paid amount come from your data, not from the model. Fill `orders` from your shop's webhook,
    // as the order-status template does, or look the order up in your own API here.
    const order = await ctx.step.do("load-order", () =>
      ctx.db.first<{ bill_id: string; amount: number }>("SELECT bill_id, amount FROM orders WHERE id = ?", [input.orderId]),
    );
    if (!order || input.amount > order.amount) return { status: "NOT_FOUND" as const };

    // A person signs off on large refunds.
    if (input.amount > config.approvalAboveRM) {
      const decision = await ctx.step.waitForApproval("manager-ok", {
        message: `Refund RM${input.amount} on ${input.orderId} (${input.reason})?`,
        notify: config.managerChatId,
        timeout: "1 day",
      });
      if (!decision?.approved) {
        await ctx.step.do("audit-rejected", () =>
          ctx.db.sql`INSERT INTO refunds VALUES (${ctx.runId}, ${input.orderId}, ${input.amount}, ${input.reason}, 'REJECTED', ${null})`,
        );
        return { status: "REJECTED" as const };
      }
    }

    // A finished step never runs again. If this one is cut off after the refund went through, it does run again: the key
    // lets Stripe see a repeat for a day, also when you retry the failed run yourself.
    const refund = await ctx.step.do("refund", async () => {
      const r = await ctx.payment.refund({ billId: order.bill_id, amount: input.amount, reason: input.reason, idempotencyKey: `refund:${input.orderId}` });
      if (r.status === "failed") throw new Error(`Refund ${r.id} failed at the payment provider.`);
      return r;
    });

    await ctx.step.do("audit-refunded", () =>
      ctx.db.sql`INSERT INTO refunds VALUES (${ctx.runId}, ${input.orderId}, ${input.amount}, ${input.reason}, 'REFUNDED', ${refund.id})`,
    );
    return { status: "REFUNDED" as const, refundId: refund.id };
  },
});
```

What the model can and cannot do with this tool:

- It can choose the order, the amount and one of four reasons. The schema rejects anything else before the actuator wakes.
- It cannot refund more than the order's paid amount or `maxRefundRM`, because those checks are in code.
- It cannot skip the approval. Above the threshold the run waits for a manager, and a timeout counts as a rejection.
- It cannot refund twice for one retried call. A retry for the same order gets the first run's receipt, with or without a `_meta` idempotency key, and once the `refund` step has finished it never runs again. If it is cut off after the refund went through, it can run again: Stripe skips the repeat for a day because of the key, but Chip takes no key, so check there before you retry a failed run. Some calls still start a second run for the same order. See [one action per order](#one-action-per-order).
- Every refund and every rejection leaves a row in `refunds` that you can browse and export. Calls refused before that (`OVER_LIMIT`, `NOT_FOUND`) show only in the run's record.

On a payment provider without refunds (Billplz or ToyyibPay), `ctx.payment.refund` throws and the run fails, so use this tool with Stripe or Chip.

## Errors an agent can act on

The example returns `NOT_FOUND`, `OVER_LIMIT` and `REJECTED` as outcomes, in the output. Do the same for anything that is an answer rather than a failure: the agent gets a typed result, and the run is `COMPLETED`. A failed run shows as failed and, on the hosted platform, [alerts](/docs/guides/alerts/) you.

When the run really can't do what was asked, and the agent should know why, throw [`ToolError`](/docs/reference/sdk/#toolerror) with a code it can branch on:

```ts
import { ToolError } from "@actuate/sdk";

const bill = await ctx.step.do("check-bill", () => ctx.payment.getBill(order.bill_id));
if (bill.status !== "paid") {
  throw new ToolError("NOT_PAID", `Order ${input.orderId} has nothing to refund: its bill is ${bill.status}.`, {
    details: { billStatus: bill.status },
  });
}
```

- The run fails, and its error carries `code`, `retryable` and `details` next to the message.
- Set `retryable: true` only when the same call may work later with nobody changing anything, for example when a downstream service is busy. It defaults to `false`, which tells the agent not to loop on the call.
- Thrown inside a step, it fails the step at once, without the step's retries.
- Codes are yours, such as `CARD_DECLINED`. Say in the tool's `description` which codes it can return and what the agent should do about each.

The code reaches callers of a self-hosted runtime's [run API](/docs/reference/runtime-http/#the-run-record) (`error.code`) and shows in `actuate run` and `actuate logs`. Hosted MCP tool errors carry it as `tool.code`, beside the platform's own `RUN_FAILED` (see [tool errors](/docs/guides/connect-your-agent/#tool-errors)).

## One action per order

An idempotency key only helps when the client sends one. Many chat clients don't, and a stateless (2026-07-28) MCP client then starts a new run for every retry. Each run has its own run ID, so the provider idempotency keys Actuate derives differ too. Two runs for the same order can both refund unless something stops the second one.

Key fields fix the common case. With `idempotencyKey: ["orderId"]`, as in the example above, a call without a key for an order that already has a run returns that run, while it is running or waiting and for 24 hours after it completed. A run that failed or was cancelled doesn't count, so a later call can try the order again. See [key fields](/docs/concepts/mcp-and-openapi/#key-fields) for the rules.

Some runs for the same order still overlap, and the key can't stop them:

- calls that send their own keys, because a key the caller sends replaces the key fields (two different keys for one order start two runs);
- runs you start yourself from the dashboard or with `actuate run`, and webhooks, which never use the key fields;
- a call for an order whose run completed more than 24 hours ago.

So keep a guard in your code too. Claim the thing you act on before the first wait, in a step that does only database work:

```ts
const claim = await ctx.step.do("claim-order", async ({ now }) => {
  const done = await ctx.db.first("SELECT 1 FROM refunds WHERE order_id = ? AND status = 'REFUNDED'", [orderId]);
  if (done) return "refunded";
  const busy = await ctx.db.first(
    "SELECT 1 FROM refunds WHERE order_id = ? AND status = 'PENDING' AND run_id != ? AND at > ?",
    [orderId, ctx.runId, now - staleAfter],
  );
  if (busy) return "busy";
  ctx.db.commitWithStep([ctx.db.statement`INSERT INTO refunds (order_id, run_id, amount, status, at) VALUES (${orderId}, ${ctx.runId}, ${amount}, 'PENDING', ${now})`]);
  return "claimed";
});
```

In the example above, this needs an `at INTEGER` column in `refunds`, and the run must update its claimed row at the end (`UPDATE refunds SET status = ... WHERE run_id = ...`) instead of inserting a second one.

Because the step makes no network calls, no other run can claim the same order between the check and the insert. A second call then returns at once instead of waiting for its own approval. Turn the claim into the outcome when the run ends (refunded, declined, or failed so the order can be tried again), and treat a claim older than your longest wait as stale, so a run cancelled while it waited doesn't block the order forever. The [`refund-order` template](/docs/guides/templates/) does all of this.

A checking step placed before an approval wait is not enough on its own, because both runs pass it before either one pays.

To try an order again while its earlier run still matches, send a new key, as `_meta["run.actuate/idempotencyKey"]` over MCP or the `Idempotency-Key` header over HTTP. The call then starts a new run. The claim step decides whether it may act, so an order that was already refunded stays refunded.

On the hosted platform, a key in `_meta` deduplicates for as long as the platform keeps the run it started, which is 7 days on Sandbox, 30 on Maker and 90 on Agency. A run still waiting is never deleted.

## Let the caller preview

Actuate can't dry-run a tool for you, because it can't know what your code will do without running it. If a preview helps the model or the person approving, add it to your input:

```ts
input: z.object({
  orderId: z.string(),
  amount: z.number().positive().max(500),
  preview: z.boolean().default(false).describe("Return what would happen without refunding"),
}),
```

In `run`, compute the capped amount and whether approval is needed, and return that plan before the first side effect when `preview` is true. Say in the description that a preview call changes nothing.

## Designing tools for agents

- **One actuator, one job.** "Refund an order" is a good tool. "Manage orders" is not.
- **Write `description` for the model.** Say what it does, what it returns, and when not to call it. Use `.describe()` on every input field.
- **Push rules into the schema.** Use enums over free strings, `min`/`max` on numbers, and `regex` on phone numbers and IDs. Rules the schema cannot express go in `run` before the first side effect.
- **Look up, don't trust.** Take IDs from the model and load amounts, addresses and account details from your database or provider inside a step.
- **Return a small, typed result.** Set `output`, so the model gets a predictable shape and the run fails if your code returns something else.
- **Fail with a code.** For a real failure the agent can act on, throw a [`ToolError`](#errors-an-agent-can-act-on) rather than a bare `Error`.
- **Gate what is irreversible.** For money, messages to customers and deletions, put a `waitForApproval` in front, at least above a threshold.
- **Say when a tool can wait.** If a call may pause for a person or a payment, say so in the description so the model doesn't assume an immediate result.
