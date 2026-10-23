# Python package reference: fourteenth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/fourteenth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/__init__.py)

```text
fourteenth: the seed of `prompt/fourteenth/seed_prompt.md`, leftover as a writing.

The fourteenth seed is the ninth (`prompt/ninth/seed_prompt.md`: two relations,
nothing given, four kinds, nothing forbidden) with one passage added: after
every change, record what that change leaves.  A leftover is written neither
`xry` nor `xsy`.  A leftover is not an assertion and is not an answer.  This
package imports from `xry` through `ninth` only what leftover-as-writing
leaves intact (the ninth's empty two-relation state, the four kinds, the
size as the cost, the has-a-term criterion), and defines afresh the leftover
writing, whether it is an assertion of either relation, whether clearing it
is one of the four kinds, and the unchosen tagged reading.  Each module's
docstring says which notions are given by the seed, which are cited from an
earlier derivation and re-checked (and whether they survive a leftover that
is a writing and not an assertion), and which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/fourteenth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/__main__.py)

```text
`python -m fourteenth`: regenerate the computed files of `evidence/fourteenth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one C-F1 exploration passes. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/__main__.py#L37) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/fourteenth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/changes.py)

```text
Changes of the fourteenth seed: the ninth's four kinds, each with a leftover writing.

Given by the fourteenth seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  After every change, record what that
    change leaves.  A leftover is written neither `xry` nor `xsy`.

Cited from the ninth derivation (`ninth.changes`) and re-checked
    The list of changes, `perform`, `Kind`, `is_addition` and
    `attempt_counts` mention no leftover: they survive and are imported.
    Every change of the ninth is a change of the fourteenth, and conversely.

Derived (paper, `lean4/Fourteenth/`)
    Leftover of a removal ignores the relation: leftover of `xry` removed is
    leftover of `xsy` removed, both written `xℓy`.  Leftover is not an
    assertion and not an answer.  Clearing leftover is not one of the four
    kinds.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [leftover_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/changes.py#L54) | leftover_counts(state: DState) | How many changes 'state' has, and how many of each leftover writing kind. |
| [tagged_perform](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/changes.py#L69) | tagged_perform(tagged: Tagged, change: Change) | Perform 'change' on a tagged state: the leftover of this change becomes the tag.  The result state and the leftover's terms are renumbered together ('canonical_tagged'), so the tag names the result's own terms rather than the pre-change numbering. |
| [leftover_of_outcome](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/changes.py#L80) | leftover_of_outcome(state: DState, change: Change) | The leftover writing of 'change' on 'state' (C-F1). |

## cost

[code/fourteenth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/cost.py)

```text
The fewest changes that reach a result, under the fourteenth seed.

Cited from the ninth derivation (`ninth.cost`) and re-checked
    Under C-F1 the fewest changes is the size: leftover is not an assertion
    and is not counted.  `cost`, `part_costs`, `raises_by_one` and
    `GIVEN_SIZE` survive and are imported.

Derived (paper, `lean4/Fourteenth/Compare.lean`)
    Under C-F2 the fewest changes to a tagged result is its tagged depth,
    which can exceed the ninth's size (witness: the one-term state asserting
    nothing, tagged with leftover `0ℓ0`, costs 3 against size 1).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [tagged_cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/cost.py#L32) | tagged_cost(expl: TaggedExploration, tagged: Tagged) | Fewest changes from the empty beginning to 'tagged' under C-F2, or 'None' if unreached. |

## evidence

[code/fourteenth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py)

```text
Writes `evidence/fourteenth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_fourteenth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on leftover.

Cited from the ninth derivation (`ninth.explore`, `ninth.orbits`, `ninth.cost`,
`ninth.reach`) and re-checked by computation
    The fourteenth exploration under C-F1 is the ninth's: the results, rounds
    and shortest-sequence counts must agree at the same bound.  Completeness
    within the bound is the ninth's independent count.  Leftover writing is
    filled on every performed change.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L67) | bound, rounds, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, tagged_bound, tagged_rounds, layers_upto, count_upto, count_total_upto; methods: runs | The declared bounds of one evidence run.  Under C-F1 the results of round 'r' are the ninth's, so the bound is on terms and on rounds together as there.  The unchosen tagged reading is explored at 'tagged_bound' terms and 'tagged_rounds' rounds. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L93) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [compare_with_ninth](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L98) | compare_with_ninth(expl: Exploration) | The fourteenth's results against the ninth's at the same bound and rounds. |
| [ninth_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L133) | ninth_ok(block: dict[str, object]) | The comparison with the ninth has no disagreement. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L151) | write_given(out: Path) | 'given.json': the empty beginning, leftover of its one change, witnesses. |
| [write_leftovers](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L210) | write_leftovers(out: Path, expl: Exploration, tag: str) | 'leftovers_&lt;tag&gt;.csv' and the leftover check of one exploration. |
| [leftover_summary](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L235) | leftover_summary(edges: LeftoverCheck) | The leftover check as a JSON object.  Disagreement lists empty on correct code. |
| [leftovers_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L262) | leftovers_ok(block: dict[str, object]) | The leftover classification of one run has no disagreement. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L280) | write_run(out: Path, bound: int, rounds: int, plan: Plan, keep_log: bool=False) | One C-F1 exploration: leftover classification and the ninth comparison. |
| [write_tagged](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L344) | write_tagged(out: Path, bound: int, rounds: int) | The unchosen reading C-F2: tagged results, cost not the size. |
| [tagged_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L387) | tagged_ok(block: dict[str, object]) | C-F2 has extra results and a cost that is not the size. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/evidence.py#L399) | write_all(out: Path, plan: Plan \| None=None) | Every computed file of 'evidence/fourteenth/'. |

## explore

[code/fourteenth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py)

```text
Attempting every change of the fourteenth seed, recording leftover writing, and the unchosen tagged reading.

Given by the fourteenth seed
    Attempt every change, fewest additions first.  After every change, record
    what that change leaves.

Cited from the ninth derivation (`ninth.explore`) and re-checked
    The protocol, the bound, the frontier and the shortest-sequence counts
    mention no leftover: they survive and are imported.  Under C-F1 the
    exploration is the ninth's, with leftover writing filled on every attempt.
    `cycle` is imported.  The unchosen tagged reading is explored afresh.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L49) | state, change, outcome, beyond, xrx, xsx, leftover; methods: | One attempted change of the fourteenth seed: the ninth's record plus leftover writing. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L61) | attempt(state: DState, change: Change, bound: int) | Attempt 'change' on 'state' and record leftover writing.  Every change is performed. |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L70) | start, bound, rounds, depth, new_per_round, attempts_per_round, xrx_per_round, xsx_per_round, leftover_per_round, frontier, log; methods: last_new_round, awaiting | The ninth's exploration with leftover writing filled on every kept attempt. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L96) | explore(start: DState, bound: int, rounds: int=100, keep_log: bool=False) | The ninth's exploration, leftover writing recorded on every attempt when the log is kept.  Results, rounds and the frontier are the ninth's (C-F1).  Leftover of every performed change within the bound is available through 'performed' even when the log is empty. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L142) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L147) | count_shortest_sequences(expl: Exploration) | How many shortest sequences reach each explored result from the start. |
| [leftover_performed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L152) | leftover_performed(expl: Exploration) | Every change within the bound, with its leftover writing. |
| [TaggedExploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L159) | start, bound, rounds, depth, new_per_round; methods: | Exploration under the unchosen reading C-F2: results are tagged states. |
| [tagged_order](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L169) | tagged_order(tagged: Tagged) | A fixed order on tagged states. |
| [explore_tagged](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L174) | explore_tagged(bound: int, rounds: int=100) | Breadth-first from the empty beginning, tagging each arrival with leftover writing. |
| [tagged_performed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/explore.py#L199) | tagged_performed(expl: TaggedExploration) | Every change within the bound on every tagged result whose changes were attempted. |

## follows

[code/fourteenth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/follows.py)

```text
Statements about leftover writings, and witnesses that they do not follow.

Computed.  A statement about a *change* does not follow when some performed
change satisfies it and some performed change violates it.  The ninth's
statements about states are imported and re-checked: leftover is not in the
state, so their verdicts are the ninth's.

Cited from the ninth derivation (`ninth.follows`) and re-checked
    Every statement about a two-relation state mentions no leftover: the
    verdicts survive.  No tested statement holds in every result (9:D14).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [leaves_nothing](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/follows.py#L57) | leaves_nothing(writing: LeftWriting) | The change left nothing. |
| [leaves_pair](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/follows.py#L62) | leaves_pair(writing: LeftWriting) | The change left a pair, written neither 'xry' nor 'xsy'. |
| [leaves_merge](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/follows.py#L67) | leaves_merge(writing: LeftWriting) | The change left two identified terms, not an assertion. |
| [is_assertion_writing](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/follows.py#L72) | is_assertion_writing(writing: LeftWriting) | The leftover is an assertion of 'r' or of 's'. |
| [LeftoverVerdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/follows.py#L86) | name, holds_at, fails_at; methods: follows | Where a leftover statement first holds and first fails among performed changes. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/follows.py#L99) | verdicts(expl: Exploration) | The ninth's state-statements, on this exploration (C-F1: the same results). |
| [leftover_verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/follows.py#L118) | leftover_verdicts(expl: Exploration) | For each leftover statement, the earliest change where it holds and where it fails. |

## invariants

[code/fourteenth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/invariants.py)

```text
Checks that leftover writings behave as declared.

Derived (paper, `lean4/Fourteenth/`)
    Every performed change has a leftover written neither `xry` nor `xsy`.
    Additions leave nothing.  Removals leave a pair with no relation, so
    leftover of a removal in `r` equals leftover of a removal in `s` of the
    same pair.  Identifications leave a merge.  Leftover is not an assertion
    and not an answer.  Clearing leftover is not one of the four kinds.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [LeftoverCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/invariants.py#L24) | checked, nothing, pair, merge, additions_not_nothing, removals_not_pair, identify_not_merge, assertion_writings, answer_writings, clearing_kind, cross_relation_disagree; methods: | What 'check_leftovers' records.  Disagreement lists are empty on correct code. |
| [check_leftovers](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/invariants.py#L40) | check_leftovers(expl: Exploration) | Classify every performed change within the bound and record disagreements. |

## leanreport

[code/fourteenth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leanreport.py)

```text
`python -m fourteenth.leanreport`: build `lean4/` and record what the fourteenth library rests on.

Writes `evidence/fourteenth/lean_axioms.txt`: the outcome of `lake build` (all
fourteen libraries), the output of `#print axioms` for every theorem the
fourteenth paper cites (the file `Fourteenth/Axioms.lean`), and a scan of all
Lean sources for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on leftover.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leanreport.py#L24) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leanreport.py#L49) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## leftover

[code/fourteenth/leftover.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leftover.py)

```text
Leftover writings of a change of the fourteenth seed.

Given by the fourteenth seed
    After every change, record what that change leaves.  A leftover is
    written neither `xry` nor `xsy`.  A leftover is not an assertion and is
    not an answer.

Chosen here (reading C-F1 of the paper)
    Leftover is recorded on the change, not as a field of the result.  The
    leftover writing of a change from `S` to `T` is:

    * an addition (a term, or an assertion of either relation): nothing —
      the added thing is a term or an assertion;
    * a removal of a pair `(x, y)` in either relation: that pair, written
      `xℓy` with a third letter `ℓ` that is neither `r` nor `s`;
    * an identification of terms `u` and `v`: those two terms, written
      `u∼v`, not an assertion.

    The writing of a removal names no relation, so leftover of a removal in
    `r` of a pair is leftover of a removal in `s` of that pair.

Cited from the ninth derivation (`ninth.changes`, `ninth.state`) and re-checked
    `perform`, `changes`, `Kind` and `same` mention no leftover: they survive
    and are imported.  Leftover is not a third multiplicity beside `r` and
    `s` (the state is the ninth's).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [LeftWriting](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leftover.py#L47) | kind, x, y; methods: written, is_xry, is_xsy, is_assertion, is_answer | A leftover writing: neither 'xry' nor 'xsy'. |
| [leftover_nothing](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leftover.py#L92) | leftover_nothing() | The leftover writing of an addition: nothing. |
| [leftover_pair](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leftover.py#L97) | leftover_pair(x: int, y: int) | The leftover writing of a removal: the pair, no relation. |
| [leftover_merge](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leftover.py#L102) | leftover_merge(u: int, v: int) | The leftover writing of an identification: the two terms, not an assertion. |
| [leftover_merge_survivor](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leftover.py#L107) | leftover_merge_survivor(u: int) | The canonical merge tag of a result (C-F2): the surviving term alone, '∼u'. |
| [other_relation](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leftover.py#L112) | other_relation(rel: str) | The other of the two relations. |
| [leftover_of](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leftover.py#L121) | leftover_of(_state: object, change: Change) | Which leftover writing 'change' has (C-F1).  The state is unused: leftover is of the change. |
| [clearing_is_a_kind](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/leftover.py#L132) | clearing_is_a_kind(leftover: LeftWriting) | Is leftover an object of one of the four kinds?  Never: leftover is not a term and not an assertion. |

## reach

[code/fourteenth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/reach.py)

```text
Reachability between results of the fourteenth seed.

Cited from the ninth derivation (`ninth.reach`) and re-checked
    Under C-F1 a result reaches another exactly when the other has a term or
    the first is empty: leftover is not in the state, so the criterion
    survives and is imported.

Derived
    Under C-F2 tagged reachability follows the tagged changes: a leftover
    writing does not block later changes of either relation, but two writings
    on one ninth state are different results.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [tagged_reachable](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/reach.py#L31) | tagged_reachable(expl: TaggedExploration, start: Tagged, end: Tagged) | Is 'end' among the tagged results reached from 'start' in this exploration?  The exploration is from the empty beginning; 'start' must be that beginning for the recorded depths to apply.  Used as a witness that several leftover writings on one ninth state are reached, not as a closed criterion. |

## state

[code/fourteenth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/state.py)

```text
Two-relation states without names, and the unchosen tagged reading (fourteenth seed).

Given by the fourteenth seed
    The state is the ninth's: terms, a multiplicity per ordered pair in `r`
    and in `s`, nothing given.  A leftover is not an assertion.

Chosen here (C-F1)
    A result is a two-relation state up to sameness, as under the ninth.
    Leftover is not a field of the state.

Unchosen, kept (C-F2)
    A result is a ninth state together with the leftover writing of the
    incoming change; the beginning is tagged nothing.  `Tagged` is that pair.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Tagged](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/state.py#L81) | state, leftover; methods: n, size | A ninth state with leftover writing (unchosen reading C-F2). |
| [tagged_start](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/state.py#L98) | tagged_start() | The empty beginning, tagged nothing (no incoming change). |
| [canonical_tagged](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fourteenth/state.py#L103) | canonical_tagged(state: DState, leftover: LeftWriting) | The canonical tagged result of a state and the leftover of the change that reached it.  Under C-F2 a result is a state with the leftover of the incoming change, counted up to writing.  The state and the leftover's terms must be renumbered \*together\*, so that the tag names the result's own terms: two results the same up to a term-renaming that also carries the leftover are one result.  The leftover's terms are given in the state's numbering — a removal's pair '(x, y)', or an identification's surviving term 'min(x, y)' (the other term is gone from the result).  This minimizes '(r, s, terms)' over the renumberings, so the state is 'canonical(state)' and the tag is read in that same numbering. |
