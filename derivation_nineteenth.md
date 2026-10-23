# Derivation 19: nineteenth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **Identification in one chosen assertion**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_nineteenth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [first](derivation_first) |
| Input seed | [prompt/nineteenth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/nineteenth/seed_prompt.md) |
| Task | [prompt/nineteenth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/nineteenth/prompt.md) |
| Findings paper | [paper/nineteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/nineteenth/paper.md) |
| Claim ledger | [paper/nineteenth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/nineteenth/claim_ledger.md) |
| Change history | [paper/nineteenth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/nineteenth/change_log.md) |
| Python package | `nineteenth`; 6 tracked files |
| Lean package / library | `lean4` / `Nineteenth`; 3 tracked Lean files |
| Test files / named definitions | 2 / 8; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/nineteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/nineteenth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> The seed is the base seed with one sentence changed. Identifying two terms
> replaces both by one term in one chosen assertion, and nowhere else. The
> parent is the base derivation. Nothing later is an input.

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/seed_prompt.md
+++ prompt/nineteenth/seed_prompt.md
@@ -12 +12 @@
-A change is exactly one of: identifying two terms; removing an assertion; adding a term; adding an assertion. Nothing else is a change. Identifying two terms replaces both by one term in every assertion.
+A change is exactly one of: identifying two terms; removing an assertion; adding a term; adding an assertion. Nothing else is a change. Identifying two terms replaces both by one term in one chosen assertion.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | A closed form for 68 and 19 | open | the rounds in N9 | — | a proved formula | — |
```

## Implementation and reuse

Python package dependencies found in imports: `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/__init__.py) | Nineteenth derivation: identification rewrites one chosen assertion. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/__main__.py) | 'python -m nineteenth': write 'evidence/nineteenth/' or check it regenerates.; Names: main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/changes.py) | Identification rewrites one chosen assertion and leaves the terms in place.; Names: Partial, rewrite_pair, perform_partial, partials, other_changes, between_the_two, obstructed |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/evidence.py) | Evidence that a partial identification does not erase a term.; Names: PartialCheck, audit, measure, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/explore.py) | Reachable states when identification rewrites one assertion.; Names: PartialExploration, explore_partial |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/leanreport.py) | Build the nineteenth library and record the axioms of its cited theorems.; Names: report, main |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/lean_report_nineteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/lean_report_nineteenth.py)
- [code/run_nineteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/run_nineteenth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/nineteenth/MANIFEST.sha256)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/nineteenth/lean_axioms.txt)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/nineteenth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Nineteenth.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Nineteenth.lean)
- [lean4/Nineteenth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Nineteenth/Axioms.lean)
- [lean4/Nineteenth/Partial.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Nineteenth/Partial.lean)

## Test source files

- [tests/test_nineteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_nineteenth.py): 5 statically named test definitions.
- [tests/test_nineteenth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_nineteenth_leanreport.py): 3 statically named test definitions.

## Further source navigation

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
