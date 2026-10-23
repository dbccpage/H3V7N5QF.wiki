# Derivation 12: twelfth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows once identifying keeps a per-relation record**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_twelfth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [ninth](derivation_ninth) |
| Input seed | [prompt/twelfth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/twelfth/seed_prompt.md) |
| Task | [prompt/twelfth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/twelfth/prompt.md) |
| Findings paper | [paper/twelfth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twelfth/paper.md) |
| Claim ledger | [paper/twelfth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twelfth/claim_ledger.md) |
| Change history | [paper/twelfth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twelfth/change_log.md) |
| Python package | `twelfth`; 12 tracked files |
| Lean package / library | `lean4` / `Twelfth`; 6 tracked Lean files |
| Test files / named definitions | 7 / 20; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/twelfth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twelfth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The twelfth seed is the ninth (nothing given, two relations, four kinds,
>    nothing forbidden) with one passage added: identifying two terms records,
>    for each relation, which assertions of those two terms become one
>    assertion, and the record is kept with the result.
> 2. **The record is not a third relation.** Under the chosen reading C-M1 it
>    is computed from the start and the two terms, not a multiplicity beside
>    `r` and `s` (D6, `no_third_rel`, `record_not_assertion`).
> 3. **The record of one relation is determined by that relation alone**
>    (D3, `record_determined_by_rel`). Zeroing the other relation leaves it
>    unchanged.
> 4. **The two records can differ.** Two terms, `0 r 1` once, nothing with
>    `s`: the `r` record lists `xy`, the `s` record is empty (D5,
>    `r_record_not_s`, `no_cross_constraint`).
> 5. **A later change can restore what the record lists, or not, by kind of
>    record.** An empty record of two isolated terms is restored by adding a
>    term (D4, `empty_record_restored_by_addTerm`). A record that lists a
>    between-assertion (`xy` or `yx`) or that merges two asserted pairs into
>    one is not restored by any one later change of the four kinds (D4,
>    `nonempty_not_restored`). Identifying a blank extra term into a term
>    that already carries assertions can restore the start in one change
>    (the extra term comes back by adding a term); that record is nonempty
>    but lists no between-assertion.
> 6. **The ninth's cost, reachability, jointly free results and non-product
>    count survive under C-M1** (D9–D11): the states and the changes are the
>    ninth's. Under C-M2 they do not as a *count of results*: the one-term
>    state asserting nothing is several recorded results — within the 2-term
>    5-round bound, six: the never-identified one at cost 1, the empty-record
>    one (identifying two isolated terms) at cost 3, and four more at cost 5
>    (`recorded.json`). The Lean `recorded_extra` shows only that two of them
>    differ. The fewest changes to the empty-record one is 3, not the size 1
>    (computed).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/ninth/seed_prompt.md
+++ prompt/twelfth/seed_prompt.md
@@ -7 +7 @@
-A change is exactly one of: identifying two terms; removing an assertion; adding a term; adding an assertion. Nothing else is a change. Identifying two terms replaces both by one term in every assertion.
+A change is exactly one of: identifying two terms; removing an assertion; adding a term; adding an assertion. Nothing else is a change. Identifying two terms replaces both by one term in every assertion. Identifying two terms records, for each relation, which assertions of those two terms become one assertion. The record is kept with the result.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | Results beyond the declared bounds | open as a listing | ninth frontier; 9:D11 | — | 9:O2 | — |
| O2 | Lean record of other-term groups vs the 2×2 block | open in Lean | paper §9; Python `record_rel` outgoing/incoming | — | — | a Lean identity of those two records |
```

## Implementation and reuse

Python package dependencies found in imports: `ninth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/__init__.py) | twelfth: the seed of 'prompt/twelfth/seed_prompt.md', identification records. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/__main__.py) | 'python -m twelfth': regenerate the computed files of 'evidence/twelfth/'.; Names: run_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/changes.py) | Changes of the twelfth seed: the ninth's four kinds, each identification with a record.; Names: record_of_change, recorded_perform |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/cost.py) | The fewest changes that reach a result, under the twelfth seed.; Names: recorded_cost |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py) | Writes 'evidence/twelfth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, compare_with_ninth, ninth_ok, write_given, write_records, records_summary, records_ok, write_run, write_recorded, recorded_ok, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py) | Attempting every change of the twelfth seed, recording identification records.; Names: Attempt, attempt, Exploration, explore, performed, count_shortest_sequences, RecordedExploration, recorded_order, explore_recorded, recorded_performed |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py) | Statements about identification records, and witnesses that they do not follow.; Names: empty_record, nonempty_record, differs, r_became_one, restored, determined, RecordVerdict, verdicts, record_verdicts, record_of_ident |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/invariants.py) | Checks that identification records behave as declared.; Names: RecordCheck, check_records |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/leanreport.py) | 'python -m twelfth.leanreport': build 'lean4/' and record what the twelfth library rests on.; Names: report, main |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/reach.py) | Reachability between results of the twelfth seed.; Names: recorded_reachable |
| [record.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py) | Per-relation identification records of the twelfth seed.; Names: RelRecord, empty_rel, IdentRecord, other_relation, zero_relation, record_rel, record_of, record_determined_by_rel, became_one, restores_listed |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/state.py) | Two-relation states without names, and the unchosen recorded reading (twelfth seed).; Names: Recorded, recorded_start |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_twelfth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate_twelfth.py)
- [code/lean_report_twelfth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_twelfth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/MANIFEST.sha256)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/attempts_bound2_rounds3.jsonl)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/lean_axioms.txt)
- [recorded.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/recorded.json)
- [records_bound2_rounds3.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/records_bound2_rounds3.csv)
- [records_bound2_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/records_bound2_rounds8.csv)
- [records_bound3_rounds5.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/records_bound3_rounds5.csv)
- [records_bound3_rounds6.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/records_bound3_rounds6.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/summary.json)
- [summary_bound2_rounds3.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/summary_bound2_rounds3.json)
- [summary_bound2_rounds8.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/summary_bound2_rounds8.json)
- [summary_bound3_rounds5.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/summary_bound3_rounds5.json)
- [summary_bound3_rounds6.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twelfth/summary_bound3_rounds6.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Twelfth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Twelfth.lean)
- [lean4/Twelfth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Twelfth/Axioms.lean)
- [lean4/Twelfth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Twelfth/Compare.lean)
- [lean4/Twelfth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Twelfth/Rename.lean)
- [lean4/Twelfth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Twelfth/State.lean)
- [lean4/Twelfth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Twelfth/Step.lean)

## Test source files

- [tests/test_twelfth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twelfth_changes.py): 2 statically named test definitions.
- [tests/test_twelfth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twelfth_evidence.py): 9 statically named test definitions.
- [tests/test_twelfth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twelfth_explore.py): 2 statically named test definitions.
- [tests/test_twelfth_follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twelfth_follows.py): 1 statically named test definitions.
- [tests/test_twelfth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twelfth_launchers.py): 1 statically named test definitions.
- [tests/test_twelfth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twelfth_leanreport.py): 3 statically named test definitions.
- [tests/test_twelfth_record.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twelfth_record.py): 2 statically named test definitions.

## Further source navigation

- [research/twelfth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twelfth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
