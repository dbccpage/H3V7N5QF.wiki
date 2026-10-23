# Derivation 17: seventeenth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows when `xrx` is not forbidden, and is still obstructed**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_seventeenth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [first](derivation_first) |
| Input seed | [prompt/seventeenth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/seventeenth/seed_prompt.md) |
| Task | [prompt/seventeenth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/seventeenth/prompt.md) |
| Findings paper | [paper/seventeenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/seventeenth/paper.md) |
| Claim ledger | [paper/seventeenth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/seventeenth/claim_ledger.md) |
| Change history | [paper/seventeenth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/seventeenth/change_log.md) |
| Python package | `seventeenth`; 6 tracked files |
| Lean package / library | `lean4` / `Seventeenth`; 8 tracked Lean files |
| Test files / named definitions | 3 / 19; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/seventeenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/seventeenth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The seed is the base seed with one sentence struck: "For no term `x` may
>    `xrx` be asserted." The obstruction paragraph is unchanged. A change that
>    makes some `xrx` asserted is still obstructed and must still be answered.
> 2. "Makes some `xrx`" has two readings, both kept. **M1** (chosen; the base's
>    obstruction): the assertions that would become some `xrx`. **M2**
>    (unchosen): the outcome asserts some `xrx`, whether or not the change just
>    made it. On a loop-free state they name the same changes (derived). On a
>    state that already asserts `ara`, identifying two other terms with nothing
>    between them is obstructed under M2 and not under M1 (derived).
> 3. What is done with an obstructed change has two readings, both kept.
>    **A-replace** does not enter it (the base). **A-perform** enters it, and
>    the outcome is a result. Refusal still changes nothing, under both.
> 4. Under A-replace, from either beginning, every result asserts no `xrx`
>    (derived, and computed on the bound). The obstruction rule together with
>    "do not enter an obstructed change" reconstructs the struck sentence for
>    the results. The base's results, rounds and cost survive on that set,
>    through the embedding.
> 5. Under A-perform the predicate `has_xrx` is true of a reached result.
>    Adding `ara` to what is given, and identifying `a` with `b` while `arb`
>    is asserted, are each one change, and each outcome asserts `ara`. The
>    struck sentence is not redundant under this reading. The base cost of the
>    one-term outcome is 3 without `bra` and 4 with `bra`; the length is 1, so
>    the base cost is not a lower bound (derived).
> 6. Remove-then-identify and identify-then-remove end at the same state
>    (the base's theorem, re-checked). Only the second path has an `xrx` in
>    between, and under A-perform that intermediate is a result.
> 7. The process does not terminate: adding a term is never obstructed under
>    M1 and produces a new state, so every round has a new result if no bound
>    is imposed (derived, written). Declared bound: 3 terms and 6 rounds, both
>    beginnings, both readings of sameness. The frontier exports both cuts:
>    every attempt whose outcome has more than 3 terms, and every result first
>    reached in round 6, whose changes the round bound left unattempted. The
>    round bound binds: every A-perform run, and A-replace with names kept,
>    still found new results in round 6 (computed, `unexpanded_by_run`).
>    Within the declared bound A-replace is certified by listing every
>    loop-free state whose base cost is at most 6. A-perform is the
>    breadth-first closure; there is no separate count of every state that
>    asserts `xrx` (the count is partial, O4).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/seed_prompt.md
+++ prompt/seventeenth/seed_prompt.md
@@ -8 +7,0 @@
-- For no term `x` may `xrx` be asserted.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| D9 | For an injective rewriting, a `Step17` becomes a `Step17` of the same kind, and so do `Reach17` and `ReachAll`; loop-freeness is carried | derived | Lean `Step17.rename`, `Reach17.rename`, `ReachAll.rename`, `loopFree_rename` | std | the base's open rewriting step, for these steps | an injective rewriting that does not carry one of the four kinds |
| O2 | A closed form for the fewest A-perform changes | open | D6 refutes the base formula; no replacement | — | — | a proved formula, checked against the rounds |
| O3 | A path that leaves the term bound cannot be shorter than the recorded A-perform round | open | paper §6 | — | — | a proof, or a witness path |
| O4 | The A-perform closure equals the well-formed states inside the bound | open | no listing; K2 is the frontier instead | — | the base orbit count counts loop-free states only | a count that matches the closure |
| O5 | The base cost at a writing other than `a = 0`, `b ∈ {0, 1}` | open | D9 carries the steps; D5 does not claim the other writings | — | 1: the same open rewriting of the cost | a Lean theorem without that hypothesis |
```

## Implementation and reuse

Python package dependencies found in imports: `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/__init__.py) | seventeenth: the base seed with the ban on 'xrx' struck. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/__main__.py) | 'python -m seventeenth': regenerate 'evidence/seventeenth/'.; Names: main |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/evidence.py) | Checks and the regenerable files of 'evidence/seventeenth/'.; Names: LoopCheck, disagreements, check_bounds, passes, result_rows, Plan, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py) | The two explorations: do not enter an obstructed change, or perform it.; Names: StepRecord, Closure, closure, closure_unobstructed, closure_perform, loopfree_states, by_cost, identified, added_loop, with_loop, with_other_loop, loopy_witness |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/leanreport.py) | 'python -m seventeenth.leanreport': build 'lean4/' and record what the seventeenth library rests on.; Names: report, main |
| [loop.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/loop.py) | Whether a state asserts some 'xrx', and the two readings of "makes".; Names: has_xrx, obstructed_m1, outcome_has_xrx, readings_agree |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/lean_report_seventeenth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_seventeenth.py)
- [code/run_seventeenth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/run_seventeenth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventeenth/MANIFEST.sha256)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventeenth/attempts_bound2_rounds3.jsonl)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventeenth/lean_axioms.txt)
- [results_bound3_rounds6.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventeenth/results_bound3_rounds6.csv)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/seventeenth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Seventeenth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventeenth.lean)
- [lean4/Seventeenth/Answers.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventeenth/Answers.lean)
- [lean4/Seventeenth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventeenth/Axioms.lean)
- [lean4/Seventeenth/Embed.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventeenth/Embed.lean)
- [lean4/Seventeenth/Perform.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventeenth/Perform.lean)
- [lean4/Seventeenth/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventeenth/Rename.lean)
- [lean4/Seventeenth/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventeenth/State.lean)
- [lean4/Seventeenth/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Seventeenth/Step.lean)

## Test source files

- [tests/test_seventeenth_core.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventeenth_core.py): 10 statically named test definitions.
- [tests/test_seventeenth_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventeenth_evidence.py): 5 statically named test definitions.
- [tests/test_seventeenth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_seventeenth_leanreport.py): 4 statically named test definitions.

## Further source navigation

- [research/seventeenth/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/seventeenth/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
