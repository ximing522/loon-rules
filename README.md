# Loon Rules

Loon remote rule sets maintained for personal use.

## Rule sets

- `appleflow-direct.list` — Chinese Siri / Mandarin call screening, real IP. Route DIRECT, placed before the Apple relay set.
- `apple-intelligence-siri-relay.list` — Apple Intelligence / PCC / Siri / Private Relay domains only. Route to `AI 专用场景` (same exit as `ai.list`).
- `ai.list` — Third-party AI domains (OpenAI, Google Gemini / Antigravity / Cloud Code, Claude, Grok). Route to `AI 专用场景`. Replaces the former `antigravity-gemini.list`.
- `emby.list` — Emby domains.
- `AppleFlow.module` — Upstream reference only (Surge/Shadowrocket syntax, hard-coded PROXY). Do not load it as a Loon plugin; subscribe the `.list` files under `[Remote Rule]` instead, and put its `[General]` entries (skip-proxy / real-ip) in the main profile manually.

## Loon usage

Add the raw file URLs under `[Remote Rule]` and assign the policy group that fits your setup:

```ini
[Remote Rule]
https://raw.githubusercontent.com/ximing522/loon-rules/main/appleflow-direct.list, policy=DIRECT, tag=AppleFlow Direct, enabled=true
https://raw.githubusercontent.com/ximing522/loon-rules/main/apple-intelligence-siri-relay.list, policy=AI 专用场景, tag=AppleFlow Proxy, enabled=true
https://raw.githubusercontent.com/ximing522/loon-rules/main/ai.list, policy=AI 专用场景, tag=AI, enabled=true
https://raw.githubusercontent.com/ximing522/loon-rules/main/emby.list, policy=Emby 专线场景, tag=Emby, enabled=true
```
