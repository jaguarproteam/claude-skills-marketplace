# Hermes Tweet Skills

Hermes Tweet adds a Hermes Agent workflow for X/Twitter exploration, read tasks, and guarded actions through Xquik.

**Version:** 0.1.0

## Skills Included

### hermes-tweet

**Purpose:** Install and operate Hermes Tweet in Hermes Agent.

**Activates when you say:**
- "Install Hermes Tweet"
- "Add Twitter tools to Hermes Agent"
- "Use tweet_read from Hermes"
- "Enable X actions in Hermes"

**What it does:**
- Installs Hermes Tweet through the Hermes runtime.
- Configures `XQUIK_API_KEY` without exposing the value.
- Uses `tweet_explore` before networked reads.
- Keeps `tweet_action` blocked until `HERMES_TWEET_ENABLE_ACTIONS=1`.
- Checks public examples for placeholder-only credentials.

## Installation

Install the plugin in Claude Code from this marketplace:

```bash
/plugin marketplace add jaguarproteam/claude-skills-marketplace/hermes-tweet-plugin
```

Install Hermes Tweet in Hermes Agent:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

Configure the runtime with placeholders replaced by user-managed values:

```bash
export XQUIK_API_KEY="xq_your_api_key_here"
export HERMES_TWEET_ENABLE_ACTIONS=0
```

## Usage Tips

- Run `tweet_explore` first to inspect workflows and examples.
- Use `tweet_read` for read-only X/Twitter lookup and summarization.
- Enable `tweet_action` only for explicit, user-approved actions.
- Keep credentials in the runtime environment, not in prompts or files.

## Integration

Hermes Tweet works with Hermes Agent's plugin discovery and tool registration. The skill guides setup and safe operation while keeping X/Twitter access inside the Hermes Tweet tool boundary.

## Author

**Xquik**
