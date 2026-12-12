# Startup Credits Wiki

> Public (`Apache-2.0`) catalog of `47` first-party verified startup credit programs, profile matcher, and `Perkus` sync payloads for `Colorado-Startups/perkules`.

```mermaid
flowchart LR
  CAT["catalog/*.json (47 Programs)"] --> CHECK["catalog/check.ts + tools/checks.ts"]
  CHECK --> MATCH["match/match.ts Profile Matcher"]
  CHECK --> SYNC["scripts/sync_perkules.ts (Perkus Schema)"]
  CHECK --> SITE["Colorado Startups /perks/ + /mcp"]
  SYNC --> HUB["Live Worker + D1 Offers Table"]
```

## Wiki Map

| Page | Covers |
| --- | --- |
| [[Architecture]] | Catalog schema, `match.ts` scoring, `sync_perkules.ts` idempotent SQL/JSON payloads |
| [[Catalog-and-Perkus-MCP]] | 47 verified programs, cardless/trap metadata, weekly freshness diffing |
