# Derivation 11: eleventh

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows once a writing can collide terms it does not identify**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_eleventh)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [ninth](derivation_ninth) |
| Input seed | [prompt/eleventh/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/eleventh/seed_prompt.md) |
| Task | [prompt/eleventh/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/eleventh/prompt.md) |
| Findings paper | [paper/eleventh/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eleventh/paper.md) |
| Claim ledger | [paper/eleventh/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eleventh/claim_ledger.md) |
| Change history | [paper/eleventh/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eleventh/change_log.md) |
| Python package | `eleventh`; 12 tracked files |
| Lean package / library | `lean4` / `Eleventh`; 6 tracked Lean files |
| Test files / named definitions | 7 / 23; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/eleventh/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eleventh/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The eleventh seed is the ninth (nothing given, two relations, four kinds,
>    nothing forbidden) with one passage added: a writing of terms may give two
>    terms the same letter while they remain two terms; assertions are read from
>    the writing; if two terms are written the same and their assertions differ,
>    the writing does not determine the assertions.
> 2. **A writing is not identifying, and is not a third relation.** Under the
>    chosen reading C-W1 it is a function from a result's terms to letters, not
>    a multiplicity beside `r` and `s` — by construction, the state having no
>    place for it (D6). Identifying two terms drops a term; a writing is not a
>    change of the state at all, so it leaves both (D8, `writing_not_identify`).
> 3. **An injective writing always determines the assertions** (D3,
>    `inj_determines`, `apart_determines_twoBetween`). A writing determines
>    exactly when, in each relation, the multiplicity is constant on every
>    letter-pair rectangle.
> 4. **A collision forbids every coarser writing from determining** (D4,
>    `coarser_of_not_determines`). That is what "same writing, different
>    assertions" forbids of every coarser writing.
> 5. **A collision of one relation does not constrain the other.** Two terms
>    written the same, `xry` asserted and nothing with `s`, fails to determine
>    `r` and determines `s` (D5, `r_collision_not_s`, `no_cross_constraint`).
> 6. **The ninth's cost, reachability, jointly free results and non-product
>    count survive under C-W1** (D9–D11): the states and the changes are the
>    ninth's. Under C-W2 they do not as a *count of results*: a result is a
>    state with a writing of its terms up to the state's automorphisms, and the
>    two-term state asserting nothing is two labeled results (its two writings
>    lie in different orbits; D12). The fewest changes to a labeled result is
>    still the size (computed; the Lean `labeled_cost_is_size` only unfolds the
>    definition).

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/ninth/seed_prompt.md
+++ prompt/eleventh/seed_prompt.md
@@ -8,0 +9,2 @@
+A writing of terms may give two terms the same letter while they remain two terms. Assertions are read from the writing. If two terms are written the same and their assertions differ, the writing does not determine the assertions.
+
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | Results beyond the declared bounds | open as a listing | ninth frontier; 9:D11 | — | 9:O2 | — |
| O2 | Reading a determining colliding writing is not the identification of the collided terms | open in Lean | paper §9; Python `read_from` vs `perform` identify | — | — | a Lean identity of those two operations |
```

## Implementation and reuse

Python package dependencies found in imports: `ninth`, `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/__init__.py) | eleventh: the seed of 'prompt/eleventh/seed_prompt.md', writings that can collide. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/__main__.py) | 'python -m eleventh': regenerate the computed files of 'evidence/eleventh/'.; Names: run_ok, main |
| [changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/changes.py) | Changes of the eleventh seed: the ninth's four kinds; writing is not a change.; Names: labeled_of |
| [cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/cost.py) | The fewest changes that reach a result, under the eleventh seed.; Names: labeled_cost |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/evidence.py) | Writes 'evidence/eleventh/': every file is a pure function of the code, so it is regenerable.; Names: Plan, run_tag, compare_with_ninth, ninth_ok, write_given, perform_identify, write_writings, writings_summary, writings_ok, write_run, write_labeled, labeled_ok, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/explore.py) | Attempting every change of the eleventh seed, and the unchosen labeled reading.; Names: Exploration, explore, performed, count_shortest_sequences, writings_of, LabeledExploration, labeled_order, explore_labeled, labeled_determines |
| [follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/follows.py) | Statements about writings, and witnesses that they do not follow (eleventh seed).; Names: is_injective, determines_both, collides, collides_r_only, WritingVerdict, verdicts, writing_verdicts |
| [invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/invariants.py) | Checks that writings determine as declared, and that a collision forbids coarser writings.; Names: WritingCheck, check_writings |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/leanreport.py) | 'python -m eleventh.leanreport': build 'lean4/' and record what the eleventh library rests on.; Names: report, main |
| [reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/reach.py) | Reachability between results of the eleventh seed.; Names: labeled_reachable |
| [state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/state.py) | Two-relation states without names, and the unchosen labeled reading (eleventh seed).; Names: Labeled, labeled_start |
| [writing.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eleventh/writing.py) | Writings of a state's terms, determination, and coarser writings (eleventh seed).; Names: writings, bell, restricted_growth, permute_writing, automorphisms, writing_orbits, orbit_count_burnside, injective, determines_rel, determines, coarser_than, read_from, terms_after_writing |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/generate_eleventh.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/generate_eleventh.py)
- [code/lean_report_eleventh.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_eleventh.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/MANIFEST.sha256)
- [attempts_bound2_rounds3.jsonl](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/attempts_bound2_rounds3.jsonl)
- [given.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/given.json)
- [labeled.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/labeled.json)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/lean_axioms.txt)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/summary.json)
- [summary_bound2_rounds3.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/summary_bound2_rounds3.json)
- [summary_bound2_rounds8.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/summary_bound2_rounds8.json)
- [summary_bound3_rounds5.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/summary_bound3_rounds5.json)
- [summary_bound3_rounds6.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/summary_bound3_rounds6.json)
- [writings_bound2_rounds3.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/writings_bound2_rounds3.csv)
- [writings_bound2_rounds8.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/writings_bound2_rounds8.csv)
- [writings_bound3_rounds5.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/writings_bound3_rounds5.csv)
- [writings_bound3_rounds6.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eleventh/writings_bound3_rounds6.csv)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Eleventh.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eleventh.lean)
- [lean4/Eleventh/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eleventh/Axioms.lean)
- [lean4/Eleventh/Compare.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eleventh/Compare.lean)
- [lean4/Eleventh/Rename.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eleventh/Rename.lean)
- [lean4/Eleventh/State.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eleventh/State.lean)
- [lean4/Eleventh/Step.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eleventh/Step.lean)

## Test source files

- [tests/test_eleventh_changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eleventh_changes.py): 2 statically named test definitions.
- [tests/test_eleventh_evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eleventh_evidence.py): 10 statically named test definitions.
- [tests/test_eleventh_explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eleventh_explore.py): 2 statically named test definitions.
- [tests/test_eleventh_follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eleventh_follows.py): 1 statically named test definitions.
- [tests/test_eleventh_launchers.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eleventh_launchers.py): 1 statically named test definitions.
- [tests/test_eleventh_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eleventh_leanreport.py): 3 statically named test definitions.
- [tests/test_eleventh_writing.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eleventh_writing.py): 4 statically named test definitions.

## Further source navigation

- [research/eleventh/reading_the_seed.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/research/eleventh/reading_the_seed.md)

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
