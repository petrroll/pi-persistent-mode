# pi-persistent-mode

A [pi](https://github.com/earendil-works/pi) extension that adds Codex-style persistent reasoning for GPT-6.3 Astra.

In persistent mode the model keeps working on one task for hours: it questions its assumptions, tries other approaches when one fails, verifies its work, and waits on long-running jobs instead of handing back early. This extension does what [Codex](https://github.com/openai/codex) and [oh-my-pi](https://github.com/can1357/oh-my-pi) do: it runs the model at the backend's `disabled` reasoning effort, and the harness supplies the deadline and the current time.

It does not use OpenAI's hosted variant ([`reasoning.experimental.persistent`](https://developers.openai.com/api/docs/guides/persistent-reasoning) with the `clock` tool).

## Install

```bash
pi install git:github.com/petrroll/pi-persistent-mode
```

Or try it for one run:

```bash
pi -e git:github.com/petrroll/pi-persistent-mode --model openai-codex/gpt-6.3-astra
```

## Use

| Command | Effect |
|---|---|
| `/persistent` | Toggle |
| `/persistent on` | On, with the default budget: 24h per turn, renewed every 12h |
| `/persistent 4h`, `/persistent on 90m`, `/persistent 2d` | On, with a fixed budget per turn (1 minute to 30 days) |
| `/persistent on default` | Back to the default budget |
| `/persistent off` | Off |

The on/off state and the budget are saved in the session and restored on resume. A new budget applies from the next prompt. The footer shows `persistent • <time> left`.

Supported: `gpt-6.3-astra` on `openai-codex` (ChatGPT subscription), `openai`, `azure-openai-responses`, and `github-copilot`. Only `openai-codex` is known to accept the `disabled` effort; the others are untested. The extension refuses to turn on for other models.

For prefixed model IDs such as `vendor/gpt-6.3-astra`, the extension checks the name after the last `/` and sends the full ID unchanged.

## What it does

While persistent mode is on:

- **Effort.** Sends `reasoning.effort: "disabled"` instead of the selected thinking level.
- **Instructions.** Adds a `persistent_mode` system prompt section: keep going until the task is done and verified, retry with new approaches, wait on long jobs with `sleep`, stay within the user's scope, no busywork.
- **Deadline.** Adds a `persistent_deadline` section, set when each user prompt starts a turn. The default budget is Codex's bundled one: 24 hours, with the model-visible deadline renewed every 12 hours, so the turn has no hard limit. A budget you set is fixed and not renewed. The deadline is guidance for the model; nothing enforces it.
- **Time reminders.** After every tool batch (at most once per second, Codex's default interval) adds a hidden `<current_time_reminder>It is … UTC.</current_time_reminder>`. Codex sends this as a developer message; a pi extension can only add it as a hidden user-role message.
- **Tools.** Activates `curr_time` (current UTC time and time left) and `sleep` (pause up to 12h; wakes early when you type), like Codex's `clock` tools.

### Why replies are relabeled

pi rebuilds the whole request from the session every time. For GPT-6.3 Astra, before each earlier reply it writes a `configuration_update` item with the effort that reply was generated at, read from the reply's `providerThinkingLevel`. OpenAI drops the reasoning of a reply when the input before it differs from the request that produced it.

If the extension only rewrote the outgoing effort:

```
req 1: developer user cu(disabled)
req 2: developer user cu(high) rs_1 call result cu(disabled)
       mismatch at item 2: cu(disabled) -> cu(high)
```

Reply 1 was generated after `cu(disabled)` but saved with pi's selected level, `high`, so request 2 replays `cu(high)` in its place. The extension sets `providerThinkingLevel: "disabled"` on each reply produced in persistent mode, so pi's own replay sends what was sent:

```
req 1: developer user cu(disabled)
req 2: developer user cu(disabled) rs_1 call result cu(disabled)   prefix ok
```

The Codex and OpenAI Responses adapters place the effort differently (the Codex adapter pins the first effort on the request and adds an update only where it changes; the Responses adapter always ends with one), and the extension handles both. Turning persistent mode on or off mid-session keeps the prefix stable too.

## How long turns work

A persistent turn is not one long HTTP stream. It is a chain of ordinary model requests: each response ends when the model calls a tool, pi runs the tool locally, and sends the result in the next request. Long waits happen inside tools (`bash`, `sleep`) with no connection open. Each request replays the full history, including the model's encrypted reasoning, so the model continues where it left off.

If a single response breaks mid-stream (network, proxy, pi's HTTP idle timeout of 5 minutes by default), pi discards that partial response and auto-retries the same step. Completed steps are kept. If long silent stretches inside one response turn out to be a problem, raise `httpIdleTimeoutMs`.

## Limitations

- Not available through gateways that build the upstream request themselves, such as Radius (`pi-messages`): the extension cannot set the effort there.
- The time reminder is a user-role message, not a developer message.
- Codex can wake the agent again after a final answer; this extension does not. The turn ends when the model gives its final answer.
- The hosted API variant (`reasoning.experimental.persistent`, `clock`, `reasoning_deadline` items) is not supported.
