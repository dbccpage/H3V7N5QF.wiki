# Repository map

Complete tracked-file population at `9da20199101160aadf0aa3f66ec51e6652cdc008`: **1,897 files**. Every path is linked in an area inventory below. Inventory completion is not a new semantic audit or execution pass.

| Area | Files | Purpose | Complete file index |
| --- | ---: | --- | --- |
| Root | 7 | Contract, toolchain, Python configuration, license | [Root](files_root) |
| `.claude/` | 1 | Derivation session isolation configuration | [Settings](files_claude) |
| `.github/` | 1 | Narrow next-ten proposal workflow | [Workflow](files_github) |
| `prompt/` | 50 | Task and seed for all 25 derivations | [Inputs](files_prompt) |
| `code/` | 318 | Derivation packages, generators, report launchers | [Code](files_code) |
| `tests/` | 167 | Root Python tests | [Tests](files_tests) |
| `lean4/` | 137 | Mathlib-backed formal package and libraries 1–21 | [Lean package](files_lean4) |
| `lean4_core/` | 48 | Dependency-free formal package for 22–25 | [Core Lean package](files_lean4_core) |
| `evidence/` | 646 | Generated data, summaries, manifests, axiom reports | [Evidence](files_evidence) |
| `paper/` | 75 | Paper, ledger, and change log for every derivation | [Papers](files_paper) |
| `research/` | 56 | Reading notes, probes, and scratch tools | [Research](files_research) |
| `ci/` | 7 | Existing narrow detectors and watchlist | [Detectors](files_ci) |
| `meta/` | 384 | Fenced reviews, proposals, climbing packets, receipts | [Meta](files_meta) |

## The six-surface family

For a later ordinal, find `prompt/<ordinal>/`, `code/<ordinal>/`, `tests/test_<ordinal>*`, a Lean library, `evidence/<ordinal>/`, and `paper/<ordinal>/`. The first family instead uses `code/xry/` and root-level prompt/paper/evidence files. Its launcher is `code/generate.py`; later launcher names vary between `generate_<ordinal>.py` and `run_<ordinal>.py`.

Every derivation page in the [index](derivation_index) lists actual paths rather than guessing a naming pattern. [Python reference](python_reference_index) covers all 25 packages.

## An important missing path

This repository has no `docs/index/topics.md` and no source `docs/` directory. Some preserved task files cite that path. `meta/next_ten/README.md` records the imported phrasing and explains the intended family layout. The old prompts remain records; this Wiki provides navigation without editing them or pretending the path exists.

## Counts and populations

Across the entire repository are 567 Python files and 191 `.lean` files. These include meta prototypes and research probes, not only product/formal-package roots. There are 167 root test files and 972 statically named test definitions; parametrized collection and historical passes are different counts. All three tracked toolchain pins are Lean 4.33.1.

The root does not currently provide a README. This Wiki's Home offers a practical entry point without altering the source snapshot or claiming that navigation repairs mathematical obligations.
