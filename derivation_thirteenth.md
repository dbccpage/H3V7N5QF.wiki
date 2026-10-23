# Derivation 13: thirteenth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows once a coarser writing forgets which relation asserted**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_thirteenth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [ninth](derivation_ninth) |
| Input seed | [prompt/thirteenth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/thirteenth/seed_prompt.md) |
| Task | [prompt/thirteenth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/thirteenth/prompt.md) |
| Findings paper | [paper/thirteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/thirteenth/paper.md) |
| Claim ledger | [paper/thirteenth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/thirteenth/claim_ledger.md) |
| Change history | [paper/thirteenth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/thirteenth/change_log.md) |
| Python package | `thirteenth`; 12 tracked files |
| Lean package / library | `lean4` / `Thirteenth`; 6 tracked Lean files |
| Test files / named definitions | 7 / 21; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/thirteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/thirteenth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The thirteenth seed is the ninth (nothing given, two relations, four
>    kinds, nothing forbidden) with one passage added: a coarser writing of an
>    assertion forgets whether it was written with `r` or with `s`; every
>    result is recorded also in that coarser writing; two results that differ
>    only in which relation wrote their assertions may be the same coarser
>    result.
> 2. **The coarser writing is not a third relation.** Under the chosen reading
>    C-C1 it is the one-relation state whose multiplicity at each pair is the
>    sum of the `r` and `s` multiplicities (a seventh state), computed from
>    the result, not a multiplicity beside `r` and `s` (D6, `no_third_rel`,
>    `coarse_not_assertion`).
> 3. **The coarser writing determines the finer one exactly when nothing is
>    asserted** (D3, `determines_of_nothing`, `not_determines_twoBetween`).
>    The splits of a sum `N` are the pairs `(A, B)` with `A + B = N`; that
>    pair is unique iff `N` is zero. Within 3 terms and 6 rounds, 4 results
>    determine (the empty-assertion states on 0–3 terms) and 514 do not.
> 4. **Two finer results that differ only in which relation wrote the
>    assertion may be the same coarser result.** `0 r 1` and `0 s 1` are
>    different finer results and the same coarser result (D5, `coarse_extra`,
>    `r_and_s_same_coarse`). Adding in `r` and adding in `s` land on the same
>    coarser writing (D4, `coarse_addAssertion_r_s`).
> 5. **A coarser collision on one pair does not constrain another.** The two
>    splits of `0-1` agree on the loop `(0, 0)` (D5, `no_cross_constraint`).
> 6. **The ninth's cost, reachability, jointly free results and non-product
>    count survive under C-C1** (D9–D11): the states and the changes are the
>    ninth's. The size of the coarser writing equals the size of the finer
>    state (`size_coarse`), and the coarser writing has a term exactly when
>    the finer state has one (`coarse_has_term`), so cost and reachability
>    *descend*. Under C-C2 they do not as a *count of results*: at 2 terms
>    and 5 rounds the ninth has 101 results and the coarser writing has 25
>    (the seventh's count); `0 r 1` and `0 s 1` collapse (D12, `coarse_extra`).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/ninth/seed_prompt.md
+++ prompt/thirteenth/seed_prompt.md
@@ -8,0 +9,2 @@
+A coarser writing of an assertion forgets whether it was written with `r` or with `s`. For every result, record also its coarser writing. Two results that differ only in which relation wrote their assertions may be the same coarser result.
+
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | Results beyond the declared bounds | open as a listing | ninth frontier; 9:D11; seventh two-term form for C-C2 | — | 9:O2 | — |
| O2 | Number of finer preimages up to rewriting of terms | open in Lean | paper §9; Python `splits` in a fixed writing | — | — | a Lean enumeration of preimages up to rewriting |
```

## Implementation and reuse

Python package dependencies found in imports: `fourth`, `ninth`, `seventh`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/__init__.py) | thirteenth: the seed of 'prompt/thirteenth/seed_prompt.md', coarser writings. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/__main__.py) | 'python -m thirteenth': regenerate the computed files of 'evidence/thirteenth/'.; Names: run_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/changes.py) | Changes of the thirteenth seed: the ninth's four kinds, each result with a coarser writing.; Names: coarse_of_outcome |
| [coarse.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/coarse.py) | Coarser writings of the thirteenth seed.; Names: coarse, coarse_key, determines, same_coarser, splits, add_r_or_s_same_coarser, swap_keeps_coarse |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/cost.py) | The fewest changes that reach a result, under the thirteenth seed.; Names: coarse_cost |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py) | Writes 'evidence/thirteenth/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, compare_with_ninth, ninth_ok, write_given, write_coarses, coarses_summary, coarses_ok, write_run, write_coarse, coarse_ok, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py) | Attempting every change of the thirteenth seed, recording coarser writings.; Names: Attempt, attempt, Exploration, explore, performed, count_shortest_sequences, CoarseExploration, coarse_order, explore_coarse, coarse_performed |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/follows.py) | Statements about coarser writings, and witnesses that they do not follow.; Names: determines_finer, unique_split, swap_same_coarse, both_relations, CoarseVerdict, verdicts, coarse_verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/invariants.py) | Checks that coarser writings behave as declared.; Names: CoarseCheck, check_coarses |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/leanreport.py) | 'python -m thirteenth.leanreport': build 'lean4/' and record what the thirteenth library rests on.; Names: report, main |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/reach.py) | Reachability between results of the thirteenth seed.; Names: coarse_reachable |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/state.py) | Two-relation states without names, and the unchosen coarser reading (thirteenth seed). |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_thirteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate_thirteenth.py)
- [code/lean_report_thirteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_thirteenth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/MANIFEST.sha256)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/attempts_bound2_rounds3.jsonl)
- [coarse.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/coarse.json)
- [coarses_bound2_rounds3.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/coarses_bound2_rounds3.csv)
- [coarses_bound2_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/coarses_bound2_rounds8.csv)
- [coarses_bound3_rounds5.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/coarses_bound3_rounds5.csv)
- [coarses_bound3_rounds6.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/coarses_bound3_rounds6.csv)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/given.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/lean_axioms.txt)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/summary.json)
- [summary_bound2_rounds3.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/summary_bound2_rounds3.json)
- [summary_bound2_rounds8.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/summary_bound2_rounds8.json)
- [summary_bound3_rounds5.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/summary_bound3_rounds5.json)
- [summary_bound3_rounds6.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/thirteenth/summary_bound3_rounds6.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Thirteenth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Thirteenth.lean)
- [lean4/Thirteenth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Thirteenth/Axioms.lean)
- [lean4/Thirteenth/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Thirteenth/Compare.lean)
- [lean4/Thirteenth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Thirteenth/Rename.lean)
- [lean4/Thirteenth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Thirteenth/State.lean)
- [lean4/Thirteenth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Thirteenth/Step.lean)

## Test source files

- [tests/test_thirteenth_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_thirteenth_changes.py): 2 statically named test definitions.
- [tests/test_thirteenth_coarse.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_thirteenth_coarse.py): 2 statically named test definitions.
- [tests/test_thirteenth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_thirteenth_evidence.py): 9 statically named test definitions.
- [tests/test_thirteenth_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_thirteenth_explore.py): 2 statically named test definitions.
- [tests/test_thirteenth_follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_thirteenth_follows.py): 2 statically named test definitions.
- [tests/test_thirteenth_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_thirteenth_launchers.py): 1 statically named test definitions.
- [tests/test_thirteenth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_thirteenth_leanreport.py): 3 statically named test definitions.

## Further source navigation

- [research/thirteenth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/thirteenth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
