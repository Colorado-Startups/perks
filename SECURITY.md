# Security Policy

## Reporting a Vulnerability

Please report security issues privately through GitHub Security Advisories for `Colorado-Startups/perks`:
https://github.com/Colorado-Startups/perks/security/advisories/new

Include reproduction steps and the affected file or script. Do not open public issues for unpatched security vulnerabilities.

## Repository Security Guarantees

- **Public-only catalog:** This repository contains no `cs_*` keys, no `evidence` objects, no application drafts, no account records, no contact data, and no personal email addresses (`tools/checks.ts` enforces this in CI).
- **First-party HTTPS sources:** Program facts cite first-party HTTPS pages with `source` and `checked` fields verified by `catalog/check.ts`.
- **No secrets in git:** Credentials and tokens never enter this repository; `tools/secret_scan.sh` checks commit history in CI.
