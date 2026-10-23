# Python package reference: eleventh

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/eleventh/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/__init__.py)

```text
eleventh: the seed of `prompt/eleventh/seed_prompt.md`, writings that can collide.

The eleventh seed is the ninth (`prompt/ninth/seed_prompt.md`: two relations,
nothing given, four kinds, nothing forbidden) with one passage added: a
writing of terms may give two terms the same letter while they remain two
terms, and assertions are read from the writing.  This package imports from
`xry` through `ninth` only what writing leaves intact (the ninth's empty
two-relation state, the four kinds, the size as the cost, the has-a-term
criterion), and defines afresh the writing, when it determines the
assertions, coarser writings, and the unchosen labeled reading.  Each
module's docstring says which notions are given by the seed, which are cited
from an earlier derivation and re-checked (and whether they survive a
writing that can collide terms it does not identify), and which are readings
chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/eleventh/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/__main__.py)

```text
`python -m eleventh`: regenerate the computed files of `evidence/eleventh/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one C-W1 exploration passes. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/__main__.py#L37) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/eleventh/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/changes.py)

```text
Changes of the eleventh seed: the ninth's four kinds; writing is not a change.

Given by the eleventh seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  A writing of terms may give two
    terms the same letter while they remain two terms — that is not a
    change.

Cited from the ninth derivation (`ninth.changes`) and re-checked
    The list of changes, `perform`, `Kind`, `is_addition` and
    `attempt_counts` mention no writing: they survive and are imported.
    Every change of the ninth is a change of the eleventh, and conversely.
    Identifying two terms drops a term; writing them the same does not.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [labeled_of](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/changes.py#L49) | labeled_of(state: DState) | Each distinct writing of 'state', as a labeled result (C-W2).  Writings that an automorphism of the state carries onto each other label the same result (they differ only in how the terms are written), so it is the orbits of the writings under the state's automorphisms, not every restricted-growth string, that count.  At two terms every writing is its own orbit, so this agrees with the earlier per-writing reading there. |

## cost

[code/eleventh/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/cost.py)

```text
The fewest changes that reach a result, under the eleventh seed.

Cited from the ninth derivation (`ninth.cost`) and re-checked
    Under C-W1 the fewest changes is the size: a writing is not an assertion
    and is not counted.  `cost`, `part_costs`, `raises_by_one` and
    `GIVEN_SIZE` survive and are imported.

Derived (paper, `lean4/Eleventh/Compare.lean`)
    Under C-W2 the fewest changes to a labeled result is still the ninth's
    size of the underlying state (a writing is not a change); the count of
    labeled results is larger.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [labeled_cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/cost.py#L32) | labeled_cost(expl: LabeledExploration, labeled: Labeled) | Fewest changes from the empty beginning to 'labeled' under C-W2, or 'None' if unreached. |

## evidence

[code/eleventh/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py)

```text
Writes `evidence/eleventh/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_eleventh.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on writing.

Cited from the ninth derivation (`ninth.explore`, `ninth.orbits`, `ninth.cost`,
`ninth.reach`) and re-checked by computation
    The eleventh exploration under C-W1 is the ninth's: the results, rounds
    and shortest-sequence counts must agree at the same bound.  Completeness
    within the bound is the ninth's independent count.  Writings are filled
    on every explored result.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L73) | bound, rounds, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, labeled_bound, labeled_rounds, layers_upto, count_upto, count_total_upto; methods: runs | The declared bounds of one evidence run.  Under C-W1 the results of round 'r' are the ninth's, so the bound is on terms and on rounds together as there.  The unchosen labeled reading is explored at 'labeled_bound' terms and 'labeled_rounds' rounds. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L99) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [compare_with_ninth](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L104) | compare_with_ninth(expl: Exploration) | The eleventh's results against the ninth's at the same bound and rounds. |
| [ninth_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L139) | ninth_ok(block: dict[str, object]) | The comparison with the ninth has no disagreement. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L157) | write_given(out: Path) | 'given.json': the empty beginning, writings of small states, witnesses. |
| [perform_identify](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L210) | perform_identify(state: DState) | Identify the first two terms of 'state'. |
| [write_writings](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L224) | write_writings(out: Path, expl: Exploration, tag: str) | 'writings_&lt;tag&gt;.csv' and the writing check of one exploration. |
| [writings_summary](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L249) | writings_summary(edges: WritingCheck) | The writing check as a JSON object.  Disagreement lists empty on correct code. |
| [writings_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L270) | writings_ok(block: dict[str, object]) | The writing classification of one run has no disagreement. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L284) | write_run(out: Path, bound: int, rounds: int, plan: Plan, keep_log: bool=False) | One C-W1 exploration: writing classification and the ninth comparison. |
| [write_labeled](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L345) | write_labeled(out: Path, bound: int, rounds: int) | The unchosen reading C-W2: labeled results, more than the ninth. |
| [labeled_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L390) | labeled_ok(block: dict[str, object]) | C-W2 has extra results; cost of a labeled result is still the size. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/evidence.py#L402) | write_all(out: Path, plan: Plan \| None=None) | Every computed file of 'evidence/eleventh/'. |

## explore

[code/eleventh/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/explore.py)

```text
Attempting every change of the eleventh seed, and the unchosen labeled reading.

Given by the eleventh seed
    Attempt every change, fewest additions first.  A writing of terms may
    collide two terms that remain two; that is not a change.

Cited from the ninth derivation (`ninth.explore`) and re-checked
    The protocol, the bound, the frontier and the shortest-sequence counts
    mention no writing: they survive and are imported.  Under C-W1 the
    exploration is the ninth's.  `cycle` is imported.  The unchosen labeled
    reading tags each ninth result with every writing of its terms.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/explore.py#L47) | start, bound, rounds, depth, new_per_round, attempts_per_round, xrx_per_round, xsx_per_round, frontier, log; methods: last_new_round, awaiting | The ninth's exploration (C-W1: writings are readings, not results). |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/explore.py#L72) | explore(start: DState, bound: int, rounds: int=100, keep_log: bool=False) | The ninth's exploration.  Results, rounds and the frontier are the ninth's (C-W1). |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/explore.py#L105) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/explore.py#L110) | count_shortest_sequences(expl: Exploration) | How many shortest sequences reach each explored result from the start. |
| [writings_of](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/explore.py#L115) | writings_of(state: DState) | The writings of 'state' (up to renaming letters). |
| [LabeledExploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/explore.py#L121) | start, bound, rounds, depth, new_per_round; methods: | Exploration under the unchosen reading C-W2: results are labeled states. |
| [labeled_order](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/explore.py#L131) | labeled_order(labeled: Labeled) | A fixed order on labeled states. |
| [explore_labeled](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/explore.py#L136) | explore_labeled(bound: int, rounds: int=100) | Each ninth result within the bound, with every writing of its terms.  A writing is not a change, so the round of a labeled result is the ninth's round of its state.  The empty beginning has one writing. |
| [labeled_determines](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/explore.py#L162) | labeled_determines(labeled: Labeled) | Does this labeled result's writing determine its assertions? |

## follows

[code/eleventh/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/follows.py)

```text
Statements about writings, and witnesses that they do not follow (eleventh seed).

Computed.  A statement about a *writing of a result* does not follow when
some (state, writing) pair satisfies it and some pair violates it.  The
ninth's statements about states are imported and re-checked: a writing is
not in the state, so their verdicts are the ninth's.

Cited from the ninth derivation (`ninth.follows`) and re-checked
    Every statement about a two-relation state mentions no writing: the
    verdicts survive.  No tested statement holds in every result (9:D14).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [is_injective](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/follows.py#L57) | is_injective(writing: tuple[int, ...]) | The writing gives every term its own letter. |
| [determines_both](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/follows.py#L62) | determines_both(state: DState, writing: tuple[int, ...]) | The writing determines both relations. |
| [collides](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/follows.py#L67) | collides(state: DState, writing: tuple[int, ...]) | The writing does not determine the assertions. |
| [collides_r_only](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/follows.py#L72) | collides_r_only(state: DState, writing: tuple[int, ...]) | The writing collides in 'r' and determines 's'. |
| [WritingVerdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/follows.py#L86) | name, holds_at, fails_at; methods: follows | Where a writing statement first holds and first fails among (state, writing) pairs. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/follows.py#L99) | verdicts(expl: Exploration) | The ninth's state-statements, on this exploration (C-W1: the same results). |
| [writing_verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/follows.py#L118) | writing_verdicts(expl: Exploration) | For each writing statement, the earliest pair where it holds and where it fails. |

## invariants

[code/eleventh/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/invariants.py)

```text
Checks that writings determine as declared, and that a collision forbids coarser writings.

Derived (paper, `lean4/Eleventh/`)
    Every injective writing determines.  If a writing does not determine,
    neither does any coarser writing.  A collision of one relation need not
    be a collision of the other.  Identifying two terms drops a term;
    writing them the same does not.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [WritingCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/invariants.py#L23) | checked, injective_writings, determining, colliding, r_not_s, injective_not_determining, coarser_of_collision_determines, identify_kept_both_terms, collide_dropped_a_term; methods: | What 'check_writings' records.  Disagreement lists are empty on correct code. |
| [check_writings](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/invariants.py#L37) | check_writings(expl: Exploration) | Classify every writing of every explored result and record disagreements. |

## leanreport

[code/eleventh/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/leanreport.py)

```text
`python -m eleventh.leanreport`: build `lean4/` and record what the eleventh library rests on.

Writes `evidence/eleventh/lean_axioms.txt`: the outcome of `lake build` (all
eleven libraries), the output of `#print axioms` for every theorem the
eleventh paper cites (the file `Eleventh/Axioms.lean`), and a scan of all
Lean sources for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on writing.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/leanreport.py#L24) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/leanreport.py#L49) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## reach

[code/eleventh/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/reach.py)

```text
Reachability between results of the eleventh seed.

Cited from the ninth derivation (`ninth.reach`) and re-checked
    Under C-W1 a result reaches another exactly when the other has a term or
    the first is empty: a writing is not in the state, so the criterion
    survives and is imported.

Derived
    Under C-W2 labeled reachability follows the underlying state: a writing
    does not block later changes of either relation, but two writings on one
    ninth state are different results.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [labeled_reachable](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/reach.py#L31) | labeled_reachable(expl: LabeledExploration, start: Labeled, end: Labeled) | Is 'end' among the labeled results reached from 'start' in this exploration?  The exploration is from the empty beginning; 'start' must be that beginning for the recorded depths to apply.  Used as a witness that several writings on one ninth state are reached, not as a closed criterion. |

## state

[code/eleventh/state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/state.py)

```text
Two-relation states without names, and the unchosen labeled reading (eleventh seed).

Given by the eleventh seed
    The state is the ninth's: terms, a multiplicity per ordered pair in `r`
    and in `s`, nothing given.  A writing of terms may collide two terms
    that remain two.

Chosen here (C-W1)
    A result is a two-relation state up to sameness, as under the ninth.
    A writing is not a field of the state.

Unchosen, kept (C-W2)
    A result is a ninth state together with a writing of its terms (up to
    renaming letters).  `Labeled` is that pair.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Labeled](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/state.py#L73) | state, writing; methods: n, size | A ninth state with a writing of its terms (unchosen reading C-W2). |
| [labeled_start](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/state.py#L94) | labeled_start() | The empty beginning, with its only writing. |

## writing

[code/eleventh/writing.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py)

```text
Writings of a state's terms, determination, and coarser writings (eleventh seed).

Given by the eleventh seed
    A writing of terms may give two terms the same letter while they remain
    two terms.  Assertions are read from the writing.  If two terms are
    written the same and their assertions differ, the writing does not
    determine the assertions.

Chosen here (reading C-W1 of the paper)
    A writing is a function from a result's terms to letters, not a field of
    the result.  Letters are renamed so a writing is a restricted growth
    string.  The writing determines the assertions exactly when, in each
    relation, the multiplicity is constant on every rectangle of pairs of
    terms that share a pair of letters.  A writing `w'` is coarser than `w`
    when it writes together every pair `w` writes together, and possibly
    more.

Cited from the ninth derivation (`ninth.state`) and re-checked
    `DState`, `same` and `swap` mention no writing: they survive and are
    imported.  A writing is not a third multiplicity beside `r` and `s`
    (the state is the ninth's).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [writings](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L48) | writings(n: int) | Restricted growth strings of length 'n': writings up to renaming letters. |
| [bell](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L72) | bell(n: int) | How many writings of 'n' terms there are, up to renaming letters. |
| [restricted_growth](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L77) | restricted_growth(writing: tuple[int, ...]) | The writing with letters renamed by first occurrence (its class up to renaming letters). |
| [permute_writing](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L88) | permute_writing(writing: tuple[int, ...], p: tuple[int, ...]) | The writing after the terms are rewritten by 'p' (term 't' becomes term 'p[t]').  In the same convention as 'rewrite': the letter of term 't' moves to term 'p[t]', so the result is read back up to renaming letters. |
| [automorphisms](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L101) | automorphisms(state: DState) | The term permutations that leave 'state' unchanged (its automorphisms). |
| [writing_orbits](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L106) | writing_orbits(state: DState) | One writing of 'state' per orbit under its automorphisms — its distinct labeled writings.  Two writings that a term-automorphism of 'state' carries onto each other (up to renaming letters) label the same result, since results that differ only in how their terms are written are the same. |
| [orbit_count_burnside](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L124) | orbit_count_burnside(state: DState) | The number of distinct writings by Burnside's count, independent of 'writing_orbits'.  The number of orbits of the writings under the automorphisms equals the average, over the automorphisms, of the writings each one fixes. |
| [injective](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L137) | injective(writing: tuple[int, ...]) | Does every term have a letter no other term has? |
| [determines_rel](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L152) | determines_rel(state: DState, writing: tuple[int, ...], rel: str) | Does 'writing' determine the assertions of one relation? |
| [determines](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L161) | determines(state: DState, writing: tuple[int, ...]) | Does 'writing' determine the assertions of both relations? |
| [coarser_than](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L166) | coarser_than(writing: tuple[int, ...], coarser: tuple[int, ...]) | Does 'coarser' write together every pair 'writing' writes together? |
| [read_from](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L179) | read_from(state: DState, writing: tuple[int, ...]) | The letter-pair multiplicities, or 'None' when the writing does not determine. |
| [terms_after_writing](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/eleventh/writing.py#L192) | terms_after_writing(state: DState, writing: tuple[int, ...]) | How many terms remain after the writing.  A writing is not identifying. |
