# Changes carried on `local`

Upstream: [open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis). Base release: `v1.0.4`.

| Change | Branch | Source | Upstream status |
|---|---|---|---|
| Return flat `tool_calls` from OpenRouter, so agents can use tools | `topic/openrouter-flat-tool-calls` | open-jarvis/OpenJarvis@50a8c58baf1a (#1333), OpenRouter half only | Merged 2026-11-26; drop when a release includes it |
| List the server's active cloud model in `/v1/models`, so the browser UI can send messages | `topic/list-active-cloud-model` | Ours | Not reported; drop when upstream lists the configured cloud model. open-jarvis/OpenJarvis#1468 (open) is related but does not |
