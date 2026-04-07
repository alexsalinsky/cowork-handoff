# cowork-handoff

A Claude Code skill that lets Claude Code delegate tasks to Claude Cowork (Desktop) and automatically detect when Cowork is done — no manual status relaying required.

## How it works

1. Claude Code appends a signal instruction to the Cowork prompt
2. Claude Cowork does the work, then writes a small JSON file when done
3. Claude Code runs a background poller watching for that file
4. When the file appears, Claude Code reads it and continues

Both tools need access to a shared folder (OneDrive, Dropbox, or any local path they can both reach).

## Install

In Claude Code, run:

```
/plugins install alexsalinsky/cowork-handoff
```

## Activate in a conversation

Once installed, the skill activates automatically when Claude Code recognizes it's writing a prompt for Cowork or waiting for Cowork to finish. You can also be explicit:

> "Write a prompt for Cowork to summarize this doc, and let me know when it's done."

Claude Code will append the signal instruction to the Cowork prompt and start polling in the background.

## One-time setup

Create a `.signals/` folder that both Claude Code and Cowork can write to:

```bash
# Example — adjust to your own shared folder path
mkdir ~/OneDrive/signals
```

Tell Claude Code your signals path once and it will use it every time.

## What the signal file looks like

Cowork writes this when done:

```json
{
  "status": "ready",
  "notes": "Optional notes or flags",
  "output_file": "/path/to/result.md"
}
```

Claude Code reads it and continues automatically.

## Contributing

Open an issue or PR — this is intentionally minimal.
