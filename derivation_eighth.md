# Derivation 8: eighth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows from `arb` once with a second relation `s`: counted assertions, four kinds of change, nothing forbidden**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_eighth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [seventh](derivation_seventh) |
| Input seed | [prompt/eighth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/eighth/seed_prompt.md) |
| Task | [prompt/eighth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/eighth/prompt.md) |
| Findings paper | [paper/eighth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eighth/paper.md) |
| Claim ledger | [paper/eighth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eighth/claim_ledger.md) |
| Change history | [paper/eighth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eighth/change_log.md) |
| Python package | `eighth`; 12 tracked files |
| Lean package / library | `lean4` / `Eighth`; 8 tracked Lean files |
| Test files / named definitions | 9 / 40; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/eighth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eighth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The eighth seed is the sixth (counted assertions, four kinds of change,
>    nothing forbidden) with a second relation: an assertion is `xry` or
>    `xsy`; `arb` alone is given; whether `bra` or anything written with `s` is
>    asserted is not given (given, §1). The state gains a second multiplicity
>    function on the same terms; the changes range over both relations; an
>    identification merges both; a rewriting rewrites both.
> 2. **The results are every well-formed two-relation state with a term, and
>    they are jointly free**: for every well-formed `r` part and every
>    well-formed `s` part on the same terms and names, the pair is a result
>    (D5, `results_pair`). No result in one relation constrains the other.
>    The sixth's results are exactly the results asserting nothing with `s`,
>    at the same rounds, reached by the same shortest sequences (computed
>    again on every run).
> 3. **The cost is additive per relation.** The fewest changes to a result is
>    the sixth's fewest changes to its `r` part plus the total multiplicity of
>    its `s` part: `size − size(given) + 2·lost`, with the size counting both
>    relations and the destroyed givens read on `r` (D4, `costA8_eq`,
>    `fewest_changes8_A`). The `s` part costs exactly its total, as the
>    seventh seed's states cost their size: nothing is given in `s`, so
>    nothing in `s` is ever destroyed.
> 4. **The reachability criterion survives as a statement about the `r`
>    part's names**: a result reaches another exactly when the names, if one
>    term at the start, are one term at the end (names kept), always (any
>    rewriting) — and the `s` parts impose nothing (D8, `reach8_iff`,
>    `reach8_iff_r`). Two results with the same `r` part reach each other
>    whatever their `s` parts.
> 5. **Separability — telling the two named terms apart — is a property of
>    the terms, shared by both relations**: the names are one term in `r`
>    exactly when they are in `s`, an identification merges both relations at
>    once, and the one-way merge of the names is the eighth's one irreversible
>    change as it was the sixth's (D2, D7). Nothing separates one relation
>    from the other but the assertions themselves.
> 6. **How the two relations interact**: through the terms and the names
>    only. An assertion of one relation leaves the other part as it is; a
>    term and an identification act on both; a rewriting rewrites both
>    (`interaction`). This is why the *set* of results is a product of the
>    single-relation results (jointly free), the *cost* is a sum, the
>    *criterion* reads `r` alone — and why the *count* of results up to
>    sameness is *not* the product of the single-relation counts (the swap of
>    two terms acts on both relations at once: with two terms and one
>    assertion in each relation there are 8 results, not 2 × 2 = 4; D10, K1).
>    `s` is an independent copy of `r`'s structure in every respect but this
>    one, and in one more: it carries no given, so its cost and its statements
>    are the seventh seed's, not the sixth's.
> 7. A result with `n` terms and `d_r + d_s` asserted pairs (diagonal pairs
>    included) has `C(n, 2) + d_r + d_s + 1 + 2n²` changes, none obstructed,
>    `n` plus the related pairs in `r` of them making some `xrx` asserted on a
>    result asserting none, and likewise for `s` (D3). With the given terms
>    only the results of round `r` are the sixth's two-term kinds convolved
>    with the `s` states, quartic in `r` (D11), so far fewer rounds than 100
>    complete and the bounds are declared (C8′). Within the bounds the
>    exploration is complete, certified by an independent count with two
>    multiplicities on every cycle of the rewriting (D10). Everything claimed
>    as derived is in Lean, the every-writing statements included (target 5
>    of the plan closed on the single attempt); proved in the paper and
>    checked by computation only: the change-count of a result and which
>    changes make some loop asserted (D3), which changes raise the cost by
>    exactly one (D4(iv)), the within-bound completeness (D10), the two-term
>    closed forms (D11), the fate of the unchosen beginnings with
>    something in `s` (C2″) and of the unchosen reading of identification
>    (D15).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/seventh/seed_prompt.md
+++ prompt/eighth/seed_prompt.md
@@ -3 +3 @@
-Terms are written with letters. An assertion is written `xry`, where `x` and `y` are terms; it is asserted a number of times, its multiplicity. Adding an assertion raises its multiplicity by one; removing an assertion lowers it by one.
+Terms are written with letters. An assertion is written `xry` or `xsy`, where `x` and `y` are terms and `r` and `s` are the two relations; it is asserted a number of times, its multiplicity. Adding an assertion raises its multiplicity by one; removing an assertion lowers it by one.
@@ -5 +5,5 @@
-Nothing is given: to begin with there are no terms and nothing is asserted.
+Given:
+
+- `arb` is asserted with multiplicity one.
+
+Whether `bra`, or anything written with `s`, is asserted is not given.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| D3 | A result with `n` terms and `d_r + d_s` asserted pairs has `C(n, 2) + d_r + d_s + 1 + 2n²` changes, all performed; on a result asserting no `xrx` (`xsx`), `n` plus the related pairs in `r` (`s`) make some `xrx` (`xsx`) asserted | derived + computed | `code/eighth/changes.py`, `tests/test_eighth_changes.py`; paper §4 (from 6:D3 on each part); `summary.json` (`attempts_equal_formula`, `xrx_making_equal_sixth_formula`, `xsx_making_equal_sixth_formula` true in every run); not in Lean (O3). `Step8.proj` splits a change onto a part and does not prove the count | — | 6:D3 on a part; the total gains `d_s + n²` | a state whose list has another length; a loop count off the sixth's function on a part |
| O1 | A closed form for the number of shortest sequences with three or more terms, or with the names one term | open: computed per result within the bound (K7); two terms, names apart: the multinomial of D11 | `results_*.csv` | — | 6:O5 with four more items | a formula agreeing with every computed count |
| O2 | Results beyond the declared bounds, listed | open: frontier exported (both parts); census counts at 4 terms; two-term rounds in closed form (D11) | `frontier_*.csv`, `summary.json` | — | 6:O3 | a larger run |
| O3 | Lean statements of D3, of D4(iv), of the exactness of the shortest-sequence counts (D10), of D11, of D15 and of the non-product count (D10) | open: proved in the paper, checked by computation | paper §4; `summary.json` | — | 6:O7 | the Lean proofs |
| O4 | The cost from a beginning asserting something with `s` | open: the formula of C2″, proved in the paper; not computed | paper §3 | — | — (new) | a computation from such a beginning |
```

## Implementation and reuse

Python package dependencies found in imports: `fifth`, `fourth`, `sixth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/__init__.py) | eighth: the seed of 'prompt/eighth/seed_prompt.md', two relations 'r' and 's'. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/__main__.py) | 'python -m eighth': regenerate the computed files of 'evidence/eighth/'.; Names: run_ok, reach_ok, census_ok, shared_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/changes.py) | Changes of the eighth seed: the sixth's four kinds over two relations, every one performed.; Names: Change, is_change, changes, attempt_counts, perform, makes_some_loop |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/cost.py) | The fewest changes that reach a result, in closed form, under the eighth seed.; Names: destroyed, cost, cost_free_by_placement, raises_by_one |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py) | Writes 'evidence/eighth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, attempt_record, write_given, result_rows, added_rows, frontier_rows, ChangeCheck, check_changes, compare_with_sixth, two_term_multinomial, write_run, write_census, write_log, write_reach, write_counts, check_free_cost, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py) | Attempting every change of the eighth seed on every alternative, round by round.; Names: order, Attempt, Exit, Exploration, attempt, explore, performed, count_shortest_sequences, sequences_exact, cycle |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py) | Statements about a two-relation state, and witnesses that they do not follow (eighth seed).; Names: on_part, nothing_in_s, nothing_in_r, some_pair_in_both, relations_agree, s_within_r, r_within_s, statements, Verdict, verdict, verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/invariants.py) | What a change of the eighth seed keeps, and what it does not keep.; Names: cost_rises_by_at_most_one, names_stay_merged, lowered |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/leanreport.py) | 'python -m eighth.leanreport': build 'lean4/' and record what the eighth library rests on.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/orbits.py) | Counting the results of the eighth seed without listing them.; Names: count_free, count_named, counts_by_lost, counts_upto, layer_counts, counts_within, product_count, two_term_round_count |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/reach.py) | Reachability between results under the eighth seed: the names on the 'r' part decide.; Names: reachable, mutual, reachable_by_search, reach_graph, reachable_in_graph |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py) | States with two relations, and sameness (eighth seed).; Names: DState, pair, of_r, rewrite, canonical, same, forget_canonical_forms, given, added, remove, identify, names_one_term |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_eighth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate_eighth.py)
- [code/lean_report_eighth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_eighth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/MANIFEST.sha256)
- [added_bound2_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound2_rounds8_anchored_with_bra.csv)
- [added_bound2_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound2_rounds8_anchored_without_bra.csv)
- [added_bound2_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound2_rounds8_free_with_bra.csv)
- [added_bound2_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound2_rounds8_free_without_bra.csv)
- [added_bound3_rounds5_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound3_rounds5_anchored_with_bra.csv)
- [added_bound3_rounds5_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound3_rounds5_anchored_without_bra.csv)
- [added_bound3_rounds6_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound3_rounds6_anchored_with_bra.csv)
- [added_bound3_rounds6_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound3_rounds6_anchored_without_bra.csv)
- [added_bound3_rounds6_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound3_rounds6_free_with_bra.csv)
- [added_bound3_rounds6_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound3_rounds6_free_without_bra.csv)
- [added_bound4_rounds5_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound4_rounds5_free_with_bra.csv)
- [added_bound4_rounds5_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/added_bound4_rounds5_free_without_bra.csv)
- [attempts_bound2_rounds3_anchored_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/attempts_bound2_rounds3_anchored_with_bra.jsonl)
- [attempts_bound2_rounds3_anchored_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/attempts_bound2_rounds3_anchored_without_bra.jsonl)
- [attempts_bound2_rounds3_free_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/attempts_bound2_rounds3_free_with_bra.jsonl)
- [attempts_bound2_rounds3_free_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/attempts_bound2_rounds3_free_without_bra.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/counts.csv)
- [follows_bound2_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound2_rounds8_anchored_with_bra.csv)
- [follows_bound2_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound2_rounds8_anchored_without_bra.csv)
- [follows_bound2_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound2_rounds8_free_with_bra.csv)
- [follows_bound2_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound2_rounds8_free_without_bra.csv)
- [follows_bound3_rounds5_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound3_rounds5_anchored_with_bra.csv)
- [follows_bound3_rounds5_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound3_rounds5_anchored_without_bra.csv)
- [follows_bound3_rounds6_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound3_rounds6_anchored_with_bra.csv)
- [follows_bound3_rounds6_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound3_rounds6_anchored_without_bra.csv)
- [follows_bound3_rounds6_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound3_rounds6_free_with_bra.csv)
- [follows_bound3_rounds6_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound3_rounds6_free_without_bra.csv)
- [follows_bound4_rounds5_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound4_rounds5_free_with_bra.csv)
- [follows_bound4_rounds5_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/follows_bound4_rounds5_free_without_bra.csv)
- [frontier_bound2_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound2_rounds8_anchored_with_bra.csv)
- [frontier_bound2_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound2_rounds8_anchored_without_bra.csv)
- [frontier_bound2_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound2_rounds8_free_with_bra.csv)
- [frontier_bound2_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound2_rounds8_free_without_bra.csv)
- [frontier_bound3_rounds5_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound3_rounds5_anchored_with_bra.csv)
- [frontier_bound3_rounds5_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound3_rounds5_anchored_without_bra.csv)
- [frontier_bound3_rounds6_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound3_rounds6_anchored_with_bra.csv)
- [frontier_bound3_rounds6_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound3_rounds6_anchored_without_bra.csv)
- [frontier_bound3_rounds6_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound3_rounds6_free_with_bra.csv)
- [frontier_bound3_rounds6_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound3_rounds6_free_without_bra.csv)
- [frontier_bound4_rounds5_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound4_rounds5_free_with_bra.csv)
- [frontier_bound4_rounds5_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/frontier_bound4_rounds5_free_without_bra.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/lean_axioms.txt)
- [reach_bound2_rounds4_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/reach_bound2_rounds4_anchored_with_bra.csv)
- [reach_bound2_rounds4_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/reach_bound2_rounds4_anchored_without_bra.csv)
- [reach_bound2_rounds4_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/reach_bound2_rounds4_free_with_bra.csv)
- [reach_bound2_rounds4_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/reach_bound2_rounds4_free_without_bra.csv)
- [results_bound2_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound2_rounds8_anchored_with_bra.csv)
- [results_bound2_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound2_rounds8_anchored_without_bra.csv)
- [results_bound2_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound2_rounds8_free_with_bra.csv)
- [results_bound2_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound2_rounds8_free_without_bra.csv)
- [results_bound3_rounds5_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound3_rounds5_anchored_with_bra.csv)
- [results_bound3_rounds5_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound3_rounds5_anchored_without_bra.csv)
- [results_bound3_rounds6_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound3_rounds6_anchored_with_bra.csv)
- [results_bound3_rounds6_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound3_rounds6_anchored_without_bra.csv)
- [results_bound3_rounds6_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound3_rounds6_free_with_bra.csv)
- [results_bound3_rounds6_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound3_rounds6_free_without_bra.csv)
- [results_bound4_rounds5_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound4_rounds5_free_with_bra.csv)
- [results_bound4_rounds5_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/results_bound4_rounds5_free_without_bra.csv)
- [rounds_bound2_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound2_rounds8_anchored_with_bra.csv)
- [rounds_bound2_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound2_rounds8_anchored_without_bra.csv)
- [rounds_bound2_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound2_rounds8_free_with_bra.csv)
- [rounds_bound2_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound2_rounds8_free_without_bra.csv)
- [rounds_bound3_rounds5_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound3_rounds5_anchored_with_bra.csv)
- [rounds_bound3_rounds5_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound3_rounds5_anchored_without_bra.csv)
- [rounds_bound3_rounds6_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound3_rounds6_anchored_with_bra.csv)
- [rounds_bound3_rounds6_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound3_rounds6_anchored_without_bra.csv)
- [rounds_bound3_rounds6_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound3_rounds6_free_with_bra.csv)
- [rounds_bound3_rounds6_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound3_rounds6_free_without_bra.csv)
- [rounds_bound4_rounds5_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound4_rounds5_free_with_bra.csv)
- [rounds_bound4_rounds5_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/rounds_bound4_rounds5_free_without_bra.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Eighth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighth.lean)
- [lean4/Eighth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighth/Axioms.lean)
- [lean4/Eighth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighth/Compare.lean)
- [lean4/Eighth/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighth/Cost.lean)
- [lean4/Eighth/Reach.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighth/Reach.lean)
- [lean4/Eighth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighth/Rename.lean)
- [lean4/Eighth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighth/State.lean)
- [lean4/Eighth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighth/Step.lean)

## Test source files

- [tests/test_eighth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighth_changes.py): 2 statically named test definitions.
- [tests/test_eighth_cost_reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighth_cost_reach.py): 5 statically named test definitions.
- [tests/test_eighth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighth_evidence.py): 16 statically named test definitions.
- [tests/test_eighth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighth_explore.py): 4 statically named test definitions.
- [tests/test_eighth_follows_invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighth_follows_invariants.py): 2 statically named test definitions.
- [tests/test_eighth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighth_launchers.py): 1 statically named test definitions.
- [tests/test_eighth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighth_leanreport.py): 3 statically named test definitions.
- [tests/test_eighth_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighth_orbits.py): 3 statically named test definitions.
- [tests/test_eighth_state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighth_state.py): 4 statically named test definitions.

## Further source navigation

- [research/eighth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/eighth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
