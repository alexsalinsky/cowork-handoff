---
name: cowork-handoff
description: Use when Claude Code needs to delegate a task to Claude Cowork (Desktop) and automatically detect when Cowork is done and has returned a result. Triggers when writing prompts for Cowork, handing off between agents, or waiting for a Cowork task to complete.
---

# Cowork Handoff

## Overview

A file-based signaling pattern that lets Claude Code dispatch work to Claude Cowork (Desktop) and automatically detect completion without manual status relaying. Cowork writes a JSON signal file when done; Claude Code polls for it in the background.

## When to Use

- Writing a prompt that Claude Cowork will execute
- Any task where you need to know when Cowork finishes
- Handing structured output back from Cowork to Claude Code

## The Pattern

**Two parts: the signal instruction (appended to the Cowork prompt) and the poller (run by Claude Code).**

### Part 1 — Append to every Cowork prompt

```
When fully done, write a signal file to:
<SIGNALS_DIR>/<task-name>.json

Contents:
{
  "status": "ready",
  "notes": "<anything unusual or worth flagging>",
  ... (any task-specific fields useful to Claude Code)
}
```

Replace `<SIGNALS_DIR>` with your signals directory path. Set it up once and reuse.

### Part 2 — Claude Code runs this poller

```bash
SIGNAL="<SIGNALS_DIR>/<task-name>.json"
for i in $(seq 1 20); do
  sleep 30
  if [ -f "$SIGNAL" ]; then
    echo "SIGNAL RECEIVED after $((i * 30)) seconds:"
    cat "$SIGNAL"
    exit 0
  fi
  echo "Check $i/20 — not ready yet"
done
echo "TIMEOUT — signal not received within 10 minutes"
```

Run with `run_in_background=true` and `timeout=600000` (10 min).

## Setup (one-time)

1. Create a `.signals/` folder somewhere both tools can reach (shared OneDrive/Dropbox path works well)
2. Note the full path — use it consistently in every prompt and poller
3. The folder persists; individual `.json` files can be deleted after reading

## Signal File Format

Minimum:
```json
{ "status": "ready", "notes": "" }
```

Add task-specific fields so Claude Code gets structured output:
```json
{
  "status": "ready",
  "notes": "Found 3 issues, flagged in the doc",
  "output_file": "/path/to/result.md",
  "items_processed": 12
}
```

## Quick Reference

| Step | Who | What |
|------|-----|-------|
| Write prompt | Claude Code | Append the signal instruction at the end |
| Execute task | Claude Cowork | Does the work, writes `.json` when done |
| Poll for signal | Claude Code | Background bash loop, checks every 30s |
| Read result | Claude Code | Cat the signal file, process fields |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Forgetting the signal instruction in the prompt | Always append it — Cowork won't know to write the file otherwise |
| Using a relative path | Use absolute paths in both the prompt and the poller |
| Not running poller in background | Use `run_in_background=true` so Claude Code stays responsive |
| Polling a task that takes >10 min | Extend `seq 1 20` or increase the timeout; default is 10 min |
| Signal file left from previous run | Delete stale `.json` files before starting, or use unique task names |
