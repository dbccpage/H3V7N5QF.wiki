# Troubleshooting

## `import xry` works in pytest but not in Python

Pytest configuration adds `code/`; standalone Python does not. From the root, set `$env:PYTHONPATH = "code"`. Do not import through a new package named `code`, which would shadow the standard-library module.

## A path to `docs/index/topics.md` fails

That path does not exist in this repository. Preserved prompts contain inherited phrasing; `meta/next_ten/README.md` documents it. Use [Repository map](repository_map) and the actual ordinal family paths. Do not edit immutable prompts merely to fix navigation.

## The wrong Lean version starts building

Use the explicit pinned command with `+leanprover/lean4:v4.33.1` and the intended package directory. `lean4/` and `lean4_core/` are different packages. Do not rely on an ambient default or import the original Genesis repo's version.

## Lake wants to download Mathlib

The derivation contract requires already provisioned pinned dependencies and no network. Stop the run and report the missing offline input; do not fetch or update it silently. The core-only package has no external `require`, but it still needs the installed pinned Lean toolchain.

## `Classical.choice` passes one report and fails another

That is consistent with the package policies. The Mathlib-backed writer allows it in the standard set. The core-only reports for 22–25 allow only `propext` and `Quot.sound`. Do not spread either rule to every package or companion repo.

## Tests pass but the coverage gate fails

The combined pytest threshold is not the independent line/branch check. Run `code/xry/gate.py` on a fresh complete report. Evidence modules have an additional full-coverage requirement; their disagreement branches need actual injection tests, not only green happy-path execution.

## A paper's theorem name is absent from its own report

The build can pass while the report inventory omits a citation. Run the existing citation/report check and inspect the exact local report. A suffix match is not semantic proof; read the statement and ledger too. An authorized report repair requires regeneration and custody, not a literal “passed” field.

## A small audit reports a mismatch the main run does not

Check whether the audit's term/round bounds can witness required detours or joins. The twins' change logs record exactly this issue and added plan preconditions. Lowering bounds is not always a conservative verification substitute.

## A launch packet says “not launched,” but a paper exists

The packet is a historical preparation record. Inspect later paper/change-log/evidence files. Conversely, implementation presence does not prove today's environment freshly passed its suite.

## The historical “full suite” passes, but the last four were not run

Its ordinal list ends at 21 and its build is the Mathlib-backed root. A current 25-family claim needs separately named later evidence/report checks and the core-only build. Do not rewrite the historical receipt's scope.

## A clone without `meta/` still exposes operator history

That was the H1 leakage channel. The later protocol uses a history-free snapshot rather than a worktree only omitting files. A routine documentation checkout is not a clean-room run checkout.

Primary entry points and source links are in [Local validation](local_validation), [Lean](lean_verification), and [Climbing](climbing_and_operator_targeting).
