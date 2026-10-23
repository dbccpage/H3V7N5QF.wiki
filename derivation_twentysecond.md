# Derivation 22: twentysecond

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **Two relations, nothing given, and a pair asserted in both relations taken out: what follows**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_twentysecond)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [ninth](derivation_ninth) |
| Input seed | [prompt/twentysecond/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/twentysecond/seed_prompt.md) |
| Task | [prompt/twentysecond/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/twentysecond/prompt.md) |
| Findings paper | [paper/twentysecond/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/twentysecond/paper.md) |
| Claim ledger | [paper/twentysecond/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/twentysecond/claim_ledger.md) |
| Change history | [paper/twentysecond/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/twentysecond/change_log.md) |
| Python package | `twentysecond`; 12 tracked files |
| Lean package / library | `lean4_core` / `Twentysecond`; 14 tracked Lean files |
| Test files / named definitions | 5 / 51; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/twentysecond/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/twentysecond/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The seed is the ninth's with one sentence changed: two results that differ
>    only by an `xry` and an `xsy` asserted together are also the same result.
>    States, the empty beginning and the four kinds of change are the ninth's;
>    only *when two states are one result* changes.
> 2. **Sameness.** The sameness the changed sentence generates is exactly: equally
>    many terms and, after one rewriting of the terms, the same *excess*
>    `M_r(x, y) − M_s(x, y)` at every ordered pair (D1; `gen_iff_same`,
>    `same_iff_excess`, `genW_iff_sameW`). Every result has one *plain state* up to
>    writing — at every pair at most one relation asserts — and a result is an
>    excess function (a whole number of either sign at each ordered pair) on its
>    terms, up to rewriting.
> 3. **In the ninth no addition undoes an earlier addition; here one does.**
>    In the ninth every addition raises the size by one and the ninth's sameness
>    keeps the size, so a non-empty run of additions never returns to its start's
>    result, in any writing (D5; `ninth_additions_never_return_every_writing`).
>    Here adding `xry` and then `xsy` returns to the result before both
>    (`addition_undoes_addition`) — the start and the two outcomes are three
>    different ninth results (`addition_undoes_not_in_ninth`). On every state, adding `xsy` has the
>    result of removing `xry` (`same_remove_add_partner`). At a fixed writing two
>    additions in a row return exactly when they are one pair in the two relations
>    (`two_additions_return_iff`); after a rewriting other pairs can too
>    (`given.json`).
> 4. **Fewest changes.** The fewest changes from what is given to a result is
>    `n + Σ |excess|` — the terms plus the assertions of its plain state, which is
>    the ninth's cost of the plain state (D4; `fewest_changes`,
>    `fewest_changes_every_writing`). The ninth's size of any other state of the
>    result exceeds it by twice the pairs that state asserts together
>    (`size_eq_phi_add_together`). A shortest sequence is additions only, never
>    adds both relations at one pair, and every state along it is plain
>    (`shortest_additions`, `shortest_all_plain`). Every change changes the parity
>    of the cost (`Step.phi_parity`), so no change keeps a result in its round and
>    none returns to its own result (`Step.not_same`); the ninth's "every change
>    moves the cost by exactly one" fails: an identification can lower it by any
>    odd number (D6).
> 5. **Which changes lower what is recorded, and by how much** (D6). What is
>    recorded for a result is read on its plain state: its terms, its assertions
>    in `r`, in `s` (reading C-R). Adding a term: never lowers (terms `+1`).
>    Adding `xqy`: lowers the assertions by exactly one when the result asserts the
>    pair in the other relation, raises them by one otherwise (`record_add`).
>    Removing `xqy`: lowers them by exactly one when the result asserts `xqy`,
>    raises them by one otherwise — possible from a state asserting the pair in
>    both relations (`record_remove`). Identifying two terms: lowers the terms by
>    one and the assertions by an even number `2c ≥ 0` (`record_identify`), any
>    even number (`identify_takes`: `c` copies of `0r1` and of `1s0` lose all `2c`
>    at once). In the ninth only a removal (one assertion) and an identification
>    (one term) lower it, and no addition does (`ninth_record_add`).
> 6. **Which of the ninth's results remain different.** The ninth's results that
>    assert no pair in both relations remain pairwise different, in every writing
>    (`plain_states_stay_apart_every_writing`), and every ninth result is the same
>    here as exactly one of them (`same_plainSt`, `together_plain`). A merge loses
>    exactly the pairs asserted together, `min(M_r, M_s)` at each pair
>    (`count_together`): a ninth state is determined by its result and that common
>    part (`state_of_result_and_together`); with it go the ninth's size, both
>    totals, each part as a seventh state, and the joint statement "some pair
>    asserted in both relations" (`merge_loses`). Computed: of the ninth's 22 021
>    results with two terms and 12 rounds, 17 786 merge away into 4 235 results
>    here; one result takes in up to 70 of them (K4).
> 7. **Relating the seed to the earlier ones.** The ninth's states do not map one
>    to one into this seed's results (witness: `a` and `a; ara asa`,
>    `ninth_not_one_to_one`), and no map carrying every ninth addition to the same
>    addition here can keep them apart (`carried_additions_merge`). The seventh's
>    states do (D8): a seventh state read as asserting nothing with `s` (`ofR`) is
>    its own plain state, every seventh change is carried to a change of the same
>    kind (`Step7.embed`, `Reach7.embed`), and two seventh states give one result
>    exactly when they are one seventh result (`ofR_same_iff`, and in every
>    writing `ofR_sameW_iff`). The map back (`readBack`) reads the plain state: its
>    `r` part if it asserts nothing with `s`, "none" otherwise; it returns the
>    original on every mapped state (`readBack_ofR`), answers exactly the embedded
>    results (`same_ofR_of_readBack`), and answers "none" on the one-term result
>    asserting `asa` once (`readBack_asa`), **the smallest such result**: every
>    result answered "none" costs at least two changes (`readBack_none_phi`) and the
>    only one costing two is it (`readBack_none_smallest`). The eighth's and the
>    first's states carry names that results here forget: not one to one (D8).
> 8. **What of the ninth holds here.** Reachability (a result reaches another
>    exactly when the other has a term or the first is empty) holds, re-proved
>    (`reach_criterion`); the empty state is never returned to
>    (`empty_never_returned`). The exchange of the two relations is still a
>    symmetry of results, cost and reachability, and now negates every excess
>    (`same_swap_iff`, `phi_swap`, `excess_swap`, `Step.swap`). The cost holds on
>    plain states only (cost = size exactly there). The ninth's "the relations
>    interact through the terms alone" fails for results: adding `xsy` can take
>    `xry` out of a result's plain state. The ninth's one-term interleaving count
>    `C(p + q, p)` fails: a one-term result has one shortest sequence (the
>    seventh's 7:D11 is back). The ninth's count fails: here each cycle of pairs
>    of a rewriting contributes `(1 + x^L)/(1 − x^L)`, and with at most two terms
>    the results of round `r` are `[r = 0] + [r ≥ 1]·one(r − 1) + [r ≥ 2]·two(r − 2)`,
>    `one(0) = 1`, `one(t) = 2`, `two(0) = 1`, `two(t) = 4t(t² + 2)/3 + [t even]·t`
>    — of order `r³`, the ninth's being of order `r⁷` (D11): 31 391 855 results
>    with at most two terms within the seed's 100 rounds, given by formula.
> 9. **Readings kept.** The chosen reading (C-J1) takes the extra `xry` and `xsy`
>    on one pair of terms. Kept and computed: C-J2 (any `xry` with any `usv`:
>    a result is its terms and `Σ M_r − Σ M_s`), and C-J3 (only `x ≠ y`: loops not
>    merged); under C-J3 a change of a result depends on the state taken, and
>    round 3 already holds infinitely many results (D15).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/ninth/seed_prompt.md
+++ prompt/twentysecond/seed_prompt.md
@@ -9 +9 @@
-Attempt every change, fewest additions first. For every result, record how many terms and assertions it adds to what is given. Two results that differ only in how their terms are written are the same result.
+Attempt every change, fewest additions first. For every result, record how many terms and assertions it adds to what is given. Two results that differ only in how their terms are written, or only by an `xry` and an `xsy` asserted together, are the same result.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | A closed form for the shortest-sequence counts with two or more terms. | open | computed per result (K5) | — | — | a closed form checked against the computed counts would close it |
| O2 | Results beyond the bounds, listed. | open | counted by formula (D11) | — | — | a listing beyond the bounds would close it |
| O3 | Lean statements of D11–D15 and of the first seed's witness. | open | proved in the paper, checked by computation | — | — | Lean proofs of these statements would close it |
```

## Implementation and reuse

Python package dependencies found in imports: `fourth`, `ninth`, `seventh`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/__init__.py) | The twenty-second derivation: the ninth seed with pairs asserted together made one result. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/__main__.py) | 'python -m twentysecond': write 'evidence/twentysecond/', or check that it regenerates.; Names: main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/changes.py) | Changes of the twenty-second seed: the ninth's four kinds, attempted on results.; Names: result_changes, attempt_count, merge_loss, removal_move, pad, add_r_then_s, padded_removals, predicted_move |
| [embed.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/embed.py) | The seventh's states in, the map back, and the ninth's results merged.; Names: embed, read_back, smallest_none, ninth_image |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py) | Writes 'evidence/twentysecond/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, JointCheck, one_term_asa, check_results, check_changes, compare_with_seventh, compare_with_ninth, check_sameness, check_readings, check_reach, audit, attempt_record, write_given, write_run, write_reach, write_log, write_counts, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/explore.py) | Attempting every change of the twenty-second seed on results, round by round, from the empty state.; Names: order, Attempt, Exit, Exploration, attempt, explore, performed, count_shortest_sequences |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/follows.py) | What does not follow: the ninth's statements about a result, read on its plain state.; Names: Verdict, verdict, verdicts |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/leanreport.py) | Build 'lean4_core/' (library 'Twentysecond') and record the axioms of every cited theorem.; Names: outside_allowed, report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/orbits.py) | Counting the results of the twenty-second seed without listing them.; Names: all_pair_cycles, count_results, layer_counts, counts_within, one_term_count, two_term_count, two_term_count_by_parts, two_term_round_count |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/reach.py) | Reachability between results under the twenty-second seed.; Names: reachable, reach_graph, reachable_in_graph |
| [readings.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py) | The unchosen readings C-J2 and C-J3 of the changed sentence, computed at a small bound.; Names: key_j2, rep_j2, cost_j2, explore_j2, round_count_j2, reduce_j3, cost_j3, explore_j3, count_j3, padding_witness |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py) | States, the excess, the plain state and the result (twenty-second seed).; Names: excess, common, together_count, plain, is_plain, result_of, same, recorded, cost, written |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/lean_report_twentysecond.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/lean_report_twentysecond.py)
- [code/run_twentysecond.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/run_twentysecond.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/MANIFEST.sha256)
- [added_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/added_bound2_rounds24.csv)
- [added_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/added_bound3_rounds10.csv)
- [added_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/added_bound5_rounds8.csv)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/attempts_bound2_rounds3.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/counts.csv)
- [follows_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/follows_bound2_rounds24.csv)
- [follows_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/follows_bound3_rounds10.csv)
- [follows_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/follows_bound5_rounds8.csv)
- [frontier_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/frontier_bound2_rounds24.csv)
- [frontier_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/frontier_bound3_rounds10.csv)
- [frontier_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/frontier_bound5_rounds8.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/lean_axioms.txt)
- [reach_bound3_rounds4.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/reach_bound3_rounds4.csv)
- [readings.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/readings.json)
- [results_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/results_bound2_rounds24.csv)
- [results_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/results_bound3_rounds10.csv)
- [results_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/results_bound5_rounds8.csv)
- [rounds_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/rounds_bound2_rounds24.csv)
- [rounds_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/rounds_bound3_rounds10.csv)
- [rounds_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/rounds_bound5_rounds8.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/twentysecond/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4_core/Twentysecond.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond.lean)
- [lean4_core/Twentysecond/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Axioms.lean)
- [lean4_core/Twentysecond/Basic.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Basic.lean)
- [lean4_core/Twentysecond/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Cost.lean)
- [lean4_core/Twentysecond/Merge.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Merge.lean)
- [lean4_core/Twentysecond/Plain.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Plain.lean)
- [lean4_core/Twentysecond/Reach.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Reach.lean)
- [lean4_core/Twentysecond/Record.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Record.lean)
- [lean4_core/Twentysecond/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Rename.lean)
- [lean4_core/Twentysecond/Same.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Same.lean)
- [lean4_core/Twentysecond/Seventh.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Seventh.lean)
- [lean4_core/Twentysecond/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/State.lean)
- [lean4_core/Twentysecond/Swap.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Swap.lean)
- [lean4_core/Twentysecond/Undo.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4_core/Twentysecond/Undo.lean)

## Test source files

- [tests/test_twentysecond_embed_readings.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_twentysecond_embed_readings.py): 6 statically named test definitions.
- [tests/test_twentysecond_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_twentysecond_evidence.py): 17 statically named test definitions.
- [tests/test_twentysecond_explore_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_twentysecond_explore_orbits.py): 9 statically named test definitions.
- [tests/test_twentysecond_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_twentysecond_launchers.py): 8 statically named test definitions.
- [tests/test_twentysecond_state_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_twentysecond_state_changes.py): 11 statically named test definitions.

## Further source navigation

- [research/twentysecond/check_counts.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/twentysecond/check_counts.py)
- [research/twentysecond/check_earlier.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/twentysecond/check_earlier.py)
- [research/twentysecond/make_axioms_file.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/twentysecond/make_axioms_file.py)
- [research/twentysecond/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/twentysecond/reading_the_seed.md)
- [research/twentysecond/show_follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/twentysecond/show_follows.py)
- [research/twentysecond/show_summary.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/twentysecond/show_summary.py)
- [research/twentysecond/timing.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/twentysecond/timing.py)
- [research/twentysecond/try_audit.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/twentysecond/try_audit.py)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
