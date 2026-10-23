# Derivation 18: eighteenth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

Paper title: **What follows when a different writing is a different result**.

[All derivations](derivation_index) | [Seed lineage](seed_lineage) | [Python reference](python_eighteenth)

## Source and scope

This reference describes a published source record, not a newly executed derivation or independent endorsement of every paper claim. Its choices, source statuses, alternative readings, bounds, and OPEN rows remain those of its own paper and ledger.

| Item | Snapshot source |
| --- | --- |
| Seed parent | [first](derivation_first) |
| Input seed | [prompt/eighteenth/seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/eighteenth/seed_prompt.md) |
| Task | [prompt/eighteenth/prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/prompt/eighteenth/prompt.md) |
| Findings paper | [paper/eighteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eighteenth/paper.md) |
| Claim ledger | [paper/eighteenth/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eighteenth/claim_ledger.md) |
| Change history | [paper/eighteenth/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eighteenth/change_log.md) |
| Python package | `eighteenth`; 6 tracked files |
| Lean package / library | `lean4` / `Eighteenth`; 3 tracked Lean files |
| Test files / named definitions | 2 / 12; static, not an execution count |

The seed parent is not the same concept as a Python import dependency or Lean package import. Reusing a parent result requires this derivation's explicit re-check; a filename or import does not discharge that obligation.

## Source-provided findings

Excerpt from [paper/eighteenth/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/paper/eighteenth/paper.md). The full section carries additional hypotheses, qualifications, and evidence links.

> 1. The seed is the base seed with one sentence reworded. Two results that
>    differ only in how their terms are written are different results.
> 2. The chosen sameness is equality of the written state: the same terms, the
>    same assertions, and, when the reading keeps them, the same terms carrying
>    `a` and `b`. The base's least writing is not applied.
> 3. Inside a bound of 3 terms, the changes reach 137 written results when the
>    names are kept, and 69 when they are not. The base, which still takes the
>    least writing, reaches 109 and 20 of those classes. 28 named classes and
>    15 nameless classes are reached in two writings.
> 4. The round of a named result is still the base's count of changes for that
>    writing. That count is a lower bound on every sequence, inside the bound
>    or not, so no detour through a fourth term reaches a named writing sooner.
>    Without the names, that count is the least over writings, and the
>    writing the changes reach is longer on 32 results from `arb` and on 29
>    from the beginning that also asserts `bra`, by at most 2 and 4 changes.
>    It is never shorter (`rounds_below_the_base_cost` is empty on all four
>    runs).
> 5. Swapping the two terms of what is given is a different state. The base's
>    reading that forgets the names calls the two nameless forms one result.
>    Lean proves the written states differ. The base does not formalise that
>    reading (`lean4/H3V7N5QF/Paths.lean`).
> 6. The changes do not terminate: adding a term is never obstructed. Inside
>    the bound they do: the last new result is round 10 without `bra` and with
>    the names, round 11 with `bra` and the names, and round 7 without the
>    names. The frontier is the attempts that would add a fourth term.
> 7. An unbounded supply of letters, with every injection a result whether or
>    not a change produces it, is not eliminated. On that reading the count is
>    infinite for every state that has a term. The changes themselves assign
>    the next index, so that reading is not the one the exploration runs.

## Exact seed edit relative to the declared parent

This is a source-text comparison, not a proof that every inherited theorem survives. Both seeds are read-only.

```diff
--- prompt/seed_prompt.md
+++ prompt/eighteenth/seed_prompt.md
@@ -16 +16 @@
-Attempt every change, fewest additions first. For every result, record how many terms and assertions it adds to what is given. Two results that differ only in how their terms are written are the same result.
+Attempt every change, fewest additions first. For every result, record how many terms and assertions it adds to what is given. Two results that differ only in how their terms are written are different results.
```

## Explicitly open or formally limited ledger rows

These are attributed source rows selected by their OPEN/formal-limitation wording, not an exhaustive semantic audit. An O-prefixed item need not still be open; read its status.

```text
| O1 | A closed form for 137 and 69 | open | K1, K2 | — | — | a formula checked against the runs |
| O2 | Without the names: a return from four terms cannot be shorter than the recorded round. (With the names: closed by D3.) | open | section 6 | — | — | a proof, or a shorter witness |
```

## Implementation and reuse

Python package dependencies found in imports: `xry`. This is syntactic dependency information, not a semantic bridge.

| Module | Source description and public top-level names |
| --- | --- |
| [**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/__init__.py) | Eighteenth derivation: a different writing is a different result. |
| [**main**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/__main__.py) | 'python -m eighteenth': write 'evidence/eighteenth/' or check it regenerates.; Names: main |
| [evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/evidence.py) | Evidence that a different writing is a different result.; Names: WritingCheck, base_count, audit, letter_supply_grows, write_all |
| [explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/explore.py) | Exploration that does not rewrite a result into another writing.; Names: WrittenAttempt, WrittenExploration, explore_written, answer_other_writing |
| [leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/leanreport.py) | Build the eighteenth library and record the axioms of its cited theorems.; Names: report, main |
| [writing.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/writing.py) | Sameness when a writing is part of the result.; Names: same_written, orbit, orbit_size, aut_size, orbit_splits_factorial, letter_supply |

## Entry points and evidence

Generation/report programs can write evidence or invoke Lean. Inspect the source argument parser and contract before running one. `--check` evidence regeneration is not a fresh Lean build. No entry point was run merely by indexing it.

- [code/lean_report_eighteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/lean_report_eighteenth.py)
- [code/run_eighteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/run_eighteenth.py)

### Tracked evidence

- [MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighteenth/MANIFEST.sha256)
- [lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighteenth/lean_axioms.txt)
- [summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/evidence/eighteenth/summary.json)

## Lean files

The local report writer determines the actual printed-name and axiom population. This list is not a new theorem census.

- [lean4/Eighteenth.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighteenth.lean)
- [lean4/Eighteenth/Axioms.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighteenth/Axioms.lean)
- [lean4/Eighteenth/Writing.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/Eighteenth/Writing.lean)

## Test source files

- [tests/test_eighteenth.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighteenth.py): 9 statically named test definitions.
- [tests/test_eighteenth_leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/tests/test_eighteenth_leanreport.py): 3 statically named test definitions.

## Further source navigation

Related: [Evidence and provenance](evidence_and_provenance), [Lean verification](lean_verification), [Open obligations](limitations_and_open_obligations).
