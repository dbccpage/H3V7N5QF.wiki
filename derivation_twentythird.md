# Derivation 23: twentythird

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **Two relations, nothing given, pairs asserted together taken out, and raising: what follows**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_twentythird)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [twentysecond](derivation_twentysecond) |
| Input seed | [prompt/twentythird/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/twentythird/seed_prompt.md) |
| Task | [prompt/twentythird/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/twentythird/prompt.md) |
| Findings paper | [paper/twentythird/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentythird/paper.md) |
| Claim ledger | [paper/twentythird/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentythird/claim_ledger.md) |
| Change history | [paper/twentythird/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentythird/change_log.md) |
| Python package | `twentythird`; 12 tracked files |
| Lean package / library | `lean4_core` / `Twentythird`; 10 tracked Lean files |
| Test files / named definitions | 5 / 40; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/twentythird/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentythird/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. **The seed** is the twenty-second's with its sameness sentence extended —
>    two results that differ only by raising terms are also the same result — and
>    one sentence added: raising a term `x` adds `xry` and `ysx` once for every
>    other term `y`. Raising is not a change. States, the empty beginning and the
>    four kinds of change are the twenty-second's (and the ninth's).
> 2. **Sameness.** Raising `x` moves the excess `e(u, v) = M_r(u, v) − M_s(u, v)`
>    by `+1` at `(x, y)` and `−1` at `(y, x)` for every other `y`, and touches no
>    loop (`excess_raise`). The sameness the three clauses generate is exactly:
>    equally many terms and, after one rewriting, excesses differing by
>    `g(x) − g(y)` at every ordered pair, for whole numbers `g(x)` (D1;
>    `gen3_iff_same3`, in every writing `genW3_iff_sameW3`).
> 3. **The twenty-second's question.** There, a *state* asserting something can
>    be the result asserting nothing on as many terms — exactly when it asserts
>    every pair equally often in both relations (`a; ara asa`) — but a *result*
>    whose plain state asserts something cannot: the excess is kept
>    (`same22_nothing_iff`, `state_asserting_something_is_nothing22`).
> 4. **Which results are the result asserting nothing, here.** Exactly those whose
>    loops have excess zero, whose two-way sums `e(x, y) + e(y, x)` are zero, and
>    whose sums around three terms `e(x, y) + e(y, z) + e(z, x)` are zero
>    (`same3_nothing_iff`, and in every writing `sameW3_nothing_iff`) —
>    equivalently, whose excess is `g(x) − g(y)`. `a b; arb bsa` (raising `a`) is
>    one; the twenty-second kept it apart (`raisedPair_nothing`,
>    `raisedPair_not_nothing22`). For each number of terms there is exactly one
>    such result, and from two terms on it holds infinitely many twenty-second
>    results.
> 5. **Every other result carries what shows it is not**: a loop, two terms, or
>    three terms whose sum is not zero, the same sum in every state of the result
>    (`Same3.loop`, `Same3.twoWay`, `Same3.around`). No longer sum is ever
>    needed; three terms can be: `a b c; arb bsa` has every loop and every
>    two-way sum zero and its sum around `a b c` is one (`arcThree_not_nothing`).
> 6. **Changes of a result depend on the state taken.** Adding a term to two
>    states of one result can give two results (`addTerm_not_respected`,
>    `step_of_same3_fails`), from two terms on; identifying two terms can, from
>    four terms on; adding an assertion never does, nor removing one from states
>    that both assert it (D4). So, as the
>    task says, the exploration performs changes on states and forms the results
>    afterwards.
> 7. **Fewest changes** to a result: its terms plus the fewest assertions among its
>    states, `n + min_g Σ |e(x, y) + g(x) − g(y)|` (D5; `cost3_iff`,
>    `cost3_iff_min`, in every writing `cost3_every_writing`). With at most two
>    terms: `n + Σ|loops| + |e(0, 1) + e(1, 0)|` (`cost3_two`); with three terms a
>    closed form in the loops, the two-way sums and the sum around; in general the
>    minimum is reached by raising sets of terms while the count falls, and the
>    loops and two-way sums do not fix it (`loops_and_two_way_do_not_fix_the_cost`:
>    costs 6 and 12 with the same loops and two-way sums). Every change changes
>    the cost by an odd number (`Step.cost3_odd`); performed on a state asserting
>    the fewest it raises it by at most one (`Step.cost3_le`); performed on
>    another state of the same result, adding a term raises it by `2k + 1` for
>    every `k` (`adding_a_term_raises_the_cost`).
> 8. **Which states of a result assert the fewest.** Exactly those asserting no
>    pair in both relations from which raising no set of terms (then taking out
>    the pairs asserted together) lowers the count (D7; `Fewest.plain`,
>    `fewest_iff`; the general criterion proved in the paper, checked on every
>    state explored). With two terms: no `xry` asserted together with `ysx`
>    (`fewest_two_iff`). Up to three terms single terms suffice; with four they
>    do not (`four_single_terms_do_not_find_the_fewest`). A result can have many
>    such states — up to 22 within the two-term run.
> 9. **Relating the seed to the earlier ones.** None of the twenty-second, the
>    ninth, the seventh or the first maps its states one to one into this seed's
>    results: `a b; arb arb` and `a b; arb bra` are two seventh results, two ninth
>    states and two twenty-second results in every writing, and one result here
>    (`seventh_pair_apart`, `twentysecond_pair_apart`, `ninth_pair_apart`,
>    `seventh_pair_merge`); for the first seed, `a b c; arb arc` and
>    `a b c; bra cra` (`first_pair_apart`, `first_pair_merge`); and any map
>    carrying additions to the same additions merges them
>    (`carried_additions_merge3`). **The map back** goes to the twenty-second's
>    results — a result's state asserting the fewest when that is one
>    twenty-second result up to writing, "none" otherwise (`ReadBack3`). It
>    returns `a b; arb` on itself (`readBack3_arb`), returns `a b` on
>    `a b; arb bsa` (`readBack3_raisedPair`), answers "none" on `a b; arb arb`
>    (`readBack3_none`), and answers on every result costing at most three
>    (`readBack3_some_of_cost_le_three`): **the smallest results answered "none"
>    cost four**; there are six, all with two terms, and the first in the
>    explorations' order is `a b; bsa bsb`.
> 10. **What of the twenty-second holds here.** Reachability holds
>     (`reach3_criterion`); the exchange of the two relations holds
>     (`same3_swap_iff`, `cost3_swap`, `reach3_swap`); the twenty-second's cost of
>     one of its results is the cost here exactly when that result asserts the
>     fewest of the result it falls in, and exceeds it by an even number
>     otherwise; "the results one change away do not depend on the state" fails
>     (item 6); its counts fail (two-term results recording `t` assertions number
>     `2t² + t + 1`).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/twentysecond/seed_prompt.md
+++ prompt/twentythird/seed_prompt.md
@@ -9 +9 @@
-Attempt every change, fewest additions first. For every result, record how many terms and assertions it adds to what is given. Two results that differ only in how their terms are written, or only by an `xry` and an `xsy` asserted together, are the same result.
+Attempt every change, fewest additions first. For every result, record how many terms and assertions it adds to what is given. Two results that differ only in how their terms are written, only by an `xry` and an `xsy` asserted together, or only by raising terms, are the same result. Raising a term `x` adds `xry` and `ysx` once for every other term `y`.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | A closed form of the cost with four or more terms; whether the best closed-walk bound equals it. | open | computed by descent (D5(c)) | — | — | a closed form checked against the computed costs, or a proof of the equality, would close it |
| O2 | Lean statements of the set criterion, the three-term closed form, which changes respect the sameness, and the counts. | open | proved in the paper, checked by computation | — | — | Lean proofs would close it |
| O3 | A closed form of the shortest-sequence counts with two or more terms. | open | computed per result | — | — | a closed form checked against `results_*.csv` would close it |
| O4 | Whether some map carrying each change of an earlier seed to some change here is one to one. | open | D9 refutes maps carrying additions to the same additions | — | — | such a map, or a proof that none exists |
```

## Implementation and reuse

Python package dependencies found in imports: `fourth`, `ninth`, `seventh`, `twentysecond`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/__init__.py) | The twenty-third derivation: the twenty-second seed with raising a term made part of sameness. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/__main__.py) | 'python -m twentythird': write 'evidence/twentythird/', or check that it regenerates.; Names: main |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/cost.py) | The fewest changes to a result, and the states of a result asserting the fewest.; Names: table_weight, masks, raise_set, descend, fewest, cost, record, set_moves_least, single_moves_least, together_free_of_opposites, least_tables, fewest_states, lower_bound, cost_closed, search_box, search_fewest |
| [embed.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/embed.py) | The earlier seeds mapped in, what the merge loses, and the map back.; Names: seventh_pair, first_pair, read_back, read_back_direct, smallest_none, returns_on_mapped, Merges, seventh_merges, order_part, canonical_seventh |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/evidence.py) | Writes 'evidence/twentythird/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, RaisingCheck, key_text, outcome_key, check_results, check_changes, check_respect, compare_with_plain, compare_with_ninth, compare_with_seventh, check_read_back, check_reach, check_sameness, check_readings, audit, four_term_witness, write_given, write_run, write_reach, write_log, write_counts, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/explore.py) | Changes performed on states, the results formed afterwards (reading C-E).; Names: Grouped, group_depths, group, explore, shortest_sequences |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/follows.py) | What does not follow: the earlier statements, read on the states of a result asserting the fewest.; Names: nothing_asserted_up_to_raising, unchanged_by_exchange_here, Verdict, verdict, one_state_asserting_the_fewest, verdicts |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/leanreport.py) | Build 'lean4_core/' (library 'Twentythird') and record the axioms of every cited theorem.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/orbits.py) | Counting the results of the twenty-third seed without the exploration.; Names: one_term_count, two_term_count, two_term_count_by_points, two_term_round_count, three_term_counts, tables, off_diagonal_tables, listing_counts, counts_within, layer_counts |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/reach.py) | Reachability between results under the twenty-third seed.; Names: reachable, search_graph, reached_by_search |
| [readings.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/readings.py) | The unchosen readings, and the sameness the seed's clauses generate, found by search.; Names: raise_all, box_states, steps_h1, generated_classes, key_j3, cost_j3, explore_j3 |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentythird/state.py) | Raising, the results of the twenty-third seed, and the sums that tell them apart.; Names: excess_table, plain_of, raise_term, raise_terms, shifted, normal_table, rewrite_table, result_key, align, forget_keys, same, nothing_key, two_way, around, total_excess, nothing_certificate, is_nothing, sum_profile |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/lean_report_twentythird.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_twentythird.py)
- [code/run_twentythird.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/run_twentythird.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/MANIFEST.sha256)
- [added_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/added_bound2_rounds24.csv)
- [added_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/added_bound3_rounds10.csv)
- [added_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/added_bound5_rounds8.csv)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/attempts_bound2_rounds3.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/counts.csv)
- [follows_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/follows_bound2_rounds24.csv)
- [follows_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/follows_bound3_rounds10.csv)
- [follows_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/follows_bound5_rounds8.csv)
- [frontier_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/frontier_bound2_rounds24.csv)
- [frontier_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/frontier_bound3_rounds10.csv)
- [frontier_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/frontier_bound5_rounds8.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/lean_axioms.txt)
- [reach_bound3_rounds4.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/reach_bound3_rounds4.csv)
- [readings.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/readings.json)
- [results_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/results_bound2_rounds24.csv)
- [results_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/results_bound3_rounds10.csv)
- [results_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/results_bound5_rounds8.csv)
- [rounds_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/rounds_bound2_rounds24.csv)
- [rounds_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/rounds_bound3_rounds10.csv)
- [rounds_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/rounds_bound5_rounds8.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentythird/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4_core/Twentythird.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentythird.lean)
- [lean4_core/Twentythird/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentythird/Axioms.lean)
- [lean4_core/Twentythird/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentythird/Cost.lean)
- [lean4_core/Twentythird/Fewest.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentythird/Fewest.lean)
- [lean4_core/Twentythird/Map.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentythird/Map.lean)
- [lean4_core/Twentythird/Nothing.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentythird/Nothing.lean)
- [lean4_core/Twentythird/Raise.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentythird/Raise.lean)
- [lean4_core/Twentythird/Reach.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentythird/Reach.lean)
- [lean4_core/Twentythird/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentythird/Rename.lean)
- [lean4_core/Twentythird/Same.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentythird/Same.lean)

## Test source files

- [tests/test_twentythird_embed_reach_readings.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentythird_embed_reach_readings.py): 5 statically named test definitions.
- [tests/test_twentythird_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentythird_evidence.py): 15 statically named test definitions.
- [tests/test_twentythird_explore_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentythird_explore_orbits.py): 4 statically named test definitions.
- [tests/test_twentythird_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentythird_launchers.py): 7 statically named test definitions.
- [tests/test_twentythird_state_cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentythird_state_cost.py): 9 statically named test definitions.

## Further source navigation

- [research/twentythird/check_earlier.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentythird/check_earlier.py)
- [research/twentythird/make_axioms_file.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentythird/make_axioms_file.py)
- [research/twentythird/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentythird/reading_the_seed.md)
- [research/twentythird/scratch_check.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentythird/scratch_check.py)
- [research/twentythird/try_audit.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentythird/try_audit.py)
- [research/twentythird/try_counts.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentythird/try_counts.py)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
