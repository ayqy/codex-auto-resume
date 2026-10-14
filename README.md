<div align="center">

**[ C :: A ]**

# Codex Auto-Resume

[**English**](./README.md) | [中文](./README.zh-CN.md)

[![Project Status: Active](https://img.shields.io/badge/status-active-success.svg)](https://github.com/ayqy/codex-auto-resume)
[![Python Version](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

**Never let a usage limit interrupt your flow again. This tool automatically resumes your Codex sessions for you.**

</div>

---

## What It Does

You're in the zone, deep in a coding session with Codex, and suddenly... **"You've hit your usage limit."**

Your focus is shattered. You have to remember to come back in an hour to resume your work.

**Codex Auto-Resume** solves this. It runs in the background, watches for usage limit errors, and automatically opens a new terminal to resume your session as soon as the lockout is over.

## Features

- **Automatic Session Resumption**: Detects usage limit lockouts and automatically schedules a new terminal to open right when you can resume.
- **Cross-Platform**: Works on macOS (iTerm2, Terminal.app) and Linux (gnome-terminal, etc.).
- **Usage Analytics**: Provides commands to track your token usage, costs, and active coding time.
- **Resilient**: Works even if some of the usual log files are unavailable, ensuring you don't miss a resumption.

## Getting Started

### Prerequisites

- Python 3.x
- An existing Codex installation.

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/ayqy/codex-auto-resume.git
    cd codex-auto-resume
    ```

2.  **Make scripts executable**:
    ```bash
    make chmod
    ```

3.  **Configure terminal proxy and workat schedule**:
    ```bash
    make config
    ```
    This interactively writes your terminal proxy settings, optional `workat` schedule, and resume mode to `config.json`. Proxy settings include `HTTP_PROXY`, `HTTPS_PROXY`, and `ALL_PROXY`. `workat` accepts one or more `HH:MM` values such as `10:30,14:00`. Resume mode can be `interactive` or `silent`, and the default is `silent`.

4.  **Start the watcher**:
    ```bash
    make run
    ```
    This starts the watcher in your current terminal. Keep it running to monitor your Codex sessions.

## Usage

### Main Commands

| Command      | Description                                                                          |
|--------------|--------------------------------------------------------------------------------------|
| `make config`| Interactively configure proxy, `workat`, and resume mode in `config.json` (default resume mode: `silent`). |
| `make config proxy`| Configure the `HTTP_PROXY`, `HTTPS_PROXY`, and `ALL_PROXY` values in `config.json`. |
| `make config workat`| Configure one or more daily `workat` values in `config.json` using `HH:MM` format. |
| `make config resume`| Configure whether auto-resume uses an interactive terminal or silent background mode. The default is `silent`. |
| `make run`   | **(Most important)** Starts the background watcher to monitor for usage limits and resume your session automatically. Console output is intentionally concise; detailed diagnostics continue to be written to `tmp/logs/watcher.log`. |
| `make check` | Runs the same silent availability probe once on demand, so you can manually check whether usage has recovered. |
| `make today` | Shows a detailed report of your token usage, active time, and estimated costs for today. |
| `make yesterday` | Shows the same detailed report for yesterday. |
| `make usage` | Shows the same report for a specific day. (e.g., `make usage D=2026-07-03`) |
| `make recent`| Shows usage stats for the last 30 days. (e.g., `make recent N=7` for the last 7 days) |
| `make session ID=<session-uuid>` | Shows token usage, models, active time, and estimated cost for one complete session across all dates. |
| `make status`| Shows the current status of the watcher, including pending and triggered resume jobs. |
| `make test`  | Runs the automated tests for the project. |
| `make reset` | The single reset-credit entry point: prepare, cross-query, select a card, choose immediate or scheduled execution, dry-run, confirm, and start. Run it again to inspect an existing task. |

### Usage Examples

-   `make config`
    > Configure proxy settings first, then optionally configure one or more `workat` times.

-   `make config proxy`
    > Update the HTTP/HTTPS/ALL proxy used by the auto-resume terminal.

-   `make config workat`
    > Update only the `workat` schedule, for example `10:30,14:00`.

-   `make config resume`
    > Switch auto-resume between `interactive` terminal mode and `silent` non-interactive mode. The default is `silent`.

-   `make today`
    > Get a summary of your usage for today.

-   `make yesterday`
    > Get a summary of your usage for yesterday.

-   `make usage D=2026-07-03`
    > Get a usage report for a specific date.

-   `make recent N=7`
    > See your usage statistics for the last 7 days.

-   `make session ID=aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa`
    > Use a complete session UUID to count that session alone, without merging child sessions. Add `F=/tmp/codex-session.txt` to choose the detail file.

-   `make check`
    > Run the same silent probe manually once to test whether usage is available again.

-   `make today F=/tmp/codex-today.txt`
    > Save today's detailed report to a specific file.

-   `make yesterday F=/tmp/codex-yesterday.txt`
    > Save yesterday's detailed report to a specific file.

### Pricing Data Source

Existing model prices are based on OpenAI official pricing pages checked on July 25, 2026:
`https://developers.openai.com/api/docs/pricing`,
`https://developers.openai.com/api/docs/models/gpt-5.6-sol`,
`https://developers.openai.com/api/docs/models/gpt-5.6-terra`,
and `https://developers.openai.com/api/docs/models/gpt-5.6-luna`.
GPT-6 family prices were checked on September 24, 2026 against the official
[pricing table](https://developers.openai.com/api/docs/pricing) and the
[Astra](https://developers.openai.com/api/docs/models/gpt-6-astra),
[Sol](https://developers.openai.com/api/docs/models/gpt-6-sol), and
[Luna](https://developers.openai.com/api/docs/models/gpt-6-luna) model pages.
GPT-6.1 prices were checked on October 14, 2026 against the official pricing table and
[GPT-6.1 Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol) model page.
The officially priced GPT-6.1 model is currently Sol. Standard prices per 1M tokens are:

| Model | Uncached input | Cached input | Cache writes | Output |
| --- | ---: | ---: | ---: | ---: |
| GPT-6.1 Sol | $2 | $0.10 | $2.50 | $10 |
| GPT-6 Astra | $10 | $1 | $12.50 | $50 |
| GPT-6 Sol | $2 | $0.20 | $2.50 | $10 |
| GPT-6 Luna | $0.10 | $0.01 | $0.125 | $0.50 |

For the GPT-6 (including GPT-6.1) and `gpt-5.6` series, the usage report applies event-level
pricing from rollout logs when those log fields are present, including:
`default`, `priority` (including `fast`), `batch`, and `flex` service tiers, the official `>272K input tokens` long-context
multiplier, and `cache write` billing when cache-write token fields can be recovered. Fast/Priority costs 2x Standard, while Batch/Flex costs half. For long-context requests, input, cached input, and cache-write rates are doubled and output rates are multiplied by 1.5.
GPT-6.1 Sol also supports `ultrafast` pricing at 6x Standard, with the same long-context multipliers.
If a GPT-6 or `gpt-5.6` event does not expose cache-write token fields in the
local log, the report estimates the visible portion without those cache-write charges.
Other models continue using the supported
aggregate `uncached input`, `cached input`, and `output` dimensions. These are API token price estimates, not ChatGPT subscription allowance or credit charges.

Auto-resume now restores the original session model and reasoning effort from that session's rollout log before running `codex resume`. This avoids switching models and losing cache continuity.

If a scheduled session later receives a normal AI reply, the watcher cancels that pending resume on the next polling cycle instead of waiting until the scheduled trigger time.

If `workat` is configured, `make run` schedules one upcoming silent prewarm probe per configured time at `workat - 4 hours`. The probe runs non-interactively with `codex exec`, fixed model `gpt-5.4-mini`, fixed `low` effort, and prompt `Just say Hi`, so it refreshes the rolling window with minimal token cost and without opening a terminal window.

If pending resumes exist, each polling cycle also reuses that same probe to check whether usage has already recovered early. Limit errors returned by the probe itself are ignored, so probe sessions do not accumulate new auto-resume jobs.

You can also run that probe manually at any time with `make check`.

When `make run` is healthy and there are no user-visible changes, it prints a single short summary line for that cycle. If you need the full internal trace, inspect `tmp/logs/watcher.log`; `tmp/state.json` remains the source of truth for pending and triggered jobs.

### Redeeming an expiring reset credit automatically

Use a single command:

```bash
make reset
```

It checks macOS, Codex, authentication, `launchctl`, the system-provided `caffeinate`, and the
bundled rescue; cross-validates both read paths; lets you select a credit and scheduled (default) or
immediate execution; performs a zero-POST dry-run; and asks for final confirmation before persisting
the selected credit and idempotency key. Running `make reset` again shows and reuses an active task.
Output and logs never contain tokens, full credit IDs, or idempotency keys.

If the primary path is not confirmed within ten minutes, the watcher escalates to the official
Codex `/usage` UI. Two minutes later it can use a rescue runner derived from the pinned OpenAI Codex
source contract. The current official backend route is
`/wham/rate-limit-reset-credits/consume`, not `/wham/rate-limit-reset`. Every fallback remains bound
to the locked credit and the pending idempotency key.

The LaunchAgent starts in the login session and uses macOS `caffeinate` to prevent sleep during the
critical window. `caffeinate` is a standard macOS component, not a third-party package, so setup
checks it instead of invoking a package manager. The official-contract rescue is bundled in this
repository and has no dependency on a separate source checkout.

The installer deploys a minimal snapshot of the current project and private state under
`~/Library/Application Support/codex-auto-resume/reset-credit/`, outside the macOS-protected
`Documents` directory. This snapshot is required for LaunchAgent access and is refreshed from the
current project whenever a task is started or resumed; it is not a separately maintained codebase.
The private operation file is `0600`; restarting the process does not select another credit or
replace an uncertain key.

<details>
<summary><b>Advanced Usage & Debugging</b></summary>

For more advanced use cases, you can use the `make debug` command or call the Python scripts directly.

#### Debug Commands

-   `make debug`: Prints a full debug dashboard.
-   `make debug DEBUG_ARGS="--debug-limit-history --days 14"`: Show recent limit history.
-   `make debug DEBUG_ARGS="--debug-session <session_id>"`: Print merged metadata for a specific session.
-   `make debug DEBUG_ARGS="--debug-schedule-once"`: Run one scheduling cycle and exit.
-   `make debug DEBUG_ARGS="--debug-force-latest"`: Force-trigger the latest detected session.

#### Direct Script Execution

You can also run the usage script directly for more control, such as specifying exact time ranges or timezones.

```bash
python3 scripts/codex_token_usage.py "2026-07-01 00:00:00" "2026-07-01 23:59:59" -z America/Los_Angeles
```

</details>

## Contributing

Contributions are welcome! Please see `CONTRIBUTING.md` for more details.

## License

Distributed under the MIT License. See `LICENSE` for more information.
