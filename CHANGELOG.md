# Changelog

## Unreleased

- Upgraded CI and release workflows to Node 24-compatible immutable action revisions.
- Pinned every GitHub Action dependency to an immutable commit SHA.
- Corrected author attribution to Abinav Katuru.
- Published PEP 561 typing metadata and removed blanket mypy import suppression.
- Added Python 3.13 CI coverage and modern SPDX package metadata.

## v0.1.0 (2026-06-28)

- Initial release with 14 deterministic lint rules
- Regex-based report parser with findings and measurement extraction
- LintEngine for multi-rule orchestration
- Rich table and JSON output formats
- 11 synthetic demo report scenarios
- Typer CLI with lint, check, demo, and rules commands
