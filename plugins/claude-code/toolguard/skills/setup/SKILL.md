---
name: klisten-toolguard-setup
description: Configure the existing ToolGuard public MCP client with its original three permissions.
---

Use the included `.mcp.json` for the ToolGuard HTTP endpoint and native8080 callback. Complete the existing account sign-in and owner consent flow with an already-authorized backing key. The original permission string is `gate:check attestations:read toolguard:private-negative`; private-negative access retains the existing complete-set rule and explicit permission selection.

Do not mint keys, expand scopes or roles, change limits, or run paid checks merely to validate installation. Local source/configuration validation does not establish a real user connection, product action or marketplace approval. Report these states separately and retain existing readiness flags until independently verified.
