# PatchProof for Claude Code

This package includes public OAuth configuration for PatchProof's existing status-read MCP interface at `https://api.klisten.co.kr/mcp/patchproof`. It requests only `verify:read` and uses the registered `http://localhost:8080/callback` redirect. No secret or bearer credential is included.

After connecting through Claude Code `/mcp`, use `patchproof_status` with an existing verification UUID that your account is authorized to read. The tool returns verification state and report/receipt presence. It does not run code, submit or cancel jobs, verify signatures, or charge. Existing account permissions and budget limits continue to apply. Never send secrets in chat.

Version 0.1.2 replaces the setup-only 0.1.1. Existing installations must update `klisten-patchproof@klisten-public-client-candidates`, then run `/reload-plugins` or start a new session to load the configuration. Claude Code caches marketplace packages by version; see the [official plugin loading reference](https://code.claude.com/docs/en/plugins/loading#versions-and-updates).

The package passes native validation with Claude Code 2.1.304. Actual user installation, OAuth sign-in and product workflow remain unverified, and readiness.json retains false readiness and approval flags. Publication of this source package does not establish marketplace publication or approval. The [official MCP documentation](https://code.claude.com/docs/en/mcp) describes the supported OAuth configuration and connection flow.

This package contains only public client configuration, setup instructions, documentation, and an icon. It does not contain a backend engine or database. The MIT license in LICENSE applies only to the contents distributed in this package. It does not license the Klisten server, hosted API implementation, databases, private code, or other materials outside this package. Access to hosted services remains subject to their applicable terms and authorization.

Publisher: Klisten Inc. Product information: https://klisten.co.kr/products. Documentation: https://klisten.co.kr/docs.html. Support: https://klisten.co.kr/customer-guide.html. Privacy: https://klisten.co.kr/privacy.html. Terms: https://klisten.co.kr/terms.html.

Authentication uses the existing account and an already permitted key/record. This package does not grant verify:read to a key or provision sample records.
