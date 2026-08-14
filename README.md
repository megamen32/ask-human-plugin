# Ask Human Plugin

Portable [Agent Plugins 1.0](https://agent-plugins.org/specification) package
for one correlated human decision or missing non-secret detail.

## Install

Point an Agent Plugins 1.0-compatible client at:

```text
https://github.com/megamen32/ask-human-plugin
```

The plugin needs client-managed authorization for the configured AskHuman MCP
server. This repository contains no credentials.

## Use

Invoke the discovered `askhuman` skill or the client-specific `/askhuman`
command. The request returns only opaque state such as `request_id` and
`state`; one correlated response resolves it.

## Source and CI

The source package is maintained in
[`megamen32/LastHumanCommit`](https://github.com/megamen32/LastHumanCommit).
CI validates the manifest, MCP configuration, skill boundaries, and
secret-free package contents on every change and creates a GitHub release for
`v*` tags.
