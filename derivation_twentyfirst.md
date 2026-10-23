# Derivation 21: twentyfirst

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **An obstructed change is refused**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_twentyfirst)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [first](derivation_first) |
| Input seed | [prompt/twentyfirst/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/twentyfirst/seed_prompt.md) |
| Task | [prompt/twentyfirst/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/twentyfirst/prompt.md) |
| Findings paper | [paper/twentyfirst/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/twentyfirst/paper.md) |
| Claim ledger | [paper/twentyfirst/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/twentyfirst/claim_ledger.md) |
| Change history | [paper/twentyfirst/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/twentyfirst/change_log.md) |
| Python package | `twentyfirst`; 5 tracked files |
| Lean package / library | `lean4` / `Twentyfirst`; 3 tracked Lean files |
| Test files / named definitions | 2 / 9; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/twentyfirst/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/twentyfirst/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> The seed is the base seed with one sentence changed. An obstructed change
> is refused. The ban on `xrx` stays. There is no removal of an obstruction
> and no building of structure as an answer. The parent is the base
> derivation.

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/seed_prompt.md
+++ prompt/twentyfirst/seed_prompt.md
@@ -14 +14 @@
-A change that makes some `xrx` asserted is obstructed. An obstructed change must be answered: remove the obstruction, or build structure by further changes; declare which, and record the change, the obstruction, and the answer. A refused change is recorded and changes nothing.
+A change that makes some `xrx` asserted is obstructed. An obstructed change is refused. A refused change is recorded and changes nothing.
```

## Implementation and reuse

Python package dependencies found in imports: `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfirst/__init__.py) | Twenty-first derivation: an obstructed change is refused. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfirst/__main__.py) | 'python -m twentyfirst': write 'evidence/twentyfirst/' or check it regenerates.; Names: main |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfirst/evidence.py) | Evidence that refusal reaches the base closure.; Names: RefusalCheck, answer_is_new, has_unobstructed, audit, measure, write_all |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfirst/leanreport.py) | Build the twenty-first library and record the axioms of its cited theorems.; Names: report, main |
| [refusal.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfirst/refusal.py) | An obstructed change is refused, and a refusal changes nothing.; Names: refusal_result, refused, RefusingExploration, explore_refusing |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/lean_report_twentyfirst.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/lean_report_twentyfirst.py)
- [code/run_twentyfirst.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/run_twentyfirst.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentyfirst/MANIFEST.sha256)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentyfirst/lean_axioms.txt)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentyfirst/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Twentyfirst.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Twentyfirst.lean)
- [lean4/Twentyfirst/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Twentyfirst/Axioms.lean)
- [lean4/Twentyfirst/Refusal.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Twentyfirst/Refusal.lean)

## Test source files

- [tests/test_twentyfirst.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_twentyfirst.py): 6 statically named test definitions.
- [tests/test_twentyfirst_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_twentyfirst_leanreport.py): 3 statically named test definitions.

## Further source navigation

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
