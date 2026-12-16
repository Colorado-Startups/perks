# Perks Wiki

> Public (`CC0-1.0` content, `0BSD` code) catalog of `52` first-party verified startup credit programs, profile matcher, and `Perkus` (AI agent character) sync payloads for `Colorado-Startups/perkules`.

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
| Next mini-plan (`P1`) | C7: freshness drift opens Issues with `GITHUB_TOKEN`, plus a monthly cap and trap PR (no board token needed) | https://github.com/orgs/Colorado-Startups/projects/16 |
| Open bug (`P1`) | [`#40`](https://github.com/Colorado-Startups/perks/issues/40) `mcp-registry.yml` duplicate version | Bump `server.json` `version` |
| Parity & Type Checks | Node 24 TypeScript (`OPEN_FIELDS` + zero em/en dashes) | `node tools/checks.ts && node match/match.ts --self-test && npx tsc --noEmit` |
