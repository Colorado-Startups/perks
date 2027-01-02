# Perks: startup credits & Perkus MCP

Find verified startup credits, check traps, and match your company in seconds across 52 verified credit and discount programs for cloud compute, GPUs, AI inference, dev tools, design, and finance. Every row comes from the provider's own page on its `checked` date (latest `2026-12-15`). Open-tier trials with no incorporated entity live in [SoulCraft-Org/pylon](https://github.com/SoulCraft-Org/pylon).

Brand: [Colorado Startups brand guide](https://colorado-startups.github.io/brand/) ([`Colorado-Startups/brand@v6.1.0`](https://github.com/Colorado-Startups/brand/releases/tag/v6.1.0), Decisions 147 and 151 to 154; [`61797e5`](https://github.com/Colorado-Startups/brand/commit/61797e565d68f7ef5d9a32f456411a9963139d07), Decisions 155 and 156; docs head [`f52e518`](https://github.com/Colorado-Startups/brand/commit/f52e51812b95cf82a4bac42d84e92ac3d1a900e5)) | Tracking: [Project Board #16](https://github.com/orgs/Colorado-Startups/projects/16)

## Three doors

```mermaid
flowchart LR
  SC["Colorado-Startups/perks<br/>52 Verified Perks (Open Catalog)"] --> D1["Door 1: Apply<br/>(Founders & CLI)"]
  SC --> D2["Door 2: Connect Perkus<br/>(13+ AI Desktops & MCP)"]
  SC --> D3["Door 3: Sync & Self-Host<br/>(Perkules product.lock)"]
  D1 --> G["GPU Guide + match/match.ts"]
  D2 --> MCP["coloradostartups.org/mcp/perkules"]
  D3 --> PK["Colorado-Startups/perkules"]
```

| Door | Who it serves | Entrypoint |
| --- | --- | --- |
| **1. Apply (Founders)** | Startups matching credits by stage, funding, and trap rules | [GPU credits guide](guides/free-gpu-credits-for-founders.md) or `node match/match.ts match/examples/colorado-preseed-ai.json` |
| **2. Perkus Sign Up (AI Host)** | Claude, OpenCode, Devin, Zed, Goose, Copilot, Gemini, and Codex users | Add remote HTTP `https://coloradostartups.org/mcp/perkules` (free [Colorado Startups](https://coloradostartups.org/login/) OAuth 2.1 account) or install the [Claude plugin](#1-claude-desktop--claude-code) |
| **3. Sync & Self-Host (Perkules)** | Downstream hubs and contributors syncing `dist/perks.json` | `node scripts/export_bundle.ts --check` and `node scripts/sync_perkules.ts --self-test` |

## Architecture

```mermaid
flowchart LR
  Catalog["catalog/programs.json (52 perks)"] --> Match["match/match.ts"]
  Catalog --> Bundle["scripts/export_bundle.ts -> dist/perks.json"]
  Catalog --> Fresh["scripts/freshness.ts (74 URLs)"]
  Catalog --> Perkus["Perkus MCP (Hero Agent)"]
  Profile["Founder profile JSON"] --> Match
  Match --> Perkus
  Perkus --> Apps["13+ AI Desktop Apps + Claude Plugin"]
  Bundle --> Perkules["Colorado-Startups/perkules Sync (product.lock)"]
```

| Component | Purpose | Key files and commands |
| --- | --- | --- |
| `catalog/` | 52 verified perks across 2 buckets and 8 categories | `catalog/programs.json`, `node catalog/check.ts` |
| `match/` | Zero-dependency matcher (`yes`, `check`, `no`) | `node match/match.ts match/examples/colorado-preseed-ai.json` |
| `mcp/`, `plugins/perkus/` | **Perkus** (AI-powered Hero Agent run by Colorado Startups, **Powered by [Perkules](https://github.com/Colorado-Startups/perkules)**): read-only MCP and Claude plugin | `server.json`, `node mcp/stdio_server.ts` |
| `scripts/`, `dist/` | Open-data `dist/perks.json` bundle, URL freshness monitor, and signed Perkules sync | `node scripts/export_bundle.ts --check`, `node scripts/sync_perkules.ts --self-test` |
| `guides/`, `program/` | GPU credits guide and Accelerator Program design | `guides/free-gpu-credits-for-founders.md`, `program/DESIGN.md` |
| `tools/`, `quality/` | Text, JSON, dash, email, private-field, and secret gates | `node tools/checks.ts` |

## Bucket & Category scoreboard

### Buckets

| Bucket | Eligibility gate | Programs |
| --- | --- | --- |
| `incorporated` | Needs a registered company | 30 |
| `funded_or_partner` | Needs outside funding, a partner code, or an invitation | 22 |
| **Total** | **Verified catalog (`checked` 2026-12-15)** | **52** |

### Categories

| Category | Covers | Programs |
| --- | --- | --- |
| `cloud-gpu` | Cloud VMs, bare-metal GPUs, and accelerated clusters | 31 |
| `dev-tools` | Hosting, repos, databases, IDEs, and CI sandboxes | 8 |
| `ai-inference` | Model APIs, voice AI, and generative media inference | 8 |
| `finance-legal` | Incorporation and business banking perks | 3 |
| `design-productivity` | 3D CAD/CAM and team workspace tools | 2 |
| `analytics` | Product analytics and telemetry perks | 0 |
| `security` | Compliance and security platform perks | 0 |
| `other` | Other verified startup credit programs | 0 |

## Connect Perkus MCP (13+ Desktop Apps · Powered by Perkules)

**Disclosure:** Perkus is a Hero Agent run by Colorado Startups. It is read-only, powered by AI, can make mistakes, and answers only from Colorado startup perk catalog data (**Powered by [Perkules](https://github.com/Colorado-Startups/perkules)**, free [Colorado Startups](https://coloradostartups.org/login/) OAuth 2.1 account, `https://coloradostartups.org/mcp/perkules`).

### Tools exposed by Perkus

| Tool | What it does |
| --- | --- |
| `match_perks` | Evaluates a founder profile (`yes`, `check`, `no`) with quoted rules and apply steps |
| `search_perks` | Filters perks by keyword, `category`, `bucket`, `covers`, `funding_rule`, or dollar cap |
| `compare_credits` | Compares dollar caps, terms, and traps across 2 or more programs |
| `check_traps` | Checks `card_required`, `expiry`, `overage`, `trains_on_data`, and fine print |
| `perk_details` | Returns the full catalog row, `apply_steps`, `link`, `source`, and `checked` date |

### 1. Claude Desktop & Claude Code

Install the standalone Perkus plugin from this repository's marketplace, or add the HTTP MCP directly:

```text
/plugin marketplace add Colorado-Startups/perks
/plugin install perkus@perkus
```

```bash
claude mcp add --transport http perkus https://coloradostartups.org/mcp/perkules
```

### 2. OpenCode (`mcp.servers`)

Add Perkus to `opencode.json`:

```json
{
  "mcp": {
    "servers": {
      "perkus": {
        "type": "remote",
        "url": "https://coloradostartups.org/mcp/perkules"
      }
    }
  }
}
```

### 3. Devin (`devin mcp add -s user`)

```bash
devin mcp add -s user perkus https://coloradostartups.org/mcp/perkules
```

### 4. Zed (`context_servers`)

Add Perkus to Zed's `settings.json`:

```json
{
  "context_servers": {
    "perkus": {
      "url": "https://coloradostartups.org/mcp/perkules"
    }
  }
}
```

### 5. Goose (Streamable HTTP)

Add a `streamable_http` extension in `~/.config/goose/config.yaml`:

```yaml
extensions:
  perkus:
    type: streamable_http
    uri: https://coloradostartups.org/mcp/perkules
    enabled: true
```

### 6. GitHub Copilot (VS Code `servers` + Global `mcpServers`)

Workspace `.vscode/mcp.json` (`servers`):

```json
{
  "servers": {
    "perkus": {
      "type": "http",
      "url": "https://coloradostartups.org/mcp/perkules"
    }
  }
}
```

Global user `mcp.json` (`mcpServers`):

```json
{
  "mcpServers": {
    "perkus": {
      "type": "http",
      "url": "https://coloradostartups.org/mcp/perkules"
    }
  }
}
```

### 7. Gemini (`httpUrl`)

Add Perkus to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "perkus": {
      "httpUrl": "https://coloradostartups.org/mcp/perkules"
    }
  }
}
```

### 8. More Supported AI Desktops (ChatGPT / Codex, Antigravity, Grok Build, M365 Copilot, LM Studio, AnythingLLM)

Any Streamable HTTP MCP desktop (`ChatGPT / Codex`, `Microsoft 365 Copilot`, `Antigravity`, `Grok Build`, `LM Studio`, `AnythingLLM`) connects to `https://coloradostartups.org/mcp/perkules` with a free Colorado Startups OAuth 2.1 account, or runs `node mcp/stdio_server.ts` locally.

### Local offline stdio runner

Run Perkus locally with Node.js 24 and zero dependencies:

```bash
node mcp/stdio_server.ts
```

## Quick CLI match

| Step | Action |
| --- | --- |
| 1. Copy a profile | Copy [`match/examples/colorado-preseed-ai.json`](match/examples/colorado-preseed-ai.json); leave unknown fields `null` |
| 2. Run the matcher | `node match/match.ts my-startup.json` |
| 3. Read the guide | No Node.js? Open [the GPU founder guide](guides/free-gpu-credits-for-founders.md) or [`dist/perks.json`](dist/perks.json) |

## Contribute

See [`CONTRIBUTING.md`](CONTRIBUTING.md) and [Project Board #16](https://github.com/orgs/Colorado-Startups/projects/16).

| Step | Command or link |
| --- | --- |
| 1. Pick or open an issue | Use the [Submit Perk](.github/ISSUE_TEMPLATE/submit-perk.yml) or [Update Perk](.github/ISSUE_TEMPLATE/update-perk.yml) form |
| 2. Branch and edit | Edit `catalog/programs.json` from a first-party `https` source and update `source` + `checked` |
| 3. Format and bundle | `node catalog/check.ts --fix && node scripts/export_bundle.ts` |
| 4. Run all checks | `node tools/checks.ts && node catalog/check.ts && node match/match.ts --check-catalog && npx tsc --noEmit` |
| 5. Sign off and PR | `git commit -s` and open a pull request |

Colorado Startups publishes this catalog for founders; it is not a partner of any provider listed, and no provider paid to appear.

## License

Everything Colorado Startups wrote here is dedicated to the public domain under [CC0 1.0](LICENSE). The code (`tools/`, `match/match.ts`, `catalog/check.ts`, `scripts/`, `mcp/`, `.github/workflows/`) is also offered under [0BSD](LICENSES/0BSD.txt). Your contribution comes in under the same terms. Provider names and marks belong to their owners.
