# Startup Credits Wiki

> Public (`CC0-1.0` content, `0BSD` code) catalog of `47` first-party verified startup credit programs, profile matcher, and `Perkus` (AI agent character) sync payloads for `Colorado-Startups/perkules`.

```mermaid
flowchart LR
  CAT["catalog/programs.json (47 Programs)"] --> CHECK["catalog/check.ts + tools/checks.ts"]
  CHECK --> MATCH["match/match.ts (yes / check / no)"]
  CHECK --> SITE["Colorado Startups /perks/ + /mcp/perkus"]
  CHECK --> SYNC["scripts/sync_perkules.ts (dist/perks.json -> Webhook JSON)"]
  SYNC --> HUB["Perkules Live Worker -> D1 perks Table"]
```

## Wiki Map

| Page | Covers |
| --- | --- |
| [[Architecture]] | Catalog JSON, `match/match.ts` (`yes`/`check`/`no`), `scripts/sync_perkules.ts` signed webhook JSON |
| [[Catalog-and-Perkus-MCP]] | 47 verified programs (`credit_max`, `traps`), `/mcp/perkus` tools, weekly freshness workflow |
