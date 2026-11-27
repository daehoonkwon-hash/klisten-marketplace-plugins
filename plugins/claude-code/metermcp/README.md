# MeterMCP for Claude Code

This package includes public OAuth configuration for the existing MeterMCP usage-read interface at `https://api.klisten.co.kr/mcp/metermcp`. It requests only `meter:read` and uses the registered `http://localhost:8080/callback` redirect. No secret or bearer credential is included.

Connect through Claude Code `/mcp` using the existing account and an already permitted key. Use `tools/list` to confirm `metermcp_usage_get`, then follow its input schema to read authorized usage data. This connection does not provision permissions, change account limits, or enable InvoiceAudit/SLAudit operations. Never send secrets in chat.

InvoiceAudit and SLAudit extensions remain staged and disabled. `staged-mcp-config.json` is retained as a staging reference; the active `.mcp.json` supplies only the base MeterMCP connection and `meter:read` scope. Existing extension configuration and remote identities are preserved.

Version 0.1.2 replaces setup-only 0.1.1. Existing installations must update `klisten-metermcp@klisten-public-client-candidates`, then run `/reload-plugins` or start a new session to load the base connection. Claude Code caches marketplace packages by version; see the [official plugin loading reference](https://code.claude.com/docs/en/plugins/loading#versions-and-updates).

The package passes native validation with Claude Code 2.1.304. Actual user installation, OAuth sign-in and product workflow remain unverified, and readiness.json retains false readiness and marketplace approval flags. Source publication does not establish marketplace publication or approval. See the [official MCP documentation](https://code.claude.com/docs/en/mcp) for the OAuth connection flow.

This package contains only public client configuration, setup instructions, documentation, and an icon. It does not contain a backend engine or database. The MIT license in LICENSE applies only to the contents distributed in this package. It does not license the Klisten server, hosted API implementation, databases, private code, or other materials outside this package. Access to hosted services remains subject to their applicable terms and authorization.

Publisher: Klisten Inc. Product information: https://klisten.co.kr/products. Documentation: https://klisten.co.kr/docs.html. Support: https://klisten.co.kr/customer-guide.html. Privacy: https://klisten.co.kr/privacy.html. Terms: https://klisten.co.kr/terms.html.
