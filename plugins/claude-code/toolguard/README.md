# Klisten ToolGuard

The included Claude Code MCP source configuration uses the existing approved public client `d09e75e9-08e1-47ac-89f8-ae20c28dc69b`, `https://api.klisten.co.kr/mcp/toolguard`, and native callback `http://localhost:8080/callback`. No client secret is needed.

The requested permissions are the original `gate:check attestations:read toolguard:private-negative` set. Use an existing authorized account and backing key. Review and explicitly select intended permissions; private-negative access retains the existing complete-set requirement. Connecting does not add key scopes, roles or spending authority, create keys, or perform paid checks.

Source configuration, local parser/configuration-load checks, production activation, actual user installation/OAuth and marketplace approval are separate evidence states. Readiness flags remain false; no real user connection or business action is claimed. MIT covers these client materials only and does not license server engines or hosted services.
