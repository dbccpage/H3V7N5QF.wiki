# Derivation 20: twentieth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **Fewest total changes first**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_twentieth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [first](derivation_first) |
| Input seed | [prompt/twentieth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/twentieth/seed_prompt.md) |
| Task | [prompt/twentieth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/twentieth/prompt.md) |
| Findings paper | [paper/twentieth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentieth/paper.md) |
| Claim ledger | [paper/twentieth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentieth/claim_ledger.md) |
| Change history | [paper/twentieth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentieth/change_log.md) |
| Python package | `twentieth`; 5 tracked files |
| Lean package / library | `lean4` / `Twentieth`; 3 tracked Lean files |
| Test files / named definitions | 2 / 8; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/twentieth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentieth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> The seed is the base seed with one sentence changed. The attempts are
> ordered by how many changes a result stands from what is given, not by how
> many additions it makes. The parent is the base derivation.

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/seed_prompt.md
+++ prompt/twentieth/seed_prompt.md
@@ -16 +16 @@
-Attempt every change, fewest additions first. For every result, record how many terms and assertions it adds to what is given. Two results that differ only in how their terms are written are the same result.
+Attempt every change, fewest total changes first. For every result, record how many terms and assertions it adds to what is given. Two results that differ only in how their terms are written are the same result.
```

## Implementation and reuse

Python package dependencies found in imports: `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/__init__.py) | Twentieth derivation: attempt fewest total changes first. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/__main__.py) | 'python -m twentieth': write 'evidence/twentieth/' or check it regenerates.; Names: main |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/evidence.py) | Evidence that the round is the number of changes.; Names: OrderCheck, audit, witness, capped, measure, write_all |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/leanreport.py) | Build the twentieth library and record the axioms of its cited theorems.; Names: report, main |
| [order.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/order.py) | The round is the number of changes, not the number of additions.; Names: frontiers, rankings_differ, additions_priority, changes_priority |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/lean_report_twentieth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_twentieth.py)
- [code/run_twentieth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/run_twentieth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentieth/MANIFEST.sha256)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentieth/lean_axioms.txt)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentieth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Twentieth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Twentieth.lean)
- [lean4/Twentieth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Twentieth/Axioms.lean)
- [lean4/Twentieth/Order.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Twentieth/Order.lean)

## Test source files

- [tests/test_twentieth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentieth.py): 5 statically named test definitions.
- [tests/test_twentieth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentieth_leanreport.py): 3 statically named test definitions.

## Further source navigation

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
