# Python package reference: twentieth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/twentieth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/__init__.py)

```text
Twentieth derivation: attempt fewest total changes first.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/twentieth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/__main__.py)

```text
`python -m twentieth`: write `evidence/twentieth/` or check it regenerates.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/__main__.py#L15) | main(argv: Sequence[str] \| None=None) | See implementation. |

## evidence

[code/twentieth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/evidence.py)

```text
Evidence that the round is the number of changes.

The disagreement lists are empty on the real exploration. Each has a branch
that records a failure, driven by the tests and by the twentieth panel of
`ci/check_mutation_bite.py`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [OrderCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/evidence.py#L25) | layer_mismatch, frontier_mismatch, additions_track_rounds, differs_from_base, o2_closure_differs; methods: | Disagreements between listings, and a missing witness that the rankings differ. |
| [audit](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/evidence.py#L35) | audit(bra: bool, bound: int=3, rounds: int=12, sameness: Sameness=Sameness.ANCHORED) | Compare an additions-first listing with a changes-first listing, and with the base. |
| [witness](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/evidence.py#L61) | witness(depth: dict[State, int]) | See implementation. |
| [capped](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/evidence.py#L76) | capped(bra: bool, bound: int=3, rounds: int=12) | Unchosen reading, stopped before its closure is finished.  The plan's cap expands as many results as O1 has reached by round 2. O1 itself needs fewer expansions to reach them (only the results of rounds 0 and 1 are expanded), so O2 at that cap has also spent more expansions. The matched comparison gives O2 the expansions O1 uses. |
| [measure](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/evidence.py#L104) | measure(bra: bool, sameness: Sameness, bound: int, rounds: int) | One beginning under the chosen reading. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/evidence.py#L125) | write_all(out: Path, bound: int=3, rounds: int=12) | Write 'summary.json' and the manifest for the declared bound. |

## leanreport

[code/twentieth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/leanreport.py)

```text
Build the twentieth library and record the axioms of its cited theorems.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/leanreport.py#L15) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'. Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/leanreport.py#L40) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## order

[code/twentieth/order.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/order.py)

```text
The round is the number of changes, not the number of additions.

Every performed change counts one, so the set of results first reached at
each round does not depend on the order of attempts inside a round. The
base already explores that way. "Fewest additions first" only lists the
changes inside a result. Additions (terms and assertions added to what is
given) are a different ranking.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [frontiers](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/order.py#L48) | frontiers(depth: dict[State, int], bound: int) | Results at the term bound: adding a term would leave it. |
| [rankings_differ](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/order.py#L53) | rankings_differ(depth: dict[State, int]) | Two results where fewer additions is the later round, if there are any. |
| [additions_priority](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/order.py#L98) | additions_priority(start: State, bound: int, expansions: int) | Expand reached results fewest additions first, for 'expansions' expansions.  Unchosen reading of the base sentence: the additions rank the results globally, instead of listing the attempts inside one round. |
| [changes_priority](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twentieth/order.py#L107) | changes_priority(start: State, bound: int, expansions: int) | The chosen reading with the same cap: expand reached results round by round. |
