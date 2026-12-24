# Catalog and Perkus MCP

`Perkus` (an AI-powered Hero Agent run by Colorado Startups, Decision 147) connects founders to verified offers via `/mcp/perkus` (`search_perks`, `match_perks`, `compare_credits`, `check_traps`, `perk_details`), while `scripts/sync_perkules.ts` pushes signed JSON updates from `dist/perks.json` to the live `Perkules` Worker.

```mermaid
flowchart LR
  SRC["First-Party Vendor Pages"] --> REC["source + checked + credit_max + traps.card_required"]
  REC --> JSON["dist/perks.json"]
  JSON --> SYNC["scripts/sync_perkules.ts (Webhook JSON)"]
  JSON --> MCP["/mcp/perkus (5 MCP Tools)"]
  WF["freshness.yml (Weekly Diff)"] --> REC
```

| Policy | Rule | Enforced By |
| --- | --- | --- |
| **First-Party Only** | Official URLs in `source` + verified `checked` date; fields include `credit_max` & `traps` | `catalog/check.ts` |
| **Weekly Freshness** | Scheduled diff flags vendor changes as review issues | `.github/workflows/freshness.yml` |
| **Public-Safe & License** | Zero `cs_*`, zero `evidence`, zero non-example emails; `CC0-1.0` data / `0BSD` code | `tools/checks.ts` |
| **Live Sync & AI Boundary** | `dist/perks.json` -> signed webhook JSON (`product.lock` pins `Perkules` ref); `Perkus` is a Hero Agent run by Colorado Startups (read-only, powered by AI, can make mistakes) | `.github/workflows/sync-perkules.yml` |
