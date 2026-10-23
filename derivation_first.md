# Derivation 1: first

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows from `arb`, no `xrx`, and four kinds of change**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_xry)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | none; first seed |
| Input seed | [prompt/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/seed_prompt.md) |
| Task | [prompt/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/prompt.md) |
| Findings paper | [paper/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/paper.md) |
| Claim ledger | [paper/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/claim_ledger.md) |
| Change history | [paper/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/change_log.md) |
| Python package | `xry`; 11 tracked files |
| Lean package / library | `lean4` / `H3V7N5QF`; 7 tracked Lean files |
| Test files / named definitions | 14 / 116; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. `a` and `b` are two terms (derived). Whether `bra` is asserted is
>    independent of what is given (derived: two legal models). On the given terms
>    there are exactly two legal states containing `arb`; both are kept as
>    alternatives for what is given, and each is one change away from the other.
> 2. Exactly two kinds of change can be obstructed: adding `xrx`, and identifying
>    `x` and `y` while `xry` or `yrx` is asserted (derived). The first is
>    obstructed in every state and nothing can clear it. The second is cleared by
>    removing the assertions between the two terms and by nothing else.
> 3. However obstructed changes are answered, the results are the same: every
>    answer is a sequence of unobstructed changes (derived). The protocol of
>    obstruction and answer adds records, not results.
> 4. The results are all finite legal states with at least one term — every one
>    of them, and nothing else (derived). So a statement about the asserting
>    holds in every result only if it holds in every finite legal state; nothing
>    beyond "no `xrx`" is forced.
> 5. The fewest changes that reach a result is given by a closed formula (derived,
>    Lean): *terms plus assertions of the result, minus terms plus assertions of
>    what is given, plus two for each given that the result has destroyed.* A
>    destroyed given is a given assertion no longer asserted between `a` and `b`,
>    or the twoness of `a` and `b`.
> 6. Identifying `a` and `b` cannot be undone: no sequence of changes tells them
>    apart again, and `arb` is then never asserted again (derived; meaningful only
>    when the names `a`, `b` are kept).
> 7. 100 rounds cannot be listed: every round has new results, 33 748 590 999 of
>    them in round 20 alone under one reading (computed from 5.). Declared bound:
>    at most 5 terms (any rewriting) and 4 terms (names kept). Within the bound
>    the exploration is complete, certified by an independent count, and the
>    frontier is exported exactly.

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| D5 | An obstruction to identifying `u`, `v` is cleared only by removing `urv`, `vru`; once asserted, `xrx` survives replacements and additions | derived | Lean, for one change: `obstruction_persists`, `identify_keeps_apart`; for a sequence of changes: paper §4 (D5), not in Lean (O6); Lean `loop_survives_replacement`, `loop_survives_additions`, `only_removal_restores` | std; the two `loop_survives_*`: none | a performed change other than the removal after which `u`, `v` (or their replacements) are unrelated |
| D9 | Every finite legal state with at least one term, names anywhere, is a result under either beginning | derived + computed | Lean `reach_by_edits`, `givenA_to_oneTerm`, `givenB_to_oneTerm` (names at `a = 0`, `b = 1` or `a = b = 0`); names elsewhere: rewriting step, paper §4 (D8), open in Lean (O3); `evidence/summary.json` (`explored_equals_independent_count: true`) | std | a legal state within the bound missing from `evidence/results_*.csv` |
| R3 | An obstructed identification can be cleared by building, without a removal | refuted | D5 (sequences: paper, not in Lean; O6) | std | a sequence of changes without a removal after which identifying the terms that `u`, `v` became is unobstructed |
| O1 | The seed read with multiplicity of assertions | open | not explored | — | a model of states with multiplicity and its exploration |
| O2 | Number of new results in rounds 21–100 | open | determined by D8; not computed | — | a count up to sameness for up to 102 terms |
| O3 | Lean proof that changes commute with rewriting of terms (carries `fewest_changes_A/B` to every writing; used by D8, D9, D10) | open in Lean; proved on paper; computed within the bound | paper §4 (D8) | — | a Lean proof |
| O4 | Results beyond the declared bound, listed | open | frontier exported | — | a larger run |
| O5 | Other readings of "build structure" | open as to records; closed as to results (D10) | paper §3 (C7) | — | — |
| O6 | Lean proof of D5 for a sequence of changes (the Lean statements are for one change) | open in Lean; argued on paper (D5) | paper §4 (D5) | — | a Lean proof |
```

## Implementation and reuse

Python package dependencies found in imports: none on other local derivation packages. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/__init__.py) | xry: terms, assertions 'xry', changes, obstructions, and their exploration. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/__main__.py) | 'python -m xry': regenerate the computed files of 'evidence/'.; Names: run_ok, shared_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/changes.py) | Changes, obstructions, and the ways an obstructed change can be answered.; Names: Kind, Change, changes, identification_map, perform, obstruction, AnswerKind, Answer, answers, one_term_builds, is_build_of |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/cost.py) | The fewest changes that reach a result, in closed form.; Names: given_size, destroyed, cost_anchored, has_two_way, cost_free, cost_free_by_placement, cost |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/evidence.py) | Writes 'evidence/': every file is a pure function of the code, so it is regenerable.; Names: Plan, alternative, states_on_given_terms, attempt_record, write_given, result_rows, added_rows, frontier_rows, write_run, write_log, write_counts, check_free_cost, compare_evidence, write_manifest, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/explore.py) | Attempting every change on every alternative, round by round.; Names: order, Attempt, Exit, Exploration, attempt, explore, AnswerCheck, check_answers, rigid |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/follows.py) | Statements about a state, and witnesses that they do not follow.; Names: bra_asserted, arb_asserted, names_apart, both_ways_always, both_ways_never, passes_on, any_two_related, every_term_first, every_term_mentioned, exactly_two_terms, something_asserted, at_least_one_term, no_xrx, Verdict, verdict, verdicts |
| [gate.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/gate.py) | 'python -m xry.gate coverage.json': line and branch coverage, and evidence fully covered.; Names: rates, uncovered_evidence, main |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/leanreport.py) | 'python -m xry.leanreport': build 'lean4/' and record what its theorems rest on.; Names: run, nonstandard, forbidden, report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/orbits.py) | Counting legal states up to sameness without listing them.; Names: partitions, class_size, pair_cycles, expand, count_free, count_one_way, count_named, count_states, layer_counts |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/xry/state.py) | States and sameness.; Names: Sameness, letter, State, rewrite, canonical, same, given, added |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate.py)
- [code/lean_report.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report.py)
- The package also provides `python -m xry`; see its `__main__.py`.

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/MANIFEST.sha256)
- [added_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/added_anchored_with_bra.csv)
- [added_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/added_anchored_without_bra.csv)
- [added_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/added_free_with_bra.csv)
- [added_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/added_free_without_bra.csv)
- [attempts_bound3_anchored_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/attempts_bound3_anchored_with_bra.jsonl)
- [attempts_bound3_anchored_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/attempts_bound3_anchored_without_bra.jsonl)
- [attempts_bound3_free_with_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/attempts_bound3_free_with_bra.jsonl)
- [attempts_bound3_free_without_bra.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/attempts_bound3_free_without_bra.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/counts.csv)
- [follows_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/follows_anchored_with_bra.csv)
- [follows_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/follows_anchored_without_bra.csv)
- [follows_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/follows_free_with_bra.csv)
- [follows_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/follows_free_without_bra.csv)
- [frontier_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/frontier_anchored_with_bra.csv)
- [frontier_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/frontier_anchored_without_bra.csv)
- [frontier_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/frontier_free_with_bra.csv)
- [frontier_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/frontier_free_without_bra.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/lean_axioms.txt)
- [results_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/results_anchored_with_bra.csv)
- [results_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/results_anchored_without_bra.csv)
- [results_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/results_free_with_bra.csv)
- [results_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/results_free_without_bra.csv)
- [rounds_anchored_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/rounds_anchored_with_bra.csv)
- [rounds_anchored_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/rounds_anchored_without_bra.csv)
- [rounds_free_with_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/rounds_free_with_bra.csv)
- [rounds_free_without_bra.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/rounds_free_without_bra.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/H3V7N5QF.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/H3V7N5QF.lean)
- [lean4/H3V7N5QF/Answers.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/H3V7N5QF/Answers.lean)
- [lean4/H3V7N5QF/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/H3V7N5QF/Axioms.lean)
- [lean4/H3V7N5QF/Basic.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/H3V7N5QF/Basic.lean)
- [lean4/H3V7N5QF/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/H3V7N5QF/Cost.lean)
- [lean4/H3V7N5QF/Finite.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/H3V7N5QF/Finite.lean)
- [lean4/H3V7N5QF/Paths.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/H3V7N5QF/Paths.lean)

## Test source files

- [tests/test_axiom_citations.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_axiom_citations.py): 3 statically named test definitions.
- [tests/test_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_changes.py): 12 statically named test definitions.
- [tests/test_cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_cost.py): 5 statically named test definitions.
- [tests/test_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_evidence.py): 14 statically named test definitions.
- [tests/test_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_explore.py): 11 statically named test definitions.
- [tests/test_follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_follows.py): 5 statically named test definitions.
- [tests/test_gate.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_gate.py): 8 statically named test definitions.
- [tests/test_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_launchers.py): 1 statically named test definitions.
- [tests/test_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_leanreport.py): 7 statically named test definitions.
- [tests/test_mutation_bite.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_mutation_bite.py): 6 statically named test definitions.
- [tests/test_oewas_gates.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_oewas_gates.py): 10 statically named test definitions.
- [tests/test_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_orbits.py): 6 statically named test definitions.
- [tests/test_prose_watchlist.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_prose_watchlist.py): 18 statically named test definitions.
- [tests/test_state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_state.py): 10 statically named test definitions.

## Further source navigation

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
