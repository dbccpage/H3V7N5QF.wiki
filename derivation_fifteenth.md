# Derivation 15: fifteenth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows once reaching a result does not make it admitted**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_fifteenth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [ninth](derivation_ninth) |
| Input seed | [prompt/fifteenth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/fifteenth/seed_prompt.md) |
| Task | [prompt/fifteenth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/fifteenth/prompt.md) |
| Findings paper | [paper/fifteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fifteenth/paper.md) |
| Claim ledger | [paper/fifteenth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fifteenth/claim_ledger.md) |
| Change history | [paper/fifteenth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fifteenth/change_log.md) |
| Python package | `fifteenth`; 12 tracked files |
| Lean package / library | `lean4` / `Fifteenth`; 6 tracked Lean files |
| Test files / named definitions | 7 / 23; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/fifteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fifteenth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The fifteenth seed is the ninth (nothing given, two relations, four
>    kinds, nothing forbidden) with one passage added: a result of the
>    changes is reached; whether it is admitted is not given by the
>    reaching; record for every result whether it is admitted; reaching a
>    result does not make it admitted.
> 2. **Admission is independent of the two relations** — by construction of
>    the chosen reading C-A1. The record is `admitted`/`not-admitted`, which is
>    not an assertion of `r` or of `s` and names no relation (D3). Admission of
>    a result asserting only in `r` is the same record as admission of a result
>    asserting only in `s` (D5), the record being relation-blind; the
>    consistency check compares a result with its own `r/s` exchange.
> 3. **Every reached result can be admitted** — this is the chosen reading
>    C-A1, not a derived fact: reaching leaves not-admitted (D4), and recording
>    admission is a separate act, not one of the four kinds (D6). Nothing else
>    is a change (G6).
> 4. **An admitted result does not constrain the other relation** (D5, D8) —
>    again by construction: admission is of the result, not of a projection.
>    Both `Step9.remove` exist on `twoBoth`.
> 5. **The ninth's cost, reachability, jointly free results and non-product
>    count survive under C-A1** (D9–D11): the states and the changes are the
>    ninth's. Under C-A2 they do not as a count of results: the one-term
>    state asserting nothing is two tagged results, and the admitted copy costs
>    2 against size 1 (D12: a route of 2 in Lean, `tagged_cost_fails`, an upper
>    bound; that 2 is the fewest is computed).
> 6. Admission is not a third relation — by construction (the state is `NDSt`).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/ninth/seed_prompt.md
+++ prompt/fifteenth/seed_prompt.md
@@ -8,0 +9,2 @@
+A result of the changes is reached. Whether it is admitted is not given by the reaching. Record for every result whether it is admitted. Reaching a result does not make it admitted.
+
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | Results beyond the declared bounds | open | ninth frontier; 9:D11 two-term closed form | — | 9:O bounds | a complete run of 100 rounds within minutes |
| O2 | A Lean function `Step9 s t → Admission` | open in Lean | paper §9; Python `admission_of_reaching`; Lean `reaching` is of the result, not a `Step9` | — | — | a definition eliminating `Step9` into `Admission` without `Prop`→`Type` |
```

## Implementation and reuse

Python package dependencies found in imports: `ninth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/__init__.py) | fifteenth: the seed of 'prompt/fifteenth/seed_prompt.md', reaching does not admit. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/__main__.py) | 'python -m fifteenth': regenerate the computed files of 'evidence/fifteenth/'.; Names: run_ok, main |
| [admission.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/admission.py) | Admission records of a result of the fifteenth seed.; Names: Admission, not_admitted_record, admitted_record, other_relation, admission_of_reaching, can_admit, admission_is_a_kind |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/changes.py) | Changes of the fifteenth seed: the ninth's four kinds, each reaching a not-admitted result.; Names: admission_counts, tagged_perform, tagged_admit, admission_of_outcome |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/cost.py) | The fewest changes that reach a result, under the fifteenth seed.; Names: tagged_cost |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/evidence.py) | Writes 'evidence/fifteenth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, compare_with_ninth, ninth_ok, write_given, write_admissions, admission_summary, admissions_ok, write_run, write_tagged, tagged_ok, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/explore.py) | Attempting every change of the fifteenth seed, recording admission, and the unchosen tagged reading.; Names: Attempt, attempt, Exploration, explore, performed, count_shortest_sequences, admission_performed, TaggedExploration, tagged_order, explore_tagged, tagged_performed |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/follows.py) | Statements about admission records, and witnesses that they do not follow.; Names: is_not_admitted, is_admitted, is_assertion_record, can_be_admitted, AdmissionVerdict, verdicts, admission_verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/invariants.py) | Checks that admission records behave as declared.; Names: AdmissionCheck, check_admissions |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/leanreport.py) | 'python -m fifteenth.leanreport': build 'lean4/' and record what the fifteenth library rests on.; Names: report, main |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/reach.py) | Reachability between results of the fifteenth seed.; Names: tagged_reachable |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifteenth/state.py) | Two-relation states without names, and the unchosen tagged reading (fifteenth seed).; Names: Tagged, tagged_start |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_fifteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/generate_fifteenth.py)
- [code/lean_report_fifteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/lean_report_fifteenth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/MANIFEST.sha256)
- [admissions_bound2_rounds3.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/admissions_bound2_rounds3.csv)
- [admissions_bound2_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/admissions_bound2_rounds8.csv)
- [admissions_bound3_rounds5.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/admissions_bound3_rounds5.csv)
- [admissions_bound3_rounds6.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/admissions_bound3_rounds6.csv)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/attempts_bound2_rounds3.jsonl)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/lean_axioms.txt)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/summary.json)
- [summary_bound2_rounds3.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/summary_bound2_rounds3.json)
- [summary_bound2_rounds8.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/summary_bound2_rounds8.json)
- [summary_bound3_rounds5.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/summary_bound3_rounds5.json)
- [summary_bound3_rounds6.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/summary_bound3_rounds6.json)
- [tagged.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifteenth/tagged.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Fifteenth.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifteenth.lean)
- [lean4/Fifteenth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifteenth/Axioms.lean)
- [lean4/Fifteenth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifteenth/Compare.lean)
- [lean4/Fifteenth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifteenth/Rename.lean)
- [lean4/Fifteenth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifteenth/State.lean)
- [lean4/Fifteenth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifteenth/Step.lean)

## Test source files

- [tests/test_fifteenth_admission.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifteenth_admission.py): 3 statically named test definitions.
- [tests/test_fifteenth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifteenth_changes.py): 3 statically named test definitions.
- [tests/test_fifteenth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifteenth_evidence.py): 10 statically named test definitions.
- [tests/test_fifteenth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifteenth_explore.py): 2 statically named test definitions.
- [tests/test_fifteenth_follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifteenth_follows.py): 1 statically named test definitions.
- [tests/test_fifteenth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifteenth_launchers.py): 1 statically named test definitions.
- [tests/test_fifteenth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifteenth_leanreport.py): 3 statically named test definitions.

## Further source navigation

- [research/fifteenth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/fifteenth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
