# Derivation 4: fourth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows from `arb` once, no `xrx`, and assertions that are counted**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_fourth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [third](derivation_third) |
| Input seed | [prompt/fourth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/fourth/seed_prompt.md) |
| Task | [prompt/fourth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/prompt/fourth/prompt.md) |
| Findings paper | [paper/fourth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fourth/paper.md) |
| Claim ledger | [paper/fourth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fourth/claim_ledger.md) |
| Change history | [paper/fourth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fourth/change_log.md) |
| Python package | `fourth`; 12 tracked files |
| Lean package / library | `lean4` / `Fourth`; 9 tracked Lean files |
| Test files / named definitions | 9 / 77; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/fourth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/fourth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The fourth seed is the third with the assertions counted: each `xry` is
>    asserted a number of times, adding it raises that number by one, and `arb`
>    is asserted once (given, §1). The earlier derivations' reading C1
>    ("asserted is yes or no") and their open item O1 are replaced by the seed.
> 2. `a` and `b` are two terms; there are two beginnings, with and without
>    `bra`, the one without reaching the one with in one change and never the
>    other way (D1, D2). But the given terms alone now carry infinitely many
>    legal states that contain what is given — `arb` `i` times, `bra` `j` times
>    — of which exactly two assert nothing twice (D2); the earlier "exactly two
>    states on the given terms" does not survive as stated (§7).
> 3. Every change leaves its state contained in its outcome, with every
>    multiplicity the same or higher (D5). What is given survives, no
>    multiplicity ever decreases, obstructions are never cleared, the fewest
>    classes of a split never decreases (D6, D7, D13). The multiplicity of
>    `arb` is not kept at one: adding `arb` again is a change (N11).
> 4. The obstructed changes are exactly the additions of some `xrx`; every
>    result with `n` terms has `1 + n²` changes, `n` of them obstructed,
>    whatever it asserts (D3). "Remove the obstruction" is impossible or
>    coincides with refusal (R3, C7); the one-term builds are exactly two
>    (D10).
> 5. Size, counting multiplicities, rises by exactly one per change; every
>    sequence of changes to a result has the same length, the size difference;
>    the round of a result is its size difference (D8). **The cost survives**
>    the counting, with `m` read as the sum of the multiplicities.
> 6. The results are the legal states containing what is given, multiplicities
>    compared one by one (D9). **The results survive and extend**: the results
>    asserting nothing twice are exactly the third seed's results, in the same
>    rounds, reached by the same sequences (D9, computed again on every run);
>    and the set is now infinite within any bound on terms — every round has
>    new results even with the given terms only.
> 7. **The reachability criterion survives**: a result reaches another exactly
>    when an embedding carries it into the other with every multiplicity at
>    most the image's (D12); on results asserting nothing twice this is the
>    third's criterion, in Lean both ways. **One-way reachability survives**:
>    two results reachable from each other are the same result, a result once
>    left is never returned to, only what is given reaches what is given (D13).
> 8. 100 rounds complete only with the given terms: the results at round `r`
>    are then `r + 1` (names kept) and all 5 151 results of 100 rounds are
>    listed, with the number of sequences reaching each in closed form
>    (`C(i + j, i)`, D17). With 3 or more terms the bound is on terms and on
>    rounds together (C8); within it the exploration is complete, certified by
>    an independent count by series (D14), and the frontier is exported in
>    two parts (§6). Everything claimed as derived is in Lean, including the
>    every-writing (FREE) statements and the comparison with the third
>    derivation, except the within-bound completeness (D14), the two-term
>    closed forms (D17) and the correspondence of the two ANCHORED explorations
>    (D18), proved in the paper and checked by computation.

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/third/seed_prompt.md
+++ prompt/fourth/seed_prompt.md
@@ -3 +3 @@
-Terms are written with letters. An assertion is written `xry`, where `x` and `y` are terms.
+Terms are written with letters. An assertion is written `xry`, where `x` and `y` are terms; it is asserted a number of times, its multiplicity. Adding an assertion raises its multiplicity by one.
@@ -7 +7 @@
-- `arb` is asserted.
+- `arb` is asserted with multiplicity one.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O3 | Results beyond the declared bounds, listed | open | frontier exported (both parts); census counts at 5 terms | — | 3:O3 | a larger run |
| O4 | Other readings of "build structure" | open as to records; closed as to results (D10) | paper §3 (C7) | — | 3:O4 | — |
| O5 | A closed form for the number of sequences reaching a result with three or more terms | open | computed per result within the bound (K7); two terms closed (D17) | — | 3:O5 narrowed | a formula agreeing with every computed count |
| O6 | A closed form, written out, for the number of results with `n ≥ 3` terms at round `r` | open | the series of D14 computes it for every `n`, `r` (`counts_upto`, `layer_counts`) | — | — | a formula per `n` agreeing with the series |
```

## Implementation and reuse

Python package dependencies found in imports: `second`, `third`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/__init__.py) | fourth: the seed of 'prompt/fourth/seed_prompt.md', assertions counted. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/__main__.py) | 'python -m fourth': regenerate the computed files of 'evidence/fourth/'.; Names: run_ok, reach_ok, census_ok, shared_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/changes.py) | Changes of the fourth seed, obstructions, and the answers that remain.; Names: Change, is_change, changes, attempt_counts, perform, obstruction, Answer, answers, image, one_term_builds, is_build_of |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/cost.py) | The fewest changes that reach a result, in closed form, under the fourth seed.; Names: contains_given, has_two_way, cost_anchored, cost_free, cost_free_by_placement, cost |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/evidence.py) | Writes 'evidence/fourth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, attempt_record, write_given, result_rows, added_rows, frontier_rows, ChangeCheck, check_changes, compare_with_third, write_run, write_census, write_log, write_reach, write_counts, check_free_cost, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/explore.py) | Attempting every change of the fourth seed on every alternative, round by round.; Names: order, Attempt, Exit, Exploration, attempt, explore, performed, count_sequences, AnswerCheck, check_answers, removal_answers |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/follows.py) | Statements about a counted state, and witnesses that they do not follow (fourth seed).; Names: lifted, nothing_twice, something_twice, arb_once, same_multiplicity, both_ways_equal, Verdict, verdict, verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/invariants.py) | What no change of the fourth seed lowers.; Names: fewest_classes, never_decreases |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/leanreport.py) | 'python -m fourth.leanreport': build 'lean4/' and record what the fourth library rests on.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/orbits.py) | Counting the results of the fourth seed without listing them.; Names: series, counts_upto, count_results, count_simple, layer_counts |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/reach.py) | Reachability between results under the fourth seed: containment with multiplicities.; Names: contains, embeds, embedding, reachable, reachable_by_search |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourth/state.py) | States with counted assertions, and sameness (fourth seed).; Names: MState, support, of_state, rewrite, canonical, same, given, added |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_fourth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/generate_fourth.py)
- [code/lean_report_fourth.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/lean_report_fourth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/MANIFEST.sha256)
- [added_bound2_rounds100_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound2_rounds100_anchored_with_bra.csv)
- [added_bound2_rounds100_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound2_rounds100_anchored_without_bra.csv)
- [added_bound2_rounds100_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound2_rounds100_free_with_bra.csv)
- [added_bound2_rounds100_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound2_rounds100_free_without_bra.csv)
- [added_bound3_rounds12_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound3_rounds12_anchored_with_bra.csv)
- [added_bound3_rounds12_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound3_rounds12_anchored_without_bra.csv)
- [added_bound3_rounds12_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound3_rounds12_free_with_bra.csv)
- [added_bound3_rounds12_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound3_rounds12_free_without_bra.csv)
- [added_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound4_rounds8_anchored_with_bra.csv)
- [added_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound4_rounds8_anchored_without_bra.csv)
- [added_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound5_rounds8_free_with_bra.csv)
- [added_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/added_bound5_rounds8_free_without_bra.csv)
- [attempts_bound2_rounds6_anchored_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/attempts_bound2_rounds6_anchored_with_bra.jsonl)
- [attempts_bound2_rounds6_anchored_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/attempts_bound2_rounds6_anchored_without_bra.jsonl)
- [attempts_bound2_rounds6_free_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/attempts_bound2_rounds6_free_with_bra.jsonl)
- [attempts_bound2_rounds6_free_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/attempts_bound2_rounds6_free_without_bra.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/counts.csv)
- [follows_bound2_rounds100_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound2_rounds100_anchored_with_bra.csv)
- [follows_bound2_rounds100_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound2_rounds100_anchored_without_bra.csv)
- [follows_bound2_rounds100_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound2_rounds100_free_with_bra.csv)
- [follows_bound2_rounds100_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound2_rounds100_free_without_bra.csv)
- [follows_bound3_rounds12_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound3_rounds12_anchored_with_bra.csv)
- [follows_bound3_rounds12_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound3_rounds12_anchored_without_bra.csv)
- [follows_bound3_rounds12_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound3_rounds12_free_with_bra.csv)
- [follows_bound3_rounds12_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound3_rounds12_free_without_bra.csv)
- [follows_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound4_rounds8_anchored_with_bra.csv)
- [follows_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound4_rounds8_anchored_without_bra.csv)
- [follows_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound5_rounds8_free_with_bra.csv)
- [follows_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/follows_bound5_rounds8_free_without_bra.csv)
- [frontier_bound2_rounds100_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound2_rounds100_anchored_with_bra.csv)
- [frontier_bound2_rounds100_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound2_rounds100_anchored_without_bra.csv)
- [frontier_bound2_rounds100_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound2_rounds100_free_with_bra.csv)
- [frontier_bound2_rounds100_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound2_rounds100_free_without_bra.csv)
- [frontier_bound3_rounds12_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound3_rounds12_anchored_with_bra.csv)
- [frontier_bound3_rounds12_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound3_rounds12_anchored_without_bra.csv)
- [frontier_bound3_rounds12_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound3_rounds12_free_with_bra.csv)
- [frontier_bound3_rounds12_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound3_rounds12_free_without_bra.csv)
- [frontier_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound4_rounds8_anchored_with_bra.csv)
- [frontier_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound4_rounds8_anchored_without_bra.csv)
- [frontier_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound5_rounds8_free_with_bra.csv)
- [frontier_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/frontier_bound5_rounds8_free_without_bra.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/lean_axioms.txt)
- [reach_bound3_rounds6_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/reach_bound3_rounds6_anchored_with_bra.csv)
- [reach_bound3_rounds6_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/reach_bound3_rounds6_anchored_without_bra.csv)
- [reach_bound3_rounds6_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/reach_bound3_rounds6_free_with_bra.csv)
- [reach_bound3_rounds6_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/reach_bound3_rounds6_free_without_bra.csv)
- [results_bound2_rounds100_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound2_rounds100_anchored_with_bra.csv)
- [results_bound2_rounds100_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound2_rounds100_anchored_without_bra.csv)
- [results_bound2_rounds100_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound2_rounds100_free_with_bra.csv)
- [results_bound2_rounds100_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound2_rounds100_free_without_bra.csv)
- [results_bound3_rounds12_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound3_rounds12_anchored_with_bra.csv)
- [results_bound3_rounds12_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound3_rounds12_anchored_without_bra.csv)
- [results_bound3_rounds12_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound3_rounds12_free_with_bra.csv)
- [results_bound3_rounds12_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound3_rounds12_free_without_bra.csv)
- [results_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound4_rounds8_anchored_with_bra.csv)
- [results_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound4_rounds8_anchored_without_bra.csv)
- [results_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound5_rounds8_free_with_bra.csv)
- [results_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/results_bound5_rounds8_free_without_bra.csv)
- [rounds_bound2_rounds100_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound2_rounds100_anchored_with_bra.csv)
- [rounds_bound2_rounds100_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound2_rounds100_anchored_without_bra.csv)
- [rounds_bound2_rounds100_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound2_rounds100_free_with_bra.csv)
- [rounds_bound2_rounds100_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound2_rounds100_free_without_bra.csv)
- [rounds_bound3_rounds12_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound3_rounds12_anchored_with_bra.csv)
- [rounds_bound3_rounds12_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound3_rounds12_anchored_without_bra.csv)
- [rounds_bound3_rounds12_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound3_rounds12_free_with_bra.csv)
- [rounds_bound3_rounds12_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound3_rounds12_free_without_bra.csv)
- [rounds_bound4_rounds8_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound4_rounds8_anchored_with_bra.csv)
- [rounds_bound4_rounds8_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound4_rounds8_anchored_without_bra.csv)
- [rounds_bound5_rounds8_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound5_rounds8_free_with_bra.csv)
- [rounds_bound5_rounds8_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/rounds_bound5_rounds8_free_without_bra.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/evidence/fourth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Fourth.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourth.lean)
- [lean4/Fourth/Answers.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourth/Answers.lean)
- [lean4/Fourth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourth/Axioms.lean)
- [lean4/Fourth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourth/Compare.lean)
- [lean4/Fourth/Contain.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourth/Contain.lean)
- [lean4/Fourth/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourth/Cost.lean)
- [lean4/Fourth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourth/Rename.lean)
- [lean4/Fourth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourth/State.lean)
- [lean4/Fourth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/lean4/Fourth/Step.lean)

## Test source files

- [tests/test_fourth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourth_changes.py): 11 statically named test definitions.
- [tests/test_fourth_cost_reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourth_cost_reach.py): 9 statically named test definitions.
- [tests/test_fourth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourth_evidence.py): 19 statically named test definitions.
- [tests/test_fourth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourth_explore.py): 15 statically named test definitions.
- [tests/test_fourth_follows_invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourth_follows_invariants.py): 5 statically named test definitions.
- [tests/test_fourth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourth_launchers.py): 1 statically named test definitions.
- [tests/test_fourth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourth_leanreport.py): 3 statically named test definitions.
- [tests/test_fourth_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourth_orbits.py): 6 statically named test definitions.
- [tests/test_fourth_state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/tests/test_fourth_state.py): 8 statically named test definitions.

## Further source navigation

- [research/fourth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/research/fourth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
