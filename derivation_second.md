# Derivation 2: second

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows from `arb`, no `xrx`, and three kinds of change**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_second)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [first](derivation_first) |
| Input seed | [prompt/second/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/second/seed_prompt.md) |
| Task | [prompt/second/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/second/prompt.md) |
| Findings paper | [paper/second/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/second/paper.md) |
| Claim ledger | [paper/second/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/second/claim_ledger.md) |
| Change history | [paper/second/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/second/change_log.md) |
| Python package | `second`; 11 tracked files |
| Lean package / library | `lean4` / `Second`; 7 tracked Lean files |
| Test files / named definitions | 10 / 60; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/second/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/second/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The second seed is the first with one kind of change struck out: removing
>    an assertion. Every other sentence is the same (given, §1).
> 2. `a` and `b` are two terms; there are exactly two beginnings, with and
>    without `bra`; the one without reaches the one with in one change, and the
>    one with never reaches the one without (D1, D2, R8).
> 3. Nothing is ever un-asserted. Every sequence of changes comes with a map of
>    terms that carries each asserted `xry` to an asserted `q(x) r q(y)` and the
>    names to the names (D5). Hence what is given survives in every result:
>    `arb` stays asserted, `bra` too if it was given, `a` and `b` stay two terms,
>    every result has at least two terms and asserts something (D6). Three of
>    the four "does not follow" items of the first derivation's N4 now follow.
> 4. Exactly the same two kinds of change can be obstructed as before (D3, D4),
>    and no obstruction is ever cleared (D7). "Remove the obstruction" names an
>    answer that no sequence of changes realises (R3); an obstructed change is
>    refused or built around (N6).
> 5. The results are exactly the legal states that contain what is given, names
>    in place (D9); without names, the legal states with some assertion (or,
>    with `bra` given, with some pair asserted both ways). The first
>    derivation's "everything legal is a result" is refuted (R9); the one-term
>    state is unreachable (R4).
> 6. The fewest changes to a result is its size minus the size of what is given
>    (terms plus assertions), and additions alone reach it in that many; an
>    identification never reaches anything new (D8, D10). The first derivation's
>    term "two for each destroyed given" is always zero on a result.
> 7. Reachability between results is the existence of a carrying map (D12). It
>    has cycles: what is given is left and returned to in two changes (N9), 14
>    of the 1 090 results within the bound return to it; but it is not
>    symmetric, and the fewest classes of a split of the terms never decreases
>    (D13).
> 8. 100 rounds cannot be listed: every round has a new result. Declared bounds:
>    5 terms (any rewriting), 4 terms (names kept; a counts-only census at 5).
>    Within the bound the exploration is complete, certified by an independent
>    count; the frontier is exported exactly (D14). The rewriting step that the
>    first derivation left open in Lean (1:O3) is proved in Lean for this seed
>    (D11).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/seed_prompt.md
+++ prompt/second/seed_prompt.md
@@ -12 +12 @@
-A change is exactly one of: identifying two terms; removing an assertion; adding a term; adding an assertion. Nothing else is a change. Identifying two terms replaces both by one term in every assertion.
+A change is exactly one of: identifying two terms; adding a term; adding an assertion. Nothing else is a change. Identifying two terms replaces both by one term in every assertion.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | The seed read with multiplicity of assertions | open | not explored | — | 1:O1 | a model with multiplicity and its exploration |
| O2 | Number of new results in rounds 21–100 | open | determined by D8, D9; not computed | — | 1:O2 | a count up to sameness for up to 102 terms |
| O3 | Lean proof of the "if" direction of D12 when the carrying map merges terms | open in Lean; proved on paper; computed within 3 terms | paper §4 (D12) | — | — | a Lean proof (the identifications along the map) |
| O4 | Results beyond the declared bounds, listed | open | frontier exported (bounds 5 / 4); census counts at 5 | — | 1:O4 | a larger run |
| O5 | Other readings of "build structure" | open as to records; closed as to results (D10) | paper §3 (C7) | — | 1:O5 | — |
```

## Implementation and reuse

Python package dependencies found in imports: `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/__init__.py) | second: the seed of 'prompt/second/seed_prompt.md', three kinds of change. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/__main__.py) | 'python -m second': regenerate the computed files of 'evidence/second/'.; Names: run_ok, reach_ok, census_ok, shared_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/changes.py) | Changes of the second seed, obstructions, and the answers that remain.; Names: is_change, changes, perform, answers |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/cost.py) | The fewest changes that reach a result, in closed form, under the second seed.; Names: contains_given, cost_anchored, cost_free, cost_free_by_placement, cost |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py) | Writes 'evidence/second/': every file is a pure function of the code, so it is regenerable.; Names: Plan, attempt_record, write_given, result_rows, check_classes, write_run, write_census, write_log, write_reach, write_counts, check_free_cost, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/explore.py) | Attempting every change of the second seed on every alternative, round by round.; Names: attempt, explore, check_answers, removal_answers |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/follows.py) | Statements about a state, and witnesses that they do not follow (second seed).; Names: at_least_two_terms, verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/invariants.py) | A number that no change of the second seed lowers.; Names: fewest_classes |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/leanreport.py) | 'python -m second.leanreport': build 'lean4/' and record what the second library rests on.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/orbits.py) | Counting the results of the second seed without listing them.; Names: count_results, layer_counts |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/reach.py) | Reachability between results: the carrying-map criterion.; Names: carries, carrying_map, reachable, reachable_by_search |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_second.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate_second.py)
- [code/lean_report_second.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_second.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/MANIFEST.sha256)
- [added_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/added_anchored_with_bra.csv)
- [added_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/added_anchored_without_bra.csv)
- [added_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/added_free_with_bra.csv)
- [added_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/added_free_without_bra.csv)
- [attempts_bound3_anchored_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/attempts_bound3_anchored_with_bra.jsonl)
- [attempts_bound3_anchored_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/attempts_bound3_anchored_without_bra.jsonl)
- [attempts_bound3_free_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/attempts_bound3_free_with_bra.jsonl)
- [attempts_bound3_free_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/attempts_bound3_free_without_bra.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/counts.csv)
- [follows_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/follows_anchored_with_bra.csv)
- [follows_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/follows_anchored_without_bra.csv)
- [follows_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/follows_free_with_bra.csv)
- [follows_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/follows_free_without_bra.csv)
- [frontier_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/frontier_anchored_with_bra.csv)
- [frontier_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/frontier_anchored_without_bra.csv)
- [frontier_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/frontier_free_with_bra.csv)
- [frontier_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/frontier_free_without_bra.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/lean_axioms.txt)
- [reach_bound3_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/reach_bound3_anchored_with_bra.csv)
- [reach_bound3_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/reach_bound3_anchored_without_bra.csv)
- [reach_bound3_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/reach_bound3_free_with_bra.csv)
- [reach_bound3_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/reach_bound3_free_without_bra.csv)
- [results_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/results_anchored_with_bra.csv)
- [results_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/results_anchored_without_bra.csv)
- [results_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/results_free_with_bra.csv)
- [results_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/results_free_without_bra.csv)
- [rounds_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/rounds_anchored_with_bra.csv)
- [rounds_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/rounds_anchored_without_bra.csv)
- [rounds_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/rounds_free_with_bra.csv)
- [rounds_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/rounds_free_without_bra.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/second/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Second.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Second.lean)
- [lean4/Second/Answers.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Second/Answers.lean)
- [lean4/Second/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Second/Axioms.lean)
- [lean4/Second/Carry.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Second/Carry.lean)
- [lean4/Second/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Second/Cost.lean)
- [lean4/Second/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Second/Rename.lean)
- [lean4/Second/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Second/Step.lean)

## Test source files

- [tests/test_second_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_second_changes.py): 8 statically named test definitions.
- [tests/test_second_cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_second_cost.py): 7 statically named test definitions.
- [tests/test_second_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_second_evidence.py): 13 statically named test definitions.
- [tests/test_second_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_second_explore.py): 12 statically named test definitions.
- [tests/test_second_follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_second_follows.py): 3 statically named test definitions.
- [tests/test_second_invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_second_invariants.py): 2 statically named test definitions.
- [tests/test_second_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_second_launchers.py): 1 statically named test definitions.
- [tests/test_second_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_second_leanreport.py): 3 statically named test definitions.
- [tests/test_second_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_second_orbits.py): 4 statically named test definitions.
- [tests/test_second_reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_second_reach.py): 7 statically named test definitions.

## Further source navigation

- [research/second/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/second/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
