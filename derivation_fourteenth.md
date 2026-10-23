# Derivation 14: fourteenth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows once leftover is a writing that is not an assertion**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_fourteenth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [ninth](derivation_ninth) |
| Input seed | [prompt/fourteenth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/fourteenth/seed_prompt.md) |
| Task | [prompt/fourteenth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/fourteenth/prompt.md) |
| Findings paper | [paper/fourteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fourteenth/paper.md) |
| Claim ledger | [paper/fourteenth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fourteenth/claim_ledger.md) |
| Change history | [paper/fourteenth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fourteenth/change_log.md) |
| Python package | `fourteenth`; 12 tracked files |
| Lean package / library | `lean4` / `Fourteenth`; 6 tracked Lean files |
| Test files / named definitions | 7 / 22; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/fourteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fourteenth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The fourteenth seed is the ninth (nothing given, two relations, four
>    kinds, nothing forbidden) with one passage added: after every change,
>    record what that change leaves. A leftover is written neither `xry` nor
>    `xsy`. A leftover is not an assertion and is not an answer.
> 2. **Leftover cannot be identified with an assertion of `r` or of `s`.** It
>    is written neither `xry` nor `xsy` and is not an assertion (G15, D3,
>    `leftover_not_assertion`). A leftover of a removal is the pair written
>    `xℓy` with a third letter `ℓ`.
> 3. **Clearing leftover is not one of the four kinds.** Leftover is not a
>    term and not an assertion; leftover is not an answer; nothing else is a
>    change (D6, `clearing_not_a_kind`, `leftover_remove_ne_nothing`). Adding
>    the corresponding `xry` after a removal restores the *state* (a ninth
>    fact about terms and multiplicities) and leaves leftover-as-writing
>    untouched: leftover of that later addition is nothing (`leftoverAdd`).
> 4. **Leftover of one relation is leftover of the other, as writings.** A
>    removal of `(x, y)` in `r` and a removal of `(x, y)` in `s` have the same
>    leftover writing `xℓy` — by construction, since the writing names no
>    relation (D5). Both changes exist on a state that asserts the pair in each
>    relation (`twoBoth_remove_r`, `twoBoth_remove_s`, now in the axiom report).
> 5. **The ninth's cost, reachability, jointly free results and non-product
>    count survive under C-F1** (D9–D11): the states and the changes are the
>    ninth's. Under C-F2 they do not as a count of results: the one-term state
>    asserting nothing is three tagged results — tagged nothing at cost 1, and a
>    pair tag `0ℓ0` and a merge tag `∼0`, both at cost 3 against size 1 (D12).
>    A route of 3 to the pair tag is shown in Lean (`tagged_cost_fails`, an
>    upper bound); that 3 is the fewest is computed.
> 6. Leftover is not a third relation (`no_third_rel`). The tenth's
>    three-outcome grading is a different seed.

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/ninth/seed_prompt.md
+++ prompt/fourteenth/seed_prompt.md
@@ -8,0 +9,2 @@
+After every change, record what that change leaves. A leftover is written neither `xry` nor `xsy`. A leftover is not an assertion and is not an answer.
+
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | Results beyond the declared bounds | open | ninth frontier; 9:D11 two-term closed form | — | 9:O bounds | a complete run of 100 rounds within minutes |
| O2 | A Lean function `Step9 s t → LeftWriting` | open in Lean | paper §9; Python `leftover_of`; Lean `leftoverRemove` takes the pair, not a `Step9` | — | — | a definition eliminating `Step9` into `LeftWriting` without `Prop`→`Type` |
```

## Implementation and reuse

Python package dependencies found in imports: `ninth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/__init__.py) | fourteenth: the seed of 'prompt/fourteenth/seed_prompt.md', leftover as a writing. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/__main__.py) | 'python -m fourteenth': regenerate the computed files of 'evidence/fourteenth/'.; Names: run_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/changes.py) | Changes of the fourteenth seed: the ninth's four kinds, each with a leftover writing.; Names: leftover_counts, tagged_perform, leftover_of_outcome |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/cost.py) | The fewest changes that reach a result, under the fourteenth seed.; Names: tagged_cost |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py) | Writes 'evidence/fourteenth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, compare_with_ninth, ninth_ok, write_given, write_leftovers, leftover_summary, leftovers_ok, write_run, write_tagged, tagged_ok, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py) | Attempting every change of the fourteenth seed, recording leftover writing, and the unchosen tagged reading.; Names: Attempt, attempt, Exploration, explore, performed, count_shortest_sequences, leftover_performed, TaggedExploration, tagged_order, explore_tagged, tagged_performed |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/follows.py) | Statements about leftover writings, and witnesses that they do not follow.; Names: leaves_nothing, leaves_pair, leaves_merge, is_assertion_writing, LeftoverVerdict, verdicts, leftover_verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/invariants.py) | Checks that leftover writings behave as declared.; Names: LeftoverCheck, check_leftovers |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leanreport.py) | 'python -m fourteenth.leanreport': build 'lean4/' and record what the fourteenth library rests on.; Names: report, main |
| [leftover.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leftover.py) | Leftover writings of a change of the fourteenth seed.; Names: LeftWriting, leftover_nothing, leftover_pair, leftover_merge, leftover_merge_survivor, other_relation, leftover_of, clearing_is_a_kind |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/reach.py) | Reachability between results of the fourteenth seed.; Names: tagged_reachable |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/state.py) | Two-relation states without names, and the unchosen tagged reading (fourteenth seed).; Names: Tagged, tagged_start, canonical_tagged |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_fourteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/generate_fourteenth.py)
- [code/lean_report_fourteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/lean_report_fourteenth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/MANIFEST.sha256)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/attempts_bound2_rounds3.jsonl)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/lean_axioms.txt)
- [leftovers_bound2_rounds3.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/leftovers_bound2_rounds3.csv)
- [leftovers_bound2_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/leftovers_bound2_rounds8.csv)
- [leftovers_bound3_rounds5.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/leftovers_bound3_rounds5.csv)
- [leftovers_bound3_rounds6.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/leftovers_bound3_rounds6.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/summary.json)
- [summary_bound2_rounds3.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/summary_bound2_rounds3.json)
- [summary_bound2_rounds8.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/summary_bound2_rounds8.json)
- [summary_bound3_rounds5.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/summary_bound3_rounds5.json)
- [summary_bound3_rounds6.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/summary_bound3_rounds6.json)
- [tagged.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourteenth/tagged.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Fourteenth.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourteenth.lean)
- [lean4/Fourteenth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourteenth/Axioms.lean)
- [lean4/Fourteenth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourteenth/Compare.lean)
- [lean4/Fourteenth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourteenth/Rename.lean)
- [lean4/Fourteenth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourteenth/State.lean)
- [lean4/Fourteenth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourteenth/Step.lean)

## Test source files

- [tests/test_fourteenth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourteenth_changes.py): 3 statically named test definitions.
- [tests/test_fourteenth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourteenth_evidence.py): 8 statically named test definitions.
- [tests/test_fourteenth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourteenth_explore.py): 2 statically named test definitions.
- [tests/test_fourteenth_follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourteenth_follows.py): 1 statically named test definitions.
- [tests/test_fourteenth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourteenth_launchers.py): 1 statically named test definitions.
- [tests/test_fourteenth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourteenth_leanreport.py): 3 statically named test definitions.
- [tests/test_fourteenth_leftover.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourteenth_leftover.py): 4 statically named test definitions.

## Further source navigation

- [research/fourteenth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/fourteenth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
