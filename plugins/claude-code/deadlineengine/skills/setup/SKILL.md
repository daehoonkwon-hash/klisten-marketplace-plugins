---
name: setup
description: Connect DeadlineEngine using its existing base interface.
---

Confirm the configured server is `https://api.klisten.co.kr/mcp/deadlineengine`. Authenticate through Claude Code `/mcp` using the existing account and an already permitted key. The source configuration requests only `deadline:compute deadline:diff`. Provider callback registration, matching service configuration and resource authorization must already be approved. Never request secret values in chat.

After an authorized connection, inspect `tools/list` for `deadline_compute` and `deadline_diff` and follow the current input schemas. Use the current tool input schemas for the supplied deadline computation or comparison inputs. Do not invent identifiers, provision keys/permissions, change existing limits, or claim an unrun operation succeeded.

Actual user OAuth sign-in and the product workflow remain unverified. Follow readiness.json when describing readiness.
