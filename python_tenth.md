# Python package reference: tenth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/tenth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/__init__.py)

```text
tenth: the seed of `prompt/tenth/seed_prompt.md`, leftover outcomes on the ninth's changes.

The tenth seed is the ninth (`prompt/ninth/seed_prompt.md`: two relations,
nothing given, four kinds, nothing forbidden) with one passage added: after
every change, record what that change leaves.  A leftover is not an
assertion.  The three outcomes are nothing left, a leftover that a later
change of the four kinds can clear, and a leftover that none of them can.
This package imports from `xry` through `ninth` only what leftover leaves
intact (the ninth's empty two-relation state, the four kinds, the size as
the cost, the has-a-term criterion), and defines afresh the leftover
outcome, the attempt record that carries it, and the unchosen tagged
reading.  Each module's docstring says which notions are given by the seed,
which are cited from an earlier derivation and re-checked (and whether they
survive leftover outcomes), and which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/tenth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/__main__.py)

```text
`python -m tenth`: regenerate the computed files of `evidence/tenth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one C-L1 exploration passes. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/__main__.py#L37) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/tenth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/changes.py)

```text
Changes of the tenth seed: the ninth's four kinds, each with a leftover outcome.

Given by the tenth seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  After every change, record what that
    change leaves.

Cited from the ninth derivation (`ninth.changes`) and re-checked
    The list of changes, `perform`, `Kind`, `is_addition` and
    `attempt_counts` mention no leftover: they survive and are imported.
    Every change of the ninth is a change of the tenth, and conversely.

Derived (paper, `lean4/Tenth/`)
    The three leftover outcomes split the ninth's changes: additions leave
    nothing; removals leave a clearable leftover; identifications leave a
    leftover that is clearable or uncleared according as a later change
    restores the start.  A leftover of a removal in one relation is not
    cleared by a change of the other.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [leftover_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/changes.py#L58) | leftover_counts(state: DState) | How many changes 'state' has, and how many of each leftover outcome. |
| [other_clears](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/changes.py#L73) | other_clears(state: DState, change: Change) | Would a change of the other relation restore 'state' after this removal?  'False' when 'change' is not a removal, and when no later change of the other relation restores 'state'. |
| [tagged_perform](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/changes.py#L89) | tagged_perform(tagged: Tagged, change: Change) | Perform 'change' on a tagged state: the leftover of this change becomes the tag. |

## cost

[code/tenth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/cost.py)

```text
The fewest changes that reach a result, under the tenth seed.

Cited from the ninth derivation (`ninth.cost`) and re-checked
    Under C-L1 the fewest changes is the size: leftover is not an assertion
    and is not counted.  `cost`, `part_costs`, `raises_by_one` and
    `GIVEN_SIZE` survive and are imported.

Derived (paper, `lean4/Tenth/Compare.lean`)
    Under C-L2 the fewest changes to a tagged result is its tagged depth,
    which can exceed the ninth's size (witness: the one-term state asserting
    nothing, tagged with a clearable leftover, costs 3 against size 1).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [tagged_cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/cost.py#L32) | tagged_cost(expl: TaggedExploration, tagged: Tagged) | Fewest changes from the empty beginning to 'tagged' under C-L2, or 'None' if unreached. |

## evidence

[code/tenth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py)

```text
Writes `evidence/tenth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_tenth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on leftover.

Cited from the ninth derivation (`ninth.explore`, `ninth.orbits`, `ninth.cost`,
`ninth.reach`) and re-checked by computation
    The tenth exploration under C-L1 is the ninth's: the results, rounds and
    shortest-sequence counts must agree at the same bound.  Completeness
    within the bound is the ninth's independent count.  Leftover is filled
    on every performed change.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L66) | bound, rounds, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, tagged_bound, tagged_rounds, layers_upto, count_upto, count_total_upto; methods: runs | The declared bounds of one evidence run.  Under C-L1 the results of round 'r' are the ninth's, so the bound is on terms and on rounds together as there.  The unchosen tagged reading is explored at 'tagged_bound' terms and 'tagged_rounds' rounds. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L92) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [compare_with_ninth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L97) | compare_with_ninth(expl: Exploration) | The tenth's results against the ninth's at the same bound and rounds. |
| [ninth_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L132) | ninth_ok(block: dict[str, object]) | The comparison with the ninth has no disagreement. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L150) | write_given(out: Path) | 'given.json': the empty beginning, leftover of its one change, witnesses for the three outcomes. |
| [write_leftovers](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L191) | write_leftovers(out: Path, expl: Exploration, tag: str) | 'leftovers_&lt;tag&gt;.csv' and the leftover check of one exploration. |
| [leftover_summary](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L215) | leftover_summary(edges: LeftoverCheck) | The leftover check as a JSON object.  Disagreement lists empty on correct code. |
| [leftovers_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L238) | leftovers_ok(block: dict[str, object]) | The leftover classification of one run has no disagreement.  All three outcomes are inhabited once the bound and rounds hold a two-term state with an assertion between the terms (round 4); smaller runs may see only additions and removals, or only additions. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L258) | write_run(out: Path, bound: int, rounds: int, plan: Plan, keep_log: bool=False) | One C-L1 exploration: leftover classification and the ninth comparison. |
| [write_tagged](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L321) | write_tagged(out: Path, bound: int, rounds: int) | The unchosen reading C-L2: tagged results, cost not the size. |
| [tagged_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L354) | tagged_ok(block: dict[str, object]) | C-L2 has extra results and a cost that is not the size. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/evidence.py#L365) | write_all(out: Path, plan: Plan \| None=None) | Every computed file of 'evidence/tenth/'. |

## explore

[code/tenth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py)

```text
Attempting every change of the tenth seed, recording leftover, and the unchosen tagged reading.

Given by the tenth seed
    Attempt every change, fewest additions first.  After every change, record
    what that change leaves.

Cited from the ninth derivation (`ninth.explore`) and re-checked
    The protocol, the bound, the frontier and the shortest-sequence counts
    mention no leftover: they survive and are imported.  Under C-L1 the
    exploration is the ninth's, with leftover filled on every attempt.
    `cycle` is imported.  The unchosen tagged reading is explored afresh.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L48) | state, change, outcome, beyond, xrx, xsx, leftover; methods: | One attempted change of the tenth seed: the ninth's record plus leftover. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L60) | attempt(state: DState, change: Change, bound: int) | Attempt 'change' on 'state' and record leftover.  Every change is performed. |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L69) | start, bound, rounds, depth, new_per_round, attempts_per_round, xrx_per_round, xsx_per_round, leftover_per_round, frontier, log; methods: last_new_round, awaiting | The ninth's exploration with leftover filled on every kept attempt. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L95) | explore(start: DState, bound: int, rounds: int=100, keep_log: bool=False) | The ninth's exploration, leftover recorded on every attempt when the log is kept.  Results, rounds and the frontier are the ninth's (C-L1).  Leftover of every performed change within the bound is available through 'performed' even when the log is empty. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L130) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L147) | count_shortest_sequences(expl: Exploration) | How many shortest sequences reach each explored result from the start. |
| [leftover_performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L164) | leftover_performed(expl: Exploration) | Every change within the bound, with its leftover outcome. |
| [TaggedExploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L171) | start, bound, rounds, depth, new_per_round; methods: | Exploration under the unchosen reading C-L2: results are tagged states. |
| [tagged_order](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L181) | tagged_order(tagged: Tagged) | A fixed order on tagged states. |
| [explore_tagged](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L186) | explore_tagged(bound: int, rounds: int=100) | Breadth-first from the empty beginning, tagging each arrival with leftover. |
| [tagged_performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/explore.py#L211) | tagged_performed(expl: TaggedExploration) | Every change within the bound on every tagged result whose changes were attempted. |

## follows

[code/tenth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/follows.py)

```text
Statements about leftover, and witnesses that they do not follow (tenth seed).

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
| [leaves_nothing](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/follows.py#L56) | leaves_nothing(leftover: LeftOver) | The change left nothing. |
| [leaves_clearable](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/follows.py#L61) | leaves_clearable(leftover: LeftOver) | The change left a leftover that a later change of the four kinds can clear. |
| [leaves_uncleared](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/follows.py#L66) | leaves_uncleared(leftover: LeftOver) | The change left a leftover that none of the four kinds can clear. |
| [LeftoverVerdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/follows.py#L79) | name, holds_at, fails_at; methods: follows | Where a leftover statement first holds and first fails among performed changes. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/follows.py#L92) | verdicts(expl: Exploration) | The ninth's state-statements, on this exploration (C-L1: the same results). |
| [leftover_verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/follows.py#L111) | leftover_verdicts(expl: Exploration) | For each leftover statement, the earliest change where it holds and where it fails. |

## invariants

[code/tenth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/invariants.py)

```text
Checks that leftover outcomes split the ninth's changes as declared.

Derived (paper, `lean4/Tenth/`)
    Every performed change has exactly one leftover outcome.  Additions leave
    nothing.  Removals leave a clearable leftover, cleared by adding that
    assertion and not by a change of the other relation.  Identifications
    leave a leftover that is clearable exactly when a later change restores
    the start.

Derived (paper D8), and checked here independently of `leftover_of`
    An identification is restored by one later change exactly when one of
    the two identified terms is bare: in no assertion of either relation, as
    either term of the pair.  One change back to the start's number of terms
    must add a term, and an added term is bare, so the start must be the
    outcome plus one bare term.  Identifying two terms that are not bare
    keeps the count of bare terms, and adding one raises it, so no one
    change restores the start; identifying a bare term into another leaves
    the other's assertions as they were, and adding a bare term restores the
    start.  `bare_criterion` computes that from the start alone, without
    performing any change, and `check_leftovers` compares it with the
    search `leftover_of` makes.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [bare](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/invariants.py#L38) | bare(state: DState, t: int) | Is term 't' in no assertion of either relation, as either term of the pair? |
| [bare_criterion](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/invariants.py#L46) | bare_criterion(state: DState, change: Change) | The leftover of an identification by D8's criterion: clearable iff one of the two terms is bare. |
| [LeftoverCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/invariants.py#L54) | checked, nothing_left, clearable, uncleared, additions_not_nothing, removals_not_clearable, other_relation_cleared, identify_disagreements, clearing_failed; methods: | What 'check_leftovers' records.  Disagreement lists are empty on correct code. |
| [check_leftovers](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/invariants.py#L68) | check_leftovers(expl: Exploration) | Classify every performed change within the bound and record disagreements. |

## leanreport

[code/tenth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/leanreport.py)

```text
`python -m tenth.leanreport`: build `lean4/` and record what the tenth library rests on.

Writes `evidence/tenth/lean_axioms.txt`: the outcome of `lake build` (all
ten libraries), the output of `#print axioms` for every theorem the tenth
paper cites (the file `Tenth/Axioms.lean`), and a scan of all Lean sources
for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on leftover.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/leanreport.py#L24) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/leanreport.py#L49) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## leftover

[code/tenth/leftover.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/leftover.py)

```text
Leftover outcomes of a change of the tenth seed.

Given by the tenth seed
    After every change, record what that change leaves.  A leftover is not
    an assertion.  Nothing left, a leftover that a later change of the four
    kinds can clear, and a leftover that none of them can, are three
    outcomes.  Declare which, for every change.

Chosen here (reading C-L1 of the paper)
    Leftover is recorded on the change, not as a field of the result.  The
    leftover of a change from `S` to `T` is:

    * an addition (a term, or an assertion of either relation): nothing
      left — the added thing is a term or an assertion;
    * a removal: a leftover that adding that same assertion clears;
    * an identification: a leftover that a later change can clear if some
      one change of the four kinds on `T` restores `S` (up to writing), and
      a leftover that none of them can otherwise.

Cited from the ninth derivation (`ninth.changes`, `ninth.state`) and re-checked
    `perform`, `changes`, `Kind` and `same` mention no leftover: they survive
    and are imported.  Leftover is not a third multiplicity beside `r` and
    `s` (the state is the ninth's).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [LeftOver](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/leftover.py#L42) | ; methods: | The three leftover outcomes the seed names, in the seed's order. |
| [other_relation](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/leftover.py#L53) | other_relation(rel: str) | The other of the two relations. |
| [clearing_change](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/leftover.py#L62) | clearing_change(change: Change) | The later change that restores a removal: adding that same assertion.  'None' when 'change' is not a removal. |
| [restores_in_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/leftover.py#L72) | restores_in_one(state: DState, change: Change) | Does some one later change of the four kinds restore 'state' (up to writing)? |
| [leftover_of](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/leftover.py#L78) | leftover_of(state: DState, change: Change) | Which of the three outcomes 'change' on 'state' has (C-L1). |

## reach

[code/tenth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/reach.py)

```text
Reachability between results of the tenth seed.

Cited from the ninth derivation (`ninth.reach`) and re-checked
    Under C-L1 a result reaches another exactly when the other has a term or
    the first is empty: leftover is not in the state, so the criterion
    survives and is imported.

Derived
    Under C-L2 tagged reachability follows the tagged changes: a tag does
    not block later changes of either relation, but two tags on one ninth
    state are different results.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [tagged_reachable](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/reach.py#L31) | tagged_reachable(expl: TaggedExploration, start: Tagged, end: Tagged) | Is 'end' among the tagged results reached from 'start' in this exploration?  The exploration is from the empty beginning; 'start' must be that beginning for the recorded depths to apply.  Used as a witness that several tags on one ninth state are reached, not as a closed criterion. |

## state

[code/tenth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/state.py)

```text
Two-relation states without names, and the unchosen tagged reading (tenth seed).

Given by the tenth seed
    The state is the ninth's: terms, a multiplicity per ordered pair in `r`
    and in `s`, nothing given.  A leftover is not an assertion.

Chosen here (C-L1)
    A result is a two-relation state up to sameness, as under the ninth.
    Leftover is not a field of the state.

Unchosen, kept (C-L2)
    A result is a ninth state together with the leftover of the incoming
    change; the beginning is tagged "nothing left".  `Tagged` is that pair.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Tagged](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/state.py#L74) | state, leftover; methods: n, size | A ninth state with leftover status (unchosen reading C-L2). |
| [tagged_start](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/tenth/state.py#L91) | tagged_start() | The empty beginning, tagged nothing left (no incoming change). |
