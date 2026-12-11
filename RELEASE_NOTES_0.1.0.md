# n8n-nodes-agentchange-ledger 0.1.0

n8n community node for AgentChange Ledger. It calls the documented `/v1/*` API.

## What it does

Three operations:

- **Decide** submits a change and returns `ALLOW`, `DENY` or `REQUIRE_APPROVAL` with the ledger's reason codes.
- **Await Approval** polls an approval id until it is consumed, revoked or expired.
- **Verify Chain** verifies the ledger hash chain and returns `ok`, `head_hash` and `count`.

There is no AI in the decision path. Policy evaluation, approvals, idempotency and the audit chain are server-side.

## Install

```bash
npm install ./n8n-nodes-agentchange-ledger-0.1.0.tgz
```

For a self-hosted n8n instance, install the tarball in the n8n installation or copy the unpacked package into the custom nodes folder, then restart n8n.

## Why the artifact is a tarball

The npm registry is not reachable from the maintainer's network; the tarball is the canonical artifact until that is resolved.

## Artifact

- File: `n8n-nodes-agentchange-ledger-0.1.0.tgz`
- Size: 14535 bytes
- SHA-256: `FA8DDF6A7E4E86CE922B4D7CD46E1C5871D3EA11317DDD462686967B1A855BDA`

## Documentation

- Operator guide: [docs/N8N_NODE.md](../docs/N8N_NODE.md)
- Importable workflow: [examples/agentchange-demo.json](examples/agentchange-demo.json)

## Disclosures

- No customers.
- No revenue.
- No SOC 2 certification or audit opinion. The repository contains a SOC 2 readiness pack only.
- No independent security review and no penetration test.
- The package licence is MIT. The ledger repository licence is BUSL-1.1, and no commercial licence has been issued.
