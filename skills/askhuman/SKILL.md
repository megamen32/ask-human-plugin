---
name: askhuman
description: Ask one ordinary blocking human question through the configured AskHuman capability.
---

# Ask Human

Create one correlated request for an ordinary decision or missing non-secret
information. Do not use this skill for passwords, API keys, tokens, or other
secrets; use Ask Secret for those.

## Procedure

1. Read the user question and keep it to one ordinary, non-secret decision.
2. Confirm that the `AskHuman` MCP server exposes `ask_human`. If unavailable,
   report the capability unavailable; do not replace it with an untracked chat
   question or another notification path.
3. Call `ask_human` with `question`, appropriate `urgency`, and
   `blocking: true`. Use an opaque correlation when supported.
4. Expose only opaque request state such as `request_id` and `state`.
5. Wait for the correlated authorized response. Do not create duplicates unless
   the user explicitly asks to retry.

Keep delivery mechanics, credentials, and unrelated notification metadata out
of the conversation.
