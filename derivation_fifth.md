# Derivation 5: fifth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows from `arb` once, no `xrx`, counted assertions, and four kinds of change**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_fifth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [fourth](derivation_fourth) |
| Input seed | [prompt/fifth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/fifth/seed_prompt.md) |
| Task | [prompt/fifth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/fifth/prompt.md) |
| Findings paper | [paper/fifth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fifth/paper.md) |
| Claim ledger | [paper/fifth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fifth/claim_ledger.md) |
| Change history | [paper/fifth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fifth/change_log.md) |
| Python package | `fifth`; 12 tracked files |
| Lean package / library | `lean4` / `Fifth`; 9 tracked Lean files |
| Test files / named definitions | 9 / 62; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/fifth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fifth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The fifth seed is the fourth (assertions counted) with the first seed's
>    four kinds of change restored: identifying two terms and removing an
>    assertion are changes again, and removing lowers a multiplicity by one
>    (given, §1). So the state is the fourth's and the changes are the
>    first's; everything the fourth derivation argued from "a change only
>    adds" had to be looked at again, and most of it does not survive (§7).
> 2. `a` and `b` are two terms; there are two beginnings, with and without
>    `bra`, and now each is one change from the other in both directions
>    (D1, D2). What is given is not kept: `arb` can be removed, its
>    multiplicity can fall to zero and rise again, and `a` and `b` can be
>    identified once nothing is asserted between them (N13, N15).
> 3. The obstructed changes are exactly the additions of some `xrx` and the
>    identifications of two related terms (D3). A result with `n` terms and
>    `d` asserted pairs has `C(n, 2) + d + 1 + n²` changes, `n` plus the number
>    of related pairs of them obstructed. "Remove the obstruction" is now a
>    real answer for an obstructed identification — `M(u,v) + M(v,u)`
>    removals, then the identification — and it, refusal and the builds reach
>    nothing the unobstructed changes do not reach (D5, D10).
> 4. **The cost does not survive as the size difference.** The fewest changes
>    to a result is the first derivation's formula with size counting
>    multiplicities: *size minus the size of what is given, plus two for each
>    destroyed given* (D8). The size difference survives exactly on the
>    results that contain what is given. Every change moves the cost by an odd
>    amount, so no change keeps the round, and a result is reached by
>    sequences of every length of the right parity (D8, D13).
> 5. **The results extend from "everything containing what is given" to
>    everything.** Every legal state with at least one term is a result of
>    either beginning, its names anywhere (D9). The fourth seed's results are
>    exactly the results with no destroyed given, at the same rounds, reached
>    by the same shortest sequences (D9, computed again on every run).
> 6. **The reachability criterion does not survive.** Containment is still
>    sufficient but no longer necessary. A result reaches another exactly when
>    the names, if one term at the start, are one term at the end (names
>    kept); always (any rewriting) (D12).
> 7. **One-way reachability does not survive.** Every result with `a` and `b`
>    two terms reaches what is given; two different results reach each other;
>    every result reaches itself in two changes; any two results are
>    comparable (D13). What is left of one-way reachability is the first
>    derivation's: once `a` and `b` are one term they stay one term (D7).
> 8. Within the bound (terms and rounds) the exploration is complete, certified
>    by an independent count by terms, total multiplicity and destroyed givens
>    (D14); the frontier is exported in two parts; 100 rounds complete with the
>    given terms only, where round `r` has `2r` results for `r ≥ 3` (D17).
>    Everything claimed as derived is in Lean, including the every-writing
>    statements (target 6 of the plan closed), the answers, and the comparison
>    with the fourth derivation (`Fifth/Compare.lean`); proved in the paper and
>    checked by computation only: the within-bound completeness (D14), the
>    characterisation of the changes that raise the cost by exactly one
>    (D8(iv)), the exactness of the shortest-sequence counts (D14), and the
>    two-term closed forms (D17).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/fourth/seed_prompt.md
+++ prompt/fifth/seed_prompt.md
@@ -3 +3 @@
-Terms are written with letters. An assertion is written `xry`, where `x` and `y` are terms; it is asserted a number of times, its multiplicity. Adding an assertion raises its multiplicity by one.
+Terms are written with letters. An assertion is written `xry`, where `x` and `y` are terms; it is asserted a number of times, its multiplicity. Adding an assertion raises its multiplicity by one; removing an assertion lowers it by one.
@@ -12 +12 @@
-A change is exactly one of: adding a term; adding an assertion. Nothing else is a change.
+A change is exactly one of: identifying two terms; removing an assertion; adding a term; adding an assertion. Nothing else is a change. Identifying two terms replaces both by one term in every assertion.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| D10 | Every answer is a sequence of performed changes; the results are those of unobstructed changes alone; exactly two builds add one term | derived + computed | Lean `remove_answer5`, `build_answer5`, `build_answer5_reverse`; 4:D10 (`one_term_builds`, `is_build_of`, computed on the beginnings: `listed_builds_that_are_not_builds: 0`); `summary.json` (`answers_reaching_something_new` empty in every run) | std | 1:D10 re-proved; 4:D10's builds through the embedding; the fourth's build reading (identify the added term back) not in Lean on counted states (O6), computed | an answer whose result the changes do not reach |
| O3 | Results beyond the declared bounds, listed | open | frontier exported (both parts); census counts at 5 terms | — | 4:O3 | a larger run |
| O4 | Other readings of "build structure" | open as to records; closed as to results (D10) | paper §3 (C7) | — | 4:O4 | — |
| O5 | A closed form for the number of shortest sequences with three or more terms, or with the names one term | open | computed per result within the bound (K7); two terms, no destroyed given: `C(i + j, i)` (D17) | — | 4:O5 | a formula agreeing with every computed count |
| O6 | A Lean statement on counted states that identifying a build's added term back gives the would-be outcome | open (attempted once, not closed: change log 11) | computed (`is_build_of`); on supports Lean `Seed.build_gives_back` | std | 4:D10's reading | the Lean proof |
| O7 | Lean statements of D8(iv) (exactly which changes raise the cost by one) and of the exactness of the shortest-sequence counts (D14) | open: proved in the paper, checked by computation | paper §4; `summary.json` (`cost_rule_disagreements` empty) | — | — | the Lean proofs |
```

## Implementation and reuse

Python package dependencies found in imports: `fourth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/__init__.py) | fifth: the seed of 'prompt/fifth/seed_prompt.md', four kinds of change on counted states. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/__main__.py) | 'python -m fifth': regenerate the computed files of 'evidence/fifth/'.; Names: run_ok, reach_ok, census_ok, shared_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py) | Changes of the fifth seed, obstructions, and the answers to an obstructed change.; Names: Change, is_change, changes, attempt_counts, perform, obstruction, obstruction_counted, Answer, answers, is_build_of |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/cost.py) | The fewest changes that reach a result, in closed form, under the fifth seed.; Names: lost, lost_free, cost_anchored, cost_free, cost_free_by_placement, cost, raises_by_one |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py) | Writes 'evidence/fifth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, destroyed, attempt_record, write_given, result_rows, added_rows, frontier_rows, ChangeCheck, check_changes, compare_with_fourth, two_term_round_count, write_run, write_census, write_log, write_reach, write_counts, check_free_cost, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py) | Attempting every change of the fifth seed on every alternative, round by round.; Names: order, Attempt, Exit, Exploration, attempt, explore, performed, count_shortest_sequences, sequences_exact, cycle, AnswerCheck, check_answers, removal_answers |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/follows.py) | Statements about a counted state, and witnesses that they do not follow (fifth seed).; Names: names_merged, nothing_asserted, Verdict, verdict, verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/invariants.py) | What a change of the fifth seed keeps, and what it no longer keeps.; Names: cost_rises_by_at_most_one, names_stay_merged, lowered |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/leanreport.py) | 'python -m fifth.leanreport': build 'lean4/' and record what the fifth library rests on.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/orbits.py) | Counting the results of the fifth seed without listing them.; Names: lost_of_kind, count_free_all, count_one_way, count_named, counts_by_lost, counts_upto, layer_counts |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/reach.py) | Reachability between results under the fifth seed: the names decide.; Names: reachable, mutual, reachable_by_search, reach_graph, reachable_in_graph |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/state.py) | Counted states under the fifth seed: the fourth's, plus removal and identification.; Names: remove, identify, names_one_term, forget_canonical_forms |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_fifth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/generate_fifth.py)
- [code/lean_report_fifth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/lean_report_fifth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/MANIFEST.sha256)
- [added_bound2_rounds100_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound2_rounds100_anchored_with_bra.csv)
- [added_bound2_rounds100_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound2_rounds100_anchored_without_bra.csv)
- [added_bound2_rounds100_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound2_rounds100_free_with_bra.csv)
- [added_bound2_rounds100_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound2_rounds100_free_without_bra.csv)
- [added_bound3_rounds12_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound3_rounds12_anchored_with_bra.csv)
- [added_bound3_rounds12_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound3_rounds12_anchored_without_bra.csv)
- [added_bound3_rounds12_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound3_rounds12_free_with_bra.csv)
- [added_bound3_rounds12_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound3_rounds12_free_without_bra.csv)
- [added_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound4_rounds8_anchored_with_bra.csv)
- [added_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound4_rounds8_anchored_without_bra.csv)
- [added_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound5_rounds8_free_with_bra.csv)
- [added_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/added_bound5_rounds8_free_without_bra.csv)
- [attempts_bound2_rounds4_anchored_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/attempts_bound2_rounds4_anchored_with_bra.jsonl)
- [attempts_bound2_rounds4_anchored_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/attempts_bound2_rounds4_anchored_without_bra.jsonl)
- [attempts_bound2_rounds4_free_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/attempts_bound2_rounds4_free_with_bra.jsonl)
- [attempts_bound2_rounds4_free_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/attempts_bound2_rounds4_free_without_bra.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/counts.csv)
- [follows_bound2_rounds100_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound2_rounds100_anchored_with_bra.csv)
- [follows_bound2_rounds100_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound2_rounds100_anchored_without_bra.csv)
- [follows_bound2_rounds100_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound2_rounds100_free_with_bra.csv)
- [follows_bound2_rounds100_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound2_rounds100_free_without_bra.csv)
- [follows_bound3_rounds12_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound3_rounds12_anchored_with_bra.csv)
- [follows_bound3_rounds12_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound3_rounds12_anchored_without_bra.csv)
- [follows_bound3_rounds12_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound3_rounds12_free_with_bra.csv)
- [follows_bound3_rounds12_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound3_rounds12_free_without_bra.csv)
- [follows_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound4_rounds8_anchored_with_bra.csv)
- [follows_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound4_rounds8_anchored_without_bra.csv)
- [follows_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound5_rounds8_free_with_bra.csv)
- [follows_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/follows_bound5_rounds8_free_without_bra.csv)
- [frontier_bound2_rounds100_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound2_rounds100_anchored_with_bra.csv)
- [frontier_bound2_rounds100_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound2_rounds100_anchored_without_bra.csv)
- [frontier_bound2_rounds100_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound2_rounds100_free_with_bra.csv)
- [frontier_bound2_rounds100_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound2_rounds100_free_without_bra.csv)
- [frontier_bound3_rounds12_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound3_rounds12_anchored_with_bra.csv)
- [frontier_bound3_rounds12_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound3_rounds12_anchored_without_bra.csv)
- [frontier_bound3_rounds12_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound3_rounds12_free_with_bra.csv)
- [frontier_bound3_rounds12_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound3_rounds12_free_without_bra.csv)
- [frontier_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound4_rounds8_anchored_with_bra.csv)
- [frontier_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound4_rounds8_anchored_without_bra.csv)
- [frontier_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound5_rounds8_free_with_bra.csv)
- [frontier_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/frontier_bound5_rounds8_free_without_bra.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/lean_axioms.txt)
- [reach_bound3_rounds6_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/reach_bound3_rounds6_anchored_with_bra.csv)
- [reach_bound3_rounds6_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/reach_bound3_rounds6_anchored_without_bra.csv)
- [reach_bound3_rounds6_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/reach_bound3_rounds6_free_with_bra.csv)
- [reach_bound3_rounds6_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/reach_bound3_rounds6_free_without_bra.csv)
- [results_bound2_rounds100_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound2_rounds100_anchored_with_bra.csv)
- [results_bound2_rounds100_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound2_rounds100_anchored_without_bra.csv)
- [results_bound2_rounds100_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound2_rounds100_free_with_bra.csv)
- [results_bound2_rounds100_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound2_rounds100_free_without_bra.csv)
- [results_bound3_rounds12_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound3_rounds12_anchored_with_bra.csv)
- [results_bound3_rounds12_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound3_rounds12_anchored_without_bra.csv)
- [results_bound3_rounds12_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound3_rounds12_free_with_bra.csv)
- [results_bound3_rounds12_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound3_rounds12_free_without_bra.csv)
- [results_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound4_rounds8_anchored_with_bra.csv)
- [results_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound4_rounds8_anchored_without_bra.csv)
- [results_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound5_rounds8_free_with_bra.csv)
- [results_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/results_bound5_rounds8_free_without_bra.csv)
- [rounds_bound2_rounds100_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound2_rounds100_anchored_with_bra.csv)
- [rounds_bound2_rounds100_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound2_rounds100_anchored_without_bra.csv)
- [rounds_bound2_rounds100_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound2_rounds100_free_with_bra.csv)
- [rounds_bound2_rounds100_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound2_rounds100_free_without_bra.csv)
- [rounds_bound3_rounds12_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound3_rounds12_anchored_with_bra.csv)
- [rounds_bound3_rounds12_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound3_rounds12_anchored_without_bra.csv)
- [rounds_bound3_rounds12_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound3_rounds12_free_with_bra.csv)
- [rounds_bound3_rounds12_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound3_rounds12_free_without_bra.csv)
- [rounds_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound4_rounds8_anchored_with_bra.csv)
- [rounds_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound4_rounds8_anchored_without_bra.csv)
- [rounds_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound5_rounds8_free_with_bra.csv)
- [rounds_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/rounds_bound5_rounds8_free_without_bra.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fifth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Fifth.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifth.lean)
- [lean4/Fifth/Answers.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifth/Answers.lean)
- [lean4/Fifth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifth/Axioms.lean)
- [lean4/Fifth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifth/Compare.lean)
- [lean4/Fifth/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifth/Cost.lean)
- [lean4/Fifth/Reach.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifth/Reach.lean)
- [lean4/Fifth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifth/Rename.lean)
- [lean4/Fifth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifth/State.lean)
- [lean4/Fifth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fifth/Step.lean)

## Test source files

- [tests/test_fifth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifth_changes.py): 7 statically named test definitions.
- [tests/test_fifth_cost_reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifth_cost_reach.py): 7 statically named test definitions.
- [tests/test_fifth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifth_evidence.py): 17 statically named test definitions.
- [tests/test_fifth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifth_explore.py): 14 statically named test definitions.
- [tests/test_fifth_follows_invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifth_follows_invariants.py): 4 statically named test definitions.
- [tests/test_fifth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifth_launchers.py): 1 statically named test definitions.
- [tests/test_fifth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifth_leanreport.py): 3 statically named test definitions.
- [tests/test_fifth_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifth_orbits.py): 5 statically named test definitions.
- [tests/test_fifth_state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fifth_state.py): 4 statically named test definitions.

## Further source navigation

- [research/fifth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/fifth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
