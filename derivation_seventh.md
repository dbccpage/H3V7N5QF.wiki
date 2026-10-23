# Derivation 7: seventh

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows from nothing: counted assertions, four kinds of change, and an empty beginning**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_seventh)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [sixth](derivation_sixth) |
| Input seed | [prompt/seventh/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/seventh/seed_prompt.md) |
| Task | [prompt/seventh/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/seventh/prompt.md) |
| Findings paper | [paper/seventh/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/seventh/paper.md) |
| Claim ledger | [paper/seventh/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/seventh/claim_ledger.md) |
| Change history | [paper/seventh/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/seventh/change_log.md) |
| Python package | `seventh`; 12 tracked files |
| Lean package / library | `lean4` / `Seventh`; 8 tracked Lean files |
| Test files / named definitions | 9 / 42; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/seventh/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/seventh/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The seventh seed is the sixth (counted assertions, four kinds of change,
>    nothing forbidden) with the given replaced by "nothing is given: to begin
>    with there are no terms and nothing is asserted" (given, §1). There is no
>    `a`, no `b`, no `bra` to be unsure of, and one beginning: the empty state.
>    With no names the two readings of sameness of the earlier derivations
>    coincide (D12), so there is one reading too.
> 2. **The first change can only add a term** (D1, `first_change_adds_term`), and
>    **a term, once there, stays**: every change on a state with a term leaves a
>    state with a term (D2). So the empty state is a result (round 0) that is
>    never returned to — the seventh's one irreversible change, in place of the
>    sixth's merge of the two names, which has no object.
> 3. **The results are every well-formed state, the empty one included** (D5).
>    The sixth's results are exactly the results with at least one term: with
>    their names forgotten, and once the seventh's results are named — computed
>    again on every run (`same_results_as_sixth_derivation_any_rewriting`).
> 4. **The cost is the size.** Every change moves the size (terms plus the sum
>    of the multiplicities) by exactly one, and additions alone reach every
>    well-formed state from the empty one, so the fewest changes to a result is
>    its size, every shortest sequence is additions only, and the round of a
>    result is its size (D4). Nothing is destroyed because nothing is given to
>    destroy: the sixth's cost, measured from `arb`, does not survive (the
>    one-term state costs one change here and two there, D13); what survives is
>    the size difference with `size(given) = 0`.
> 5. **Reachability: a term decides.** A result reaches another exactly when the
>    other has a term or the first is empty (D8): mutual among the results with
>    a term, one-way out of the empty state, any two results comparable, a
>    two-change cycle at every result but the empty one (D9). The sixth's names
>    criterion, through the naming map, says "always" on states with a term and
>    survives there; the empty-state clause is new.
> 6. **Nothing about the asserting is forced from nothing.** Every well-formed
>    state is a result, so of the eighteen statements tested none holds in every
>    result — the sixth's "at least one term" fails at round 0 (D14, N1). What
>    is forced is the first change, the cost of every result, the one-way exit
>    from the empty state, and the number of changes of a result,
>    `C(n, 2) + d + 1 + n²` (D3).
> 7. With at most two terms the results of round `r` are
>    `[r = 0] + [r ≥ 1] + [r ≥ 2] · (C(r+1, 3) + [r even] · r/2) / 2` — cubic
>    (D11), so the seed's 100 rounds with two terms would hold about two
>    million results and 40 are run, the closed form being proved for every
>    round. Within the bounds the exploration is complete, certified by the
>    sixth's independent count with the empty state added (D10). Everything
>    claimed as derived is in Lean, the every-writing statements included
>    (target 5 of the plan closed on the single attempt); proved in the paper
>    and checked by computation only: the within-bound completeness (D10), the
>    two-term closed form (D11), and the coincidence of the two readings of
>    sameness (D12).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/sixth/seed_prompt.md
+++ prompt/seventh/seed_prompt.md
@@ -5,5 +5 @@
-Given:
-
-- `arb` is asserted with multiplicity one.
-
-Whether `bra` is asserted is not given.
+Nothing is given: to begin with there are no terms and nothing is asserted.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | A closed form for the number of shortest sequences reaching a result with two or more terms | open: computed per result within the bound (K7), exact there (D10); one for one-term results (D11) | `results_*.csv` | — | 6:O5 restated from the empty beginning | a formula agreeing with every computed count |
| O2 | Results beyond the declared bounds, listed | open: the frontier exported (both parts); the census counts at 6 terms; the two-term rounds in closed form (D11) | `frontier_*.csv`, `summary.json` | — | 6:O3 | a larger run |
| O3 | Lean statements of D10's completeness, D11's closed form, D12 and D15 | open: proved in the paper, checked by computation | paper §4; `summary.json` | — | 6:O7 | the Lean proofs |
```

## Implementation and reuse

Python package dependencies found in imports: `fifth`, `fourth`, `sixth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/__init__.py) | seventh: the seed of 'prompt/seventh/seed_prompt.md', four kinds of change from nothing. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/__main__.py) | 'python -m seventh': regenerate the computed files of 'evidence/seventh/'.; Names: run_ok, reach_ok, census_ok, shared_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/changes.py) | Changes of the seventh seed: the sixth's four kinds, from a state that may be empty.; Names: is_addition, first_changes, attempt_counts |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/cost.py) | The fewest changes that reach a result, in closed form, under the seventh seed.; Names: cost, cost_sixth, raises_by_one |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/evidence.py) | Writes 'evidence/seventh/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, attempt_record, write_given, result_rows, added_rows, frontier_rows, ChangeCheck, check_changes, one_term_sequences, compare_with_sixth, sixth_ok, write_run, write_census, write_log, write_reach, write_counts, count_results_no_xrx, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/explore.py) | Attempting every change of the seventh seed from the empty state, round by round.; Names: order, Attempt, Exit, Exploration, attempt, explore, performed, count_shortest_sequences, sequences_exact |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/follows.py) | Statements about a counted state, and witnesses that they do not follow (seventh seed).; Names: nothing_at_all, Verdict, verdict, verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/invariants.py) | What a change of the seventh seed keeps, and what it does not keep.; Names: size_moves_by_one, term_stays, lowered |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/leanreport.py) | 'python -m seventh.leanreport': build 'lean4/' and record what the seventh library rests on.; Names: report, main |
| [orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/orbits.py) | Counting the results of the seventh seed without listing them.; Names: count_results, layer_counts, counts_within, two_term_count, two_term_round_count |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/reach.py) | Reachability between results under the seventh seed: a term decides.; Names: reachable, mutual, reachable_by_search, reach_graph, reachable_in_graph |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventh/state.py) | Counted states without names, and the empty beginning (seventh seed).; Names: empty, has_term, added, written, forget_names, name_terms |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_seventh.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate_seventh.py)
- [code/lean_report_seventh.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_seventh.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/MANIFEST.sha256)
- [added_bound2_rounds40.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/added_bound2_rounds40.csv)
- [added_bound3_rounds14.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/added_bound3_rounds14.csv)
- [added_bound5_rounds11.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/added_bound5_rounds11.csv)
- [attempts_bound2_rounds4.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/attempts_bound2_rounds4.jsonl)
- [counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/counts.csv)
- [follows_bound2_rounds40.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/follows_bound2_rounds40.csv)
- [follows_bound3_rounds14.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/follows_bound3_rounds14.csv)
- [follows_bound5_rounds11.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/follows_bound5_rounds11.csv)
- [frontier_bound2_rounds40.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/frontier_bound2_rounds40.csv)
- [frontier_bound3_rounds14.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/frontier_bound3_rounds14.csv)
- [frontier_bound5_rounds11.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/frontier_bound5_rounds11.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/lean_axioms.txt)
- [reach_bound3_rounds6.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/reach_bound3_rounds6.csv)
- [results_bound2_rounds40.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/results_bound2_rounds40.csv)
- [results_bound3_rounds14.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/results_bound3_rounds14.csv)
- [results_bound5_rounds11.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/results_bound5_rounds11.csv)
- [rounds_bound2_rounds40.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/rounds_bound2_rounds40.csv)
- [rounds_bound3_rounds14.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/rounds_bound3_rounds14.csv)
- [rounds_bound5_rounds11.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/rounds_bound5_rounds11.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventh/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Seventh.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventh.lean)
- [lean4/Seventh/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventh/Axioms.lean)
- [lean4/Seventh/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventh/Compare.lean)
- [lean4/Seventh/Cost.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventh/Cost.lean)
- [lean4/Seventh/Reach.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventh/Reach.lean)
- [lean4/Seventh/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventh/Rename.lean)
- [lean4/Seventh/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventh/State.lean)
- [lean4/Seventh/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventh/Step.lean)

## Test source files

- [tests/test_seventh_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventh_changes.py): 3 statically named test definitions.
- [tests/test_seventh_cost_reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventh_cost_reach.py): 4 statically named test definitions.
- [tests/test_seventh_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventh_evidence.py): 16 statically named test definitions.
- [tests/test_seventh_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventh_explore.py): 6 statically named test definitions.
- [tests/test_seventh_follows_invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventh_follows_invariants.py): 2 statically named test definitions.
- [tests/test_seventh_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventh_launchers.py): 1 statically named test definitions.
- [tests/test_seventh_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventh_leanreport.py): 3 statically named test definitions.
- [tests/test_seventh_orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventh_orbits.py): 3 statically named test definitions.
- [tests/test_seventh_state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventh_state.py): 4 statically named test definitions.

## Further source navigation

- [research/seventh/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/seventh/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
