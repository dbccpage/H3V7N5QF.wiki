# Python package reference: seventeenth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/seventeenth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/__init__.py)

```text
seventeenth: the base seed with the ban on `xrx` struck.

`prompt/seventeenth/seed_prompt.md` is `prompt/seed_prompt.md` with one
sentence deleted: "For no term `x` may `xrx` be asserted." The obstruction
paragraph is kept. This package imports `code/xry` (states, the four kinds,
`perform`, the base obstruction, the base exploration, the base cost) and
defines the predicate `has_xrx`, the second obstruction test, and the
exploration that performs an obstructed change. Each module's docstring says
what is given, what is cited from the base and re-checked, and what is chosen.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/seventeenth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/__main__.py)

```text
`python -m seventeenth`: regenerate `evidence/seventeenth/`.

With `--check`, regenerate into a temporary folder and compare with `--out`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/__main__.py#L18) | main(argv: Sequence[str] \| None=None) | See implementation. |

## evidence

[code/seventeenth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/evidence.py)

```text
Checks and the regenerable files of `evidence/seventeenth/`.

Each list below is empty on the derivation as it stands, and names a
disagreement between two computations that do not call each other:

* the A-replace closure against `xry.explore`;
* that closure against the base cost, state by state and as a set;
* the A-perform closure against the one-step witnesses;
* M1 against M2, on loop-free states and on the loopy witness;
* the base answer "remove the obstruction" against perform-then-remove;
* a refusal against the state it was refused on.

The frontier has two kinds of entry: `|terms`, an attempt whose outcome has
more terms than the bound, and `|rounds`, a result first reached in the last
round, whose changes the round bound left unattempted. `results_*.csv`
records, for every result, what it adds to what is given.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [LoopCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/evidence.py#L44) | replace_has_xrx, replace_not_base, replace_cost_mismatch, replace_not_formula, perform_misses_witness, perform_cost_not_above, m_disagree_loopfree, m_agree_on_loop, remove_first_differs, refusal_changes_something, loop_beginning_in_replace, loop_beginning_not_in_perform, replace_results, perform_results, frontier, by_run, unexpanded_by_run; methods: | Disagreements of one bounded check. Empty lists are the passing check. |
| [disagreements](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/evidence.py#L66) | disagreements(report: LoopCheck) | Every disagreement list of 'report', by field name. |
| [check_bounds](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/evidence.py#L86) | check_bounds(bound: int, rounds: int) | Run both readings at one bound. Disagreement lists are sorted. |
| [passes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/evidence.py#L196) | passes(report: LoopCheck) | Every disagreement list is empty. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/evidence.py#L215) | result_rows(bound: int, rounds: int) | One row per result of each run and reading: what it adds to what is given, and when. |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/evidence.py#L245) | bound, rounds, log_bound, log_rounds; methods: | Bounds written into 'evidence/seventeenth/'. Small enough to regenerate. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/evidence.py#L254) | write_all(out: Path, plan: Plan \| None=None) | Write 'summary.json', the result rows, and the small attempt log. Return the summary. |

## explore

[code/seventeenth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py)

```text
The two explorations: do not enter an obstructed change, or perform it.

Given
    Attempt every change, fewest additions first. A refused change changes
    nothing. Any outcome is valid.

Cited from the base and re-checked
    A-replace is the closure under unobstructed `perform`, which `xry.explore`
    computes. The base cost is `xry.cost.cost`.

Chosen
    A-perform enters `perform` of an obstructed change as well. The round of
    a result is the length of the shortest sequence of performed changes.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [StepRecord](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L27) | reading, round, state, change, obstructed, outcome, entered; methods: | One attempted change in a reading. |
| [Closure](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L40) | depth, frontier, log, unexpanded; methods: | States reached, by round, and where the declared bound cut the closure.  'frontier' lists the attempts that leave the term bound. 'unexpanded' lists the results first reached in the last round: the round bound left their changes unattempted. Both are empty only for a closure that finished inside the bound. |
| [closure](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L55) | closure(start: State, bound: int, rounds: int, \*, enter_obstructed: bool, keep_log: bool=False) | Breadth-first closure under 'perform'.  'enter_obstructed' is A-perform when true and A-replace when false. An outcome with more than 'bound' terms is frontier, not a result. A result first reached in round 'rounds' is unexpanded. |
| [closure_unobstructed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L107) | closure_unobstructed(start: State, bound: int, rounds: int, keep_log: bool=False) | A-replace: an obstructed change is not entered. |
| [closure_perform](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L112) | closure_perform(start: State, bound: int, rounds: int, keep_log: bool=False) | A-perform: every change is entered, obstructed or not. |
| [loopfree_states](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L117) | loopfree_states(n: int, sameness: Sameness) | Every state of 'n' terms that asserts no 'xrx', up to 'sameness'.  Independent of the exploration: each off-diagonal mask, each placement of the names, then the least writing. |
| [by_cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L138) | by_cost(bound: int, rounds: int, bra: bool, sameness: Sameness) | Loop-free states with at most 'bound' terms whose base cost is at most 'rounds'.  The base formula, cited. It is a certificate for A-replace only if it agrees with the closure. |
| [identified](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L152) | identified(bra: bool, sameness: Sameness) | The outcome of identifying 'a' with 'b' in what is given. One change. |
| [added_loop](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L157) | added_loop(bra: bool, sameness: Sameness) | The outcome of adding 'ara' to what is given. One change. |
| [with_loop](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L171) | with_loop(bra: bool, sameness: Sameness) | The unchosen beginning: what is given, and also 'ara'. |
| [with_other_loop](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L176) | with_other_loop(bra: bool, sameness: Sameness) | The unchosen beginning: what is given, and also 'brb'. |
| [loopy_witness](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/explore.py#L181) | loopy_witness() | A state asserting 'ara', and an identification M1 allows and M2 does not.  Terms 0, 1, 2; '0r0' asserted; nothing between 1 and 2. |

## leanreport

[code/seventeenth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/leanreport.py)

```text
`python -m seventeenth.leanreport`: build `lean4/` and record what the seventeenth library rests on.

Writes `evidence/seventeenth/lean_axioms.txt`: the outcome of `lake build`, the
output of `#print axioms` for every theorem the seventeenth paper cites (the
file `Seventeenth/Axioms.lean`), and a scan of the Lean sources for `sorry`,
`admit`, and declared axioms.

Cited from the base (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not mention the struck sentence.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/leanreport.py#L24) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/leanreport.py#L49) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## loop

[code/seventeenth/loop.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/loop.py)

```text
Whether a state asserts some `xrx`, and the two readings of "makes".

Given
    A change that makes some `xrx` asserted is obstructed. The ban "for no
    term `x` may `xrx` be asserted" is not in this seed.

Cited from the base and re-checked
    `xry.changes.obstruction` is M1: the assertions that would become `xrx`.
    `State.legal` is the predicate "no `xrx`", no longer a given.

Chosen
    M2: the change is obstructed when its outcome asserts some `xrx`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [has_xrx](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/loop.py#L21) | has_xrx(state: State) | Does 'state' assert some 'xrx'? |
| [obstructed_m1](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/loop.py#L26) | obstructed_m1(state: State, change: Change) | M1: the base obstruction is non-empty. |
| [outcome_has_xrx](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/loop.py#L31) | outcome_has_xrx(state: State, change: Change) | M2: 'perform' of 'change' asserts some 'xrx'. |
| [readings_agree](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/seventeenth/loop.py#L36) | readings_agree(state: State) | Do M1 and M2 name the same changes of 'state'? |
