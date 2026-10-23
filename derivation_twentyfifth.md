# Derivation 25: twentyfifth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **Two relations, nothing given, raising, and filled triples that balance: what follows**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_twentyfifth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [twentythird](derivation_twentythird) |
| Input seed | [prompt/twentyfifth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/twentyfifth/seed_prompt.md) |
| Task | [prompt/twentyfifth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/twentyfifth/prompt.md) |
| Findings paper | [paper/twentyfifth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentyfifth/paper.md) |
| Claim ledger | [paper/twentyfifth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentyfifth/claim_ledger.md) |
| Change history | [paper/twentyfifth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentyfifth/change_log.md) |
| Python package | `twentyfifth`; 13 tracked files |
| Lean package / library | `lean4_core` / `Twentyfifth`; 10 tracked Lean files |
| Test files / named definitions | 5 / 45; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/twentyfifth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/twentyfifth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. **The seed** is the twenty-third's with a fifth kind of change, "filling
>    three different terms", and one sentence: three filled terms `x`, `y`, `z`
>    balance when, going from `x` to `y` to `z` and back to `x`, as many
>    assertions are written with `r` as with `s`; for every result, record which
>    filled terms balance. The seed does not say what filling does beyond making
>    three terms filled; the readings of §3 fill that silence, and every one that
>    gives other results is computed.
> 2. **Balance is the twenty-third's sum around three terms.** Going from `x` to
>    `y` goes along `xry` and `xsy` (reading C-B1), so a filled triple balances
>    when `e(x, y) + e(y, z) + e(z, x) = 0`, `e` the excess `M_r − M_s`. That sum is
>    kept by every clause of the sameness (23:D2), by going round from another
>    term, and is negated by exchanging the relations: **which filled triples
>    balance is a record of the result** (`Same25.balanced_iff`, `around_norm`,
>    `balanced_swap`).
> 3. **The twenty-third's question: its record shows whether, not which.** The
>    twenty-third recorded a result's terms and its assertions in `r` and in `s`.
>    That record shows *whether* a result is the one asserting nothing on as many
>    terms — it records no assertion exactly then (`record_shows_whether`) — but
>    not *which* terms keep it from being so: `a b; ara` and `a b; arb` record
>    the same (two terms, one assertion in `r`) and are kept from nothing by one
>    term (a loop) and by two terms (a two-way sum) (`record_pair_two_terms`);
>    `a b c; ara bsb`, `a b c; arb bsc` and `a b c; arb bsa` record the same and
>    are kept by one, two and three terms (`record_does_not_show_which_terms`).
>    In the five-term run 55 of the 90 records are shared by results kept by
>    sets of terms of different sizes.
> 4. **Told, here: exactly by a filled triple that does not balance.** A result
>    asserting nothing balances every filled triple (`nothing_balanced`), so a
>    result is told from the result asserting nothing on as many terms by filled
>    terms that do not balance exactly when one of its filled triples does not
>    balance (`told_iff`); a told result is the same as no result asserting
>    nothing (`told_not_nothing`); in every writing (`SameW25.told_iff`). Each such
>    triple is a set of terms keeping the result from nothing.
> 5. **Not told, although not the result asserting nothing:** every result with
>    nothing filled — all results with at most two terms among them; results
>    differing from nothing only at loops, which no triple goes along
>    (`around_add_loop`, `loop_unseen`); results whose sums around are zero on the
>    filled triples and not elsewhere — a two-way sum can be seen one way round
>    and not the other (`arb_one_way`), and filled triples force the balance of
>    others only as far as a rank condition allows (D7). **No filling tells** a
>    result whose every sum around three different terms, both ways round, is
>    zero: with three terms, the two-way sums adding up to zero and the sum
>    around zero (`blind_three_iff`); with four, the two-way sums equal on the two
>    pairs of each split of the terms, the three values adding up to zero
>    (`blind_four`), with a four-term witness (`blind_four_not_nothing`); **with
>    five terms or more, only a result differing from nothing at loops**
>    (`blind_five`).
> 6. **Which sets of filled triples decide** (every loop and two-way sum zero,
>    all filled triples balancing, the result is the one asserting nothing):
>    exactly those whose sums around have rank `C(n − 1, 2)` on such excesses; the
>    triples through one term decide (`cone_decides`); with four terms exactly the
>    sets holding three of the four triples; with five terms 3 of the 6 sets of
>    six triples up to writing, and every set of eight or more (`decide.csv`).
> 7. **Fewest changes** to a result: the twenty-third's cost of its assertions
>    plus the number of its filled triples,
>    `n + min_g Σ |e(x, y) + g(x) − g(y)| + |F|` (`cost25_eq`; with nothing filled
>    exactly the twenty-third's, `cost25_embed_iff`; in every writing,
>    `cost25_every_writing`).
> 8. **Relating the seed to the earlier ones.** **The twenty-third maps one to
>    one**: its states read with nothing filled are one result here exactly when
>    they are one result there, in every writing (`embed_same_iff`,
>    `embed_sameW_iff`), and each of its changes is carried to the same change
>    (`embed_step`, `embed_reach`). The twenty-second, the ninth, the seventh and
>    the first do not (their pairs stay merged, `seventh_pair_merge25`,
>    `first_pair_merge25`). **The map back** gives the twenty-third result of a
>    result with nothing filled and "none" otherwise; it returns the original on
>    every mapped result (`readBack25_embed`); every result it answers "none" on
>    costs at least four (`readBack25_none_cost`), and **the smallest is `a b c`
>    with one triple filled and nothing asserted** — cost four, one result in
>    every writing (`readBack25_none_smallest_writing`). No two twenty-third
>    results are made one: nothing is lost by a merge; forgetting the filled
>    triples loses them and their record (`forget_loses`).
> 9. **What of the twenty-third holds here.** Its cost holds exactly on the
>    results with nothing filled; elsewhere the cost here is larger by the number
>    of filled triples; **its parity of the cost fails** — identifying two terms of a
>    filled triple can move the cost by an even number (`parity_fails`: four to
>    two); "a change from a state asserting the fewest raises the cost by at most
>    one" and "no change returns a state to its own result" hold
>    (`Step25.cost_le`, `Step25.not_same`). Reachability holds
>    (`reach25_criterion`: identifying down to one term drops every filled
>    triple) — under reading C-I3 it fails. The exchange of the two relations
>    holds, the balance record included (`same25_swap_iff`, `cost25_swap`,
>    `reach25_swap`, `told_swap`).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/twentythird/seed_prompt.md
+++ prompt/twentyfifth/seed_prompt.md
@@ -7 +7 @@
-A change is exactly one of: identifying two terms; removing an assertion; adding a term; adding an assertion. Nothing else is a change. Identifying two terms replaces both by one term in every assertion.
+A change is exactly one of: identifying two terms; removing an assertion; adding a term; adding an assertion; filling three different terms. Nothing else is a change. Identifying two terms replaces both by one term in every assertion. Three filled terms `x`, `y`, `z` balance when, going from `x` to `y` to `z` and back to `x`, as many assertions are written with `r` as with `s`, each counted as often as it is asserted; for every result, record which filled terms balance.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | A closed form of the cost of the assertions with four or more terms. | open | 23:O1; computed by descent | — | 23:O1 no change | a closed form checked against the computed costs would close it |
| O2 | Lean statements of the rank criterion in general, the four-term blind converse, the counts, and the readings. | open | proved in the paper, checked by computation | — | — | Lean proofs would close it |
| O3 | Which sets of filled triples decide with six terms or more, in words other than the rank. | open | computed up to five terms | — | — | a description checked against the rank would close it |
| O4 | Whether some map from the twenty-second's, ninth's, seventh's or first's states, carrying each change to some change, is one to one. | open | 23:O4 | — | 23:O4 no change | such a map, or a proof that none exists |
| O5 | A closed form for the number of shortest sequences to a result with filled triples. | open | computed per result (`results_*.csv`) | — | — | a closed form checked against the files would close it |
```

## Implementation and reuse

Python package dependencies found in imports: `fourth`, `ninth`, `twentysecond`, `twentythird`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/__init__.py) | The twenty-fifth derivation: the twenty-third seed with filling three terms made a change. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/__main__.py) | 'python -m twentyfifth': write 'evidence/twentyfifth/', or check that it regenerates.; Names: main |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/cost.py) | The fewest changes to a result, and what is recorded for it.; Names: cost, record |
| [embed.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/embed.py) | The twenty-third mapped in, the map back, and what forgetting the filled triples loses.; Names: read_back, read_back_of_mark, smallest_none, EmbedReport, compare_twentythird, seventh_pairs_merged, forget_fibres |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/evidence.py) | Writes 'evidence/twentyfifth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, FillingCheck, mark_text, psi, nothing_mark, check_results, check_counts, check_changes, check_embed, check_read_back, check_reach, check_decide, unseen_rows, check_readings, audit, check_whether, write_given, write_run, write_reach, write_log, write_counts, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/explore.py) | Changes performed on states, the results formed afterwards (the twenty-third's reading C-E, with fillings).; Names: order, Attempt, Exploration, explore_states, Grouped, group, explore, performed, shortest_sequences |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/follows.py) | What does not follow: the earlier statements and this seed's, read on the states of a result.; Names: some_triple_filled, every_filled_triple_balances, no_filling_tells_it, unchanged_by_exchange_with_fillings, Verdict, verdict, on_state, verdicts |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/leanreport.py) | Build 'lean4_core/' (library 'Twentyfifth') and record the axioms of every theorem it proves.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/orbits.py) | Counting the results of the twenty-fifth seed without the exploration.; Names: classes, stabilizer, fill_orbits, counts_within |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/reach.py) | Reachability between results under the twenty-fifth seed.; Names: reachable, search_graph, reached_by_search |
| [readings.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/readings.py) | The unchosen readings of filling and balance, explored at a small bound.; Names: Reading, balances_under, ReadingRun, explore_reading, i3_reach_failures |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/state.py) | Filled triples, the states that carry them, the five kinds of change, and the balance record.; Names: way_round, oriented_triples, FState, empty25, embed, written25, Filling, is_addition, carry, changes, perform, plain_state, rename_triples, rewrite25, canonical_state, result_mark, forget_marks, align, balances, balance_record, unbalanced, nothing_with, swap25 |
| [told.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfifth/told.py) | Which results filled triples that do not balance tell from a result asserting nothing, and which they cannot.; Names: told, record_differs_from_nothing, blind, blind_by_description, why_not_told, restrict, keeping_sets, keeping_sets_by_restriction, rank, antisymmetric_rows, decides, undecided_witness |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/lean_report_twentyfifth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_twentyfifth.py)
- [code/run_twentyfifth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/run_twentyfifth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/MANIFEST.sha256)
- [added_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/added_bound2_rounds24.csv)
- [added_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/added_bound3_rounds10.csv)
- [added_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/added_bound5_rounds8.csv)
- [attempts_bound3_rounds5.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/attempts_bound3_rounds5.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/counts.csv)
- [decide.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/decide.csv)
- [follows_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/follows_bound2_rounds24.csv)
- [follows_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/follows_bound3_rounds10.csv)
- [follows_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/follows_bound5_rounds8.csv)
- [frontier_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/frontier_bound2_rounds24.csv)
- [frontier_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/frontier_bound3_rounds10.csv)
- [frontier_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/frontier_bound5_rounds8.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/lean_axioms.txt)
- [reach_bound3_rounds5.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/reach_bound3_rounds5.csv)
- [readings.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/readings.json)
- [records_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/records_bound2_rounds24.csv)
- [records_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/records_bound3_rounds10.csv)
- [records_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/records_bound5_rounds8.csv)
- [results_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/results_bound2_rounds24.csv)
- [results_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/results_bound3_rounds10.csv)
- [results_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/results_bound5_rounds8.csv)
- [rounds_bound2_rounds24.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/rounds_bound2_rounds24.csv)
- [rounds_bound3_rounds10.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/rounds_bound3_rounds10.csv)
- [rounds_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/rounds_bound5_rounds8.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/summary.json)
- [unseen.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/twentyfifth/unseen.csv)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4_core/Twentyfifth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfifth.lean)
- [lean4_core/Twentyfifth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfifth/Axioms.lean)
- [lean4_core/Twentyfifth/Balance.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfifth/Balance.lean)
- [lean4_core/Twentyfifth/Blind.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfifth/Blind.lean)
- [lean4_core/Twentyfifth/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfifth/Cost.lean)
- [lean4_core/Twentyfifth/Fill.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfifth/Fill.lean)
- [lean4_core/Twentyfifth/Map.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfifth/Map.lean)
- [lean4_core/Twentyfifth/Reach.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfifth/Reach.lean)
- [lean4_core/Twentyfifth/Record.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfifth/Record.lean)
- [lean4_core/Twentyfifth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/Twentyfifth/Rename.lean)

## Test source files

- [tests/test_twentyfifth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentyfifth_evidence.py): 18 statically named test definitions.
- [tests/test_twentyfifth_explore_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentyfifth_explore_orbits.py): 4 statically named test definitions.
- [tests/test_twentyfifth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentyfifth_launchers.py): 7 statically named test definitions.
- [tests/test_twentyfifth_state_cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentyfifth_state_cost.py): 8 statically named test definitions.
- [tests/test_twentyfifth_told_embed_reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_twentyfifth_told_embed_reach.py): 8 statically named test definitions.

## Further source navigation

- [research/twentyfifth/check_earlier.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/check_earlier.py)
- [research/twentyfifth/make_axioms_file.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/make_axioms_file.py)
- [research/twentyfifth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/reading_the_seed.md)
- [research/twentyfifth/scratch_rank.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/scratch_rank.py)
- [research/twentyfifth/time_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/time_explore.py)
- [research/twentyfifth/time_run.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/time_run.py)
- [research/twentyfifth/try_audit.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/try_audit.py)
- [research/twentyfifth/try_bite.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/try_bite.py)
- [research/twentyfifth/try_counts.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/try_counts.py)
- [research/twentyfifth/try_readings.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/try_readings.py)
- [research/twentyfifth/watch_file.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/twentyfifth/watch_file.py)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
