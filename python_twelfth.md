# Python package reference: twelfth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/twelfth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/__init__.py)

```text
twelfth: the seed of `prompt/twelfth/seed_prompt.md`, identification records.

The twelfth seed is the ninth (`prompt/ninth/seed_prompt.md`: two relations,
nothing given, four kinds, nothing forbidden) with one passage added:
identifying two terms records, for each relation, which assertions of those
two terms become one assertion, and the record is kept with the result.
This package imports from `xry` through `ninth` only what the record leaves
intact (the ninth's empty two-relation state, the four kinds, the size as
the cost, the has-a-term criterion), and defines afresh the identification
record, whether it is determined by one relation, whether a later change
restores what it lists, and the unchosen recorded reading.  Each module's
docstring says which notions are given by the seed, which are cited from an
earlier derivation and re-checked (and whether they survive a kept
per-relation identification record), and which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/twelfth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/__main__.py)

```text
`python -m twelfth`: regenerate the computed files of `evidence/twelfth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one C-M1 exploration passes. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/__main__.py#L37) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/twelfth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/changes.py)

```text
Changes of the twelfth seed: the ninth's four kinds, each identification with a record.

Given by the twelfth seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  Identifying two terms records, for
    each relation, which assertions of those two terms become one assertion.

Cited from the ninth derivation (`ninth.changes`) and re-checked
    The list of changes, `perform`, `Kind`, `is_addition` and
    `attempt_counts` mention no record: they survive and are imported.
    Every change of the ninth is a change of the twelfth, and conversely.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [record_of_change](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/changes.py#L48) | record_of_change(state: object, change: Change) | The identification record of 'change' on 'state', or 'None' when it is not an identification. |
| [recorded_perform](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/changes.py#L59) | recorded_perform(recorded: Recorded, change: Change) | The C-M2 outcome: identifications attach a new record; other kinds keep it. |

## cost

[code/twelfth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/cost.py)

```text
The fewest changes that reach a result, under the twelfth seed.

Cited from the ninth derivation (`ninth.cost`) and re-checked
    Under C-M1 the fewest changes is the size: a record is not an assertion
    and is not counted.  `cost`, `part_costs`, `raises_by_one` and
    `GIVEN_SIZE` survive and are imported.

Derived (paper, `lean4/Twelfth/Compare.lean`)
    Under C-M2 the fewest changes to a recorded result is the BFS round, not
    always the ninth's size (an identification that attaches a record costs
    extra).  The count of recorded results is larger.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [recorded_cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/cost.py#L32) | recorded_cost(expl: RecordedExploration, recorded: Recorded) | Fewest changes from the empty beginning to 'recorded' under C-M2, or 'None' if unreached. |

## evidence

[code/twelfth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py)

```text
Writes `evidence/twelfth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_twelfth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on the identification record.

Cited from the ninth derivation (`ninth.explore`, `ninth.orbits`, `ninth.cost`,
`ninth.reach`) and re-checked by computation
    The twelfth exploration under C-M1 is the ninth's: the results, rounds
    and shortest-sequence counts must agree at the same bound.  Completeness
    within the bound is the ninth's independent count.  Identification
    records are filled on every identification.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L65) | bound, rounds, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, recorded_bound, recorded_rounds, layers_upto, count_upto, count_total_upto; methods: runs | The declared bounds of one evidence run.  Under C-M1 the results of round 'r' are the ninth's, so the bound is on terms and on rounds together as there.  The unchosen recorded reading is explored at 'recorded_bound' terms and 'recorded_rounds' rounds. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L91) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [compare_with_ninth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L96) | compare_with_ninth(expl: Exploration) | The twelfth's results against the ninth's at the same bound and rounds. |
| [ninth_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L131) | ninth_ok(block: dict[str, object]) | The comparison with the ninth has no disagreement. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L149) | write_given(out: Path) | 'given.json': the empty beginning, identification records of small states, witnesses. |
| [write_records](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L194) | write_records(out: Path, expl: Exploration, tag: str) | 'records_&lt;tag&gt;.csv' and the record check of one exploration. |
| [records_summary](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L223) | records_summary(edges: RecordCheck) | The record check as a JSON object.  Disagreement lists empty on correct code. |
| [records_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L246) | records_ok(block: dict[str, object]) | The record classification of one run has no disagreement. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L261) | write_run(out: Path, bound: int, rounds: int, plan: Plan, keep_log: bool=False) | One C-M1 exploration: record classification and the ninth comparison. |
| [write_recorded](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L320) | write_recorded(out: Path, bound: int, rounds: int) | The unchosen reading C-M2: recorded results, more than the ninth. |
| [recorded_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L360) | recorded_ok(block: dict[str, object]) | C-M2 has extra results; cost of a recorded identification is not always the size. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/evidence.py#L376) | write_all(out: Path, plan: Plan \| None=None) | Every computed file of 'evidence/twelfth/'. |

## explore

[code/twelfth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py)

```text
Attempting every change of the twelfth seed, recording identification records.

Given by the twelfth seed
    Attempt every change, fewest additions first.  Identifying two terms
    records, for each relation, which assertions of those two terms become
    one assertion.

Cited from the ninth derivation (`ninth.explore`) and re-checked
    The protocol, the bound, the frontier and the shortest-sequence counts
    mention no record: they survive and are imported.  Under C-M1 the
    exploration is the ninth's, with the record filled on every
    identification.  `cycle` is imported.  The unchosen recorded reading is
    explored afresh.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py#L50) | state, change, outcome, beyond, xrx, xsx, record; methods: | One attempted change of the twelfth seed: the ninth's record plus the identification record. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py#L62) | attempt(state: DState, change: Change, bound: int) | Attempt 'change' on 'state' and record the identification record when there is one. |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py#L72) | start, bound, rounds, depth, new_per_round, attempts_per_round, xrx_per_round, xsx_per_round, identifications_per_round, frontier, log; methods: last_new_round, awaiting | The ninth's exploration with identification records filled on identifications. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py#L98) | explore(start: DState, bound: int, rounds: int=100, keep_log: bool=False) | The ninth's exploration, identification records on every identification when the log is kept.  Results, rounds and the frontier are the ninth's (C-M1). |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py#L142) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py#L147) | count_shortest_sequences(expl: Exploration) | How many shortest sequences reach each explored result from the start. |
| [RecordedExploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py#L153) | start, bound, rounds, depth, new_per_round; methods: | Exploration under the unchosen reading C-M2: results carry the identification record. |
| [recorded_order](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py#L163) | recorded_order(recorded: Recorded) | A fixed order on recorded states. |
| [explore_recorded](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py#L170) | explore_recorded(bound: int, rounds: int=100) | Breadth-first from the empty beginning, keeping the identification record with the result. |
| [recorded_performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/explore.py#L195) | recorded_performed(expl: RecordedExploration) | Every change within the bound on every recorded result whose changes were attempted. |

## follows

[code/twelfth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py)

```text
Statements about identification records, and witnesses that they do not follow.

Computed.  A statement about a *record of an identification* does not follow
when some identification satisfies it and some identification violates it.
The ninth's statements about states are imported and re-checked: a record
is not in the state, so their verdicts are the ninth's.

Cited from the ninth derivation (`ninth.follows`) and re-checked
    Every statement about a two-relation state mentions no record: the
    verdicts survive.  No tested statement holds in every result (9:D14).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [empty_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py#L58) | empty_record(state: DState, change: Change, rec: IdentRecord) | The identification recorded nothing asserted among the two terms. |
| [nonempty_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py#L64) | nonempty_record(state: DState, change: Change, rec: IdentRecord) | The identification recorded some asserted pair among the two terms. |
| [differs](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py#L70) | differs(state: DState, change: Change, rec: IdentRecord) | The two relations' records of this identification differ. |
| [r_became_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py#L76) | r_became_one(state: DState, change: Change, rec: IdentRecord) | Two or more 'r' assertions of the two terms became one pair. |
| [restored](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py#L82) | restored(state: DState, change: Change, rec: IdentRecord) | Some one later change restores the start (what the record lists). |
| [determined](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py#L88) | determined(state: DState, change: Change, rec: IdentRecord) | The 'r' record is determined by the 'r' projection. |
| [RecordVerdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py#L105) | name, holds_at, fails_at; methods: follows | Where a record statement first holds and first fails among identifications. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py#L118) | verdicts(expl: Exploration) | The ninth's state-statements, on this exploration (C-M1: the same results). |
| [record_verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py#L137) | record_verdicts(expl: Exploration) | For each record statement, the earliest identification where it holds and where it fails. |
| [record_of_ident](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/follows.py#L155) | record_of_ident(state: DState, change: Change) | The record of an identification change. |

## invariants

[code/twelfth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/invariants.py)

```text
Checks that identification records behave as declared.

Derived (paper, `lean4/Twelfth/`)
    The record of one relation is determined by that relation.  The two
    records can differ.  A non-empty record is not restored by any one
    later change; an empty record of two isolated terms is restored by
    adding a term.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [RecordCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/invariants.py#L29) | checked, identifications, empty_records, nonempty_records, differs, restored_empty, r_not_s, not_determined_by_rel, nonempty_restored, empty_not_restored_isolated, swap_mismatch; methods: | What 'check_records' records.  Disagreement lists are empty on correct code. |
| [check_records](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/invariants.py#L45) | check_records(expl: Exploration) | Classify every identification of every explored result and record disagreements. |

## leanreport

[code/twelfth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/leanreport.py)

```text
`python -m twelfth.leanreport`: build `lean4/` and record what the twelfth library rests on.

Writes `evidence/twelfth/lean_axioms.txt`: the outcome of `lake build` (all
twelve libraries), the output of `#print axioms` for every theorem the
twelfth paper cites (the file `Twelfth/Axioms.lean`), and a scan of all
Lean sources for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on the record.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/leanreport.py#L24) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/leanreport.py#L49) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## reach

[code/twelfth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/reach.py)

```text
Reachability between results of the twelfth seed.

Cited from the ninth derivation (`ninth.reach`) and re-checked
    Under C-M1 a result reaches another exactly when the other has a term or
    the first is empty: a record is not in the state, so the criterion
    survives and is imported.

Derived
    Under C-M2 recorded reachability follows the underlying state plus the
    attached record: two records on one ninth state are different results.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [recorded_reachable](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/reach.py#L30) | recorded_reachable(expl: RecordedExploration, start: Recorded, end: Recorded) | Is 'end' among the recorded results reached from 'start' in this exploration?  The exploration is from the empty beginning; 'start' must be that beginning for the recorded depths to apply. |

## record

[code/twelfth/record.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py)

```text
Per-relation identification records of the twelfth seed.

Given by the twelfth seed
    Identifying two terms records, for each relation, which assertions of
    those two terms become one assertion.  The record is kept with the
    result.

Chosen here (reading C-M1 of the paper)
    The record of identifying `x < y` in one relation is the grouping of
    asserted pairs that mention either term, by the pair they become under
    the identification map.  It is computed from the start and the two
    terms, not stored as a third multiplicity.  "Assertions of those two
    terms" is read as every asserted pair among `{x, y}` (the 2×2 block,
    all becoming the merged loop) together with, for each other term `z`,
    the outgoing pair `(xz, yz)` becoming one pair and the incoming pair
    `(zx, zy)` becoming one pair.  Only pairs with positive multiplicity
    are listed.  Other terms are remembered only by the pattern of which
    of the two pairs were asserted, sorted, so the record is invariant
    under rewriting the other terms.

Cited from the ninth derivation (`ninth.state`, `ninth.changes`) and re-checked
    `perform`, `identify` and `same` mention no record: they survive and
    are imported.  The record is not a third multiplicity beside `r` and
    `s` (the state is the ninth's).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [RelRecord](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py#L52) | loop, outgoing, incoming; methods: is_empty | Which asserted pairs of the two identified terms became one pair, in one relation. |
| [empty_rel](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py#L64) | empty_rel() | The record of a relation that asserted nothing among the two terms. |
| [IdentRecord](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py#L70) | r, s; methods: is_empty, swapped, as_json | The pair of per-relation records of one identification. |
| [other_relation](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py#L92) | other_relation(rel: str) | The other of the two relations. |
| [zero_relation](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py#L101) | zero_relation(state: DState, rel: str) | The same terms with relation 'rel' asserting nothing. |
| [record_rel](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py#L111) | record_rel(state: DState, rel: str, x: int, y: int) | The record of identifying 'x &lt; y' in one relation. |
| [record_of](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py#L133) | record_of(state: DState, x: int, y: int) | The pair of per-relation records of identifying 'x &lt; y' on 'state'. |
| [record_determined_by_rel](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py#L138) | record_determined_by_rel(state: DState, rel: str, x: int, y: int) | Does the record of 'rel' ignore the other relation? |
| [became_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py#L144) | became_one(rec: RelRecord) | Did two or more asserted pairs become one pair? |
| [restores_listed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/record.py#L149) | restores_listed(state: DState, change: Change) | Does some one later change of the four kinds restore 'state' (up to writing)?  That is the sense in which a later change restores what the record lists: the listed assertions as they were, as separate assertions of two terms. |

## state

[code/twelfth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/state.py)

```text
Two-relation states without names, and the unchosen recorded reading (twelfth seed).

Given by the twelfth seed
    The state is the ninth's: terms, a multiplicity per ordered pair in `r`
    and in `s`, nothing given.  Identifying two terms records, for each
    relation, which assertions of those two terms become one assertion.
    The record is kept with the result.

Chosen here (C-M1)
    A result is a two-relation state up to sameness, as under the ninth.
    The record is not a field of the state; it is extra data on the
    identification that produced a result.

Unchosen, kept (C-M2)
    A result is a ninth state together with the identification record of
    the most recent identification, or no record if none has occurred.
    The record persists through later non-identify changes.  `Recorded`
    is that pair.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Recorded](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/state.py#L79) | state, record; methods: n, size | A ninth state with an identification record (unchosen reading C-M2).  'record' is 'None' when no identification has occurred yet. |
| [recorded_start](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/twelfth/state.py#L99) | recorded_start() | The empty beginning, with no identification record. |
