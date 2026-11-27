# ActionCheck for Claude Code

This source candidate includes public OAuth configuration for the existing ActionCheck interface at `https://api.klisten.co.kr/mcp/actioncheck`. It declares the existing public client ID, fixed `http://localhost:8080/callback`, and only `actions:check`. No secret or bearer credential is included.

Native sign-in requires the exact callback to be approved at the provider, matching service client configuration, and enabled base resource scopes. Those prerequisites are managed separately; this package does not register a callback, enable a database binding, create a client, or provision permissions.

After an authorized connection through Claude Code `/mcp`, use `tools/list` to confirm `actioncheck_check`. Use the base action-check contract and current input schema for the supplied action input. Use the existing account and an already permitted key, preserve account limits, and never send secrets in chat.

The Underwrite extension remains staged and disabled. `staged-mcp-config.json` is retained unchanged as a staging reference. The active source configuration requests only `actions:check` and does not enable extension scopes or operations.

Version 0.1.2 replaces setup-only 0.1.1. Existing installations must update `klisten-actioncheck@klisten-public-client-candidates`, then run `/reload-plugins` or start a new session. Claude Code caches marketplace packages by version; see the [official loading reference](https://code.claude.com/docs/en/plugins/loading#versions-and-updates).

The package passes native parsing with Claude Code 2.1.304. Actual user installation, OAuth sign-in and product workflow remain unverified, and readiness/marketplace approval flags remain false. Source publication does not establish marketplace publication or approval. See the [official MCP documentation](https://code.claude.com/docs/en/mcp) for the OAuth connection flow.

This package contains only public client configuration, setup instructions, documentation, and an icon. It does not contain a backend engine or database. The MIT license in LICENSE applies only to the contents distributed in this package. It does not license the Klisten server, hosted API implementation, databases, private code, or other materials outside this package. Access to hosted services remains subject to their applicable terms and authorization.

Publisher: Klisten Inc. Product information: https://klisten.co.kr/products. Documentation: https://klisten.co.kr/docs.html. Support: https://klisten.co.kr/customer-guide.html. Privacy: https://klisten.co.kr/privacy.html. Terms: https://klisten.co.kr/terms.html.
