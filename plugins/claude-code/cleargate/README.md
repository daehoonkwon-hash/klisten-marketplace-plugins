# Klisten cleargate

Check an existing signed licensed content grant against a supplied intent. No content fetch, grant/license creation, payment or execution.

The included Claude Code MCP source configuration uses the registered public client `fdc52617-bd83-47d4-8db8-d8d4f04df5a6`, native callback `http://localhost:8080/callback` and base permission `content:check`. No client secret is needed. Connect with an existing authorized Klisten account and select an existing key carrying that permission; connection does not expand key scopes, roles or spending limits.

Provider registration and source configuration are distinct from deployed activation, actual installation and a completed user/business flow. Native installation, account OAuth, product workflow and marketplace approval remain unverified. AgentScore additionally requires an existing valid private record for the originating key. Keep readiness flags false until their respective verification is complete.
