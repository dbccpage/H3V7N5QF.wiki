# Python package reference: eighteenth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/eighteenth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/__init__.py)

```text
Eighteenth derivation: a different writing is a different result.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/eighteenth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/__main__.py)

```text
`python -m eighteenth`: write `evidence/eighteenth/` or check it regenerates.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/__main__.py#L15) | main(argv: Sequence[str] \| None=None) | See implementation. |

## evidence

[code/eighteenth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/evidence.py)

```text
Evidence that a different writing is a different result.

The disagreement lists are empty on the real exploration. Each has a branch
that records a failure, driven by the tests and by the eighteenth panel of
`ci/check_mutation_bite.py`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [WritingCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/evidence.py#L30) | writings_called_the_same, orbit_formula_fails, rounds_below_the_base_cost; methods: | Disagreements. Empty when distinct writings stay distinct, 'n!' splits, and no writing is reached in fewer changes than the base's count. |
| [base_count](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/evidence.py#L39) | base_count(state: State, bra: bool) | The base's fewest changes. It reads the size and the destroyed givens, so it is the same for every writing of a state. |
| [audit](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/evidence.py#L45) | audit(depth: dict[State, int], bra: bool, left: State, right: State) | Check a written exploration from the beginning 'bra'.  'same_written' is compared with the written key of each state (an independent serialisation), over every pair of reached states and the two writings 'left', 'right'. The round of each reached writing is compared with the base's count, which is a lower bound on every sequence. |
| [letter_supply_grows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/evidence.py#L70) | letter_supply_grows(n: int, aut: int, span: int=12) | Every further letter raises the number of writings ('n' at least one). |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/evidence.py#L111) | write_all(out: Path, bound: int=3, rounds: int=12) | Write 'summary.json' and the manifest for the declared bound. |

## explore

[code/eighteenth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/explore.py)

```text
Exploration that does not rewrite a result into another writing.

The changes are the base's. The outcome of an unobstructed change is kept
as `perform` writes it. `canonical` is not applied.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [WrittenAttempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/explore.py#L17) | state, change, obstructed, outcome, beyond; methods: | One attempted change and the writing it reaches, if it is performed. |
| [WrittenExploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/explore.py#L28) | start, bound, rounds, depth, new_per_round, frontier, log; methods: | Results reached as written, and the attempts that leave the term bound. |
| [explore_written](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/explore.py#L40) | explore_written(start: State, bound: int, rounds: int=100, keep_log: bool=False) | Reachable legal states as written, with at most 'bound' terms. |
| [answer_other_writing](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/explore.py#L79) | answer_other_writing(expl: WrittenExploration) | Answers whose written result the unobstructed changes have not reached. |

## leanreport

[code/eighteenth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/leanreport.py)

```text
Build the eighteenth library and record the axioms of its cited theorems.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/leanreport.py#L15) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'. Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/leanreport.py#L40) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## writing

[code/eighteenth/writing.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/writing.py)

```text
Sameness when a writing is part of the result.

The base says two results that differ only in how their terms are written
are the same result (`xry.state.same`, via `canonical`). This seed says they
are different results. Equality of the written state is the finest relation
that still identifies two results.

A rewriting is still computed, so the base's collapse can be counted: the
writings of one state are the states a permutation of its terms produces.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [same_written](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/writing.py#L20) | same_written(left: State, right: State) | The eighteenth sameness: the same terms, assertions and names, as written. |
| [orbit](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/writing.py#L25) | orbit(state: State) | Every writing of 'state' obtained by permuting its terms. |
| [orbit_size](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/writing.py#L30) | orbit_size(state: State) | How many distinct writings a permutation of the terms produces. |
| [aut_size](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/writing.py#L35) | aut_size(state: State) | How many permutations of the terms leave 'state' as written. |
| [orbit_splits_factorial](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/writing.py#L40) | orbit_splits_factorial(state: State) | 'n!' is the number of writings times the permutations that fix the state. |
| [letter_supply](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighteenth/writing.py#L45) | letter_supply(n: int, aut: int, letters: int) | Writings of 'n' terms by 'letters' distinct letters, up to the permutations that fix a state.  'aut' of those permutations leave the state as written, so they are not further writings. An infinite letter supply is not a value of 'letters'. |
