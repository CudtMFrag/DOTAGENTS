---
name: colab-cli
description: >
  Operate Google Colab via the `colab` CLI (`google-colab-cli`) instead of opening a browser.
  ALWAYS use this skill whenever the user asks to check Colab compute units / balance / credits / usage rate
  (查询 Colab 积分、计算单元、余额、消耗速率), inspect or stop active Colab sessions (查看/释放 Colab GPU 会话),
  provision a Colab GPU/TPU/CPU runtime, run Python scripts or notebooks on Colab, sync files, or export session logs.
---

# Colab CLI

Operate Google Colab directly from the terminal using `colab` (`google-colab-cli`). **Always prefer `colab` CLI over opening the Colab web UI** for balance checks, session management, and remote execution.

## Installation

If `colab` is not on `PATH`:

```bash
uv tool install google-colab-cli
```

## Quick Reference (Most Common)

| Goal | Command |
|---|---|
| Check remaining compute units & burn rate | `colab usage` |
| List active server-side sessions | `colab sessions` |
| Check session hardware & IDLE/BUSY status | `colab status [-s <name>]` |
| Provision a named runtime | `colab new -s <name> [--gpu T4\|L4\|A100\|H100] [--tpu v5e1\|v6e1]` |
| Run a local Python script on a session | `colab exec -s <name> -f <script.py>` |
| One-shot ephemeral job (new → exec → stop) | `colab run [--gpu T4] <script.py> [args...]` |
| Stop & release a billable VM | `colab stop -s <name>` |
| Export session history as notebook/markdown | `colab log -s <name> -o summary.ipynb` |
| Print full bundled upstream reference | `colab skill` |

## Mental Model & Key Constraints

- **A session == a live Jupyter kernel on a billable VM.** `colab new` allocates a VM; `colab stop` releases it. Kernel state (imports, variables, functions) persists across `colab exec` calls in the same session.
- **Always release GPUs when done**: idle VMs keep burning compute units. For automated scripts, wrap execution in `try/finally` calling `colab stop`, or use `colab run` (which tears down the VM automatically even on error).
- **Always pass `-s <name>`** on `colab new` to avoid random 6-hex session names.
- **`colab exec` does not accept positional code strings**: pass a local file via `-f <script.py>` or pipe via stdin (`echo 'print(1)' | colab exec -s <name>`). Note that ipykernel swallows child-process stdout/stderr unless explicitly forwarded (`subprocess.Popen(..., stdout=PIPE, stderr=STDOUT)`).
- **Avoid interactive TTY commands from agents**: never run bare `colab repl`, `colab ssh` (without `-- CMD`), `colab auth`, or `colab drivemount` interactively — they block waiting for a TTY.
- **Historical consumption**: `colab usage` reports current balance, hourly burn rate, and active assignments. Neither the CLI nor the Colab web UI exposes an account-level historical consumption ledger.

## Authentication

- Global flag `--auth={oauth2,adc}` must appear **before** the subcommand (`colab --auth=oauth2 usage`).
- **`oauth2` (default on personal machines)**: triggers a one-time Google OAuth flow and caches credentials in the OS keyring (`keyring`).
- **`adc` (preferred for headless/server/agent use)**: uses Application Default Credentials with `openid`, `cloud-platform`, `userinfo.email`, and `colaboratory` scopes.
- **Verify auth**: `colab sessions` or `colab whoami`. Do not confuse `colab auth` (which injects VM-side GCP creds into a running kernel) with CLI authentication.

## Recovery

- **404 / "Session not found"**: backend reclaimed the VM; run `colab sessions` (auto-prunes stale local state) and `colab new`.
- **Wedged kernel / timeout**: `colab restart-kernel -s <name>`, or `colab stop` and re-provision (e.g., fall back from `L4` to `T4` if a GPU cluster returns 503).
- **Parallel runs**: isolate state with global `--config <scratch.json>` so concurrent runs don't collide on `~/.config/colab-cli/sessions.json`.
