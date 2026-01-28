---
description: Switch Claude Code profile and model (1/2/3)
argument-hint: <profile> [model]
---

# CC-Model Command

Switch between local gateway profiles and models.

## Usage

```
/cc-model <profile> [model]
```

### Examples

- List available profiles and models:
  ```
  /cc-model list
  ```

- Switch to profile 1 with default model:
  ```
  /cc-model 1
  ```

- Switch to profile 2 with specific model:
  ```
  /cc-model 2 gpt-5.2-codex
  ```

## How It Works

This command updates your Claude Code settings to use the specified profile and model by modifying:

- `ANTHROPIC_BASE_URL`
- `ANTHROPIC_AUTH_TOKEN`
- `ANTHROPIC_MODEL`
- Other model-specific settings

Changes take effect after restarting Claude Code.