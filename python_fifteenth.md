# Python package reference: fifteenth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/fifteenth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/__init__.py)

```text
fifteenth: the seed of `prompt/fifteenth/seed_prompt.md`, reaching does not admit.

The fifteenth seed is the ninth (`prompt/ninth/seed_prompt.md`: two relations,
nothing given, four kinds, nothing forbidden) with one passage added: a result
of the changes is reached; whether it is admitted is not given by the
reaching; record for every result whether it is admitted; reaching a result
does not make it admitted.  This package imports from `xry` through `ninth`
only what admission-not-given-by-reaching leaves intact (the ninth's empty
two-relation state, the four kinds, the size as the cost, the has-a-term
criterion), and defines afresh the admission record, whether it is an
assertion of either relation, whether admitting is one of the four kinds,
whether every reached result can be admitted, and the unchosen tagged
reading.  Each module's docstring says which notions are given by the seed,
which are cited from an earlier derivation and re-checked (and whether they
survive a reached result not thereby admitted), and which are readings chosen
here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/fifteenth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/__main__.py)

```text
`python -m fifteenth`: regenerate the computed files of `evidence/fifteenth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one C-A1 exploration passes. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/__main__.py#L39) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## admission

[code/fifteenth/admission.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/admission.py)

```text
Admission records of a result of the fifteenth seed.

Given by the fifteenth seed
    A result of the changes is reached.  Whether it is admitted is not given
    by the reaching.  Record for every result whether it is admitted.
    Reaching a result does not make it admitted.

Chosen here (reading C-A1 of the paper)
    Admission is recorded with the result as extra data, not as a field of
    the two-relation state.  Reaching leaves the record as not-admitted.
    Every reached result can be admitted by a record that is not a change of
    the four kinds.  Admission names no relation.

Cited from the ninth derivation (`ninth.changes`, `ninth.state`) and re-checked
    `perform`, `changes`, `Kind` and `same` mention no admission: they survive
    and are imported.  Admission is not a third multiplicity beside `r` and
    `s` (the state is the ninth's).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Admission](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/admission.py#L36) | admitted; methods: written, is_xry, is_xsy, is_assertion, is_change, is_of_relation | Whether a result is admitted: neither 'xry' nor 'xsy'. |
| [not_admitted_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/admission.py#L70) | not_admitted_record() | The admission record that reaching leaves: not admitted. |
| [admitted_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/admission.py#L75) | admitted_record() | The admission record that can be assigned independently of reaching. |
| [other_relation](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/admission.py#L80) | other_relation(rel: str) | The other of the two relations. |
| [admission_of_reaching](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/admission.py#L89) | admission_of_reaching(_state: object) | Which admission record reaching leaves (C-A1).  Reaching does not admit. |
| [can_admit](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/admission.py#L94) | can_admit(_state: object) | Can this reached result be admitted?  Yes: admission is not given by the reaching. |
| [admission_is_a_kind](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/admission.py#L99) | admission_is_a_kind(record: Admission) | Is admitting an object of one of the four kinds?  Never: admission is not a term and not an assertion. |

## changes

[code/fifteenth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/changes.py)

```text
Changes of the fifteenth seed: the ninth's four kinds, each reaching a not-admitted result.

Given by the fifteenth seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  A result of the changes is reached.
    Reaching a result does not make it admitted.

Cited from the ninth derivation (`ninth.changes`) and re-checked
    The list of changes, `perform`, `Kind`, `is_addition` and
    `attempt_counts` mention no admission: they survive and are imported.
    Every change of the ninth is a change of the fifteenth, and conversely.

Derived (paper, `lean4/Fifteenth/`)
    Reaching leaves not-admitted.  Every reached result can be admitted.
    Admission is not an assertion and not a change of the four kinds.
    Admission of one relation does not constrain the other.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [admission_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/changes.py#L54) | admission_counts(state: DState) | How many changes 'state' has, how many outcomes reaching admits, how many it does not.  Reaching never admits, so the second figure is 0 and the third is the number of changes. |
| [tagged_perform](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/changes.py#L72) | tagged_perform(tagged: Tagged, change: Change) | Perform 'change' on a tagged state: reaching leaves the outcome not admitted. |
| [tagged_admit](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/changes.py#L78) | tagged_admit(tagged: Tagged) | Record admission of the same ninth state (C-A2; not a change of the four kinds). |
| [admission_of_outcome](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/changes.py#L83) | admission_of_outcome(state: DState, change: Change) | The admission record of the outcome of 'change' on 'state' (C-A1). |

## cost

[code/fifteenth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/cost.py)

```text
The fewest changes that reach a result, under the fifteenth seed.

Cited from the ninth derivation (`ninth.cost`) and re-checked
    Under C-A1 the fewest changes is the size: admission is not an assertion
    and is not counted.  `cost`, `part_costs`, `raises_by_one` and
    `GIVEN_SIZE` survive and are imported.

Derived (paper, `lean4/Fifteenth/Compare.lean`)
    Under C-A2 the fewest steps to a tagged result is its tagged depth,
    which can exceed the ninth's size (witness: the one-term state asserting
    nothing, tagged admitted, costs 2 against size 1).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [tagged_cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/cost.py#L32) | tagged_cost(expl: TaggedExploration, tagged: Tagged) | Fewest steps from the empty beginning to 'tagged' under C-A2, or 'None' if unreached. |

## evidence

[code/fifteenth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py)

```text
Writes `evidence/fifteenth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_fifteenth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on admission.

Cited from the ninth derivation (`ninth.explore`, `ninth.orbits`, `ninth.cost`,
`ninth.reach`) and re-checked by computation
    The fifteenth exploration under C-A1 is the ninth's: the results, rounds
    and shortest-sequence counts must agree at the same bound.  Completeness
    within the bound is the ninth's independent count.  Admission is filled
    on every reached result as not-admitted.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L67) | bound, rounds, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, tagged_bound, tagged_rounds, layers_upto, count_upto, count_total_upto; methods: runs | The declared bounds of one evidence run.  Under C-A1 the results of round 'r' are the ninth's, so the bound is on terms and on rounds together as there.  The unchosen tagged reading is explored at 'tagged_bound' terms and 'tagged_rounds' rounds. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L93) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [compare_with_ninth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L98) | compare_with_ninth(expl: Exploration) | The fifteenth's results against the ninth's at the same bound and rounds. |
| [ninth_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L133) | ninth_ok(block: dict[str, object]) | The comparison with the ninth has no disagreement. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L151) | write_given(out: Path) | 'given.json': the empty beginning, admission of its one change, witnesses. |
| [write_admissions](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L200) | write_admissions(out: Path, expl: Exploration, tag: str) | 'admissions_&lt;tag&gt;.csv' and the admission check of one exploration. |
| [admission_summary](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L225) | admission_summary(edges: AdmissionCheck) | The admission check as a JSON object.  Disagreement lists empty on correct code. |
| [admissions_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L249) | admissions_ok(block: dict[str, object]) | The admission classification of one run has no disagreement. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L267) | write_run(out: Path, bound: int, rounds: int, plan: Plan, keep_log: bool=False) | One C-A1 exploration: admission classification and the ninth comparison. |
| [write_tagged](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L332) | write_tagged(out: Path, bound: int, rounds: int) | The unchosen reading C-A2: tagged results, cost not the size. |
| [tagged_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L375) | tagged_ok(block: dict[str, object]) | C-A2 has extra results and a cost that is not the size. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/evidence.py#L387) | write_all(out: Path, plan: Plan \| None=None) | Every computed file of 'evidence/fifteenth/'. |

## explore

[code/fifteenth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py)

```text
Attempting every change of the fifteenth seed, recording admission, and the unchosen tagged reading.

Given by the fifteenth seed
    Attempt every change, fewest additions first.  A result of the changes is
    reached.  Reaching a result does not make it admitted.

Cited from the ninth derivation (`ninth.explore`) and re-checked
    The protocol, the bound, the frontier and the shortest-sequence counts
    mention no admission: they survive and are imported.  Under C-A1 the
    exploration is the ninth's, with admission filled on every result.
    `cycle` is imported.  The unchosen tagged reading is explored afresh.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L49) | state, change, outcome, beyond, xrx, xsx, admission; methods: | One attempted change of the fifteenth seed: the ninth's record plus admission of the outcome. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L61) | attempt(state: DState, change: Change, bound: int) | Attempt 'change' on 'state' and record that reaching does not admit.  Every change is performed. |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L78) | start, bound, rounds, depth, new_per_round, attempts_per_round, xrx_per_round, xsx_per_round, admission_per_round, frontier, log; methods: last_new_round, awaiting | The ninth's exploration with admission filled on every kept attempt. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L104) | explore(start: DState, bound: int, rounds: int=100, keep_log: bool=False) | The ninth's exploration, admission recorded on every attempt when the log is kept.  Results, rounds and the frontier are the ninth's (C-A1).  Admission of every reached result is not-admitted. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L151) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L156) | count_shortest_sequences(expl: Exploration) | How many shortest sequences reach each explored result from the start. |
| [admission_performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L161) | admission_performed(expl: Exploration) | Every change within the bound, with the admission record of its outcome. |
| [TaggedExploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L168) | start, bound, rounds, depth, new_per_round; methods: | Exploration under the unchosen reading C-A2: results are tagged states. |
| [tagged_order](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L178) | tagged_order(tagged: Tagged) | A fixed order on tagged states. |
| [explore_tagged](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L183) | explore_tagged(bound: int, rounds: int=100) | Breadth-first from the empty beginning; changes leave not-admitted, then admission is recorded. |
| [tagged_performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/explore.py#L213) | tagged_performed(expl: TaggedExploration) | Every admission-record and every change within the bound on tagged results whose steps were attempted. |

## follows

[code/fifteenth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/follows.py)

```text
Statements about admission records, and witnesses that they do not follow.

Computed.  A statement about a *result* does not follow when some reached
result satisfies it and some reached result violates it.  The ninth's
statements about states are imported and re-checked: admission is not in the
state, so their verdicts are the ninth's.

Cited from the ninth derivation (`ninth.follows`) and re-checked
    Every statement about a two-relation state mentions no admission: the
    verdicts survive.  No tested statement holds in every result (9:D14).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [is_not_admitted](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/follows.py#L57) | is_not_admitted(record: Admission) | Reaching left the result not admitted. |
| [is_admitted](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/follows.py#L62) | is_admitted(record: Admission) | The result is admitted. |
| [is_assertion_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/follows.py#L67) | is_assertion_record(record: Admission) | The admission record is an assertion of 'r' or of 's'. |
| [can_be_admitted](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/follows.py#L72) | can_be_admitted(record: Admission) | The reached result can be admitted.  Independent of the record reaching left. |
| [AdmissionVerdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/follows.py#L87) | name, holds_at, fails_at; methods: follows | Where an admission statement first holds and first fails among reached results. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/follows.py#L100) | verdicts(expl: Exploration) | The ninth's state-statements, on this exploration (C-A1: the same results). |
| [admission_verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/follows.py#L119) | admission_verdicts(expl: Exploration) | For each admission statement, the earliest result where it holds and where it fails. |

## invariants

[code/fifteenth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/invariants.py)

```text
Checks that admission records behave as declared.

Derived (paper, `lean4/Fifteenth/`)
    Reaching a result does not admit it.  Every reached result can be
    admitted.  Admission is not an assertion of `r` or of `s` and is not one
    of the four kinds.  Admission of a result with something in `r` only is
    the same record as admission of a result with something in `s` only.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [AdmissionCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/invariants.py#L28) | checked, not_admitted, admitted, reaching_admits, cannot_admit, assertion_records, kind_records, of_relation, cross_relation_disagree; methods: | What 'check_admissions' records.  Disagreement lists are empty on correct code. |
| [check_admissions](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/invariants.py#L42) | check_admissions(expl: Exploration) | Classify every reached outcome within the bound and record disagreements. |

## leanreport

[code/fifteenth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/leanreport.py)

```text
`python -m fifteenth.leanreport`: build `lean4/` and record what the fifteenth library rests on.

Writes `evidence/fifteenth/lean_axioms.txt`: the outcome of `lake build` (all
fifteen libraries), the output of `#print axioms` for every theorem the
fifteenth paper cites (the file `Fifteenth/Axioms.lean`), and a scan of all
Lean sources for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on admission.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/leanreport.py#L24) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/leanreport.py#L49) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## reach

[code/fifteenth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/reach.py)

```text
Reachability between results of the fifteenth seed.

Cited from the ninth derivation (`ninth.reach`) and re-checked
    Under C-A1 a result reaches another exactly when the other has a term or
    the first is empty: admission is not in the state, so the criterion
    survives and is imported.

Derived
    Under C-A2 tagged reachability follows the tagged steps: admission does
    not block later changes of either relation, but admitted and not-admitted
    copies of one ninth state are different results.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [tagged_reachable](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/reach.py#L31) | tagged_reachable(expl: TaggedExploration, start: Tagged, end: Tagged) | Is 'end' among the tagged results reached from 'start' in this exploration?  The exploration is from the empty beginning; 'start' must be that beginning for the recorded depths to apply.  Used as a witness that both admission records on one ninth state are reached, not as a closed criterion. |

## state

[code/fifteenth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/state.py)

```text
Two-relation states without names, and the unchosen tagged reading (fifteenth seed).

Given by the fifteenth seed
    The state is the ninth's: terms, a multiplicity per ordered pair in `r`
    and in `s`, nothing given.  Admission is not an assertion.

Chosen here (C-A1)
    A result is a two-relation state up to sameness, as under the ninth.
    Admission is not a field of the state.

Unchosen, kept (C-A2)
    A result is a ninth state together with an admission record; the
    beginning is not admitted.  `Tagged` is that pair.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Tagged](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/state.py#L74) | state, admission; methods: n, size, admitted | A ninth state with an admission record (unchosen reading C-A2). |
| [tagged_start](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fifteenth/state.py#L96) | tagged_start() | The empty beginning, not admitted (reaching has not yet happened). |
