# Python package reference: twentyfirst

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/twentyfirst/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/__init__.py)

```text
Twenty-first derivation: an obstructed change is refused.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/twentyfirst/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/__main__.py)

```text
`python -m twentyfirst`: write `evidence/twentyfirst/` or check it regenerates.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/__main__.py#L15) | main(argv: Sequence[str] \| None=None) | See implementation. |

## evidence

[code/twentyfirst/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/evidence.py)

```text
Evidence that refusal reaches the base closure.

The disagreement lists are empty on the real exploration. Each has a branch
that records a failure, driven by the tests and by the twenty-first panel of
`ci/check_mutation_bite.py`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [RefusalCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/evidence.py#L23) | outside_the_base, answer_buys_a_result, stopped_at_the_start; methods: | Disagreements with the base closure, and answers that buy a new result. |
| [answer_is_new](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/evidence.py#L31) | answer_is_new(got: State, depth: dict[State, int]) | An answer whose result the unobstructed changes have not reached. |
| [has_unobstructed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/evidence.py#L36) | has_unobstructed(state: State) | The state has a change that is not obstructed. |
| [audit](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/evidence.py#L41) | audit(bra: bool, sameness: Sameness, bound: int=3, rounds: int=12) | Compare the refusing exploration with the base exploration at the same bound.  The refusing exploration performs every change and refuses an outcome that asserts some 'xrx'; the base spreads along the changes its obstruction test lets through. A result reached by one and not the other, or at another round, is recorded. Then every base answer other than refusal is checked against the base closure. |
| [measure](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/evidence.py#L72) | measure(bra: bool, sameness: Sameness, bound: int, rounds: int) | One beginning: the check, and how many answers were looked at. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/evidence.py#L101) | write_all(out: Path, bound: int=3, rounds: int=12) | Write 'summary.json' and the manifest for the declared bound. |

## leanreport

[code/twentyfirst/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/leanreport.py)

```text
Build the twenty-first library and record the axioms of its cited theorems.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/leanreport.py#L15) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'. Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/leanreport.py#L40) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## refusal

[code/twentyfirst/refusal.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/refusal.py)

```text
An obstructed change is refused, and a refusal changes nothing.

`explore_refusing` does not use the base's obstruction test or its answers.
It performs every change and refuses the ones whose outcome asserts some
`xrx`, which is what the seed forbids. Comparing its closure with the base's
exploration (which spreads along the changes the base calls unobstructed) is
the computed form of "the reachable set is the base's".
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [refusal_result](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/refusal.py#L19) | refusal_result(state: State) | A refused change is recorded and changes nothing (given). |
| [refused](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/refusal.py#L24) | refused(outcome: State) | The outcome asserts some 'xrx', so the change that wrote it is refused. |
| [RefusingExploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/refusal.py#L30) | depth, refusals; methods: | Results reached when every obstructed change is refused. |
| [explore_refusing](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentyfirst/refusal.py#L37) | explore_refusing(start: State, bound: int, rounds: int=12) | Breadth-first, one change per round, every change attempted and performed unless refused. |
