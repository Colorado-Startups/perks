# Perks Wiki

> Public (`CC0-1.0` content, `0BSD` code) catalog of `52` first-party verified startup credit programs, profile matcher, and `Perkus` (AI-powered Hero Agent, Colorado-Startups/brand@v6.1.0, Decisions 147 and 151 to 154; 61797e5, Decisions 155 and 156; docs head f52e518) sync payloads for `Colorado-Startups/perkules`.

```mermaid
flowchart LR
  CAT["catalog/programs.json (52 Programs)"] --> CHECK["catalog/check.ts + tools/checks.ts"]
  CHECK --> MATCH["match/match.ts (yes / check / no)"]
  CHECK --> SITE["Colorado Startups /perks/ + /mcp/perkus"]
  CHECK --> SYNC["scripts/sync_perkules.ts (dist/perks.json -> Webhook JSON)"]
  SYNC --> HUB["Perkules Live Worker -> D1 perks Table"]
```

## Wiki Map

| Page | Covers |
| --- | --- |
| [[Architecture]] | Catalog JSON, `match/match.ts` (`yes`/`check`/`no`), `scripts/sync_perkules.ts` signed webhook JSON |
| [[Catalog-and-Perkus-MCP]] | 52 verified programs (`credit_max`, `traps`), `/mcp/perkus` tools, weekly freshness workflow (`74` URLs) |

## Autonomous Handoff

| Surface / Gate | Live State & Priority (`Project #16`) | Target / Command |
| --- | --- | --- |
| Catalog & Bundle | `52` verified perks (`CC0-1.0`, `checked` `2026-12-15`) -> `dist/perks.json` | `node catalog/check.ts` |
| Next mini-plans (`P1` -> `P3`, `9` cards) | `P1`: `C7a` weekly freshness drift Issues -> `P2`: VERNOT Cloud (`#47`), `C7b` monthly cap/trap PRs, empty categories (`analytics`/`other`/`security`), `match/match.ts` trap filters, Perkus stdio MCP parity, `community_member` bucket -> `P3`: `intake_check.ts`, GitHub Pages `perks.json` feed | https://github.com/orgs/Colorado-Startups/projects/16 |
| Open Bugs (off board) | `0` P0/P1 open; `#48` (`P2` template labels), `#49` (`P2` stale `13+` counts), `#42` (`P3` `product.lock`) | https://github.com/Colorado-Startups/perks/issues |
| Parity & Type Checks | Node 24 TypeScript (`OPEN_FIELDS` + zero em/en dashes) | `node tools/checks.ts && node match/match.ts --self-test && npx tsc --noEmit` |
