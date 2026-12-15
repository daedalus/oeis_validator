# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- Keyword universe aligned with the official OEIS keyword list linked from the
  Style Sheet (28 regular + 6 administrative keywords, verified by the TLA+
  model of the Style Sheet with TLC):
  - `look` and `unreviewed` are regular keywords, no longer warned as
    unrecognized (W010 false positive)
  - `allocated`, `probation`, `recycled`, `new`, `uned` are now known
    server-managed keywords (I026 advisory), not "new"/"uned" submittable and
    the rest unrecognized
  - `hear` is a regular keyword (audio graph), not server-managed
  - `dupe` is deprecated (not in the official list): now warned (W010) with a
    dedicated "deprecated" message instead of being silently accepted
- E003 ("A-number must be exactly A + 6 digits") was unreachable dead code:
  the parser only ever extracted well-formed A-numbers. `LINE_RE` now accepts
  any letter+digit token in the A-number slot, so short/long/mis-prefixed
  A-numbers are parsed and flagged (previously the whole line was dropped)
- I020 (multi-paragraph comment `(Start)`/`(End)` convention) was dead code:
  comments are stored per line so a newline count could never match. It is
  now implemented as a `(Start)`/`(End)` marker balance check over the `%C`
  block, as prescribed by the Style Sheet

## [0.1.0] - 2026-05-11

### Added
- Initial release as installable Python package (hatchling build backend)
- Validate OEIS internal-format `.txt` draft entries
- 90+ validation rules across all 19 field tags
- CLI with file, stdin, demo, and coverage modes
- Full pytest suite with 80%+ coverage target
- Ruff format + prospector (ruff check, mypy, pylint) + semgrep + vulture CI
- `docs/SPEC.md` specification-first contract
- AGENTS.md for agentic coding workflows

[0.1.0]: https://github.com/daedalus/oeis_validator/releases/tag/v0.1.0
