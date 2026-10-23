# Python package reference: nineteenth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/nineteenth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/__init__.py)

```text
Nineteenth derivation: identification rewrites one chosen assertion.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/nineteenth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/__main__.py)

```text
`python -m nineteenth`: write `evidence/nineteenth/` or check it regenerates.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/__main__.py#L15) | main(argv: Sequence[str] \| None=None) | See implementation. |

## changes

[code/nineteenth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/changes.py)

```text
Identification rewrites one chosen assertion and leaves the terms in place.

Chosen: the two terms, the asserted pair that is rewritten, and which of the
two terms is written in that pair. A pair that does not mention either term
is not a choice. If the pair is unchanged, it is not a change. The other
three kinds are the base's.

Unchosen, kept: only a pair in which the two terms already both occur. Every
such rewrite is a loop, so every such change is obstructed.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Partial](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/changes.py#L21) | u, v, pair, survivor; methods: written | Rewrite one asserted pair, writing 'survivor' for both identified terms. |
| [rewrite_pair](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/changes.py#L45) | rewrite_pair(pair: Pair, u: int, v: int, survivor: int) | Write 'survivor' in place of 'u' and of 'v' in this one pair. |
| [perform_partial](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/changes.py#L54) | perform_partial(state: State, partial: Partial) | The outcome of one partial identification. The terms stay. |
| [partials](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/changes.py#L62) | partials(state: State, cooccur_only: bool=False) | Every partial identification on 'state'. |
| [other_changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/changes.py#L80) | other_changes(state: State) | The base changes other than a global identification. |
| [between_the_two](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/changes.py#L85) | between_the_two(partial: Partial) | The chosen assertion already names both terms. |
| [obstructed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/changes.py#L90) | obstructed(state: State, partial: Partial) | Does this partial identification write some 'xrx'? |

## evidence

[code/nineteenth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/evidence.py)

```text
Evidence that a partial identification does not erase a term.

The disagreement lists are empty on the real exploration. Each has a branch
that records a failure, driven by the tests.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [PartialCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/evidence.py#L23) | sets_differ, extra_beyond_base, term_dropped, cooccur_performed, obstruction_not_between, removal_answer_outside; methods: | Disagreements. Empty when the two readings and the base agree as stated. |
| [audit](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/evidence.py#L38) | audit(bra: bool, sameness: Sameness, bound: int=3, rounds: int=12) | Compare the two readings of "one chosen assertion" with the base closure. |
| [measure](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/evidence.py#L63) | measure(bra: bool, sameness: Sameness, bound: int, rounds: int) | One beginning: the check, and the counts the paper cites. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/evidence.py#L102) | write_all(out: Path, bound: int=3, rounds: int=12) | Write 'summary.json' and the manifest for the declared bound. |

## explore

[code/nineteenth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/explore.py)

```text
Reachable states when identification rewrites one assertion.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [PartialExploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/explore.py#L15) | start, bound, depth, new_per_round, obstructed_partials, performed_partials, min_terms, frontier, log; methods: | Results up to the base sameness, and how many partial steps were obstructed. |
| [explore_partial](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/explore.py#L29) | explore_partial(start: State, bound: int, rounds: int=12, cooccur_only: bool=False, keep_log: bool=False) | Unobstructed changes only. An obstructed partial identification is refused. |

## leanreport

[code/nineteenth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/leanreport.py)

```text
Build the nineteenth library and record the axioms of its cited theorems.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/leanreport.py#L15) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'. Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/nineteenth/leanreport.py#L40) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |
