# Derivation 3: third

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows from `arb`, no `xrx`, and two kinds of change**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_third)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [second](derivation_second) |
| Input seed | [prompt/third/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/third/seed_prompt.md) |
| Task | [prompt/third/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/third/prompt.md) |
| Findings paper | [paper/third/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/third/paper.md) |
| Claim ledger | [paper/third/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/third/claim_ledger.md) |
| Change history | [paper/third/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/third/change_log.md) |
| Python package | `third`; 11 tracked files |
| Lean package / library | `lean4` / `Third`; 7 tracked Lean files |
| Test files / named definitions | 8 / 54; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/third/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/third/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The third seed is the second with one kind of change struck out:
>    identifying two terms. Both remaining kinds add; nothing is ever taken away
>    (given, §1).
> 2. `a` and `b` are two terms; there are exactly two beginnings, with and
>    without `bra`; the one without reaches the one with in one change, and the
>    one with never reaches the one without (D1, D2, R8) — as under the second
>    seed.
> 3. Every change leaves its state contained in its outcome: every term, every
>    asserted `xry` and both names stay in place (D5). This is the second
>    derivation's carrying map with the identity as the map, and it says more:
>    the assertions themselves persist, not only their images. Hence what is
>    given survives (D6), no obstruction is ever cleared (D7), the numbers of
>    terms and of assertions never decrease (D6; the second derivation's N8 now
>    follows), and the fewest classes of a split never decreases (D13).
> 4. The only obstructed changes are the additions of some `xrx` (D3). The
>    obstruction is the assertion the change itself would add, so "remove the
>    obstruction" is impossible under one reading and coincides with refusal
>    under the other (R3, C7); an obstructed change is refused or built around
>    (N6).
> 5. The results are exactly the legal states containing what is given — the
>    same set as under the second seed, in the same rounds (D9). The second
>    derivation's run without identifications, made there as a check, is here
>    the whole exploration; the two agree result by result, round by round and
>    attempt by attempt in all four runs and both census runs.
> 6. Size rises by exactly one per change. So every sequence of changes from
>    what is given to a result has the same length, the size difference (D8): a
>    result is met in one round only, no order of attempts can move it to
>    another round, and the first derivation's term for destroyed givens is zero
>    on every result. The number of sequences reaching a result is computed for
>    every result within the bound; it is not one in general (N9).
> 7. Reachability between results is containment, up to rewriting under FREE
>    (D12), and it is one-way (D13): two results reachable from each other are
>    the same result, a result once left is never returned to, and only what is
>    given reaches what is given. The second seed's cycles are gone: within 3
>    terms (names kept, without `bra`) it reached 439 of 1 156 ordered
>    pairs where this seed reaches 294, and no pair of different results is
>    reachable both ways where the second had 34 such pairs.
> 8. 100 rounds cannot be listed: every round has a new result. Bounds as in the
>    second derivation: 5 terms (any rewriting), 4 terms (names kept; a
>    counts-only census at 5). Within the bound the exploration is complete,
>    certified by an independent count; the frontier is exported exactly (D14).
>    Both directions of the reachability criterion are in Lean, one of which the
>    second derivation left open (2:O3); the within-bound completeness (D14) and
>    the FREE-reading characterizations (D8, D9) are proved in the paper and
>    checked by computation, as the seed's Lean model does not reach them.

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/second/seed_prompt.md
+++ prompt/third/seed_prompt.md
@@ -12 +12 @@
-A change is exactly one of: identifying two terms; adding a term; adding an assertion. Nothing else is a change. Identifying two terms replaces both by one term in every assertion.
+A change is exactly one of: adding a term; adding an assertion. Nothing else is a change.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | The seed read with multiplicity of assertions | open | not explored | — | 1:O1, 2:O1 | a model with multiplicity and its exploration |
| O2 | Number of new results in rounds 21–100 | open | determined by D8, D9; not computed | — | 2:O2 (the same set) | a count up to sameness for up to 102 terms |
| O3 | Results beyond the declared bounds, listed | open | frontier exported (bounds 5 / 4); census counts at 5 | — | 2:O4 | a larger run |
| O4 | Other readings of "build structure" | open as to records; closed as to results (D10) | paper §3 (C7) | — | 2:O5 | — |
| O5 | A closed form for the number of sequences reaching a result | open | computed per result within the bound (K7); no formula sought | — | — | a formula agreeing with every computed count |
```

## Implementation and reuse

Python package dependencies found in imports: `second`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/__init__.py) | third: the seed of 'prompt/third/seed_prompt.md', two kinds of change. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/__main__.py) | 'python -m third': regenerate the computed files of 'evidence/third/'.; Names: run_ok, reach_ok, census_ok, shared_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/changes.py) | Changes of the third seed, obstructions, and the answers that remain.; Names: is_change, changes, attempt_counts, perform, answers |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/cost.py) | The fewest changes that reach a result, in closed form, under the third seed. |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/evidence.py) | Writes 'evidence/third/': every file is a pure function of the code, so it is regenerable.; Names: attempt_record, write_given, result_rows, ChangeCheck, check_changes, same_as_second, write_run, write_census, write_log, write_reach, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/explore.py) | Attempting every change of the third seed on every alternative, round by round.; Names: attempt, explore, performed, count_sequences, check_answers, removal_answers |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/follows.py) | Statements about a state, and witnesses that they do not follow (third seed). |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/invariants.py) | What no change of the third seed lowers.; Names: never_decreases |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/leanreport.py) | 'python -m third.leanreport': build 'lean4/' and record what the third library rests on.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/orbits.py) | Counting the results of the third seed without listing them. |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/third/reach.py) | Reachability between results under the third seed: containment.; Names: contains, embeds, embedding, reachable, reachable_by_search |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_third.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate_third.py)
- [code/lean_report_third.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_third.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/MANIFEST.sha256)
- [added_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/added_anchored_with_bra.csv)
- [added_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/added_anchored_without_bra.csv)
- [added_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/added_free_with_bra.csv)
- [added_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/added_free_without_bra.csv)
- [attempts_bound3_anchored_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/attempts_bound3_anchored_with_bra.jsonl)
- [attempts_bound3_anchored_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/attempts_bound3_anchored_without_bra.jsonl)
- [attempts_bound3_free_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/attempts_bound3_free_with_bra.jsonl)
- [attempts_bound3_free_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/attempts_bound3_free_without_bra.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/counts.csv)
- [follows_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/follows_anchored_with_bra.csv)
- [follows_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/follows_anchored_without_bra.csv)
- [follows_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/follows_free_with_bra.csv)
- [follows_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/follows_free_without_bra.csv)
- [frontier_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/frontier_anchored_with_bra.csv)
- [frontier_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/frontier_anchored_without_bra.csv)
- [frontier_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/frontier_free_with_bra.csv)
- [frontier_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/frontier_free_without_bra.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/lean_axioms.txt)
- [reach_bound3_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/reach_bound3_anchored_with_bra.csv)
- [reach_bound3_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/reach_bound3_anchored_without_bra.csv)
- [reach_bound3_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/reach_bound3_free_with_bra.csv)
- [reach_bound3_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/reach_bound3_free_without_bra.csv)
- [results_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/results_anchored_with_bra.csv)
- [results_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/results_anchored_without_bra.csv)
- [results_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/results_free_with_bra.csv)
- [results_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/results_free_without_bra.csv)
- [rounds_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/rounds_anchored_with_bra.csv)
- [rounds_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/rounds_anchored_without_bra.csv)
- [rounds_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/rounds_free_with_bra.csv)
- [rounds_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/rounds_free_without_bra.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/third/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Third.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Third.lean)
- [lean4/Third/Answers.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Third/Answers.lean)
- [lean4/Third/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Third/Axioms.lean)
- [lean4/Third/Contain.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Third/Contain.lean)
- [lean4/Third/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Third/Cost.lean)
- [lean4/Third/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Third/Rename.lean)
- [lean4/Third/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Third/Step.lean)

## Test source files

- [tests/test_third_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_third_changes.py): 7 statically named test definitions.
- [tests/test_third_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_third_evidence.py): 15 statically named test definitions.
- [tests/test_third_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_third_explore.py): 14 statically named test definitions.
- [tests/test_third_invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_third_invariants.py): 3 statically named test definitions.
- [tests/test_third_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_third_launchers.py): 1 statically named test definitions.
- [tests/test_third_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_third_leanreport.py): 3 statically named test definitions.
- [tests/test_third_reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_third_reach.py): 8 statically named test definitions.
- [tests/test_third_reused.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_third_reused.py): 3 statically named test definitions.

## Further source navigation

- [research/third/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/third/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
