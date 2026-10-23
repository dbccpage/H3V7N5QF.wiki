# Derivation 10: tenth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows once every change records a leftover**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_tenth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [ninth](derivation_ninth) |
| Input seed | [prompt/tenth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/tenth/seed_prompt.md) |
| Task | [prompt/tenth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/tenth/prompt.md) |
| Findings paper | [paper/tenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/tenth/paper.md) |
| Claim ledger | [paper/tenth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/tenth/claim_ledger.md) |
| Change history | [paper/tenth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/tenth/change_log.md) |
| Python package | `tenth`; 12 tracked files |
| Lean package / library | `lean4` / `Tenth`; 6 tracked Lean files |
| Test files / named definitions | 7 / 22; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/tenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/tenth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The tenth seed is the ninth (nothing given, two relations, four kinds,
>    nothing forbidden) with one passage added: after every change, record what
>    that change leaves. A leftover is not an assertion. Three outcomes:
>    nothing left; a leftover that a later change of the four kinds can clear;
>    a leftover that none of them can.
> 2. **Leftover is not a third relation.** Under the chosen reading C-L1 it is
>    recorded on the change, not as a multiplicity beside `r` and `s` (D6,
>    `no_third_rel`). The unchosen reading C-L2 that tags a result with leftover
>    is kept: that tag is a third *record* of the result, not a third relation
>    (D12, `tagged_extra`).
> 3. **The three outcomes split the ninth's changes.** Additions leave nothing
>    (D3, `leftover_addTerm`, `leftover_addAssertion`). A removal leaves a
>    leftover cleared by adding that same assertion (D4, `clears_remove`) and
>    not by a change of the other relation (D5, `other_rel_not_clear`). An
>    identification leaves a leftover that a later change can clear when some
>    one change restores the start up to writing (two terms asserting nothing:
>    D7, `leftover_identify_twoEmpty`) and a leftover that none of them can
>    otherwise. Which of the two is decided by the start alone: the leftover
>    is clearable exactly when one of the two identified terms is bare, in no
>    assertion of either relation (D8, proved in §4 and checked against the
>    search on every identification). All three outcomes are inhabited
>    (`given.json`).
> 4. **A leftover of one relation does not constrain the other.** A removal in
>    `r` is not restored by adding an assertion of `s` (D5). An identification
>    leftover is not of one relation (identification acts on both). Under C-L1
>    later changes of either relation remain the ninth's list.
> 5. **The ninth's cost, reachability, jointly free results and non-product
>    count survive under C-L1** (D9–D11): the states and the changes are the
>    ninth's. Under C-L2 they do not: the one-term state asserting nothing is
>    two tagged results, and the clearable tag costs 3 against size 1 (D12:
>    a route of 3 in Lean, `tagged_cost_fails`; that 3 is the fewest is
>    computed).
> 6. The first seed's obstruction is not restored: every change is performed;
>    leftover is three-way and is not a bar.

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/ninth/seed_prompt.md
+++ prompt/tenth/seed_prompt.md
@@ -8,0 +9,2 @@
+After every change, record what that change leaves. A leftover is not an assertion. Nothing left, a leftover that a later change of the four kinds can clear, and a leftover that none of them can, are three outcomes. Declare which, for every change.
+
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| D8 | An identification is restored by one later change iff one of the two terms is bare (in no assertion of either relation); so identifying two terms with an assertion between them is not | derived (paper §4) + computed | paper §4 D8 proof; `code/tenth/invariants.py` `bare_criterion`, compared with the search `restores_in_one` on every identification of every run (`identify_disagreements` empty); `given.json` `two_term_between_identify_leftover`. Not in Lean (O1) | — | — | an identification of two non-bare terms restored by one change, or of a bare term not restored |
| O1 | Lean of D8 | open in Lean | paper §4 D8; Python `bare_criterion` against `restores_in_one` | — | — | a Lean proof of the bare-term criterion |
| O2 | `leftoverOf s.swap t.swap = leftoverOf s t` for identifications | open in Lean | `leftover_swap_addTerm`, `_remove`; 9:D16 `Step9.swap` | — | — | a counterexample under swap |
| O3 | Results beyond the declared bounds | open as a listing | ninth frontier; 9:D11 | — | 9:O2 | — |
```

## Implementation and reuse

Python package dependencies found in imports: `ninth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/__init__.py) | tenth: the seed of 'prompt/tenth/seed_prompt.md', leftover outcomes on the ninth's changes. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/__main__.py) | 'python -m tenth': regenerate the computed files of 'evidence/tenth/'.; Names: run_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/changes.py) | Changes of the tenth seed: the ninth's four kinds, each with a leftover outcome.; Names: leftover_counts, other_clears, tagged_perform |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/cost.py) | The fewest changes that reach a result, under the tenth seed.; Names: tagged_cost |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/evidence.py) | Writes 'evidence/tenth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, compare_with_ninth, ninth_ok, write_given, write_leftovers, leftover_summary, leftovers_ok, write_run, write_tagged, tagged_ok, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/explore.py) | Attempting every change of the tenth seed, recording leftover, and the unchosen tagged reading.; Names: Attempt, attempt, Exploration, explore, performed, count_shortest_sequences, leftover_performed, TaggedExploration, tagged_order, explore_tagged, tagged_performed |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/follows.py) | Statements about leftover, and witnesses that they do not follow (tenth seed).; Names: leaves_nothing, leaves_clearable, leaves_uncleared, LeftoverVerdict, verdicts, leftover_verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/invariants.py) | Checks that leftover outcomes split the ninth's changes as declared.; Names: bare, bare_criterion, LeftoverCheck, check_leftovers |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/leanreport.py) | 'python -m tenth.leanreport': build 'lean4/' and record what the tenth library rests on.; Names: report, main |
| [leftover.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/leftover.py) | Leftover outcomes of a change of the tenth seed.; Names: LeftOver, other_relation, clearing_change, restores_in_one, leftover_of |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/reach.py) | Reachability between results of the tenth seed.; Names: tagged_reachable |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/tenth/state.py) | Two-relation states without names, and the unchosen tagged reading (tenth seed).; Names: Tagged, tagged_start |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_tenth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/generate_tenth.py)
- [code/lean_report_tenth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/lean_report_tenth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/MANIFEST.sha256)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/attempts_bound2_rounds3.jsonl)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/lean_axioms.txt)
- [leftovers_bound2_rounds3.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/leftovers_bound2_rounds3.csv)
- [leftovers_bound2_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/leftovers_bound2_rounds8.csv)
- [leftovers_bound3_rounds5.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/leftovers_bound3_rounds5.csv)
- [leftovers_bound3_rounds6.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/leftovers_bound3_rounds6.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/summary.json)
- [summary_bound2_rounds3.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/summary_bound2_rounds3.json)
- [summary_bound2_rounds8.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/summary_bound2_rounds8.json)
- [summary_bound3_rounds5.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/summary_bound3_rounds5.json)
- [summary_bound3_rounds6.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/summary_bound3_rounds6.json)
- [tagged.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/tenth/tagged.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Tenth.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Tenth.lean)
- [lean4/Tenth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Tenth/Axioms.lean)
- [lean4/Tenth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Tenth/Compare.lean)
- [lean4/Tenth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Tenth/Rename.lean)
- [lean4/Tenth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Tenth/State.lean)
- [lean4/Tenth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Tenth/Step.lean)

## Test source files

- [tests/test_tenth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_tenth_changes.py): 3 statically named test definitions.
- [tests/test_tenth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_tenth_evidence.py): 9 statically named test definitions.
- [tests/test_tenth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_tenth_explore.py): 2 statically named test definitions.
- [tests/test_tenth_follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_tenth_follows.py): 1 statically named test definitions.
- [tests/test_tenth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_tenth_launchers.py): 1 statically named test definitions.
- [tests/test_tenth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_tenth_leanreport.py): 3 statically named test definitions.
- [tests/test_tenth_leftover.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_tenth_leftover.py): 3 statically named test definitions.

## Further source navigation

- [research/tenth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/tenth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
