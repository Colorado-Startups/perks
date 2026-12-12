# Architecture

Modular TypeScript catalog & matcher compiled cleanly (`tsc --noEmit`), audited by `tools/checks.ts`, and exported to both `coloradostartups.org/perks` and the live `Perkules` Worker (`D1`).

```mermaid
flowchart TB
  C["catalog/*.json"] --> V["catalog/check.ts (First-Party HTTPS + Checked Date)"]
  V --> M["match/match.ts (Founder Profile Matcher)"]
  V --> S["scripts/sync_perkules.ts (Perkus D1 Payload)"]
  V --> G["tools/checks.ts (No cs_*, emails, secrets, dashes)"]
```

| Module | Role | Verification |
| --- | --- | --- |
| `catalog/` | First-party verified JSON entries (`47` starter perks) | `node catalog/check.ts` |
| `match/` | Filters by stage, incorporation, GPU/cloud fit | `node match/match.ts --self-test` |
| `scripts/sync_perkules.ts` | Transforms programs -> `Perkules` D1 offer rows | `node scripts/sync_perkules.ts --self-test` |
| `tools/checks.ts` | Blocks private IDs, drafts, emails, em/en dashes | `node tools/checks.ts` |
