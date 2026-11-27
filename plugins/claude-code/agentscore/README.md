# Klisten agentscore

Read an existing private first-party credential activity record using its originating key. No scan, reputation score, identity certification or record creation.

The included Claude Code MCP source configuration uses the registered public client `b90cfc25-f4e3-4ad8-b427-598cb74132de`, native callback `http://localhost:8080/callback` and base permission `agents:read`. No client secret is needed. Connect with an existing authorized Klisten account and select an existing key carrying that permission; connection does not expand key scopes, roles or spending limits.

Provider registration and source configuration are distinct from deployed activation, actual installation and a completed user/business flow. Native installation, account OAuth, product workflow and marketplace approval remain unverified. AgentScore additionally requires an existing valid private record for the originating key. Keep readiness flags false until their respective verification is complete.
