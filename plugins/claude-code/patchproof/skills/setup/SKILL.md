---
name: setup
description: Connect PatchProof and read an existing verification's status.
---

Confirm the configured server is `https://api.klisten.co.kr/mcp/patchproof`. Authenticate through Claude Code `/mcp` with the existing account and an already permitted key. The included public OAuth configuration requests only `verify:read`. Never request secret values in chat.

After an authorized connection, use `tools/list` to confirm `patchproof_status` and its current input schema. Ask for an existing verification UUID that the user is authorized to read. The status tool accepts an `id`; do not invent identifiers or add organization/execution fields.

Explain that the result reports verification state and report/receipt presence. Preserve any shared review fixture label. This interface does not run code, submit or cancel jobs, verify signatures, charge, or provision permissions. Existing budget limits remain in effect.

Actual user OAuth sign-in and the product workflow remain unverified. Do not claim a connection or an unrun operation succeeded; follow readiness.json when describing readiness.
