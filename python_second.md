# Python package reference: second

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/second/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/__init__.py)

```text
second: the seed of `prompt/second/seed_prompt.md`, three kinds of change.

The second seed differs from the first (`prompt/seed_prompt.md`) in one
sentence: removing an assertion is not a change.  This package imports from
`xry` (the first derivation) what still applies and defines afresh what that
sentence changes.  Each module's docstring says which notions are given by
the seed, which are cited from the first derivation and re-checked, and
which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/second/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/__main__.py)

```text
`python -m second`: regenerate the computed files of `evidence/second/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one exploration passes (an empty comparison does not count). |
| [reach_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/__main__.py#L35) | reach_ok(reach: dict[str, object]) | The carrying-map criterion agrees with the search on a non-empty set of pairs. |
| [census_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/__main__.py#L40) | census_ok(census: dict[str, object]) | The counts-only run agrees with the independent count and the cost formula. |
| [shared_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/__main__.py#L48) | shared_ok(summary: dict[str, object]) | The checks that are not tied to one exploration pass. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/__main__.py#L58) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/second/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/changes.py)

```text
Changes of the second seed, obstructions, and the answers that remain.

Given by the second seed
    A change is exactly one of: identifying two terms; adding a term; adding
    an assertion.  Nothing else is a change.  Identifying two terms replaces
    both by one term in every assertion.  A change that makes some `xrx`
    asserted is obstructed.  An obstructed change must be answered: remove
    the obstruction, or build structure by further changes.  A refused change
    is recorded and changes nothing.

Cited from the first derivation (`xry.changes`) and re-checked
    `Change`, `Kind`, `perform`, `obstruction`, `is_build_of` and
    `one_term_builds` are functions of one change and its kind; none of them
    depends on removal being a change.  They are used here only with the
    three kinds in `KINDS`; `perform` below refuses a removal.

Derived (paper, `lean4/Second/`)
    * Which changes are obstructed is as in the first derivation: adding
      `xrx`, and identifying `x`, `y` while `xry` or `yrx` is asserted.
    * "Remove the obstruction" is impossible for every obstructed change: no
      change of the three kinds un-asserts anything, and an assertion, once
      asserted, is carried to every later state.  An obstructed change has
      two answers: refuse, or build.

Chosen here (as in the first derivation, readings C5 and C7)
    * Adding what is asserted and identifying a term with itself change
      nothing, so they are not changes; a new term comes with no assertion;
      an added assertion is between terms that are there.
    * A build for `xrx` adds a term `t` and `xrt` or `trx` (fewest
      additions); for an obstructed identification the state itself is the
      build, with no addition.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [is_change](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/changes.py#L71) | is_change(change: Change) | Is 'change' a change of the second seed? |
| [changes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/changes.py#L76) | changes(state: State) | Every change of the second seed on 'state', fewest additions first.  Identifications (no addition), then adding a term, then adding an assertion (one addition each): the seed's order of kinds.  This is the first derivation's list without its removals ('tests/test_second_changes.py' checks that). |
| [perform](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/changes.py#L96) | perform(state: State, change: Change) | The outcome of 'change', legal or not.  A removal is not a change. |
| [answers](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/changes.py#L103) | answers(state: State, change: Change) | Every answer that remains for an obstructed 'change' on a legal 'state'.  Refusal is always there.  For an identification the state itself is the build (no addition).  For adding 'xrx' the two builds with fewest additions add a term 't' and 'xrt' or 'trx'.  "Remove the obstruction" is never among them: no change un-asserts. |

## cost

[code/second/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/cost.py)

```text
The fewest changes that reach a result, in closed form, under the second seed.

Derived (paper, `lean4/Second/Cost.lean`)
    Let what is given have `n0 = 2` terms and `m0` assertions (`1` without
    `bra`, `2` with).  A state with names is a result exactly when `a` and
    `b` are two terms and every given assertion is asserted between them
    (`contains_given`); then the fewest changes to it is

        (n + m) - (n0 + m0),

    its size minus the size of what is given.  Every change raises the size
    by at most one (an identification lowers it), and additions alone reach
    every such state.  No given is ever destroyed, so the first derivation's
    term `2 * destroyed` is always zero on a result, and states that would
    have it positive are unreachable (`cost` returns `None` for them).

    Under FREE sameness the names may be placed at will: a state is a result
    exactly when some placement contains what is given, that is, when some
    assertion is asserted (without `bra`) or some pair is asserted both ways
    (with `bra`); the cost is the same size difference.  `cost_free_by_placement`
    computes it the long way for the computed check.

Cited from the first derivation (`xry.cost`) and re-checked
    `given_size` and `has_two_way` mention no change.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [contains_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/cost.py#L43) | contains_given(state: State, bra: bool) | Are 'a', 'b' two terms with 'arb' (and 'bra', if given) asserted between them? |
| [cost_anchored](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/cost.py#L51) | cost_anchored(state: State, bra: bool) | Fewest changes from what is given to 'state', names kept; 'None' if unreachable.  An illegal state (some 'xrx' asserted) is never a result, so it is unreachable and its cost is 'None', whatever it asserts between 'a' and 'b'. |
| [cost_free](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/cost.py#L62) | cost_free(state: State, bra: bool) | Fewest changes to 'state', any rewriting allowed; 'None' if unreachable.  An illegal state is unreachable, so it is 'None' here too; without this an 'xrx'-only state would count as reached and give a negative size difference. |
| [cost_free_by_placement](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/cost.py#L74) | cost_free_by_placement(state: State, bra: bool) | 'cost_free' computed the long way: the best placement of the names. |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/cost.py#L85) | cost(state: State, bra: bool) | Fewest changes to 'state' under the sameness its names imply. |

## evidence

[code/second/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py)

```text
Writes `evidence/second/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_second.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest, `compare_evidence`,
    `states_on_given_terms`, `alternative`, `added_rows` and `frontier_rows`
    do not depend on the kinds of change.  `attempt_record`, `result_rows`,
    `write_given`, `write_run` and `write_counts` are written afresh because
    they list changes, answers, costs and counts.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L69) | free_bound, anchored_bound, census_bound, log_bound, reach_bound, rounds, layers_upto, count_upto; methods: bound | The declared bounds of one evidence run.  'census_bound' is a larger bound for the ANCHORED runs at which only counts are recorded (no per-result files); '0' turns the census off. |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L97) | attempt_record(rec: Attempt, round_: int) | One attempt as the seed asks: the change, the obstruction, the answers.  For an obstructed change the record also declares why "remove the obstruction" is not an answer under this seed. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L127) | write_given(out: Path) | 'given.json': the alternatives for what is given, and every attempt on them. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L161) | result_rows(expl: Exploration, bra: bool) | One row per result: additions, round, cost, fewest classes, obstructions, return. |
| [check_classes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L208) | check_classes(expl: Exploration) | Fewest classes never decrease along an unobstructed change within the bound.  Returns how many changes were checked and the ones that lowered the number. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L255) | write_run(out: Path, sameness: Sameness, bra: bool, plan: Plan) | All files of one exploration; returns its summary. |
| [write_census](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L366) | write_census(sameness: Sameness, bra: bool, bound: int, rounds: int) | Counts only, at a larger bound: results by terms, completeness, cost formula.  No per-result file is written; the frontier is counted, not exported. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L388) | write_log(out: Path, sameness: Sameness, bra: bool, plan: Plan) | The full attempt log of a small exploration (bound 'plan.log_bound'). |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L399) | write_reach(out: Path, sameness: Sameness, bra: bool, plan: Plan) | 'reach_bound{B}_{tag}.csv': which result reaches which, by carrying map and by search. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L437) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms and assertions, by independent count, beside all legal states. |
| [check_free_cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L472) | check_free_cost(bound: int) | Compare the closed form for FREE cost with the best placement of names.  Every legal state with at most 'bound' terms is compared, results and non-results alike (both formulas say 'None' for the latter). |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/evidence.py#L497) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/second/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/explore.py)

```text
Attempting every change of the second seed on every alternative, round by round.

Given by the second seed
    Attempt every change, fewest additions first.  Attempt 100 changes along
    each alternative, finishing earlier changes on every alternative before
    later ones.  Do not invent a change to reach 100.  If the alternatives
    exceed what can be completed, declare a finite bound, export the exact
    frontier, and prove what is complete within it.

Cited from the first derivation (`xry.explore`) and re-checked
    The records (`Attempt`, `Exit`, `Exploration`, `AnswerCheck`), the fixed
    order on states and `rigid` do not depend on which kinds of change there
    are.  The protocol is the first derivation's reading C6: round `k`
    attempts every change on every result first reached in round `k - 1`,
    each result's changes fewest additions first; a refused change is an
    attempt of its round that changes nothing.  The declared bound is on the
    number of terms; the frontier lists every attempt whose outcome or whose
    answer has more terms than the bound.

Derived (paper, `lean4/Second/`)
    Every answer is nothing (refusal) or a sequence of additions (a build), so
    answers reach nothing that unobstructed changes do not reach; and every
    result is reached by additions alone.  The exploration spreads along the
    unobstructed changes and checks the answers afterwards (`check_answers`);
    `explore(..., additions_only=True)` is compared with the full exploration
    in `second.evidence`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/explore.py#L51) | attempt(state: State, change: Change, bound: int) | Attempt 'change' on the legal 'state' and record what happens. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/explore.py#L62) | explore(start: State, bound: int, rounds: int=100, keep_log: bool=False, additions_only: bool=False) | Explore from 'start', keeping every result with at most 'bound' terms.  With 'additions_only' the identifications are not attempted; the result is compared with the full exploration as a computed check that identifications reach nothing new. |
| [check_answers](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/explore.py#L126) | check_answers(expl: Exploration) | Check that no answer reaches anything the unobstructed changes do not.  For every obstructed attempt on every explored result and every answer within the bound: the answer's result is an explored result, reached no later than the round of the state plus the changes the answer performs. |
| [removal_answers](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/explore.py#L151) | removal_answers(expl: Exploration) | How many recorded answers remove the obstruction (none can, under this seed). |

## follows

[code/second/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/follows.py)

```text
Statements about a state, and witnesses that they do not follow (second seed).

Cited from the first derivation (`xry.follows`) and re-checked
    The statements and `verdict` are about states, not changes; they apply
    to any exploration.  One statement is added: at least two terms, which
    the second seed makes true of every result (a theorem of the paper) and
    the first did not.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [at_least_two_terms](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/follows.py#L19) | at_least_two_terms(state: State) | There are at least two terms. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/follows.py#L28) | verdicts(expl: Exploration) | Verdicts for every statement that makes sense for the exploration. |

## invariants

[code/second/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/invariants.py)

```text
A number that no change of the second seed lowers.

Derived (paper, `lean4/Second/Carry.lean`, `Reach3.split_mono`)
    Split the terms of a state into classes so that no class holds two
    related terms (`xry` or `yrx` asserted).  The fewest classes of such a
    split never decreases along a change: a split of the outcome pulls back
    along the carrying map to a split of the state.  (Adding a term keeps the
    number; adding an assertion or identifying two terms can raise it.)

Computed
    `fewest_classes` finds the number by backtracking; `second.evidence`
    checks the monotonicity on every unobstructed change within the bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [fewest_classes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/invariants.py#L22) | fewest_classes(state: State) | The fewest classes of a split with no two related terms in one class. |

## leanreport

[code/second/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/leanreport.py)

```text
`python -m second.leanreport`: build `lean4/` and record what the second library rests on.

Writes `evidence/second/lean_axioms.txt`: the outcome of `lake build` (both
libraries), the output of `#print axioms` for every theorem the second paper
cites (the file `Second/Axioms.lean`), and a scan of all Lean sources for
`sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on which library is
    reported; `forbidden` scans the whole of `lean4/`.  The report is refused
    on the same grounds as the first derivation's.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/leanreport.py#L26) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/leanreport.py#L51) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/second/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/orbits.py)

```text
Counting the results of the second seed without listing them.

Computed.  The results within a bound are the legal states with at most that
many terms that contain what is given (a theorem of the paper); so their
number by terms and assertions is a restriction of the first derivation's
orbit counts.

Cited from the first derivation (`xry.orbits`) and re-checked
    `count_free`, `count_one_way`, `count_named` count legal states up to
    sameness; they mention no change.  With names, the kinds "arb only" and
    "arb and bra" are the states containing `arb` with `a`, `b` two terms;
    "arb and bra" alone contains `bra` as well.  Without names, the states
    with an asserted pair are all but the one with nothing asserted, and the
    states with a pair asserted both ways are all but the "one way" ones.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [count_results](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/orbits.py#L25) | count_results(sameness: Sameness, bra: bool, n: int, degree: int \| None=None) | Results with 'n' terms under 'sameness' and the alternative for 'bra', by assertions. |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/orbits.py#L38) | layer_counts(sameness: Sameness, bra: bool, upto: int) | How many results need exactly 'k' changes, for 'k = 0..upto', with no bound.  A result needing 'k' changes has size 'size(given) + k', so at most 'k + 2' terms and at most 'k + 2' assertions. |

## reach

[code/second/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/reach.py)

```text
Reachability between results: the carrying-map criterion.

Derived (paper, `lean4/Second/Carry.lean` and `Cost.lean`)
    A sequence of changes from `s` to `t` induces a map `q` of the terms of
    `s` to the terms of `t` that carries every asserted `xry` to an asserted
    `q(x) r q(y)` and the names to the names (identification replaces terms,
    additions keep everything).  Conversely such a map gives a sequence of
    changes: identify the terms that `q` merges (unobstructed, since `t` is
    legal), write the rest as `q` writes them, add the missing terms, add the
    missing assertions.  So `t` is reachable from `s` exactly when a carrying
    map exists, and the sequence never has more terms than `s` or `t` has.

Computed
    `carrying_map` searches for such a map by backtracking; `reachable_by_search`
    follows the changes breadth-first within a bound.  `second.evidence`
    compares the two on every pair of results within a small bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [carries](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/reach.py#L30) | carries(q: Sequence[int], s: State, t: State) | Does 'q' carry 's' to 't': assertions to assertions, names to names? |
| [carrying_map](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/reach.py#L42) | carrying_map(s: State, t: State) | A map of the terms of 's' to those of 't' carrying 's' to 't', or 'None'.  Backtracking over the terms of 's' in order; the names are placed first. |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/reach.py#L88) | reachable(s: State, t: State) | Is 't' reachable from 's' by changes of the second seed? |
| [reachable_by_search](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/second/reach.py#L93) | reachable_by_search(s: State, bound: int) | Every result (least writing) reached from 's' within 'bound' terms. |
