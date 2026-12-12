# Catalog and Perkus MCP

`scripts/sync_perkules.ts` pins its schema to `Colorado-Startups/perkules` via `product.lock` and publishes clean offer metadata to the live `/mcp` discovery hub.

```mermaid
flowchart LR
  SRC["First-Party Vendor Pages"] --> REC["checked + source + capUsd + cardRequired"]
  REC --> LOCK["product.lock (Pinned Perkules Commit)"]
  LOCK --> EXP["47 Sanitized Offer Payloads"]
  EXP --> MCP["/mcp search_perks + match_profile"]
```

| Policy | Rule | Enforced By |
| --- | --- | --- |
| **First-Party Only** | Official program URLs in `source` + recent `checked` date | `catalog/check.ts` |
| **Public-Safe** | Zero `cs_*`, zero `evidence`, zero account/contact emails | `tools/checks.ts` |
| **Transparent Traps** | Explicit `incorporatedRequired`, `needsPartner`, `cardRequired`, `traps` | `scripts/sync_perkules.ts` |
| **Live Sync** | Scheduled + dispatch workflow keeps Worker hub current | `.github/workflows/sync-perkules.yml` |
