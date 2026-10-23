# Existing local validation

## Root Python checks

```powershell
python -m pytest
python code/xry/gate.py coverage.json
python -m mypy
```

Pytest configuration measures all `code/` with branch coverage and writes `coverage.json`. Its combined `--cov-fail-under` is not enough: `code/xry/gate.py` separately requires at least 95% lines and 95% branches, and full configured coverage of every evidence module. A selected test run is not a full coverage receipt.

Mypy is strict over `code`, `tests`, and `ci`, with `code` and `ci` on its import search path. Type success does not validate a mathematical interpretation or independent oracle.

## Existing narrow detectors

| Command | Question | Limitation |
| --- | --- | --- |
| `python ci/check_prose_watchlist.py` | Does the tracked prose-hit census match its digest pin? | Not semantic blindness or unwatched terminology |
| `python ci/check_vacuous_checks.py` | Are documented local alias-resolved self-comparisons absent? | Not every cross-module computational tautology |
| `python ci/check_definitional_citations.py` | Do derived rows avoid documented undisclosed self-equality/notion-mismatch citations? | Source-based patterns, not complete English entailment |
| `python ci/check_mutation_bite.py` | Does each registered check field fire under its matched mutation? | A maintained domain-specific panel, not every possible defect |
| `python ci/check_axiom_citations.py` | Are identified citations in each derivation's own axiom report? | Short-name suffix collisions and unbackticked references remain outside full coverage |

These are existing source tools, not new Wiki gates. Generation, full tests, coverage, dynamic mutation panels, and Lean have separate costs and write surfaces. A clean static detector result does not replace them.

## Both Lean roots and every evidence family

Build `lean4/` and `lean4_core/` with the pinned 4.33.1 command. Run each relevant generator in its documented check mode, then each required report writer under controlled custody. Report writers can refresh tracked output. Inspect the final diff instead of assuming every verification command is read-only.

## Current suite helper and preserved historical recipe

After [PR #58](https://github.com/dbccpage/H3V7N5QF/pull/58), `meta/review/run_full_suite.py` extends the historical recipe with every current evidence/report launcher: **25 evidence checks, 25 axiom reports, both Lean roots**, and the existing citation check. Build commands read each package's pinned toolchain. No check, threshold, or development gate was added.

`run_baseline.py` remains the historical 21-family, one-build recipe. Old 51/52-command receipts remain historical. Eight focused command-plan/integration regressions passed for the repair, with heavy children mocked; that is not a new all-25 execution receipt. Use a fresh output directory for a real replay and inspect all child exit codes and final Git status.

## Hosted workflow scope

This repo contains `.github/workflows/next-ten.yml`: a path-filtered next-ten proposal workflow using Python 3.12 and a Lean action. It is **not** the original Genesis repo's twelve-family local-only contract, and it is not comprehensive hosted coverage of all 25 derivations. The [PR #59 run](https://github.com/dbccpage/H3V7N5QF/actions/runs/39910601467) passed package checks, Python tests/types/evidence, the Lean action, and each proposal Lean derivation at head `554d7b2`. No workflow was changed. This is a retained run result, not a new run for this Wiki update.

Sources: [source checks](files_ci), [Python configuration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/pyproject.toml), [historical command list](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/run_baseline.py), [workflow](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/.github/workflows/next-ten.yml).
