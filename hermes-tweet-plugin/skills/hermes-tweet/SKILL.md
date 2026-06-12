---
name: hermes-tweet
description: Install and operate Hermes Tweet for Hermes Agent X/Twitter workflows. Use when the user asks to add Hermes Tweet, configure XQUIK_API_KEY, run tweet_explore, tweet_read, tweet_action, or publish guarded X/Twitter actions from Hermes Agent.
---

# Hermes Tweet

## Purpose

Use Hermes Tweet as the native Hermes Agent plugin for X/Twitter exploration, read workflows, and deliberately gated actions through Xquik.

## When to Use

- The user asks to add X/Twitter capability to Hermes Agent.
- The user needs a Hermes-compatible plugin for tweet search, account reads, or timeline inspection.
- The user mentions `tweet_explore`, `tweet_read`, `tweet_action`, Hermes Tweet, or Xquik.
- The user wants to prepare a guarded X/Twitter action from an agent.

**Activation phrases:**
- "Install Hermes Tweet"
- "Add Twitter tools to Hermes Agent"
- "Use tweet_read from Hermes"
- "Enable X actions in Hermes"
- "Diagnose Hermes Tweet"

## What It Does

1. Confirms the task needs Hermes Agent and the Hermes Tweet plugin.
2. Installs the plugin with the Hermes runtime:

   ```bash
   hermes plugins install Xquik-dev/hermes-tweet --enable
   ```

3. Configures `XQUIK_API_KEY` in the user's runtime environment without printing or storing the value.
4. Uses `tweet_explore` first for local discovery and no-network planning.
5. Uses `tweet_read` only after `XQUIK_API_KEY` is configured.
6. Uses `tweet_action` only after the user explicitly enables actions with `HERMES_TWEET_ENABLE_ACTIONS=1`.
7. Validates tool output as JSON strings and reports concise next steps.

## Approach

### 1. Confirm Runtime Context

- Check that Hermes Agent is installed and project plugins are enabled.
- Prefer the Hermes plugin install command over plain package installation.
- If the user manages Hermes in a virtual environment, install inside that runtime.
- Do not create, request, or expose real API keys.

### 2. Configure Safely

Use placeholders in examples:

```bash
export XQUIK_API_KEY="xq_your_api_key_here"
export HERMES_TWEET_ENABLE_ACTIONS=0
```

Keep action mode disabled unless the user requests a specific action and understands the effect.

### 3. Choose the Smallest Tool

- `tweet_explore`: inspect available workflows, examples, and local guidance.
- `tweet_read`: search, inspect, or summarize public X/Twitter data through the configured read service.
- `tweet_action`: prepare or execute write-side actions only when action gating is enabled.

### 4. Validate Results

- Parse returned JSON before using fields.
- Treat errors as user-visible diagnostics, not as permission to retry indefinitely.
- If authentication fails, ask the user to verify the API key without pasting it.
- If an action is blocked, keep the gate closed and explain the missing runtime setting.

### 5. Use the Safety Checklist

Read `references/safety-checklist.md` before enabling action workflows, submitting public docs, or sharing examples.

## Example Interaction

```text
User: "Add Twitter search to Hermes Agent."

Skill:
1. Installs Hermes Tweet with `hermes plugins install Xquik-dev/hermes-tweet --enable`.
2. Asks the user to set `XQUIK_API_KEY` in their shell or project runtime.
3. Uses `tweet_explore` to confirm available workflows.
4. Runs a read-only `tweet_read` query after the key is configured.
5. Leaves `tweet_action` disabled unless the user explicitly enables actions.
```

## Tools Used

- **Shell**: Run Hermes plugin installation and environment checks.
- **File tools**: Inspect project Hermes configuration when present.
- **Hermes Tweet tools**: Use `tweet_explore`, `tweet_read`, and gated `tweet_action`.

## Success Criteria

- Hermes Tweet is installed through Hermes Agent.
- `tweet_explore` is available without network credentials.
- `tweet_read` reports clear diagnostics until `XQUIK_API_KEY` is configured.
- `tweet_action` stays blocked unless `HERMES_TWEET_ENABLE_ACTIONS=1`.
- Public examples contain placeholders only and no real credentials.

## Integration

Hermes Tweet works with Hermes Agent's plugin discovery and tool registration. Pair it with planning or research skills when the user needs workflow design, but keep X/Twitter access and action gating inside the Hermes Tweet tool boundary.
