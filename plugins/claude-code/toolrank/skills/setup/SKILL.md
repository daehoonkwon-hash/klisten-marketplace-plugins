---
name: setup
description: Connect ToolRank using its existing base interface.
---

Confirm the configured server is `https://api.klisten.co.kr/mcp/toolrank`. Authenticate through Claude Code `/mcp` using the existing account and an already permitted key. The source configuration requests only `tools:read`. Provider callback registration, matching service configuration and resource authorization must already be approved. Never request secret values in chat.

After an authorized connection, inspect `tools/list` for `toolrank_tools_list` and `toolrank_tools_get` and follow the current input schemas. Read the tool metadata available to the existing account using the current input schemas. Do not invent identifiers, provision keys/permissions, change existing limits, or claim an unrun operation succeeded.

Actual user OAuth sign-in and the product workflow remain unverified. Follow readiness.json when describing readiness.
