---
"@mcp-use/cli": patch
---

Reject a blank `--port`/`-p` value with `Invalid port` instead of treating it as port 0. `Number("")` is 0, so `mcp-use start --port "$PORT"` or `mcp-use dev -p "$PORT"` with `PORT` unset, or `--port=`, silently bound a random ephemeral port. An explicit `--port 0` still requests an ephemeral port.
