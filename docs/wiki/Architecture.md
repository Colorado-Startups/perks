# Architecture

TypeScript catalog & matcher compiled cleanly (`tsc --noEmit`), audited by `tools/checks.ts` and `tools/secret_scan.sh`, and published to `coloradostartups.org/perks` plus `Perkules` Worker webhook sync.

```mermaid
flowchart TB
  C["catalog/programs.json"] --> V["catalog/check.ts (First-Party source + checked date)"]
  V --> M["match/match.ts (yes / check / no Verdicts)"]
  V --> D["dist/perks.json -> scripts/sync_perkules.ts (Webhook JSON)"]
  D --> W["Perkules Worker Webhook -> D1 perks"]
  V --> G["tools/checks.ts (Public Boundary) + tools/secret_scan.sh (Secrets)"]
```

| Module | Role | Verification |
| --- | --- | --- |
| `catalog/` | First-party verified JSON entries (`47` starter perks in `programs.json`) | `node catalog/check.ts` |
| `match/` | Returns `yes` / `check` / `no` founder eligibility verdicts | `node match/match.ts --self-test` |
| `scripts/sync_perkules.ts` | Reads `dist/perks.json`, emits signed HMAC webhook JSON (`creditMaxUsd`) | `node scripts/sync_perkules.ts --self-test` |
| `tools/` | `checks.ts` blocks `cs_*`, `evidence`, drafts, emails, dashes; `secret_scan.sh` scans secrets | `node tools/checks.ts` |
