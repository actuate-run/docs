---
title: Connect your agent
description: Add a deployed actuator to Claude, ChatGPT, Cursor, Claude Code or your own agent as an MCP tool, by signing in or with an agent token.
---

Every deployed actuator is an MCP tool. So is one running under `actuate dev`, at `http://localhost:8787/mcp` with no account or token, which is the quickest way to try yours with an agent (see [MCP on the runtime](/docs/reference/runtime-http/#mcp)). This page is about the hosted endpoint. To have an agent write actuators rather than call them, see [Let an agent build actuators](/docs/guides/build-with-an-agent/).

The tool comes from the actuator. Its `name` is the tool name, its `description` is what the model reads, and its `InputSchema` is the argument schema. The gateway rejects arguments that don't fit the schema before any of your code runs.

There are two ways to connect a client:

- **Sign in.** Paste the MCP URL into a client that supports MCP sign-in (Claude, ChatGPT, Cursor, Claude Code and others) and approve it in your browser. There is no token to copy.
- **An agent token.** Create a token in the dashboard and send it as `Authorization: Bearer <token>`. Use this for clients that can't sign in, scripts and your own agents.

Both give the client the same access. It can start runs and read their results, and nothing else unless you [let it cancel](#cancel-a-run) the runs it started. The dashboard's **Connect** tab on each actuator shows the URL and these snippets with real values filled in.

## Pick an endpoint

| Endpoint | Tools |
| --- | --- |
| `https://run.actuate.run/a/<actuator-id>/mcp` | One actuator, plus the built-in tools |
| `https://run.actuate.run/mcp` | Every active actuator on your account, plus the built-in tools |

The built-in tools are `actuate_get_run` and `actuate_list_runs` on every endpoint, and `actuate_cancel_run` for a client [allowed to cancel](#cancel-a-run). The account-wide list leaves out paused actuators. A new or redeployed actuator shows up within about 30 seconds. See [tool list changes](/docs/concepts/mcp-and-openapi/#tool-list-changes).

## Sign in from your MCP client

Add the URL as a remote MCP server, with no token or header. When the client first connects, Actuate answers `401` with a pointer to its sign-in server, the client opens your browser, and you approve the connection on a page at `app.actuate.run` (sign in to the dashboard first if you aren't already).

### Claude

In Claude (on the web or in the desktop app), add a custom connector with the URL `https://run.actuate.run/mcp`, or one actuator's URL, and connect. Claude opens the Actuate sign-in page. Then turn the connector on in the chats where you want its tools. On plans that allow only one custom connector, use `https://run.actuate.run/mcp`, which has every active actuator on your account.

When a tool's run waits, Claude gets a [receipt](#the-receipt) and the chat moves on. The receipt says what the run waits for (a sleep, an event, your approval or your answer), in which step, and links the run's page in your dashboard, so Claude can tell you where to look. Nothing tells Claude when the run finishes. Ask it to check on the run later and it calls `actuate_get_run` with the `runId` from the receipt, which stays in the conversation. In a new chat, it can find the run again with [`actuate_list_runs`](#list-runs). Claude cannot approve or answer a run's question for you. Decide in the dashboard's approvals queue, or through the links your actuator sends (see [Approvals](/docs/concepts/approvals/)). To hear about runs that fail, or that finish after waiting, without asking, turn on [alerts](/docs/guides/alerts/).

### ChatGPT

In ChatGPT on the web, open **Plugins**, click the plus button, choose **Add custom MCP server**, enter the URL, choose OAuth and select **Create as a plugin**. OpenAI documents this for Business, Enterprise and Edu workspaces, where an admin may have to do it or allow it.

### Cursor

In `.cursor/mcp.json` (or the global `~/.cursor/mcp.json`), add the URL with no headers:

```json
{
  "mcpServers": {
    "actuate": { "url": "https://run.actuate.run/mcp" }
  }
}
```

Cursor shows that the server needs a login. Start it from the MCP settings to open the sign-in page.

### Claude Code

```bash
claude mcp add --transport http actuate https://run.actuate.run/mcp
```

Then run `/mcp` in Claude Code, pick `actuate` and choose **Authenticate**.

### The consent page

The page shows:

- **App** shows the name the client gave. For clients that publish a [client metadata document](/docs/reference/platform-api/#clients), it adds the website the name came from. The page marks a client that registered itself **unverified**, because Actuate can't confirm its name.
- **Sends you back to** shows where your browser goes after you decide, which is the client's website, a program on your computer (a `localhost` address) or an installed app's own link (for example `cursor://`). The page warns you about the last two.
- **Gets access to** shows every actuator in your account as tools, or the one tool, depending on the URL you pasted.

Click **Allow** only if you just started connecting that app. **Deny** sends the client an `access_denied` error. A sign-in request expires after 10 minutes and works once. If it has expired, start again from the client.

Only the account that owns the actuator can approve a per-actuator URL.

### What a connection can do

A connection is an agent token that the client manages for you:

- It can call the tools on the endpoint you approved, and `actuate_get_run` and `actuate_list_runs`, which show it only the runs it started. It can cancel the runs it started only if you [allow it](#cancel-a-run). It cannot approve or reject steps, answer questions, post events, deploy, change configuration, or read your tables, tokens or settings.
- It works only on the MCP endpoint it was approved for. A connection to `https://run.actuate.run/mcp` also works on each of your per-actuator `/a/<id>/mcp` URLs. A connection to one actuator's URL works only there. `/a/<id>/run`, the OpenAPI document, the legacy SSE endpoints and the API at `api.actuate.run` don't accept it.
- Runs it starts record it as the [agent](/docs/concepts/agents/) that started them, and it has its own row under **Agents** in **Settings**, where you can cap how often it may run tools and allow it to cancel its runs.

### Lifetime and revoking

- The client gets an access token that lasts **1 hour** and a refresh token that lasts **30 days**. The client refreshes on its own. Every refresh issues a new refresh token, valid for another 30 days. A connection the client doesn't use for 30 days has to sign in again.
- Every refresh issues a new refresh token. The previous one keeps working until the new one is used, so a client that lost a refresh response, or two windows of the same app, end up with the same tokens. A client holding an older one is asked to sign in again. The connection itself stays.
- Connections appear under **API tokens** in **Settings**, tagged **connected app** and named after the app. The row keeps the same ID for the life of the connection, so its limits and analytics carry over between refreshes. Signing in again from scratch creates a new connection with a new ID.
- **Revoke** it there to disconnect the app. The gateway stops accepting it within 30 seconds. A client can also end its own connection through the [revocation endpoint](/docs/reference/platform-api/#oauth-endpoints).

Sign-in is part of the hosted platform. The [open-source runtime](/docs/guides/self-hosting/) serves MCP [with a bearer token](/docs/reference/runtime-http/#mcp).

## Use an agent token

Create an **agent token** in the dashboard under API tokens in Settings. Agent tokens are run-scoped, and the default for new tokens. It can start and read runs, and cancel the runs it started if you [allow it](#cancel-a-run), and nothing else. It cannot approve, post events, deploy, change configuration or manage your account, so an agent holding it cannot sign off its own approval gates or fake an event a run is waiting for, such as a payment. Keep full tokens for the CLI. Treat any token like a password.

#### An agent with your terminal is you

These limits hold for what goes through the connection. An agent that can run commands on your computer, as Claude Code can, may also use what is there: `npx actuate login` saves a full token that `npx actuate approve` accepts, and a self-hosted project's `.dev.vars` holds the owner's token. If an approval must be out of the agent's reach, don't sign the CLI in on the machine it works on (or delete `~/.config/actuate/credentials.json` when you are done deploying), and approve from your phone or the dashboard.

Agent tokens work on every gateway route that starts or reads runs: both MCP endpoints, the legacy SSE endpoints, `POST /a/<id>/run`, `GET /a/<id>/runs/<runId>` and the OpenAPI document.

### Claude Code

```bash
claude mcp add --transport http deposit_reminder https://run.actuate.run/a/<actuator-id>/mcp \
  --header "Authorization: Bearer <token>"
```

### Claude Desktop

To use a token instead of signing in, Claude Desktop can start a local (stdio) server that forwards to Actuate through `mcp-remote`. In `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "deposit_reminder": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://run.actuate.run/a/<actuator-id>/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer <token>" }
    }
  }
}
```

### Cursor, VS Code and other clients

Clients that speak Streamable HTTP take a URL and headers. In Cursor, put this in `.cursor/mcp.json`. In VS Code with Copilot, put it in `~/.copilot/mcp-config.json`, or in `.mcp.json` at the workspace root. (`.vscode/mcp.json` is a different format whose top-level key is `servers`, not `mcpServers`.)

```json
{
  "mcpServers": {
    "deposit_reminder": {
      "type": "http",
      "url": "https://run.actuate.run/a/<actuator-id>/mcp",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

Older clients that only support the HTTP+SSE transport can use `/a/<actuator-id>/sse` (or `/sse` for every actuator), with a token. Those sessions close after 15 minutes and the client reconnects.

### Your own agent

With the official TypeScript SDK:

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const client = new Client({ name: "my-agent", version: "1.0.0" });
await client.connect(
  new StreamableHTTPClientTransport(new URL("https://run.actuate.run/mcp"), {
    requestInit: { headers: { Authorization: `Bearer ${process.env.ACTUATE_TOKEN}` } },
  }),
);

const { tools } = await client.listTools(); // hand these to your model
const result = await client.callTool({ name: "refund_order", arguments: { orderId: "2291", billId: "pi_123", amount: 120 } });
```

If you are building an MCP client that signs users in, see the [OAuth endpoints](/docs/reference/platform-api/#oauth-endpoints) and what Actuate requires of clients.

## What a tool call returns

A tool call answers after the run's first pass. Your code runs from the top until it returns, throws, or reaches its first wait. A wait is a `sleep` or `sleepUntil`, a `waitForEvent`, `waitForApproval` or `waitForInput`, or a failed step's retry backoff. There is no time threshold. A run that never waits answers with its output, and a run that waits, even for a second, answers with a receipt.

- If the run finished, the result is the run's output, as text and, when the actuator declares an `output` schema and the output is an object, as `structuredContent`.
- If the run is waiting (sleeping, waiting for a webhook, waiting for a person, or about to retry a step), the result is a [receipt](#the-receipt). Your agent can tell the user it's in progress and check later with `actuate_get_run`:

  ```json
  { "name": "actuate_get_run", "arguments": { "runId": "run_01a19b8e...", "actuator": "refund_order" } }
  ```

  `actuator` is needed only when the endpoint has more than one actuator, as the account-wide `/mcp` usually does.

  A client that supports the MCP Tasks extension gets a [task](#tasks) instead of the receipt, and follows the run through the protocol.
- If the run failed, the arguments were invalid, or your plan's limits or the agent's own [limits](/docs/concepts/agents/#limits) refused the call, the result is a [tool error](#tool-errors), with `isError: true`, a message the model can read and correct, and a code your agent can act on.

### The receipt

A receipt is text content only, with no `structuredContent`. It is a sentence for the model followed by a JSON object:

```text
Run run_01a19b8e... started and is waiting for a person to approve step "manager-ok". The approver decides in the Actuate dashboard or through the link the actuator sent. Tell them; never approve it yourself. Call actuate_get_run with this runId to get the result later. {"runId":"run_01a19b8e...","status":"WAITING","wakeAt":"2026-11-12T10:00:00.000Z","waitingFor":"approval","step":"manager-ok","dashboardUrl":"https://app.actuate.run/actuators/refund_order/runs/run_01a19b8e..."}
```

| Field | Meaning |
| --- | --- |
| `runId` | The run to pass to `actuate_get_run` |
| `status` | `WAITING` means the run is suspended. `RUNNING` means a pass is still in progress, which is rare |
| `wakeAt` | When the run next wakes by itself, in ISO 8601: the end of a sleep, the timeout of a wait, or the next retry of a failed step. It is `null` when it waits for an event, approval or input with no timeout |
| `waitingFor` | What a `WAITING` run waits for: `sleep`, `event`, `approval`, `input` or `retry` (below) |
| `step` | The name of the step it waits in |
| `dashboardUrl` | The run's page in your dashboard. It needs your sign-in, so the agent can pass it on to you safely. It is not an approval link |

The sentence changes with `waitingFor`, so the model can tell the user what happens next:

| `waitingFor` | The sentence says the run is |
| --- | --- |
| `sleep` | Sleeping in the step until `wakeAt` |
| `event` | Waiting in the step for an event from outside, such as a payment, a reply or another system's callback, at most until `wakeAt` |
| `approval` | Waiting for a person to approve the step, in the dashboard or through the link the actuator sent. The connection gives an agent no way to approve it |
| `input` | Waiting for a person to answer the step, in the dashboard or through the link the actuator sent. An agent cannot answer for them |
| `retry` | Waiting to retry the step after an error, and the next attempt is at `wakeAt` |

A run that is waiting before it reached any step, for example because the actuator is paused or the month's budget is spent, has no `waitingFor` or `step`, and the sentence says only that it is waiting.

Secret config values never appear in a receipt or any other tool result, because Actuate replaces them with `[secret]` (see [keys and tokens](/docs/concepts/capabilities/#redaction)).

`actuate_get_run` answers the same way as the original call: the output once the run is `COMPLETED`; a tool error once it is `FAILED` (`RUN_FAILED`, naming the step that failed) or `CANCELLED` (`RUN_CANCELLED`); otherwise the same receipt, worded "is still waiting". An agent token or a signed-in app finds only the runs it started: any other run ID, even one that exists, answers `NOT_FOUND`. A full token finds any run of the endpoint's actuators.

### Tasks

Clients on the stateless 2026-07-28 protocol that support the [MCP Tasks extension](https://modelcontextprotocol.io/extensions/tasks/overview) get a task handle instead of a receipt. A client asks for tasks by listing `io.modelcontextprotocol/tasks` in the `extensions` of the client capabilities it sends with each request, and `server/discover` lists the same extension. A call from a client that doesn't list it, and every call from a session-based client (protocol 2025-11-25 and earlier), gets the receipt above, exactly as before.

A run that finishes in its first pass, and a call Actuate refuses, still answer directly, with the output or a tool error. A run that is still running or waiting answers with `resultType: "task"`:

```json
{
  "resultType": "task",
  "taskId": "act_8Kq2mXv1Lw9pR3sT.run_01a19b8e...",
  "status": "working",
  "statusMessage": "Run run_01a19b8e... is waiting for a person to approve step \"manager-ok\". The approver decides in the Actuate dashboard or through the link the actuator sent. Tell them; never approve it yourself. Its page in the owner's dashboard (sign-in needed): https://app.actuate.run/actuators/refund_order/runs/run_01a19b8e...",
  "createdAt": "2026-12-05T09:12:03.000Z",
  "lastUpdatedAt": "2026-12-05T09:12:04.000Z",
  "ttlMs": 2592000000,
  "pollIntervalMs": 60000,
  "_meta": {
    "run.actuate/run": { "runId": "run_01a19b8e...", "actuator": "refund_order", "status": "WAITING", "wakeAt": null, "waitingFor": "approval", "step": "manager-ok", "dashboardUrl": "https://app.actuate.run/actuators/refund_order/runs/run_01a19b8e..." }
  }
}
```

The client then calls `tasks/get` with the `taskId` until the task ends. A task is the run: it has no state of its own, and the task ID names the actuator and the run.

| Run | Task `status` | What `tasks/get` adds |
| --- | --- | --- |
| `RUNNING` | `working` | `statusMessage` |
| `WAITING` | `working` | `statusMessage` saying what the run waits for, as in the [receipt](#the-receipt), with the run's dashboard page |
| `COMPLETED` | `completed` | `result`: what the call would have returned, with `structuredContent` when the actuator declares an `output` schema |
| `FAILED` | `completed` | `result`: the [tool error](#tool-errors) the call would have returned, with `isError: true` and `RUN_FAILED` (and `tool` for an actuator's `ToolError`) |
| `CANCELLED` | `cancelled` | `statusMessage` saying who cancelled it |

- **Waiting for a person stays `working`.** The extension's `input_required` asks the client to send input through `tasks/update`, and this connection gives an agent no way to approve or answer for a person. The person decides in the dashboard or through the actuator's links, and the task moves on.
- **A failed run is `completed`.** The extension keeps `failed` for protocol errors. A run's failure is a tool result, so your agent reads `isError` and the error object in `result`, as it would for a direct call.
- **`_meta["run.actuate/run"]`** carries the receipt's fields, so the `runId` still works with `actuate_get_run`, `actuate_list_runs` and the dashboard.
- **How long a task lives.** `ttlMs` comes from your plan's run history ("Settled runs kept for"): a run is deleted once it has been finished for that long, and its task is then not found. While the run works or waits, `ttlMs` reaches that long past now and grows on every poll.
- **How often to poll.** Follow `pollIntervalMs`: 5 seconds while a pass runs, about the wake time for a sleep or a retry (5 seconds to 5 minutes), and a minute while the run waits for a person or an event. A poll sooner than that may get the previous answer again, at no cost to you. Each poll that reads the run counts one row against your plan's monthly rows-read budget, plus the run's steps once after the run moves on (one row per step).
- **A backstop, not a pace.** A token may make 600 task requests a minute that need a fresh read (a full token, 1,200), enough to follow 50 running tasks at once. Beyond that, a task the token has read before gets its last answer (for a task still working, one at most two minutes old; a finished task's answer doesn't change), and a task it hasn't gets HTTP `429` with `Retry-After` and JSON-RPC error `-32603`, with the message "Rate limited (not a server fault)" and a `RATE_LIMITED` [error object](#tool-errors) in `data`.
- **Nothing is pushed.** The server never opens a stream, so it sends no `notifications/tasks`. Poll `tasks/get`.

The other methods:

- `tasks/cancel` cancels the run, under the same rules as [`actuate_cancel_run`](#cancel-a-run): an agent token needs your permission and cancels only the runs it started. The answer is an empty acknowledgement, also for a run that has already finished, which stays as it is. For a token without the permission it is acknowledged too and the run keeps going: the extension only asks a server to acknowledge a cancel. Such a token's working tasks say so in `statusMessage`: "This connection may not cancel runs; the account owner can allow it in Settings → Agents."
- `tasks/update` is acknowledged and changes nothing, because a task never asks the client for input.
- `tasks/result` and `tasks/list` belong to an older draft of tasks and aren't part of the extension; they answer `-32601`.

**Who can read a task.** Only the token that started the run, or a client that signed in and started it, can read or cancel its task. A full token can read any run of the endpoint's actuators. For anyone else, a task of another agent, another actuator or another account, a task whose run was deleted, and an ID that never existed all get the same error, `-32602` "Task not found". `actuate_get_run` follows the same rule. A call that an [idempotency key](#retries-never-act-twice) answers with another agent's run gets the receipt, not a task, because that agent couldn't read the task.

Requests for a task carry the `taskId` in the `Mcp-Name` header, as the extension requires. Clients without the extension that call `tasks/get` get `400` with error `-32021` naming the extension.

What we have tested: the official Tasks package for TypeScript, `@modelcontextprotocol/ext-tasks` 0.2.3, driving a task to its result and cancelling one, over the official Streamable HTTP transport of `@modelcontextprotocol/client` 2.4.0. The package needs the application to pass tool calls and task requests to the transport itself (`rawDispatch`), because the 2.x `Client` doesn't read task results; the `Client` connects and negotiates. We haven't confirmed that any chat or IDE app uses tasks yet; those that don't get the receipt.

### Tool errors

A tool error has `isError: true` and one text item. The item is a sentence for the model, then, on a second line, a JSON object for your agent's code:

```text
Rate limit: 60 runs per 60s on the Sandbox plan.
{"code":"RATE_LIMITED","retryable":true,"retryAfterSeconds":12}
```

The same object is in the result's `_meta["run.actuate/error"]`, for clients that read it there rather than parse the text.

| Field | Meaning |
| --- | --- |
| `code` | What went wrong (below) |
| `retryable` | Whether the same call may succeed later, unchanged, without the owner doing anything. Retry only when it is `true` |
| `retryAfterSeconds` | With `RATE_LIMITED`, when there is room again |
| `resetsAt` | With `BUDGET_EXHAUSTED`, when the monthly budget resets, in ISO 8601 |
| `step` | With `RUN_FAILED`, the step that failed |
| `tool` | With `RUN_FAILED`, when the actuator threw a [`ToolError`](/docs/reference/sdk/#toolerror): `{ code, details? }`, the code its author chose and the error's details. `retryable` is then the actuator's own word on whether the same call may work later |
| `issues` | With `INVALID_ARGUMENTS`, each problem, as `{ path, message }`. `path` is a JSON Pointer into the arguments, such as `/amount`, or `/limit` for a built-in tool |

| `code` | When | `retryable` |
| --- | --- | --- |
| `INVALID_ARGUMENTS` | The arguments don't match the tool's schema. Fix them and call again | `false` |
| `RATE_LIMITED` | The plan's run rate, the agent's own [hourly limit](/docs/concepts/agents/#limits), or too many [`actuate_list_runs`](#list-runs) calls | `true` |
| `BUDGET_EXHAUSTED` | A monthly budget of the account is used up | `false` |
| `STORAGE_FULL` | The actuator's database, or the account's total storage, is over the plan's limit | `false` |
| `ACTUATOR_PAUSED` | The actuator is paused | `false` |
| `ACCOUNT_SUSPENDED` | The account is suspended | `false` |
| `NOT_FOUND` | No such run, or no such tool for `actuator` | `false` |
| `RUN_FAILED` | The run failed | `false`, unless the actuator's `ToolError` says `true` |
| `RUN_CANCELLED` | The run was cancelled | `false` |
| `NOT_CANCELLABLE` | From `actuate_cancel_run`, when the run already finished, or another agent started it | `false` |
| `INTERNAL` | Actuate could not complete the call | `true` |

A run that failed with the actuator's own [`ToolError`](/docs/reference/sdk/#toolerror) carries the actuator's code beside the platform's, in `tool.code`:

```json
{"code":"RUN_FAILED","retryable":false,"step":"check","tool":{"code":"ALREADY_REFUNDED","details":{"refundId":"re_1"}}}
```

`code` is always one of Actuate's own, so an actuator's code never replaces it: an actuator that throws a `RATE_LIMITED` of its own shows it as `tool.code`, under `RUN_FAILED`. This needs an actuator built with `@actuate/sdk` 0.6 or later.

Paused, suspended and full are not retryable. Only the owner can change them, so an agent should stop and say so rather than loop. A call to a tool that doesn't exist on the endpoint is a protocol error (`-32602`, "Unknown tool"), not a tool error.

## Find and cancel runs

### List runs

`actuate_list_runs` lists a tool's recent runs, newest first, so an agent can find a run whose `runId` it no longer has, or see what is still waiting:

```json
{ "name": "actuate_list_runs", "arguments": { "actuator": "refund_order", "status": "WAITING", "limit": 10 } }
```

| Argument | Meaning |
| --- | --- |
| `actuator` | Which tool's runs to list. It is needed only when the endpoint has more than one actuator |
| `status` | Only runs with this status: `WAITING`, `RUNNING`, `COMPLETED`, `FAILED` or `CANCELLED` |
| `limit` | Runs per page, 1 to 20. Default 10 |
| `before` | The `nextBefore` of the previous page, for older runs |

The result is a JSON object, as text and as `structuredContent`:

```json
{
  "runs": [
    {
      "runId": "run_01a19b8e...",
      "status": "WAITING",
      "createdAt": "2026-11-05T09:12:03.000Z",
      "updatedAt": "2026-11-05T09:12:04.000Z",
      "wakeAt": "2026-11-12T09:12:04.000Z",
      "waitingFor": "approval",
      "input": { "orderId": "ORD-1042", "amount": 120, "reason": "damaged" }
    }
  ],
  "nextBefore": "run_01a19b8e..."
}
```

- An agent token, or a client that signed in, sees only the runs it started. A full token sees every run.
- Entries have no output, error or steps. Call `actuate_get_run` for those. `waitingFor` is as in the [receipt](#the-receipt), on `WAITING` runs only. An input longer than 500 characters of JSON comes as a string of its first 500 characters, with `inputTruncated: true`. Actuate replaces secret config values in inputs with `[secret]`.
- A token may call it 30 times a minute (a full token, 120). Beyond that, the call returns a `RATE_LIMITED` tool error with `retryAfterSeconds`. Each call reads runs against your plan's monthly rows-read budget, so don't poll it in a tight loop.
- Each page looks through at most the newest 1,000 runs before `before`, so a page can come back with fewer runs than `limit`, even none, and still a `nextBefore`. Keep paging until `nextBefore` is `null`.

### Cancel a run

`actuate_cancel_run` cancels a run that is still running or waiting. It takes the same arguments as `actuate_get_run`:

```json
{ "name": "actuate_cancel_run", "arguments": { "runId": "run_01a19b8e...", "actuator": "refund_order" } }
```

```text
Run run_01a19b8e... cancelled while waiting in step "manager-ok". Steps it already completed are not undone. {"runId":"run_01a19b8e...","status":"CANCELLED","wakeAt":null,"cancelledBy":{"agent":"support-bot"},"dashboardUrl":"https://app.actuate.run/actuators/refund_order/runs/run_01a19b8e..."}
```

- **Who has it.** A full token always has the tool. Agent tokens and clients that signed in don't, until you allow it. In **Settings**, under **Agents**, click **Edit** on the agent and tick **Can cancel runs it started**, or set [`canCancelRuns`](/docs/reference/platform-api/#tokens) through the API. Without it, the tool isn't listed, and Actuate refuses a call to it as an unknown tool. The change reaches the gateway within 30 seconds.
- **Which runs.** An agent token cancels only runs it started that are `RUNNING` or `WAITING`. A full token cancels any run that is. Cancelling another agent's run, or one that already completed or failed, returns a `NOT_CANCELLABLE` tool error. A run that is already cancelled answers "was already cancelled" with the receipt again, so a retried call is safe.
- **What it does.** The run stops and never wakes. Cancelling doesn't undo steps it already completed, such as a message sent or a payment taken. The run records who cancelled it as its error, `{ "name": "Cancelled", "message": "Cancelled by agent \"support-bot\"" }`, which the run page shows and `actuate_get_run` returns in its `RUN_CANCELLED` tool error, and the receipt names the agent in `cancelledBy`. The run's log has the same line.

The agent still cannot approve, reject or answer for a person, or post events.

## Retries never act twice

To make a retried call safe, for example when your agent retries after a timeout or a crash, pass your own key in `_meta`:

```json
{
  "name": "refund_order",
  "arguments": { "orderId": "2291", "billId": "pi_123", "amount": 120 },
  "_meta": { "run.actuate/idempotencyKey": "refund-2291" }
}
```

The same key on the same tool always returns the same run, instead of starting another. Use a key that names the thing you are doing, such as the order, not a random value per attempt. Actuate also accepts `actuate/idempotencyKey` and `idempotencyKey`. To run the same arguments again on purpose, send a new key.

Many agents send no key. The actuator's author can cover them by declaring [key fields](/docs/concepts/mcp-and-openapi/#key-fields), such as `idempotencyKey: ["orderId"]`. A call without a key that repeats those fields' values then returns the run that is still running or waiting, or that completed in the last 24 hours. A failed or cancelled run never matches, so a call after one starts a new run. A tool with key fields is listed with `idempotentHint: true`.

Without either, deduplication depends on the protocol version. Clients that open a session with `initialize` (protocol 2025-11-25 and earlier) get it within one session. A call repeated with the same JSON-RPC `id` returns the first call's receipt. Stateless 2026-07-28 clients have no session, so every call starts a new run. See [MCP and OpenAPI](/docs/concepts/mcp-and-openapi/#idempotent-receipts) for the full behaviour, and [Deterministic agent tools](/docs/guides/agent-tools/) for how to design a tool the model can't misuse.
