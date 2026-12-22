# Loon Rules

Loon remote rule sets maintained for personal use.

## Rule sets

- `apple-intelligence-siri-relay.list` — Apple Intelligence / Siri / Relay domains. Route to a supported-region proxy group, such as a US node.
- `emby.list` — Emby domains.
- `antigravity-gemini.list` — Antigravity / Cloud Code / Gemini domains.

## Loon usage

Add the raw file URLs under `[Remote Rule]` and assign the policy group that fits your setup:

```ini
[Remote Rule]
https://raw.githubusercontent.com/ximing522/loon-rules/main/apple-intelligence-siri-relay.list, policy=Apple AI 场景, tag=Apple Intelligence, enabled=true
https://raw.githubusercontent.com/ximing522/loon-rules/main/emby.list, policy=Emby 专线场景, tag=Emby, enabled=true
https://raw.githubusercontent.com/ximing522/loon-rules/main/antigravity-gemini.list, policy=AI 专用场景, tag=Antigravity Gemini, enabled=true
```
