---
name: setup
description: Connect ActionCheck using its existing base interface.
---

Confirm the configured server is `https://api.klisten.co.kr/mcp/actioncheck`. Authenticate through Claude Code `/mcp` using the existing account and an already permitted key. The source configuration requests only `actions:check`. Provider callback registration, matching service configuration and resource authorization must already be approved. Never request secret values in chat.

After an authorized connection, inspect `tools/list` for `actioncheck_check` and follow the current input schemas. Use the base action-check contract and current input schema for the supplied action input. Do not invent identifiers, provision keys/permissions, change existing limits, or claim an unrun operation succeeded.

Actual user OAuth sign-in and the product workflow remain unverified. Follow readiness.json when describing readiness.

Underwrite extensions remain staged and disabled. The original extension inventory below is retained only as a staging reference; it is not provided by the base `actions:check` connection and must not be called or advertised as active:

- `actioncheck_evaluateUnderwrite`
- `actioncheck_validatePolicy`
- `actioncheck_summarizeEvidence`
- `underwrite_assessRisk`
- `underwrite_quoteWarranty`
- `underwrite_bindCoverage`
- `underwrite_fileClaim`
