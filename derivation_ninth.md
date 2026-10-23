# Derivation 9: ninth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows from nothing with two relations: counted assertions, four kinds of change, and an empty beginning**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_ninth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [eighth](derivation_eighth) |
| Input seed | [prompt/ninth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/ninth/seed_prompt.md) |
| Task | [prompt/ninth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/ninth/prompt.md) |
| Findings paper | [paper/ninth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/ninth/paper.md) |
| Claim ledger | [paper/ninth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/ninth/claim_ledger.md) |
| Change history | [paper/ninth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/ninth/change_log.md) |
| Python package | `ninth`; 12 tracked files |
| Lean package / library | `lean4` / `Ninth`; 8 tracked Lean files |
| Test files / named definitions | 9 / 46; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/ninth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/ninth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The ninth seed is the eighth (a second relation: an assertion is `xry` or
>    `xsy`) with the seventh's beginning (nothing given: no terms, nothing
>    asserted). There is no `a`, no `b`, no `arb`, no `bra`; two relations `r`
>    and `s`, neither given anything; one beginning, the empty state; one
>    reading of sameness (D12).
> 2. **The seventh's collapses survive with two relations.** The fewest
>    changes to a result is its size (terms plus both totals) (D4,
>    `fewest_changes9`); a result reaches another exactly when the other has a
>    term or the first is empty (D8, `reach9_iff`); the two readings of
>    sameness coincide (D12). The first change can only add a term (D1); a
>    term, once there, stays, so the empty state is a result never returned to
>    (D2).
> 3. **The eighth's independence survives in three of four respects, and
>    fails as a sum of two seventh costs.** The results are every well-formed
>    two-relation state, the empty one included, and they are jointly free:
>    any well-formed `r` part and `s` part on the same terms make a result
>    (D5, `results_pair9`). The count of results with `n ≥ 2` terms is not the
>    product of the seventh's single-relation counts, and equals it for
>    `n ≤ 1` (D10). The cost is additive *per relation's total*, with the
>    terms counted once: `size = cost₇(r) + Σ s = cost₇(s) + Σ r` (D4,
>    `cost_adds_up9`). It is *not* `cost₇(r) + cost₇(s)`, which is `size + n`
>    (`cost_not_sum_of_parts9`; witness: the one-term state asserting nothing,
>    1 against 1 + 1).
> 4. **Where the two dials interfere.** (i) Shared terms in the cost: each
>    part's seventh cost counts the terms, which the relations share. (ii)
>    Shared rewriting in the count: one rewriting must fix both relations at
>    once (20 against 16 with two terms and total 2; 8 against 4 with one
>    assertion in each). (iii) Interleaving of additions: a one-term result
>    asserting `ara` `p` times and `asa` `q` times is reached by `C(p + q, p)`
>    shortest sequences, not 1 × 1 (D11). (iv) Exchange symmetry, new: the two
>    relations are interchangeable (`swap9`, `exchange_symmetry9`), which the
>    eighth's given forbade.
> 5. **What fails as stated.** The eighth's cost with destroyed givens
>    measured from `arb` (the one-term state: one change here, two there)
>    (D13); the eighth's names criterion (without object, replaced by D8);
>    "at least one term" in every result (fails at round 0) (D14); the
>    seventh's "one-term results have one shortest sequence"; every eighth
>    claim about `a`, `b`, `arb`, `bra`.
> 6. Nothing about the asserting is forced from nothing (D14). What is forced:
>    the first change, the cost of every result, the one-way exit from the
>    empty state, the number of changes of a result
>    (`C(n, 2) + d_r + d_s + 1 + 2n²`, D3), joint freedom of the two parts,
>    and that the count up to writing is not a product for `n ≥ 2`. With at
>    most two terms the results of round `r` are
>    `[r = 0] + [r ≥ 1]·r + [r ≥ 2]·(C(r+5, 7) + [r even]·C(r/2+2, 3))/2`
>    (D11), of order `r⁷`, so the seed's 100 rounds would hold about
>    1.5 · 10¹¹ results and 12 are run. Within the bounds the exploration is
>    complete, certified by the eighth's independent count with the empty
>    state added (D10). Everything claimed as derived is in Lean, the
>    every-writing statements included (target 5 of the plan closed on the
>    single attempt); proved in the paper and checked by computation only: the
>    change-count formula (D3), the within-bound completeness (D10), the
>    two-term closed form and the one-term binomial (D11), the coincidence of
>    the two readings of sameness (D12), the unchosen reading of identification
>    (D15), and the non-product count (D10).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/eighth/seed_prompt.md
+++ prompt/ninth/seed_prompt.md
@@ -5,5 +5 @@
-Given:
-
-- `arb` is asserted with multiplicity one.
-
-Whether `bra`, or anything written with `s`, is asserted is not given.
+Nothing is given: to begin with there are no terms and nothing is asserted.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| D3 | A result with `n` terms and `d_r + d_s` asserted pairs has `C(n, 2) + d_r + d_s + 1 + 2n²` changes, `1 + 2n²` of them additions; the empty state has one; on a result asserting no `xrx` (`xsx`), `n` plus the related pairs in `r` (`s`) make some `xrx` (`xsx`) asserted | derived (paper §4) + computed | paper §4 D3 (the four kinds enumerate the list); `code/ninth/changes.py`, `tests/test_ninth_changes.py`; `summary.json` (`attempts_equal_formula`, `xrx_making_equal_eighth_formula`, `xsx_making_equal_eighth_formula` true in every run). Not in Lean: `Step9.proj` is not a count (O3) | — | 8:D3 no change (the count mentions no name); 7:D3 restated with `+ d_s + n²` | a state whose list has another length; a loop count off the eighth's function on a part |
| O1 | A closed form for the number of shortest sequences reaching a result with two or more terms | open: computed per result within the bound (K7), exact there (D10); with one term it is `C(p + q, p)` (D11) | `results_*.csv` | — | 7:O1, 8:O1 restated from the empty beginning with two relations | a formula agreeing with every computed count |
| O2 | Results beyond the declared bounds, listed | open: the frontier exported (both parts); the census counts at 6 terms; the two-term rounds in closed form (D11) | `frontier_*.csv`, `summary.json` | — | 7:O2, 8:O2 | a larger run |
| O3 | Lean statements of D3's change-count formula, D10's completeness, D11's closed form and binomial, D12, D15 and the non-product count (D10) | open: proved in the paper, checked by computation | paper §4; `summary.json`; `Step9.proj` is not a statement of D3's formula | — | 7:O3, 8:O3 | the Lean proofs |
| O4 | The eighth paper's O4 (cost from a beginning asserting something with `s`) | open: moot for the chosen beginning; not computed | paper §3 | — | 8:O4 remains | a computation from such a beginning |
```

## Implementation and reuse

Python package dependencies found in imports: `eighth`, `fifth`, `fourth`, `seventh`, `sixth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/__init__.py) | ninth: the seed of 'prompt/ninth/seed_prompt.md', two relations and nothing given. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/__main__.py) | 'python -m ninth': regenerate the computed files of 'evidence/ninth/'.; Names: run_ok, reach_ok, census_ok, shared_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/changes.py) | Changes of the ninth seed: the eighth's four kinds over two relations, from a state that may be empty.; Names: is_addition, first_changes, attempt_counts |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/cost.py) | The fewest changes that reach a result, in closed form, under the ninth seed.; Names: cost, part_costs, cost_eighth, raises_by_one |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py) | Writes 'evidence/ninth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, attempt_record, write_given, result_rows, added_rows, frontier_rows, ChangeCheck, check_changes, one_term_binomial, compare_with_seventh, seventh_ok, compare_with_eighth, eighth_ok, write_run, write_census, write_log, write_reach, write_counts, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py) | Attempting every change of the ninth seed from the empty state, round by round.; Names: order, Attempt, Exit, Exploration, attempt, explore, performed, count_shortest_sequences, sequences_exact |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/follows.py) | Statements about a two-relation state, and witnesses that they do not follow (ninth seed).; Names: nothing_at_all, unchanged_by_exchange, Verdict, verdict, verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/invariants.py) | What a change of the ninth seed keeps, and what it does not keep.; Names: size_moves_by_one, term_stays |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/leanreport.py) | 'python -m ninth.leanreport': build 'lean4/' and record what the ninth library rests on.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py) | Counting the results of the ninth seed without listing them.; Names: count_results, layer_counts, counts_within, one_term_count, two_term_count, two_term_round_count, agreeing_count, agreeing_within, one_term_sequences |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/reach.py) | Reachability between results under the ninth seed: a term decides, whatever either relation says.; Names: reachable, reachable_on_part, mutual, reachable_by_search, reach_graph, reachable_in_graph |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py) | Two-relation states without names, and the empty beginning (ninth seed).; Names: empty, has_term, added, written, forget_names, name_terms, swap, of_s, nothing_in |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_ninth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate_ninth.py)
- [code/lean_report_ninth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_ninth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/MANIFEST.sha256)
- [added_bound2_rounds12.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/added_bound2_rounds12.csv)
- [added_bound3_rounds9.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/added_bound3_rounds9.csv)
- [added_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/added_bound5_rounds8.csv)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/attempts_bound2_rounds3.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/counts.csv)
- [follows_bound2_rounds12.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/follows_bound2_rounds12.csv)
- [follows_bound3_rounds9.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/follows_bound3_rounds9.csv)
- [follows_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/follows_bound5_rounds8.csv)
- [frontier_bound2_rounds12.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/frontier_bound2_rounds12.csv)
- [frontier_bound3_rounds9.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/frontier_bound3_rounds9.csv)
- [frontier_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/frontier_bound5_rounds8.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/lean_axioms.txt)
- [reach_bound3_rounds5.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/reach_bound3_rounds5.csv)
- [results_bound2_rounds12.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/results_bound2_rounds12.csv)
- [results_bound3_rounds9.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/results_bound3_rounds9.csv)
- [results_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/results_bound5_rounds8.csv)
- [rounds_bound2_rounds12.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/rounds_bound2_rounds12.csv)
- [rounds_bound3_rounds9.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/rounds_bound3_rounds9.csv)
- [rounds_bound5_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/rounds_bound5_rounds8.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/ninth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Ninth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Ninth.lean)
- [lean4/Ninth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Ninth/Axioms.lean)
- [lean4/Ninth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Ninth/Compare.lean)
- [lean4/Ninth/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Ninth/Cost.lean)
- [lean4/Ninth/Reach.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Ninth/Reach.lean)
- [lean4/Ninth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Ninth/Rename.lean)
- [lean4/Ninth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Ninth/State.lean)
- [lean4/Ninth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Ninth/Step.lean)

## Test source files

- [tests/test_ninth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_ninth_changes.py): 3 statically named test definitions.
- [tests/test_ninth_cost_reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_ninth_cost_reach.py): 4 statically named test definitions.
- [tests/test_ninth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_ninth_evidence.py): 20 statically named test definitions.
- [tests/test_ninth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_ninth_explore.py): 6 statically named test definitions.
- [tests/test_ninth_follows_invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_ninth_follows_invariants.py): 2 statically named test definitions.
- [tests/test_ninth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_ninth_launchers.py): 1 statically named test definitions.
- [tests/test_ninth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_ninth_leanreport.py): 3 statically named test definitions.
- [tests/test_ninth_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_ninth_orbits.py): 3 statically named test definitions.
- [tests/test_ninth_state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_ninth_state.py): 4 statically named test definitions.

## Further source navigation

- [research/ninth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/ninth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
