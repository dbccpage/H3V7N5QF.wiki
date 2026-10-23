# Python package reference: thirteenth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/thirteenth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/__init__.py)

```text
thirteenth: the seed of `prompt/thirteenth/seed_prompt.md`, coarser writings.

The thirteenth seed is the ninth (`prompt/ninth/seed_prompt.md`: two relations,
nothing given, four kinds, nothing forbidden) with one passage added: a
coarser writing of an assertion forgets whether it was written with `r` or
with `s`, every result is recorded also in that coarser writing, and two
results that differ only in which relation wrote their assertions may be the
same coarser result.  This package imports from `xry` through `ninth` only
what the coarser writing leaves intact (the ninth's empty two-relation
state, the four kinds, the size as the cost, the has-a-term criterion), and
defines afresh the coarser writing, whether it determines the finer one,
whether two finer results are the same coarser result, and the unchosen
coarser reading.  Each module's docstring says which notions are given by
the seed, which are cited from an earlier derivation and re-checked (and
whether they survive a writing that forgets which relation asserted), and
which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/thirteenth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/__main__.py)

```text
`python -m thirteenth`: regenerate the computed files of `evidence/thirteenth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one C-C1 exploration passes. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/__main__.py#L37) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/thirteenth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/changes.py)

```text
Changes of the thirteenth seed: the ninth's four kinds, each result with a coarser writing.

Given by the thirteenth seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  A coarser writing of an assertion
    forgets whether it was written with `r` or with `s`.

Cited from the ninth derivation (`ninth.changes`) and re-checked
    The list of changes, `perform`, `Kind`, `is_addition` and
    `attempt_counts` mention no coarser writing: they survive and are
    imported.  Every change of the ninth is a change of the thirteenth, and
    conversely.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [coarse_of_outcome](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/changes.py#L47) | coarse_of_outcome(state: object, change: Change) | The coarser writing of 'perform(state, change)'. |

## coarse

[code/thirteenth/coarse.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/coarse.py)

```text
Coarser writings of the thirteenth seed.

Given by the thirteenth seed
    A coarser writing of an assertion forgets whether it was written with
    `r` or with `s`.  For every result, record also its coarser writing.
    Two results that differ only in which relation wrote their assertions
    may be the same coarser result.

Chosen here (reading C-C1 of the paper)
    The coarser writing of a two-relation state is the one-relation state
    whose multiplicity at each ordered pair is the sum of the `r` and `s`
    multiplicities.  It is computed from the result, not stored as a third
    multiplicity.  Two finer results are the same coarser result when their
    coarser writings are the same up to rewriting of terms.  The coarser
    writing determines the finer one when it has a unique two-relation
    preimage: that holds exactly when nothing is asserted.

Cited from the ninth derivation (`ninth.state`) and re-checked
    `same`, `swap`, `canonical` mention no coarser writing: they survive
    and are imported.  The coarser writing is not a third multiplicity
    beside `r` and `s` (the state is the ninth's).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [coarse](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/coarse.py#L41) | coarse(state: DState) | The coarser writing: one multiplicity, the sum of 'r' and 's'. |
| [coarse_key](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/coarse.py#L46) | coarse_key(state: DState) | A compact identifier of the coarser writing, after rewriting of terms. |
| [determines](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/coarse.py#L51) | determines(state: DState) | Does the coarser writing have a unique finer preimage?  The splits of a sum 'N' are the pairs '(A, B)' with 'A + B = N' componentwise.  That pair is unique exactly when 'N' is zero, i.e. when nothing is asserted. |
| [same_coarser](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/coarse.py#L61) | same_coarser(left: DState, right: DState) | Are 'left' and 'right' the same coarser result (up to rewriting of terms)? |
| [splits](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/coarse.py#L66) | splits(state: DState) | How many finer splits of this writing of the terms have this coarser writing.  For each ordered pair the multiplicity 'N = r + s' admits 'N + 1' ways to split between the two relations.  The product is 1 exactly when nothing is asserted. |
| [add_r_or_s_same_coarser](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/coarse.py#L79) | add_r_or_s_same_coarser(state: DState, x: int, y: int) | Do adding 'xry' and adding 'xsy' land on the same coarser writing and differ as finer results? |
| [swap_keeps_coarse](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/coarse.py#L86) | swap_keeps_coarse(state: DState) | Does exchanging the two relations keep the coarser writing? |

## cost

[code/thirteenth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/cost.py)

```text
The fewest changes that reach a result, under the thirteenth seed.

Cited from the ninth derivation (`ninth.cost`) and re-checked
    Under C-C1 the fewest changes is the size: a coarser writing is not an
    assertion and is not counted.  `cost`, `part_costs`, `raises_by_one` and
    `GIVEN_SIZE` survive and are imported.  The size of the coarser writing
    equals the size of the finer state, so the cost descends.

Derived (paper, `lean4/Thirteenth/Compare.lean`)
    Under C-C2 the fewest changes to a coarser result is still the size
    (every finer preimage has that same size).  The count of coarser
    results is smaller.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [coarse_cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/cost.py#L33) | coarse_cost(expl: CoarseExploration, written: Coarse) | Fewest changes from the empty beginning to 'written' under C-C2, or 'None' if unreached. |

## evidence

[code/thirteenth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py)

```text
Writes `evidence/thirteenth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_thirteenth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on the coarser writing.

Cited from the ninth derivation (`ninth.explore`, `ninth.orbits`, `ninth.cost`,
`ninth.reach`) and re-checked by computation
    The thirteenth exploration under C-C1 is the ninth's: the results, rounds
    and shortest-sequence counts must agree at the same bound.  Completeness
    within the bound is the ninth's independent count.  Coarser writings are
    filled on every result.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L71) | bound, rounds, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, coarse_bound, coarse_rounds, layers_upto, count_upto, count_total_upto; methods: runs | The declared bounds of one evidence run.  Under C-C1 the results of round 'r' are the ninth's, so the bound is on terms and on rounds together as there.  The unchosen coarser reading is explored at 'coarse_bound' terms and 'coarse_rounds' rounds. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L97) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [compare_with_ninth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L102) | compare_with_ninth(expl: Exploration) | The thirteenth's results against the ninth's at the same bound and rounds. |
| [ninth_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L137) | ninth_ok(block: dict[str, object]) | The comparison with the ninth has no disagreement. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L155) | write_given(out: Path) | 'given.json': the empty beginning, coarser writings of small states, witnesses. |
| [write_coarses](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L203) | write_coarses(out: Path, expl: Exploration, tag: str) | 'coarses_&lt;tag&gt;.csv' and the coarser check of one exploration. |
| [coarses_summary](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L228) | coarses_summary(edges: CoarseCheck) | The coarser check as a JSON object.  Disagreement lists empty on correct code. |
| [coarses_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L255) | coarses_ok(block: dict[str, object]) | The coarser classification of one run has no disagreement. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L273) | write_run(out: Path, bound: int, rounds: int, plan: Plan, keep_log: bool=False) | One C-C1 exploration: coarser classification and the ninth comparison. |
| [write_coarse](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L332) | write_coarse(out: Path, bound: int, rounds: int) | The unchosen reading C-C2: coarser results, fewer than the ninth. |
| [coarse_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L375) | coarse_ok(block: dict[str, object]) | C-C2 has fewer results; cost of a coarser result is the size; two finer collapse. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/evidence.py#L393) | write_all(out: Path, plan: Plan \| None=None) | Every computed file of 'evidence/thirteenth/'. |

## explore

[code/thirteenth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py)

```text
Attempting every change of the thirteenth seed, recording coarser writings.

Given by the thirteenth seed
    Attempt every change, fewest additions first.  For every result, record
    also its coarser writing.

Cited from the ninth derivation (`ninth.explore`) and re-checked
    The protocol, the bound, the frontier and the shortest-sequence counts
    mention no coarser writing: they survive and are imported.  Under C-C1
    the exploration is the ninth's, with the coarser writing filled on
    every result.  `cycle` is imported.  The unchosen coarser reading is
    explored by quotienting the ninth's results.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py#L51) | state, change, outcome, beyond, xrx, xsx, coarser; methods: | One attempted change of the thirteenth seed: the ninth's record plus the coarser writing of the outcome. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py#L63) | attempt(state: DState, change: Change, bound: int) | Attempt 'change' on 'state' and record the coarser writing of the outcome when it stays in bound. |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py#L73) | start, bound, rounds, depth, new_per_round, attempts_per_round, xrx_per_round, xsx_per_round, frontier, log; methods: last_new_round, awaiting | The ninth's exploration with coarser writings filled on outcomes. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py#L98) | explore(start: DState, bound: int, rounds: int=100, keep_log: bool=False) | The ninth's exploration, coarser writings on every outcome when the log is kept.  Results, rounds and the frontier are the ninth's (C-C1). |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py#L135) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py#L140) | count_shortest_sequences(expl: Exploration) | How many shortest sequences reach each explored result from the start. |
| [CoarseExploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py#L146) | start, bound, rounds, depth, new_per_round; methods: | Exploration under the unchosen reading C-C2: results are coarser writings. |
| [coarse_order](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py#L156) | coarse_order(written: Coarse) | A fixed order on coarser states. |
| [explore_coarse](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py#L161) | explore_coarse(bound: int, rounds: int=100) | The ninth's results quotiented by coarser writing, from the empty beginning. |
| [coarse_performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/explore.py#L187) | coarse_performed(expl: CoarseExploration) | Every change of a coarser result whose ninth preimage was attempted, read on the coarser writing.  Used only to exercise the C-C2 walk; the depth is already the quotient of the ninth exploration. |

## follows

[code/thirteenth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/follows.py)

```text
Statements about coarser writings, and witnesses that they do not follow.

Computed.  A statement about a *coarser writing of a result* does not follow
when some result satisfies it and some result violates it.  The ninth's
statements about states are imported and re-checked: a coarser writing is
not in the state, so their verdicts are the ninth's.

Cited from the ninth derivation (`ninth.follows`) and re-checked
    Every statement about a two-relation state mentions no coarser writing:
    the verdicts survive.  No tested statement holds in every result (9:D14).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [determines_finer](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/follows.py#L59) | determines_finer(state: DState) | The coarser writing determines this finer result. |
| [unique_split](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/follows.py#L64) | unique_split(state: DState) | This writing of the terms has only one finer split of the coarser writing. |
| [swap_same_coarse](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/follows.py#L69) | swap_same_coarse(state: DState) | Exchanging the relations keeps the coarser writing and is a different finer result.  "Different finer result" is difference up to writing ('not same'), not a difference in the written multiplicity tuples: a state and its exchange can have 'r != s' yet be the same result up to renaming the terms. |
| [both_relations](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/follows.py#L79) | both_relations(state: DState) | Something is asserted in each relation. |
| [CoarseVerdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/follows.py#L93) | name, holds_at, fails_at; methods: follows | Where a coarser statement first holds and first fails among results. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/follows.py#L106) | verdicts(expl: Exploration) | The ninth's state-statements, on this exploration (C-C1: the same results). |
| [coarse_verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/follows.py#L125) | coarse_verdicts(expl: Exploration) | For each coarser statement, the earliest result where it holds and where it fails. |

## invariants

[code/thirteenth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/invariants.py)

```text
Checks that coarser writings behave as declared.

Derived (paper, `lean4/Thirteenth/`)
    The coarser writing is the sum of the two relations.  Exchanging the
    relations keeps it.  It determines the finer one exactly when nothing is
    asserted.  Adding in `r` and adding in `s` land on the same coarser
    writing.  The size of the coarser writing equals the size of the finer
    state.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [CoarseCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/invariants.py#L33) | checked, determines_count, not_determines_count, swap_collapses, add_r_s_same, not_sum, not_size, not_swap, determines_when_asserted, not_determines_when_empty, splits_mismatch, add_r_s_fail; methods: | What 'check_coarses' records.  Disagreement lists are empty on correct code. |
| [check_coarses](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/invariants.py#L50) | check_coarses(expl: Exploration) | Classify every explored result and record disagreements. |

## leanreport

[code/thirteenth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/leanreport.py)

```text
`python -m thirteenth.leanreport`: build `lean4/` and record what the thirteenth library rests on.

Writes `evidence/thirteenth/lean_axioms.txt`: the outcome of `lake build` (all
thirteen libraries), the output of `#print axioms` for every theorem the
thirteenth paper cites (the file `Thirteenth/Axioms.lean`), and a scan of all
Lean sources for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on the coarser writing.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/leanreport.py#L24) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/leanreport.py#L49) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## reach

[code/thirteenth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/reach.py)

```text
Reachability between results of the thirteenth seed.

Cited from the ninth derivation (`ninth.reach`) and re-checked
    Under C-C1 a result reaches another exactly when the other has a term or
    the first is empty: a coarser writing is not in the state, so the
    criterion survives and is imported.  The coarser writing has a term
    exactly when the finer state has a term, so the criterion descends.

Derived
    Under C-C2 coarser reachability is the seventh's has-a-term criterion
    on the coarser writing.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [coarse_reachable](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/reach.py#L31) | coarse_reachable(expl: CoarseExploration, start: Coarse, end: Coarse) | Is 'end' among the coarser results reached from 'start' in this exploration?  The exploration is from the empty beginning; 'start' must be that beginning for the coarser depths to apply. |

## state

[code/thirteenth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/thirteenth/state.py)

```text
Two-relation states without names, and the unchosen coarser reading (thirteenth seed).

Given by the thirteenth seed
    The state is the ninth's: terms, a multiplicity per ordered pair in `r`
    and in `s`, nothing given.  A coarser writing of an assertion forgets
    whether it was written with `r` or with `s`.  For every result, record
    also its coarser writing.

Chosen here (C-C1)
    A result is a two-relation state up to sameness, as under the ninth.
    The coarser writing is not a field of the state; it is extra data
    computed from the two multiplicities.

Unchosen, kept (C-C2)
    A result is the coarser writing: a one-relation state whose multiplicity
    at each pair is the sum of the two.  Two finer states with the same sum
    are one result.  `Coarse` is that one-relation state.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.
