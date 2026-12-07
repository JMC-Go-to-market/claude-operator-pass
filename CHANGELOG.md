# Changelog

## [Unreleased]

## [0.2.3] — 2026-12-06

- Plugin name is `operator-pass-api` so it does not collide with the member plugin `operator-pass`.
- Kickoff YAML `allowed-tools` is `Read Bash Grep`.
- Catalog copy includes `geo-visibility-audit` and `pipeline-calculator`.
- Wiki tools are described as the published customer wiki pack (no internal wiki names).
- Install line is `/plugin install operator-pass-api`.

- Wire the plugin's member MCP using the Pass key environment variable.
- Replace REST discovery routes with authenticated MCP catalog/schema lookup and a first-call check; discovery reads JSON and SSE responses.
- Add member Atlas guidance and summary-first presentation that preserves server envelope fields.

## [0.2.2] — 2026-11-08

Copy fixes. No functional changes.

### Fixed
- Office hours are described as live office hours, with no host and no cadence.
- Removed typed tool and course counts, the competitor-price table and the dollar claim from the README, and the "and 17 more" in `plugin.json`.
- The brand reads JMC Go-to-Market Systems in `plugin.json`, README and CONTRIBUTING.
- Dropped the internal "Compounding Engine" label and the word "methodology".

### Added
- `tests/test_copy_rules.py` pins these rules.
- `data-atlas-search` and `data-atlas-dossier` documented in `operator-pass/SKILL.md`: when to use them, inputs, outputs, and the `found: false` case. Usage lines in `scripts/op_api.py`.

## [0.2.1] — 2026-05-24

Marketplace-submission compliance pass. No functional changes.

### Fixed
- `plugin.json` `author` field now an object `{ "name": "..." }` per Claude Code plugin manifest schema. `claude plugin validate` now passes.

## [0.2.0] — 2026-05-23

Polish pass matching the v0.2 family.

### Added
- 3-tier config: brand-config.example.json + SOUL.md + AGENTS.md
- skills/operator-pass-onboarding (10-min setup w/ live key validation) + skills/operator-pass-kickoff (state router)
- scripts/op_api.py — zero-dep Python client: whoami / list / schema / call. Handles 401/402/429/5xx per brand-config rules.
- README rewrite: cost-replacement positioning, mermaid

### Verified
- Without API key: graceful error + subscribe URL
- Validates via /me before any tool call
- Catalog cached per brand-config.cache.tool_catalog_ttl_seconds

## [0.1.0] — 2026-05-23

Initial release.
