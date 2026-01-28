---
description: Guided switch for profile (1/2/3) and model; outputs the exact command to run
argument-hint: (no args)
allowed-tools: []
---

# /cc-model

This is a **guided** model switcher for your local gateway setup.

Because Claude Code plugin slash commands are prompt-driven (not executable scripts), this command will:

1. Ask you to choose a **profile** (1 / 2 / 3)
2. Ask you to choose a **model** from that profile
3. Output the **exact command** you should run in your terminal to apply the change.

## What you should do

When you run `/cc-model`, follow these steps:

1. Reply with the profile number: `1` / `2` / `3`
2. Then reply with the model name (copy/paste from the list shown)
3. Finally, copy and run the command it prints:

```bat
D:\Tools\CLI\claudecode\cc-model.cmd set <profile> <model>
```

After switching, **restart Claude Code** (or start a new session) so the new default model is used.

## Profiles & Models

### Profile 1
- gemini-2.5-flash
- gemini-3-flash-preview
- gemini-3-pro-preview
- gemini-claude-opus-4-5-thinking
- gemini-claude-sonnet-4-5
- gemini-claude-sonnet-4-5-thinking

### Profile 2
- gpt-5.2-codex
- gpt-5.2
- gpt-5.1-codex-max
- gpt-5.1-codex
- gpt-5.1
- gpt-5.1-codex-mini

### Profile 3
- gemini-3-flash-preview
- gemini-3-pro-preview
- gemini-2.5-pro
- gemini-2.5-flash
- gemini-2.5-flash-lite

## Output format (Claude should follow)

After you pick profile + model, Claude should output **only**:

```bat
D:\Tools\CLI\claudecode\cc-model.cmd set <profile> <model>
```
