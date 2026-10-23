# Derivation 24: twentyfourth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **Two relations, nothing given, raising, and filled terms: what follows**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_twentyfourth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [twentythird](derivation_twentythird) |
| Input seed | [prompt/twentyfourth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/twentyfourth/seed_prompt.md) |
| Task | [prompt/twentyfourth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/twentyfourth/prompt.md) |
| Findings paper | [paper/twentyfourth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentyfourth/paper.md) |
| Claim ledger | [paper/twentyfourth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentyfourth/claim_ledger.md) |
| Change history | [paper/twentyfourth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentyfourth/change_log.md) |
| Python package | `twentyfourth`; 13 tracked files |
| Lean package / library | `lean4_core` / `Twentyfourth`; 11 tracked Lean files |
| Test files / named definitions | 4 / 45; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/twentyfourth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentyfourth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. **The seed** is the twenty-third's with a fifth kind of change — filling
>    one term — and one sentence added: a filled term `x` balances when `xrx`
>    and `xsx` are asserted equally often; for every result, record which filled
>    terms balance. It does not say what filling does beyond making the term
>    filled; the sameness sentence says nothing of filled terms.
> 2. **Reading.** A state is the twenty-third's state and a set of filled terms;
>    filling marks a term and changes nothing asserted (C-F1); a rewriting
>    carries the filled terms, pairs asserted together and raising touch none,
>    and two results differing in their filled terms are two results (C-S);
>    identifying two terms fills the one term when either was (C-I1). Unchosen
>    readings of filling (a count, adding the loops, adding what balances) and
>    of identifying (filled only when both were, never) are kept (§3).
> 3. **The twenty-third's question.** Its record — terms, and the assertions in
>    `r` and in `s` of a state asserting the fewest — shows *whether* a result is
>    the one asserting nothing on as many terms (it records no assertion exactly
>    then: `record_whether`) but **not which terms keep it from being it**:
>    `a b; ara` and `a b; arb` record the same and are kept by one term and by
>    two terms together; `a b c; ara asb` and `a b c; arb bsa` record the same
>    and are kept by one term and only by three together
>    (`record23_does_not_show_which`, `record23_does_not_show_which_three`). Among
>    the twenty-third's results within three terms and six rounds, 17 of its 37
>    records hold results kept by different numbers of terms.
> 4. **Balance belongs to the result**: a filled term balances exactly when its
>    loop's excess `e(x, x) = M_r(x, x) − M_s(x, x)` is zero, and that is the same
>    in every state of the result and in every writing (`Same24.balances`,
>    `SameW24.balances`).
> 5. **Which results filled terms that do not balance tell apart from a result
>    with nothing asserted on as many terms** (the same terms filled): exactly
>    those with a filled term whose loop's excess is not zero (`told_iff`,
>    `told_not_nothing`). **Which they cannot**: every other result that is not
>    the one asserting nothing, of three kinds (`not_told_cases`) — a loop of
>    non-zero excess only at unfilled terms, one filling away from being told
>    (`told_after_fill`); every loop zero and a two-way sum `e(x, y) + e(y, x)`
>    not zero; every loop and two-way sum zero and a sum around three terms not
>    zero. For the last two kinds **no filling ever tells**
>    (`never_told_of_loops_zero`): filling is a one-term probe and sees only
>    loops. Witnesses: `a; ara` with `a` filled (told), `a b; brb` with `a` filled
>    (one filling away), `a b; arb` and `a b c; arb bsa` with every term filled
>    (never). One identification can turn the two-term kind into a told one:
>    `a b; arb` both filled, `a` and `b` identified, is `a; ara` filled
>    (`identify_tells`).
> 6. **Fewest changes** to a result: its terms, its filled terms, and the fewest
>    assertions among its states — `n + |F| + min_g Σ |e(x, y) + g(x) − g(y)|`,
>    the twenty-third's cost plus the number of filled terms (`cost24_eq`), the
>    same in every writing (`cost24_every_writing`). A shortest sequence adds
>    terms, adds assertions and fills, and nothing else (`shortest24`).
> 7. **Relating the seed to the earlier ones.** The twenty-third maps in one to
>    one: its states read with no term filled, each of its changes a change here
>    of the same kind (`same24_ofSt_iff`, `Step.toStep24`, `sameW24_ofSt_iff`); so
>    no two of its results are made one, and the merge loses nothing
>    (`no_merge`). **The map back** — a result with no filled term to its
>    twenty-third result, "none" otherwise — returns the original on every
>    mapped result (`readBack_ofSt`) and answers "none" exactly with a filled
>    term (`readBack_none_iff`); **the smallest result answered "none" is one
>    term, filled, nothing asserted, at cost two, the only one at that cost**
>    (`smallest_none`, `smallest_none_unique`). The forgetting map answers every
>    result but merges results that differ in their filled terms
>    (`forget_merges`).
> 8. **What of the twenty-third holds here.** Its cost holds on the results
>    with no filled term (`cost24_ofSt`) and gains one per filled term
>    elsewhere; its parity — every change moves the cost by an odd number —
>    fails exactly for identifying two filled terms, which moves it by an even
>    number (`identify_two_filled_even`: `a b` both filled costs 4, identified
>    costs 2). Its reachability fails under C-I1: **a filled term never goes
>    away** (`Reach24.hasFilled`), and a result reaches another exactly when the
>    other has a term or the first is empty, and the other has a filled term or
>    the first has none (`reach24_criterion`, `twentythird_criterion_fails`);
>    under C-I2 and C-I3 the twenty-third's criterion holds (`i2_unfills`,
>    computed). The exchange of the two relations holds, balance included
>    (`same24_swap_iff`, `balances_swap`, `told_swap`, `cost24_swap`,
>    `reach24_swap`).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/twentythird/seed_prompt.md
+++ prompt/twentyfourth/seed_prompt.md
@@ -7 +7 @@
-A change is exactly one of: identifying two terms; removing an assertion; adding a term; adding an assertion. Nothing else is a change. Identifying two terms replaces both by one term in every assertion.
+A change is exactly one of: identifying two terms; removing an assertion; adding a term; adding an assertion; filling one term. Nothing else is a change. Identifying two terms replaces both by one term in every assertion. A filled term `x` balances when `xrx` and `xsx` are asserted equally often; for every result, record which filled terms balance.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | A closed form of the cost with four or more terms. | open | 23:O1 | — | no change (the filled terms add their number) | — |
| O2 | Lean statements of the counts, of the C-I2 and C-I3 criteria beyond `i2_unfills`, of C-F4's results. | open (proved in the paper, computed) | paper D11, D15, §3 | — | — | — |
| O3 | A closed form of the number of shortest sequences with two or more terms. | open | `results_*.csv` | — | — | — |
| O4 | Whether some map from an earlier seed other than the twenty-third, carrying each change to some change, is one to one. | open | 23:O4 | — | no change | — |
```

## Implementation and reuse

Python package dependencies found in imports: `fourth`, `ninth`, `twentysecond`, `twentythird`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/__init__.py) | The twenty-fourth derivation: the twenty-third seed with filling one term made a change. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/__main__.py) | 'python -m twentyfourth': write 'evidence/twentyfourth/', or check that it regenerates.; Names: main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/changes.py) | Changes of the twenty-fourth seed: the four kinds of the twenty-third, and filling one term.; Names: Reading, Fill, kind_of, written, is_raising, moves, perform24 |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/cost.py) | The fewest changes to a result, and what is recorded for it.; Names: cost, cost_counted, potential |
| [embed.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/embed.py) | The twenty-third seed mapped in, the two maps back, and the twenty-third's record question.; Names: lift_key, read_back, forget_key, smallest_none, Comparison, compare_with_twentythird, record_witnesses, RecordQuestion, record_question, unfilled_key |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/evidence.py) | Writes 'evidence/twentyfourth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, FillCheck, key_text, outcome_key, align, class_from_key, check_results, check_sequences, check_changes, check_respect, compare_twentythird, check_read_back, check_forget, check_reach, check_sameness, check_readings, check_record_question, audit, write_run, write_counts, write_log, write_reach, write_given, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/explore.py) | Changes performed on states, round by round, from the empty state; the results formed afterwards.; Names: order, Attempt, Exit, Exploration, explore_states, performed, Grouped, group, explore, shortest_sequences |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/follows.py) | What does not follow: statements read on the states of a result asserting the fewest.; Names: some_term_filled, every_term_filled, every_filled_term_balances, told_apart, unbalanced_loops_filled, unchanged_by_exchange, Verdict, verdict, on_base, verdicts |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/leanreport.py) | Build 'lean4_core/' (library 'Twentyfourth') and record the axioms of every cited theorem.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/orbits.py) | Counting the results of the twenty-fourth seed without the exploration.; Names: one_term_count, one_term_sequences, two_term_count, two_term_count_by_points, two_term_round_count, three_term_counts, listing_counts, counts_within, layer_counts |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/reach.py) | Reachability between results under the twenty-fourth seed, for each reading of identifying.; Names: reachable, search_graph, reached_by_search |
| [readings.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/readings.py) | The unchosen readings, and the sameness the seed's clauses generate on states with filled terms.; Names: box_fstates, fill_steps, generated_classes, identification_outcomes |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfourth/state.py) | States with filled terms, the results of the twenty-fourth seed, and the record of which filled terms balance.; Names: FState, empty, of_state, forget, plain, swap, rewrite, canonical, state_of, result_key, forget_caches, same, balances, unbalanced_filled, key_balance, balance_record, told, tell_class, keeping_size, keeping_terms |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/lean_report_twentyfourth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_twentyfourth.py)
- [code/run_twentyfourth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/run_twentyfourth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/MANIFEST.sha256)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/attempts_bound2_rounds3.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/counts.csv)
- [follows_bound2_rounds16.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/follows_bound2_rounds16.csv)
- [follows_bound3_rounds9.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/follows_bound3_rounds9.csv)
- [follows_bound5_rounds7.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/follows_bound5_rounds7.csv)
- [frontier_bound2_rounds16.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/frontier_bound2_rounds16.csv)
- [frontier_bound3_rounds9.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/frontier_bound3_rounds9.csv)
- [frontier_bound5_rounds7.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/frontier_bound5_rounds7.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/lean_axioms.txt)
- [reach_bound2_rounds4.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/reach_bound2_rounds4.csv)
- [readings.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/readings.json)
- [results_bound2_rounds16.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/results_bound2_rounds16.csv)
- [results_bound3_rounds9.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/results_bound3_rounds9.csv)
- [results_bound5_rounds7.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/results_bound5_rounds7.csv)
- [rounds_bound2_rounds16.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/rounds_bound2_rounds16.csv)
- [rounds_bound3_rounds9.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/rounds_bound3_rounds9.csv)
- [rounds_bound5_rounds7.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/rounds_bound5_rounds7.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfourth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4_core/Twentyfourth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth.lean)
- [lean4_core/Twentyfourth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth/Axioms.lean)
- [lean4_core/Twentyfourth/Basic.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth/Basic.lean)
- [lean4_core/Twentyfourth/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth/Cost.lean)
- [lean4_core/Twentyfourth/Map.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth/Map.lean)
- [lean4_core/Twentyfourth/Reach.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth/Reach.lean)
- [lean4_core/Twentyfourth/Record.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth/Record.lean)
- [lean4_core/Twentyfourth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth/Rename.lean)
- [lean4_core/Twentyfourth/Same.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth/Same.lean)
- [lean4_core/Twentyfourth/Swap.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth/Swap.lean)
- [lean4_core/Twentyfourth/Tell.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfourth/Tell.lean)

## Test source files

- [tests/test_twentyfourth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentyfourth_evidence.py): 19 statically named test definitions.
- [tests/test_twentyfourth_explore_embed.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentyfourth_explore_embed.py): 9 statically named test definitions.
- [tests/test_twentyfourth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentyfourth_launchers.py): 7 statically named test definitions.
- [tests/test_twentyfourth_state_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentyfourth_state_changes.py): 10 statically named test definitions.

## Further source navigation

- [research/twentyfourth/check_earlier.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/check_earlier.py)
- [research/twentyfourth/make_axioms_file.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/make_axioms_file.py)
- [research/twentyfourth/probe_choice.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/probe_choice.lean)
- [research/twentyfourth/probe_decidable.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/probe_decidable.lean)
- [research/twentyfourth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/reading_the_seed.md)
- [research/twentyfourth/show_follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/show_follows.py)
- [research/twentyfourth/show_summary.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/show_summary.py)
- [research/twentyfourth/try_audit.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/try_audit.py)
- [research/twentyfourth/try_bite.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/try_bite.py)
- [research/twentyfourth/try_bounds.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/try_bounds.py)
- [research/twentyfourth/try_counts.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/try_counts.py)
- [research/twentyfourth/try_small_plan.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfourth/try_small_plan.py)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
