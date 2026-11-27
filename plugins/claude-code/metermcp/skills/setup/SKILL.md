---
name: setup
description: Connect MeterMCP and read authorized usage data.
---

Confirm the configured server is `https://api.klisten.co.kr/mcp/metermcp`. Authenticate through Claude Code `/mcp` with the existing account and an already permitted key. The included public OAuth configuration requests only `meter:read`. Never request secret values in chat.

After an authorized connection, use `tools/list` to confirm `metermcp_usage_get` and its input schema. Use only identifiers and account data the user is authorized to read. Do not invent identifiers, provision keys/permissions, change existing limits or claim an unrun operation succeeded.

Actual user OAuth sign-in and the product workflow remain unverified. Follow readiness.json when describing readiness.

InvoiceAudit/SLAudit extensions remain staged and disabled. The following original extension inventory is retained for reference only; it is not provided by the base `meter:read` connection and must not be called or advertised as active:

- `metermcp_auditMeterInvoice`
- `metermcp_auditMeterSla`
- `invoiceaudit_auditInvoice`
- `invoiceaudit_auditLine`
- `invoiceaudit_buildContractFromSnapshot`
- `sla_parseSla`
- `sla_evaluate`
- `sla_calculateCredit`
- `sla_prepareClaim`
