# Derivation 6: sixth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows from `arb` once, counted assertions, four kinds of change, and nothing forbidden**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_sixth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [fifth](derivation_fifth) |
| Input seed | [prompt/sixth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/sixth/seed_prompt.md) |
| Task | [prompt/sixth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/sixth/prompt.md) |
| Findings paper | [paper/sixth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/sixth/paper.md) |
| Claim ledger | [paper/sixth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/sixth/claim_ledger.md) |
| Change history | [paper/sixth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/sixth/change_log.md) |
| Python package | `sixth`; 12 tracked files |
| Lean package / library | `lean4` / `Sixth`; 8 tracked Lean files |
| Test files / named definitions | 9 / 60; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/sixth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/sixth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The sixth seed is the fifth (counted assertions, four kinds of change)
>    without "for no term `x` may `xrx` be asserted" and without the paragraph
>    on obstruction, answers and refusal (given, §1). The state is the fifth's;
>    a state asserting some `xrx` is a state like any other. **Nothing is
>    obstructed**: the attempts of the fifth seed are exactly the changes of
>    the sixth (D3, `try5_iff_step6`); nothing is answered, refused or built.
> 2. `a` and `b` are two terms to begin with, and they can be made one term in
>    a single change: identifying them in what is given gives `a (a and b are
>    one term); ara` — the given assertion survives the merge as `ara` (D1,
>    D2). **Legality is not kept**: `a b; arb ara` is a result one change away
>    (D6), and once the names are one term `arb` — now `ara` — *can* be
>    asserted, so the fifth's "`arb` gone for good" fails (D7).
> 3. **The results extend to every well-formed state with at least one term**,
>    its names anywhere (D9). The fifth's results are exactly the results
>    asserting no `xrx`, at the same rounds (computed again on every run).
> 4. **The reachability criterion survives**: a result reaches another exactly
>    when the names, if one term at the start, are one term at the end (names
>    kept); always (any rewriting) (D12) — re-proved without legality. So do
>    mutual reachability within the two classes, comparability, and the
>    two-change cycle (D13).
> 5. **The cost survives on every result with the names apart and on every
>    result asserting no `xrx`, and changes elsewhere.** The fewest changes to
>    a result is `size − size(given) + 2·lost`, where `lost` counts the missing
>    givens when the names are apart (as before) and `m0 + 1 − min(M(c,c), m0)`
>    when they are one term `c` — the merge, plus the givens the merge did not
>    carry into `crc` (D8). The fifth's `m0 + 1` fails: identifying `a` and `b`
>    in what is given is one change where the fifth's potential rises by three.
>    The size difference survives on results containing what is given; parity
>    survives; every change moves the cost by an odd amount.
> 6. **The obstruction and answer notions do not survive as notions.** What
>    survives is the *characterisation*: on a state asserting no `xrx`, a
>    change makes some `xrx` asserted exactly when it adds some `xrx` or
>    identifies two related terms (D3), now a fact about the outcome. The
>    fifth's answer "remove the obstruction" (lower the assertions between the
>    two terms, then identify) is still a sequence of changes, but it and the
>    direct identification reach two *different* results (D5); the fifth's
>    "removing first or last gives the same state" fails without legality.
> 7. A result with `n` terms and `d` asserted pairs (diagonal included) has
>    `C(n, 2) + d + 1 + n²` changes, none obstructed; on a result asserting no
>    `xrx`, `n` plus the number of related pairs of them make some `xrx`
>    asserted — the fifth's obstructed count, recovered exactly (D3, K3).
> 8. Within the bound (terms and rounds) the exploration is complete, certified
>    by an independent count with the diagonal pairs among the cycles of the
>    rewriting (D14); the frontier is one entry per result at the bound; with
>    the given terms only the results of round `r` grow as `r³` (D17), so the
>    seed's 100 rounds do not complete and 20 are run, the closed form being
>    proved for every round. Everything claimed as derived is in Lean, the
>    every-writing statements included (target 5 of the plan closed on the
>    single attempt); proved in the paper and checked by computation only: the
>    within-bound completeness (D14), which changes raise the cost by exactly
>    one (D8(iv)), the exactness of the shortest-sequence counts (D14), the
>    two-term closed forms (D17), and the fate of the unchosen reading of
>    identification (D19).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/fifth/seed_prompt.md
+++ prompt/sixth/seed_prompt.md
@@ -8 +7,0 @@
-- For no term `x` may `xrx` be asserted.
@@ -13,2 +11,0 @@
-
-A change that makes some `xrx` asserted is obstructed. An obstructed change must be answered: remove the obstruction, or build structure by further changes; declare which, and record the change, the obstruction, and the answer. A refused change is recorded and changes nothing.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O3 | Results beyond the declared bounds, listed | open | frontier exported (both parts); census counts at 5 terms; two-term rounds in closed form (D17) | — | 5:O3 | a larger run |
| O5 | A closed form for the number of shortest sequences with three or more terms, or with the names one term | open | computed per result within the bound (K7); two terms, names apart: a multinomial (D17) | — | 5:O5 | a formula agreeing with every computed count |
| O6 | The cost under the unchosen reading of identification with `bra` given | open: shown to differ from the chosen reading's (D19); not computed | paper §4 D19 | — | 5:D19 does not survive | a formula, or a computation under that reading |
| O7 | Lean statements of D8(iv), of the exactness of the shortest-sequence counts (D14), and of D19 | open: proved in the paper, checked by computation | paper §4; `summary.json` | — | 5:O7 | the Lean proofs |
```

## Implementation and reuse

Python package dependencies found in imports: `fifth`, `fourth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/__init__.py) | sixth: the seed of 'prompt/sixth/seed_prompt.md', four kinds of change with nothing forbidden. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/__main__.py) | 'python -m sixth': regenerate the computed files of 'evidence/sixth/'.; Names: run_ok, reach_ok, census_ok, shared_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/changes.py) | Changes of the sixth seed: the fifth's four kinds, every one performed.; Names: makes_some_xrx, related_pairs, attempt_counts |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py) | The fewest changes that reach a result, in closed form, under the sixth seed.; Names: lost, has_off_diagonal, has_two_way, lost_apart_free, lost_merged_free, lost_free, merged_optimal, cost_anchored, cost_free, cost_free_by_placement, cost, raises_by_one |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py) | Writes 'evidence/sixth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, destroyed, destroyed_fifth, attempt_record, write_given, result_rows, added_rows, frontier_rows, ChangeCheck, check_changes, names_apart_or_two_terms, compare_with_fifth, two_term_round_count, write_run, write_census, write_log, write_reach, write_counts, check_free_cost, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py) | Attempting every change of the sixth seed on every alternative, round by round.; Names: order, Attempt, Exit, Exploration, attempt, explore, performed, count_shortest_sequences, sequences_exact |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/follows.py) | Statements about a counted state, and witnesses that they do not follow (sixth seed).; Names: some_xrx, Verdict, verdict, verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/invariants.py) | What a change of the sixth seed keeps, and what it no longer keeps.; Names: cost_rises_by_at_most_one, names_stay_merged, lowered |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/leanreport.py) | 'python -m sixth.leanreport': build 'lean4/' and record what the sixth library rests on.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/orbits.py) | Counting the results of the sixth seed without listing them.; Names: lost_of_kind, diag_cycles, count_free, count_named, counts_by_lost, counts_upto, layer_counts |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/reach.py) | Reachability between results under the sixth seed: the names decide, as under the fifth.; Names: reachable, mutual, reachable_by_search, reach_graph, reachable_in_graph |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/state.py) | Counted states under the sixth seed: the fifth's, with 'xrx' a pair like any other.; Names: asserts_some_xrx, largest_xrx, named_xrx |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_sixth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate_sixth.py)
- [code/lean_report_sixth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_sixth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/MANIFEST.sha256)
- [added_bound2_rounds20_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound2_rounds20_anchored_with_bra.csv)
- [added_bound2_rounds20_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound2_rounds20_anchored_without_bra.csv)
- [added_bound2_rounds20_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound2_rounds20_free_with_bra.csv)
- [added_bound2_rounds20_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound2_rounds20_free_without_bra.csv)
- [added_bound3_rounds9_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound3_rounds9_anchored_with_bra.csv)
- [added_bound3_rounds9_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound3_rounds9_anchored_without_bra.csv)
- [added_bound3_rounds9_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound3_rounds9_free_with_bra.csv)
- [added_bound3_rounds9_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound3_rounds9_free_without_bra.csv)
- [added_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound4_rounds8_anchored_with_bra.csv)
- [added_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound4_rounds8_anchored_without_bra.csv)
- [added_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound5_rounds8_free_with_bra.csv)
- [added_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/added_bound5_rounds8_free_without_bra.csv)
- [attempts_bound2_rounds3_anchored_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/attempts_bound2_rounds3_anchored_with_bra.jsonl)
- [attempts_bound2_rounds3_anchored_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/attempts_bound2_rounds3_anchored_without_bra.jsonl)
- [attempts_bound2_rounds3_free_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/attempts_bound2_rounds3_free_with_bra.jsonl)
- [attempts_bound2_rounds3_free_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/attempts_bound2_rounds3_free_without_bra.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/counts.csv)
- [follows_bound2_rounds20_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound2_rounds20_anchored_with_bra.csv)
- [follows_bound2_rounds20_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound2_rounds20_anchored_without_bra.csv)
- [follows_bound2_rounds20_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound2_rounds20_free_with_bra.csv)
- [follows_bound2_rounds20_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound2_rounds20_free_without_bra.csv)
- [follows_bound3_rounds9_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound3_rounds9_anchored_with_bra.csv)
- [follows_bound3_rounds9_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound3_rounds9_anchored_without_bra.csv)
- [follows_bound3_rounds9_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound3_rounds9_free_with_bra.csv)
- [follows_bound3_rounds9_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound3_rounds9_free_without_bra.csv)
- [follows_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound4_rounds8_anchored_with_bra.csv)
- [follows_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound4_rounds8_anchored_without_bra.csv)
- [follows_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound5_rounds8_free_with_bra.csv)
- [follows_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/follows_bound5_rounds8_free_without_bra.csv)
- [frontier_bound2_rounds20_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound2_rounds20_anchored_with_bra.csv)
- [frontier_bound2_rounds20_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound2_rounds20_anchored_without_bra.csv)
- [frontier_bound2_rounds20_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound2_rounds20_free_with_bra.csv)
- [frontier_bound2_rounds20_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound2_rounds20_free_without_bra.csv)
- [frontier_bound3_rounds9_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound3_rounds9_anchored_with_bra.csv)
- [frontier_bound3_rounds9_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound3_rounds9_anchored_without_bra.csv)
- [frontier_bound3_rounds9_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound3_rounds9_free_with_bra.csv)
- [frontier_bound3_rounds9_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound3_rounds9_free_without_bra.csv)
- [frontier_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound4_rounds8_anchored_with_bra.csv)
- [frontier_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound4_rounds8_anchored_without_bra.csv)
- [frontier_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound5_rounds8_free_with_bra.csv)
- [frontier_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/frontier_bound5_rounds8_free_without_bra.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/lean_axioms.txt)
- [reach_bound3_rounds4_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/reach_bound3_rounds4_anchored_with_bra.csv)
- [reach_bound3_rounds4_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/reach_bound3_rounds4_anchored_without_bra.csv)
- [reach_bound3_rounds4_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/reach_bound3_rounds4_free_with_bra.csv)
- [reach_bound3_rounds4_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/reach_bound3_rounds4_free_without_bra.csv)
- [results_bound2_rounds20_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound2_rounds20_anchored_with_bra.csv)
- [results_bound2_rounds20_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound2_rounds20_anchored_without_bra.csv)
- [results_bound2_rounds20_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound2_rounds20_free_with_bra.csv)
- [results_bound2_rounds20_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound2_rounds20_free_without_bra.csv)
- [results_bound3_rounds9_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound3_rounds9_anchored_with_bra.csv)
- [results_bound3_rounds9_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound3_rounds9_anchored_without_bra.csv)
- [results_bound3_rounds9_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound3_rounds9_free_with_bra.csv)
- [results_bound3_rounds9_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound3_rounds9_free_without_bra.csv)
- [results_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound4_rounds8_anchored_with_bra.csv)
- [results_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound4_rounds8_anchored_without_bra.csv)
- [results_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound5_rounds8_free_with_bra.csv)
- [results_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/results_bound5_rounds8_free_without_bra.csv)
- [rounds_bound2_rounds20_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound2_rounds20_anchored_with_bra.csv)
- [rounds_bound2_rounds20_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound2_rounds20_anchored_without_bra.csv)
- [rounds_bound2_rounds20_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound2_rounds20_free_with_bra.csv)
- [rounds_bound2_rounds20_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound2_rounds20_free_without_bra.csv)
- [rounds_bound3_rounds9_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound3_rounds9_anchored_with_bra.csv)
- [rounds_bound3_rounds9_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound3_rounds9_anchored_without_bra.csv)
- [rounds_bound3_rounds9_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound3_rounds9_free_with_bra.csv)
- [rounds_bound3_rounds9_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound3_rounds9_free_without_bra.csv)
- [rounds_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound4_rounds8_anchored_with_bra.csv)
- [rounds_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound4_rounds8_anchored_without_bra.csv)
- [rounds_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound5_rounds8_free_with_bra.csv)
- [rounds_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/rounds_bound5_rounds8_free_without_bra.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/sixth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Sixth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixth.lean)
- [lean4/Sixth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixth/Axioms.lean)
- [lean4/Sixth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixth/Compare.lean)
- [lean4/Sixth/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixth/Cost.lean)
- [lean4/Sixth/Reach.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixth/Reach.lean)
- [lean4/Sixth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixth/Rename.lean)
- [lean4/Sixth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixth/State.lean)
- [lean4/Sixth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Sixth/Step.lean)

## Test source files

- [tests/test_sixth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixth_changes.py): 3 statically named test definitions.
- [tests/test_sixth_cost_reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixth_cost_reach.py): 8 statically named test definitions.
- [tests/test_sixth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixth_evidence.py): 21 statically named test definitions.
- [tests/test_sixth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixth_explore.py): 11 statically named test definitions.
- [tests/test_sixth_follows_invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixth_follows_invariants.py): 4 statically named test definitions.
- [tests/test_sixth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixth_launchers.py): 1 statically named test definitions.
- [tests/test_sixth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixth_leanreport.py): 3 statically named test definitions.
- [tests/test_sixth_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixth_orbits.py): 5 statically named test definitions.
- [tests/test_sixth_state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_sixth_state.py): 4 statically named test definitions.

## Further source navigation

- [research/sixth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/sixth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
