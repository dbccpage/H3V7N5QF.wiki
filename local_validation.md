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

## Historical suite helper is not the current full census

`meta/review/run_full_suite.py` composes commands from `run_baseline.py` and adds the citation gate when present. Its enumerated evidence/report ordinals end at **twenty-first**, and its build command names `lean4/`, not `lean4_core/`. Running it unchanged does not establish a current all-25 evidence/report/build pass.

This is a documentation finding, not a source repair. A properly scoped current receipt must explicitly name the later four derivations and core package. Do not relabel an old 51/52-command receipt as a current 25-family result.

## Hosted workflow scope

This repo contains `.github/workflows/next-ten.yml`: a path-filtered next-ten proposal workflow using Python 3.12 and a Lean action. It is **not** the original Genesis repo's twelve-family local-only contract, and it is not comprehensive hosted coverage of all 25 derivations. This Wiki changes no workflow and makes no claim about live hosted run status.

Sources: [source checks](files_ci), [Python configuration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/pyproject.toml), [historical command list](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/review/run_baseline.py), [workflow](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/.github/workflows/next-ten.yml).
