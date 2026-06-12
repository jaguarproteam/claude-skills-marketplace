# Hermes Tweet Safety Checklist

Use this checklist before running action workflows or publishing examples.

## Credentials

- Use `XQUIK_API_KEY` placeholders in docs and examples.
- Never paste real keys into chat, issues, logs, commits, or screenshots.
- If a real key appears in output, stop and ask the owner to rotate it.

## Tool Selection

- Start with `tweet_explore` for local workflow discovery.
- Use `tweet_read` for read-only X/Twitter data after `XQUIK_API_KEY` is configured.
- Use `tweet_action` only for explicit user-requested actions.

## Action Gate

- Keep `HERMES_TWEET_ENABLE_ACTIONS=0` by default.
- Require `HERMES_TWEET_ENABLE_ACTIONS=1` before action workflows.
- Confirm the target account, text, and intended effect before proceeding.

## Public Communication

- Describe X/Twitter access as using Xquik through Hermes Tweet.
- Do not include private infrastructure details, internal routing, or cost information.
- Keep examples focused on user setup, tool order, diagnostics, and safety.

## Validation

- Confirm plugin install with Hermes Agent.
- Parse Hermes Tweet tool responses as JSON strings.
- Report blocked actions as safety gates, not as failures to bypass.
