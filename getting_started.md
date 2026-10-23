# Getting started

## Reading requires no build

Start with [Overview](project_overview), then a [derivation page](derivation_index). Read its seed, chosen readings, findings, ledger, and limits before trying to run its generator. The root lacks a README, but the [repository map](repository_map) and [Python references](python_reference_index) cover the actual layout.

## Operator-side source checkout

```powershell
git clone https://github.com/dbccpage/H3V7N5QF.git
cd H3V7N5QF
git rev-parse HEAD
git status --short
```

These are operator/documentation commands, not commands for a blind run. A commissioned derivation uses the separate history-free isolation protocol. This Wiki binds source commit `e850806c83696d298db5c1aa9b2af65d886c0e62`; a newer checkout may differ.

## Python

`pyproject.toml` is tool configuration, not an installable application project. `code/` is a source root, not a package named `code`. Packages include `xry`, `ninth`, and `twentyfifth`. Pytest adds `code/` to its path; a standalone interpreter needs:

```powershell
$env:PYTHONPATH = "code"
```

Models use the standard library. Tests and static checks need an already provisioned compatible environment with pytest, pytest-cov, coverage, and mypy. This Wiki's examples and source-only checks ran on Python 3.12. The proposal workflow also requests 3.12; historical review receipts used another recorded local interpreter. Do not infer a pinned dependency lock from `pyproject.toml`.

```powershell
python --version
python -m pytest
python code/xry/gate.py coverage.json
python -m mypy
```

Those commands run substantial checks and produce coverage output. A small selected test is not a full coverage receipt. For a quick no-write introduction, use the [worked snippets](worked_examples).

## Lean

Every tracked toolchain file pins 4.33.1. The package roots differ:

```powershell
lake +leanprover/lean4:v4.33.1 -d lean4 build
lake +leanprover/lean4:v4.33.1 -d lean4_core build
```

Read each command's exit code separately. `lean4/` needs the already available pinned Mathlib dependency; a derivation must stop rather than fetch missing dependencies. `lean4_core/` has no external `require`. A build alone is not the axiom report or citation-completeness check.

## Evidence first, deliberately

`python code/generate.py --check` replays the first evidence family. Later launchers are listed on their derivation pages. A generator without `--check` can rewrite tracked evidence; a Lean report writer can also update a report/manifest. Do not run every writer as a harmless browsing command.

See [Local validation](local_validation), [Evidence generation](evidence_generation), and [Troubleshooting](troubleshooting) before a full replay.
