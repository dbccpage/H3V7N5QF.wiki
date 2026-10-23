# Derivation 16: sixteenth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows once a recorded leftover feeds back into the state**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_sixteenth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [fourteenth](derivation_fourteenth) |
| Input seed | [prompt/sixteenth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/sixteenth/seed_prompt.md) |
| Task | [prompt/sixteenth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/sixteenth/prompt.md) |
| Findings paper | [paper/sixteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/sixteenth/paper.md) |
| Claim ledger | [paper/sixteenth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/sixteenth/claim_ledger.md) |
| Change history | [paper/sixteenth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/sixteenth/change_log.md) |
| Python package | `sixteenth`; 13 tracked files |
| Lean package / library | `lean4` / `Sixteenth`; 7 tracked Lean files |
| Test files / named definitions | 9 / 47; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/sixteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/sixteenth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The sixteenth seed is the fourteenth with one sentence changed: a recorded
>    leftover `xℓy` may be admitted, adding the assertion `xry` or the assertion
>    `xsy`; an unadmitted leftover is not an assertion. The unadmitted leftovers
>    must therefore be carried by the state (C-R1): a state is a ninth state
>    together with its *record*, a count of unadmitted leftovers per ordered
>    pair; an admission is a change of the fourth kind (adding an assertion),
>    performed by admitting.
> 2. **Removing an assertion and admitting its leftover into the same relation
>    is the identity** on the state, record included (D1, Lean
>    `remove_admit_same`; 0 failures on the 7 494 removals checked within 3
>    terms and 8 rounds). **Admitting it into the other relation is a result
>    different from the start and from the direct addition** (D2,
>    `remove_admit_other_ne`, `remove_admit_other_ne_direct`): its ninth state is
>    the direct addition's (`remove_admit_other_st`); no *ninth* state is new —
>    what is new is the pairing with an emptier record.
> 3. **The feedback does not terminate.** A removal followed by the admission of
>    its leftover into the same relation is a two-change cycle at every state
>    with an assertion (D9, `cycle2_assert16`, `admit_remove_unbounded`); a term
>    added and identified away is one at every state with a term (`cycle2_16`);
>    the record is unbounded (D7: the results of round `k` with one term number
>    `(⌊(k−1)/2⌋+1)(⌈(k−1)/2⌉+1)`, every larger record in reach). A finite
>    bound on terms and rounds is declared (C8′), the frontier exported, and
>    completeness within it certified by an independent count (D8).
> 4. **The cost of a result is its potential, the ninth's size plus twice its
>    record** (D3, `fewest_changes16`): a term, a direct assertion and a removal
>    raise the potential by one, an admission and an identification lower it by
>    one. **No shortest sequence from the empty beginning admits or identifies**
>    (D4, `no_fall_on_shortest16`): an assertion that arrives by admission costs
>    three changes where a direct addition costs one (`admission_costs_three`).
>    The ninth's cost survives exactly on the results with an empty record
>    (`fewest_changes16_of_empty_record`) and fails off them
>    (`ninth_cost_fails_off_empty_record`: one term with one leftover recorded
>    costs 3 against size 1).
> 5. **The mass — both totals plus the record — never falls** (D5,
>    `Reach16.mass_le`), so the ninth's has-a-term criterion fails: `ara` once
>    never returns to the one-term state asserting nothing
>    (`has_term_criterion_fails16`), and reachability among the results with a
>    term is one-way again (`one_way16`). What decides reachability is that the
>    mass is *carried*: a result reaches another exactly when the first is empty
>    or some map of its terms into the other's terms sends at most each pair's
>    mass onto it (D6, computed: the criterion agrees with breadth-first search
>    on all 27 889 ordered pairs of the 167 results within 3 terms and 5 rounds;
>    the ninth's criterion admits 17 624 of those pairs and this seed refuses
>    them, never the reverse).
> 6. **The results are every well-formed state** — a ninth state with any
>    record over its terms (D8, `result16_iff`); the ninth's results are exactly
>    those with an empty record, at the ninth's rounds and with the ninth's
>    shortest-sequence counts (`results_ninth_iff16`, `ninth_round_survives`;
>    computed again on 7 271 results). The count is the orbit count with a third
>    factor `1 / (1 − x^{2L})` per cycle of pairs (D8): 10 697 results within 3
>    terms and 8 rounds against the ninth's 7 271; it is not a product of the
>    ninth's count and the record's (76 against 68 with two terms at weight 3).
> 7. **What survives** (§9): the ninth's results (as the empty-record results),
>    jointly free results, the one-way exit from the empty state, the exchange
>    symmetry, and the size as the cost on the empty-record results survive; the
>    size as the cost in general, the has-a-term criterion, mutual reachability
>    among the states with a term, and the add-then-remove cycle fail. Of the
>    fourteenth: "leftover of `r` is leftover of `s`" survives and gains force
>    (it is what admits an `r` leftover into `s`); "an unadmitted leftover is not
>    an assertion" survives with that qualifier and no further; "clearing
>    leftover is not one of the four kinds" fails (an admission clears a leftover
>    and is a change of the fourth kind); "leftover is not a third multiplicity"
>    is re-examined: the record is a count per pair in the state, but it is not
>    a third relation — no addition raises it, only a removal does, and only an
>    admission lowers it.

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/fourteenth/seed_prompt.md
+++ prompt/sixteenth/seed_prompt.md
@@ -9 +9 @@
-After every change, record what that change leaves. A leftover is written neither `xry` nor `xsy`. A leftover is not an assertion and is not an answer.
+After every change, record what that change leaves. A leftover is written neither `xry` nor `xsy`. A recorded leftover `xℓy` may be admitted, adding the assertion `xry` or the assertion `xsy`; an unadmitted leftover is not an assertion.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | Results beyond the declared bounds | open: the frontier exported; the series gives every round | `frontier_*.csv`, `counts.csv` | — | 9:O2 | a larger run |
| O2 | A reachability criterion for the set reading C-R2 | open: neither the ninth's nor the carrying criterion agrees with search | `alternatives.json` | — | — | a criterion agreeing with search |
| O3 | The sufficiency half of the carrying criterion in Lean | open: computed on 27 889 pairs; necessity in Lean through the mass | `summary.json` (`reachability`); Lean `Reach16.mass_le` | — | — | the Lean proof |
| O4 | The diagonal mass in Lean | open: computed (`diagonal_mass_fell` empty) | `summary.json` | — | — | the Lean proof |
| O5 | A closed form for the shortest-sequence counts with two or more terms | open: exact counts within the bounds | `results_*.csv` | — | 9:O1 | a formula |
```

## Implementation and reuse

Python package dependencies found in imports: `eighth`, `fifth`, `fourteenth`, `fourth`, `ninth`, `sixth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/__init__.py) | sixteenth: the seed of 'prompt/sixteenth/seed_prompt.md', a recorded leftover that feeds back. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/__main__.py) | 'python -m sixteenth': regenerate the computed files of 'evidence/sixteenth/'.; Names: run_ok, reach_ok, counts_ok, given_ok, alternatives_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py) | Changes of the sixteenth seed: the ninth's four kinds on a state with a record, and the admission.; Names: Change16, is_addition16, is_admission, is_direct_addition, raises_potential, admissions_of, changes16, first_changes16, attempt_counts16, perform16 |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/cost.py) | The fewest changes that reach a result, and what no change lowers, under the sixteenth seed.; Names: potential, cost16, cost_ninth, mass, diag_mass, raises_by_one, lowers_by_one |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py) | Writes 'evidence/sixteenth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, attempt_record, write_given, result_rows, frontier_rows, compare_with_ninth, ninth_ok, record_summary, records_ok, write_run, write_log, write_reach, write_counts, write_alternatives, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py) | Attempting every change of the sixteenth seed from the empty state, round by round.; Names: order16, Attempt16, Exit16, Exploration16, attempt16, explore16, performed16, count_shortest_sequences16, sequences_exact16, cycle16, returns_in_two |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py) | Statements about a state with a record, and about a change, with witnesses that they do not follow.; Names: on_state, nothing_recorded, something_recorded, some_recorded_pair_asserted, every_recorded_pair_unasserted, Verdict16, verdicts16, is_admission, leaves_admissible, ChangeVerdict, change_verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/invariants.py) | Checks that the feedback behaves as declared, on every change within a bound.; Names: RecordCheck, check_records |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/leanreport.py) | 'python -m sixteenth.leanreport': build 'lean4/' and record what the sixteenth library rests on.; Names: report, main |
| [leftover.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/leftover.py) | Leftover writings under the sixteenth seed: the fourteenth's, and which of them may be admitted.; Names: leftover_of16, admissible, admissions_of_writing, unadmitted_is_assertion |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/orbits.py) | Counting the results of the sixteenth seed without listing them.; Names: count_results16, ninth_part, product_count16, layer_counts16, counts_within16, one_term_round_count, two_term_round_count16 |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py) | Reachability between results under the sixteenth seed: the mass is carried, never lost.; Names: mass_ok, carrying_maps, carries, reachable16, reachable_ninth, mutual16, reachable_by_search16, reach_graph16, reachable_in_graph16 |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py) | States of the sixteenth seed: a two-relation state together with its record of unadmitted leftovers.; Names: Reading, RState, empty16, of_ninth, to_ninth, written16, rewrite16, canonical16, same16, forget_canonical_forms16, swap16, add_term16, add_assertion16, remove16, admit16, identify16, has_term16 |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_sixteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate_sixteenth.py)
- [code/lean_report_sixteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_sixteenth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/MANIFEST.sha256)
- [alternatives.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/alternatives.json)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/attempts_bound2_rounds3.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/counts.csv)
- [follows_bound2_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/follows_bound2_rounds10.csv)
- [follows_bound3_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/follows_bound3_rounds8.csv)
- [follows_bound4_rounds7.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/follows_bound4_rounds7.csv)
- [frontier_bound2_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/frontier_bound2_rounds10.csv)
- [frontier_bound3_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/frontier_bound3_rounds8.csv)
- [frontier_bound4_rounds7.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/frontier_bound4_rounds7.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/lean_axioms.txt)
- [reach_bound3_rounds5.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/reach_bound3_rounds5.csv)
- [results_bound2_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/results_bound2_rounds10.csv)
- [results_bound3_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/results_bound3_rounds8.csv)
- [results_bound4_rounds7.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/results_bound4_rounds7.csv)
- [rounds_bound2_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/rounds_bound2_rounds10.csv)
- [rounds_bound3_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/rounds_bound3_rounds8.csv)
- [rounds_bound4_rounds7.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/rounds_bound4_rounds7.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixteenth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Sixteenth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixteenth.lean)
- [lean4/Sixteenth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixteenth/Axioms.lean)
- [lean4/Sixteenth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixteenth/Compare.lean)
- [lean4/Sixteenth/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixteenth/Cost.lean)
- [lean4/Sixteenth/Reach.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixteenth/Reach.lean)
- [lean4/Sixteenth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixteenth/State.lean)
- [lean4/Sixteenth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixteenth/Step.lean)

## Test source files

- [tests/test_sixteenth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixteenth_changes.py): 4 statically named test definitions.
- [tests/test_sixteenth_cost_reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixteenth_cost_reach.py): 3 statically named test definitions.
- [tests/test_sixteenth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixteenth_evidence.py): 16 statically named test definitions.
- [tests/test_sixteenth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixteenth_explore.py): 6 statically named test definitions.
- [tests/test_sixteenth_follows_invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixteenth_follows_invariants.py): 3 statically named test definitions.
- [tests/test_sixteenth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixteenth_launchers.py): 1 statically named test definitions.
- [tests/test_sixteenth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixteenth_leanreport.py): 3 statically named test definitions.
- [tests/test_sixteenth_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixteenth_orbits.py): 3 statically named test definitions.
- [tests/test_sixteenth_state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixteenth_state.py): 8 statically named test definitions.

## Further source navigation

- [research/sixteenth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/sixteenth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
