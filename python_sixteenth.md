# Python package reference: sixteenth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/sixteenth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/__init__.py)

```text
sixteenth: the seed of `prompt/sixteenth/seed_prompt.md`, a recorded leftover that feeds back.

The sixteenth seed is the fourteenth (`prompt/fourteenth/seed_prompt.md`: the
ninth's two relations, nothing given, four kinds, nothing forbidden, and a
leftover recorded after every change) with one sentence changed: a recorded
leftover `xℓy` may be admitted, adding the assertion `xry` or the assertion
`xsy`; an unadmitted leftover is not an assertion.  The record can therefore
no longer sit off the result: the unadmitted leftovers are carried by the
state, and admitting one is a change.  This package imports from `xry`
through `fourteenth` only what the feedback leaves intact (the ninth's
two-relation state and its four kinds, the fourteenth's leftover writings,
the machinery of the orbit counts), and defines afresh the state with its
record, the five changes (the four kinds and the admission), the potential
that is the cost, the mass that never falls, the reachability criterion, the
count with a third factor, the checks and the two unchosen readings.  Each
module's docstring says which notions are given by the seed, which are cited
from an earlier derivation and re-checked (and whether they survive the
feedback), and which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/sixteenth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/__main__.py)

```text
`python -m sixteenth`: regenerate the computed files of `evidence/sixteenth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one exploration passes. |
| [reach_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/__main__.py#L42) | reach_ok(reach: dict[str, object]) | The reachability checks pass. |
| [counts_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/__main__.py#L54) | counts_ok(counts: dict[str, object]) | The independent counts agree with the ninth's on the empty-record part and with the closed forms. |
| [given_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/__main__.py#L64) | given_ok(given: dict[str, object]) | The witnesses of 'given.json' stand. |
| [alternatives_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/__main__.py#L78) | alternatives_ok(alternatives: dict[str, object]) | The unchosen readings behave as the paper says (D14).  The set reading breaks the same-relation identity, and neither the ninth's criterion nor the carrying criterion agrees with search.  The drop reading keeps the identity and the ninth's criterion, and the carrying criterion does not agree with search. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/__main__.py#L104) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/sixteenth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py)

```text
Changes of the sixteenth seed: the ninth's four kinds on a state with a record, and the admission.

Given by the sixteenth seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  Nothing else is a change.  A
    recorded leftover `xℓy` may be admitted, adding the assertion `xry` or
    the assertion `xsy`.  Attempt every change, fewest additions first.

Cited from the ninth derivation (`ninth.changes`, `eighth.changes`) and re-checked
    `Kind`, `Change` (the record of one change of the four kinds), `changes`
    (the list on a ninth state) and `perform` mention no record; every
    change of the four kinds on a ninth state is a change of the sixteenth
    on the state with any record, and its outcome on the state part is the
    ninth's.  They are imported and act on the state part; what each does to
    the record is defined in `sixteenth.state`.

Chosen here (C-R1)
    * An admission is a change: it adds an assertion (one of the four kinds),
      performed by admitting a recorded leftover rather than directly.  A
      leftover names no relation, so a recorded `xℓy` may be admitted into
      `r` or into `s`.  Admitting consumes the leftover.
    * The order, fewest additions first: identifications, removals in `r`,
      in `s`, a term, the direct additions in `r`, in `s`, then the
      admissions in `r`, in `s` (each recorded pair once per relation).  The
      order fixes the attempt log only; the results and their rounds do not
      depend on it.

Derived (paper)
    A state with `n` terms, `d_r + d_s` asserted pairs and `d_ℓ` recorded
    pairs has `C(n, 2) + d_r + d_s + 1 + 2n² + 2·d_ℓ` changes, `1 + 2n²` of
    them direct additions and `2·d_ℓ` admissions.  The empty state has one
    change, adding a term.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Change16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py#L67) | kind, rel, x, y, admits; methods: additions, ninth, written | One change.  'admits' marks an assertion added by admitting a recorded leftover of its pair. |
| [is_addition16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py#L105) | is_addition16(change: Change16) | Does 'change' add a term or an assertion (directly or by admission)? |
| [is_admission](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py#L110) | is_admission(change: Change16) | Is 'change' an admission of a recorded leftover? |
| [is_direct_addition](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py#L115) | is_direct_addition(change: Change16) | Does 'change' add a term, or an assertion directly (not by admission)? |
| [raises_potential](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py#L120) | raises_potential(change: Change16) | Does 'change' raise the potential by one?  The direct additions and the removals do; admissions and identifications lower it. |
| [admissions_of](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py#L125) | admissions_of(x: int, y: int) | The two admissions of a recorded 'xℓy': into 'r', then into 's'. |
| [changes16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py#L130) | changes16(rs: RState) | Every change on 'rs', fewest additions first: the ninth's list on the state, then the admissions. |
| [first_changes16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py#L138) | first_changes16() | The changes of the empty state: adding a term, and nothing else. |
| [attempt_counts16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py#L143) | attempt_counts16(rs: RState) | How many changes 'rs' has; how many are direct additions; how many are admissions.  'C(n, 2) + d_r + d_s + 1 + 2n² + 2·d_ℓ', '1 + 2n²', '2·d_ℓ'. |
| [perform16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/changes.py#L153) | perform16(rs: RState, change: Change16, reading: Reading=Reading.COUNT) | The outcome of 'change' on 'rs' under the chosen reading (or an unchosen one). |

## cost

[code/sixteenth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/cost.py)

```text
The fewest changes that reach a result, and what no change lowers, under the sixteenth seed.

Derived (paper, `lean4/Sixteenth/Cost.lean`, `lean4/Sixteenth/Reach.lean`)
    Let the *potential* of a state be its size (terms plus both totals, the
    ninth's) plus twice its record.  A term or a direct assertion raises it
    by one; a removal raises it by one (the multiplicity falls by one, the
    record rises by one); an admission lowers it by one; an identification
    lowers it by one (one term fewer, both totals and the record kept).  The
    empty state has potential 0, so a result of potential `k` needs at least
    `k` changes; and `k` changes reach it — the ninth's additions to the
    state part, then an addition and a removal for every recorded leftover.
    So the fewest changes from what is given to any well-formed state is

        its potential  =  size + 2 · record,

    and every shortest sequence uses only the changes that raise the
    potential: **no shortest sequence from the empty beginning admits or
    identifies**.  An assertion that arrives by admission costs three changes
    (add, remove, admit) where a direct addition costs one.

    Let the *mass* of a state be both totals plus the record.  No change
    lowers it: a removal moves one unit from a multiplicity to the record, an
    admission moves it back, an identification adds up, additions raise.
    The same holds of the mass on the pairs `(x, x)`.

Cited from the ninth derivation (`ninth.cost`) and re-checked
    The ninth's cost of a state — its size — survives on the results with an
    empty record and only there (`cost_ninth`, compared with `cost16` in
    `sixteenth.evidence`); the ninth's `raises_by_one` (the additions raise
    the size) survives as a fact about the state part and is replaced, for
    the cost, by `raises_potential` (removals raise too; admissions lower).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [potential](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/cost.py#L47) | potential(rs: RState) | The size plus twice the record. |
| [cost16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/cost.py#L52) | cost16(rs: RState) | Fewest changes from what is given (the empty state) to 'rs': its potential. |
| [cost_ninth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/cost.py#L57) | cost_ninth(rs: RState) | The ninth's fewest changes to the state part (its size), cited for the comparison. |
| [mass](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/cost.py#L62) | mass(rs: RState) | Both totals plus the record: never lowered by a change. |
| [diag_mass](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/cost.py#L67) | diag_mass(rs: RState) | The mass on the pairs '(x, x)': never lowered by a change. |
| [raises_by_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/cost.py#L72) | raises_by_one(rs: RState, change: Change16) | Does 'change' raise the cost by exactly one?  Exactly when it is a direct addition or a removal. |
| [lowers_by_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/cost.py#L78) | lowers_by_one(rs: RState, change: Change16) | Does 'change' lower the cost by exactly one?  Exactly when it is an admission or an identification. |

## evidence

[code/sixteenth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py)

```text
Writes `evidence/sixteenth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_sixteenth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on the record.

Cited from the ninth derivation (`ninth.explore`, `ninth.orbits`, `ninth.reach`)
and re-checked by computation
    The ninth's exploration is run beside the sixteenth's at the same bound
    on terms and the same rounds: the sixteenth's results with an empty
    record, read as ninth states, with their rounds and their
    shortest-sequence counts, must be exactly the ninth's
    (`compare_with_ninth`) — a real comparison, since the sixteenth explores
    a larger space; the ninth's orbit count must be the record-free part of
    the sixteenth's count (`write_counts`); the ninth's criterion must admit
    every pair the sixteenth's admits and be refuted on some pair the
    sixteenth's refuses (`write_reach`).

Cited from the fourteenth derivation (`fourteenth.leftover`) and re-checked by
computation
    The leftover writing of every change of the four kinds within the bound
    must be the fourteenth's (`check_records`, field
    `writing_not_the_fourteenth`).

Everything about the feedback — the record in the state, the admission, the
potential as the cost, the mass that never falls, the carrying criterion, the
count with a third factor, the two unchosen readings — is written afresh.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L114) | bound, rounds, wide_bound, wide_rounds, two_term_rounds, log_bound, log_rounds, reach_bound, reach_rounds, reach_extra, alt_bound, alt_rounds, alt_reach_rounds, alt_reach_extra, layers_upto, count_upto, count_weight_upto; methods: runs | The declared bounds of one evidence run.  Every exploration is bounded in terms and in rounds: three of them ('bound'/'rounds', 'wide_bound'/'wide_rounds', two terms with 'two_term_rounds'), a full attempt log at ('log_bound', 'log_rounds'), reachability by search among the results of ('reach_bound', 'reach_rounds') along the changes among those of 'reach_extra' more rounds, the two unchosen readings at ('alt_bound', 'alt_rounds') with their own reachability search at 'alt_reach_rounds' (+ 'alt_reach_extra'), and the independent counts up to 'count_upto' terms and weight 'count_weight_upto'. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L151) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L156) | attempt_record(rec: Attempt16, round_: int) | One attempt as the seed asks: the change, what it leaves, whether that may be admitted, its outcome. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L176) | write_given(out: Path) | 'given.json': the empty beginning, its one change, and the witnesses of the paper's headline claims. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L294) | result_rows(expl: Exploration16, sequences: dict[RState, int]) | One row per result. |
| [frontier_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L369) | frontier_rows(expl: Exploration16) | One row per frontier state, with how many of its attempts leave the bound on terms. |
| [compare_with_ninth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L377) | compare_with_ninth(expl: Exploration16, sequences: dict[RState, int]) | The sixteenth's results with an empty record against the ninth's exploration at the same bound.  The results with an empty record, read as ninth states, with their rounds and their shortest-sequence counts, must be exactly the ninth's.  This is not an identity: the sixteenth explores a larger space along more changes, and a removal never leads back into the empty-record results. |
| [ninth_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L405) | ninth_ok(block: dict[str, object]) | The comparison with the ninth has no disagreement. |
| [record_summary](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L416) | record_summary(edges: RecordCheck) | The record check as a JSON object.  Disagreement lists empty on correct code. |
| [records_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L439) | records_ok(block: dict[str, object]) | The record check of one run has no disagreement. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L454) | write_run(out: Path, bound: int, rounds: int, plan: Plan) | All files of one exploration ('bound' terms, 'rounds' rounds); returns its summary. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L586) | write_log(out: Path, plan: Plan) | The full attempt log of a small exploration ('plan.log_bound' terms, 'plan.log_rounds' rounds). |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L598) | write_reach(out: Path, plan: Plan) | 'reach_{tag}.csv': what each result reaches, by the carrying criterion and by search.  Every ordered pair of results of ('reach_bound', 'reach_rounds') is tested both ways; the search follows the changes among the results of 'reach_extra' more rounds.  The ninth's criterion (a term decides) is compared on every pair: it must admit every pair the sixteenth's admits, and the pairs it admits and the sixteenth's refuses are counted, as are the pairs the two mass invariants alone would admit and the criterion refuses. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L699) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms and weight, by independent count, beside the readings and the ninth. |
| [write_alternatives](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L772) | write_alternatives(out: Path, plan: Plan) | 'alternatives.json': the two unchosen readings of the record, explored and compared. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/evidence.py#L807) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/sixteenth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py)

```text
Attempting every change of the sixteenth seed from the empty state, round by round.

Given by the sixteenth seed
    Attempt every change, fewest additions first.  For every result, record
    how many terms and assertions it adds to what is given.  Attempt 100
    changes along each alternative, finishing earlier changes on every
    alternative before later ones.  Do not invent a change to reach 100.  If
    the alternatives exceed what can be completed, declare a finite bound,
    export the exact frontier, and prove what is complete within it.

Cited from the ninth derivation (`ninth.explore`) and re-checked
    The protocol (round `k` attempts every change on every result first
    reached in round `k − 1`; the bound is on terms and on rounds together;
    the frontier is the attempts that leave the bound on terms) mentions no
    record and survives.  What does not survive as code: the ninth's
    `explore` runs on ninth states and lists no admission, so the
    exploration is written again on states with a record, with the leftover
    writing of every attempt recorded (the fourteenth's C-F1, kept) and the
    admissions attempted after the direct additions.  The shortest-sequence
    count follows the changes that raise the round by one — here the direct
    additions *and the removals* — and is exact for every result within the
    bound: a shortest sequence never identifies, so no state along it has
    more terms than the result.

Derived (paper, `lean4/Sixteenth/Cost.lean`)
    The round of a result is its potential.  Every state with a term reaches
    itself in two changes (a term added and identified away); every state
    with an assertion also by a removal and the admission of its leftover
    into the same relation — the ninth's add-then-remove is no longer a
    cycle, since it leaves a leftover.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L60) | order16(rs: RState) | A fixed order on states, for reproducible output. |
| [Attempt16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L66) | state, change, outcome, beyond, leftover; methods: | One attempted change: the change, its leftover writing, and its outcome (least writing) within the bound. |
| [Exit16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L77) | state, change; methods: | A frontier entry: an attempt that leaves the bound on terms (always "add a term"). |
| [Exploration16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L85) | start, bound, rounds, reading, depth, new_per_round, attempts_per_round, admissions_per_round, frontier, log; methods: last_new_round, awaiting | Everything recorded by 'explore16'. |
| [attempt16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L110) | attempt16(rs: RState, change: Change16, bound: int, reading: Reading=Reading.COUNT) | Attempt 'change' on 'rs' and record its leftover writing.  Every change is performed. |
| [explore16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L119) | explore16(start: RState, bound: int, rounds: int=100, keep_log: bool=False, reading: Reading=Reading.COUNT) | Explore from 'start' for 'rounds' rounds, keeping every result with at most 'bound' terms.  Round 'r' attempts every change on every result first reached in round 'r − 1'; the results first reached in round 'rounds' are kept but their changes are not attempted. |
| [performed16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L175) | performed16(expl: Exploration16) | Every change within the bound on every result whose changes were attempted.  Yields the result, the change, the outcome as performed (in the result's writing), and the outcome's least writing; results in the order of their round and then the fixed order.  A result first reached in the last round has not had its changes attempted and is left out. |
| [count_shortest_sequences16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L193) | count_shortest_sequences16(expl: Exploration16) | How many shortest sequences of changes reach each explored result from the start.  Counted change by change over the changes that raise the round by one; every such change must raise the potential (a theorem of the paper), and no change may raise the round by more than one.  Both are checked here. |
| [sequences_exact16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L212) | sequences_exact16(expl: Exploration16, rs: RState) | Is the count of shortest sequences to 'rs' exact within the bound on terms?  Always, for a result within the bound: a shortest sequence never identifies, so no state along it has more terms than the result. |
| [cycle16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L221) | cycle16(rs: RState) | The two changes proposed from 'rs' back to 'rs', or 'None' on the empty state.  With an assertion: remove it and admit its leftover into the same relation.  Otherwise, with a term: add a term and identify it away. That they return to 'rs' is checked by 'returns_in_two'. |
| [returns_in_two](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/explore.py#L237) | returns_in_two(rs: RState) | Do the two changes of 'cycle16' lead from 'rs' back to 'rs' (the same result)? |

## follows

[code/sixteenth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py)

```text
Statements about a state with a record, and about a change, with witnesses that they do not follow.

Computed.  A statement about a *state* does not follow when some result
satisfies it and some result violates it; a statement about a *change* when
some performed change satisfies it and some violates it.

Cited from the ninth derivation (`ninth.follows`) and re-checked
    Every statement about a two-relation state mentions no record; each is
    read on the state part of a sixteenth state and its verdict is found
    again on the sixteenth's results.  `Verdict` is written again for states
    with a record.  No tested statement about the asserting holds in every
    result (9:D14): the empty state fails "at least one term" and every other
    fails somewhere.

Cited from the fourteenth derivation (`fourteenth.follows`) and re-checked
    The leftover statements about a change (leaves nothing; leaves a pair;
    leaves a merge; is an assertion writing) survive as statements, with the
    admission a fifth kind of performed change; new: "is an admission",
    "leaves an admissible writing".

Defined here
    Statements about the record: nothing recorded; something recorded; some
    recorded pair asserted too; every recorded pair unasserted.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [on_state](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L61) | on_state(statement: Statement8) | A ninth statement read on the state part of a sixteenth state. |
| [nothing_recorded](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L72) | nothing_recorded(rs: RState) | Nothing is recorded: the state is a ninth state. |
| [something_recorded](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L77) | something_recorded(rs: RState) | Some leftover is recorded and not admitted. |
| [some_recorded_pair_asserted](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L82) | some_recorded_pair_asserted(rs: RState) | Some recorded pair is also asserted, in 'r' or in 's'. |
| [every_recorded_pair_unasserted](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L87) | every_recorded_pair_unasserted(rs: RState) | No recorded pair is asserted in either relation (true when nothing is recorded). |
| [Verdict16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L105) | statement, wording, in_given, holds_at, holds_round, fails_at, fails_round; methods: follows_within_bound, independent | Where a statement first holds and first fails in an exploration. |
| [verdicts16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L127) | verdicts16(expl: Exploration16) | Verdicts for every statement tested on a state. |
| [is_admission](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L153) | is_admission(rs: RState, change: Change16, writing: LeftWriting) | The change admits a recorded leftover. |
| [leaves_admissible](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L159) | leaves_admissible(rs: RState, change: Change16, writing: LeftWriting) | The change leaves a writing that may be admitted at once on its outcome (a pair writing, now recorded). |
| [ChangeVerdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L175) | name, holds_at, fails_at; methods: follows | Where a statement about a change first holds and first fails among performed changes. |
| [change_verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/follows.py#L188) | change_verdicts(expl: Exploration16) | For each statement about a change, the earliest change where it holds and where it fails. |

## invariants

[code/sixteenth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/invariants.py)

```text
Checks that the feedback behaves as declared, on every change within a bound.

Derived (paper, `lean4/Sixteenth/`)
    Every change moves the potential by exactly one, up for a direct
    addition or a removal, down for an admission or an identification; the
    round of every result is its potential.  Neither the mass nor its
    diagonal part ever falls.  Removing an assertion and admitting its
    leftover into the same relation is the identity on the state; admitting
    it into the other relation gives a result different from the start and
    from removing then adding directly.  An admission leaves nothing; the
    leftover writing of a change of the four kinds is the fourteenth's; an
    unadmitted leftover is not an assertion; the admissions listed on a
    state are exactly two per recorded pair.

Each field of `RecordCheck` below a counter is a disagreement list, empty on
correct code, driven by an injection test and by a mutation in the sixteenth
panel of `ci/check_mutation_bite.py`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [RecordCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/invariants.py#L37) | checked, raised, lowered, admissions, removals, potential_not_moved_by_one, direction_mismatch, mass_fell, diagonal_mass_fell, same_relation_not_identity, other_relation_same_as_start, other_relation_same_as_direct, admission_left_something, writing_not_the_fourteenth, unadmitted_asserted, admissions_not_recorded, round_not_potential; methods: | What 'check_records' records.  Disagreement lists are empty on correct code. |
| [check_records](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/invariants.py#L68) | check_records(expl: Exploration16) | Check every performed change within the bound, and every result's round, recording disagreements. |

## leanreport

[code/sixteenth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/leanreport.py)

```text
`python -m sixteenth.leanreport`: build `lean4/` and record what the sixteenth library rests on.

Writes `evidence/sixteenth/lean_axioms.txt`: the outcome of `lake build` (all
sixteen libraries), the output of `#print axioms` for every theorem the
sixteenth paper cites (the file `Sixteenth/Axioms.lean`), and a scan of all
Lean sources for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on the record.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/leanreport.py#L24) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/leanreport.py#L49) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## leftover

[code/sixteenth/leftover.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/leftover.py)

```text
Leftover writings under the sixteenth seed: the fourteenth's, and which of them may be admitted.

Given by the sixteenth seed
    After every change, record what that change leaves.  A leftover is
    written neither `xry` nor `xsy`.  A recorded leftover `xℓy` may be
    admitted, adding the assertion `xry` or the assertion `xsy`; an
    unadmitted leftover is not an assertion.

Cited from the fourteenth derivation (`fourteenth.leftover`) and re-checked
    The leftover *writing* of a change of the four kinds survives: an
    addition leaves nothing, a removal of `(x, y)` leaves the pair written
    `xℓy` naming no relation, an identification leaves the merge writing.
    `LeftWriting`, `leftover_of`, `leftover_pair`, `leftover_nothing` and
    `leftover_merge` are imported.  What does not survive is the sentence
    that made every leftover inert: a pair writing of a recorded pair may
    now be admitted (`admissible`), and admitting is a change of the kind
    "adding an assertion".  A merge writing is not written `xℓy` and is not
    admissible; nothing is not a leftover to admit.

Chosen here (C-R1)
    An admission leaves nothing: it adds an assertion, and the leftover it
    admits becomes that assertion.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [leftover_of16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/leftover.py#L53) | leftover_of16(rs: RState, change: Change16) | The leftover writing of 'change' on 'rs': an admission leaves nothing; otherwise the fourteenth's. |
| [admissible](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/leftover.py#L60) | admissible(writing: LeftWriting, rs: RState) | May this writing be admitted on 'rs'?  Exactly when it is a pair writing of a recorded pair. |
| [admissions_of_writing](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/leftover.py#L65) | admissions_of_writing(writing: LeftWriting, rs: RState) | The changes that admit this writing on 'rs': into 'r' and into 's', or none. |
| [unadmitted_is_assertion](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/leftover.py#L72) | unadmitted_is_assertion(writing: LeftWriting) | Is an unadmitted leftover an assertion?  The seed says it is not; the writing uses neither 'r' nor 's'. |

## orbits

[code/sixteenth/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/orbits.py)

```text
Counting the results of the sixteenth seed without listing them.

Computed.  Every well-formed state — a ninth state with any record over its
terms — is a result (a theorem of the paper), so the results with `n` terms
are counted by the orbit method with the rewriting acting on all `n²` ordered
pairs *three* times: once for `r`, once for `s`, once for the record.  A
rewriting leaves a state unchanged exactly when each of the three is the same
all along each cycle of pairs; a cycle of length `L` contributes the series
`1 / (1 − x^L)` for `r`, the same for `s`, and `1 / (1 − x^{2L})` for the
record, since a recorded leftover weighs two in the potential (an addition
and a removal).  The results of round `k` with `n` terms are those of weight
`k − n`.  With the record read as a set (the unchosen C-R2) the third factor
is `1 + x^{2L}`; with the record left out it is `1`, which recovers the
ninth's count of the results with an empty record (`ninth_part`).

Derived (paper)
    * The one-term results of round `k ≥ 1` number
      `(⌊(k−1)/2⌋ + 1) · (⌈(k−1)/2⌉ + 1)` (`one_term_round_count`): the
      triples `(α, β, γ)` with `α + β + 2γ = k − 1`.
    * The count is not a product: with two terms the results exceed the
      product of the ninth's count and the one-relation count of the record
      (`product_count16`), one rewriting having to fix all three at once.

Cited from the ninth, eighth, sixth, fourth and first derivations
(`ninth.orbits`, `eighth.orbits`, `sixth.orbits`, `fourth.orbits`,
`xry.orbits`) and re-checked
    `partitions`, `class_size`, `pair_cycles`, `diag_cycles` (the cycles of
    a rewriting on ordered pairs, diagonal included) and `series` mention no
    record and survive; the ninth's `count_results` is the record-free part
    of this count and is compared with it (`ninth_part`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [count_results16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/orbits.py#L96) | count_results16(n: int, degree: int, reading: Reading \| None=Reading.COUNT) | Results with 'n' terms up to any rewriting, by weight '0..degree' (both totals plus twice the record).  'reading' selects the record's factor: 'COUNT' (the chosen reading), 'SET' (C-R2), or 'None' for no record at all (the ninth's count).  The unchosen 'DROP' reading has the same results as 'COUNT'. |
| [ninth_part](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/orbits.py#L118) | ninth_part(n: int, degree: int) | The results with an empty record by both totals, beside the ninth's count: they must agree. |
| [product_count16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/orbits.py#L123) | product_count16(n: int, degree: int) | The ninth's count times the record's one-relation count with weight two, by weight.  What the count would be if the record were counted apart from the two relations; it equals 'count_results16' for at most one term and falls short from two terms on. |
| [layer_counts16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/orbits.py#L141) | layer_counts16(upto: int, reading: Reading \| None=Reading.COUNT) | How many results need exactly 'k' changes, for 'k = 0..upto', with no bound on terms. |
| [counts_within16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/orbits.py#L150) | counts_within16(bound: int, rounds: int, reading: Reading \| None=Reading.COUNT) | The results within 'bound' terms and 'rounds' rounds, by "terms/weight" (non-zero counts only). |
| [one_term_round_count](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/orbits.py#L160) | one_term_round_count(k: int) | Results of round 'k' with exactly one term, in closed form: '(⌊(k−1)/2⌋ + 1)·(⌈(k−1)/2⌉ + 1)' for 'k ≥ 1'. |
| [two_term_round_count16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/orbits.py#L170) | two_term_round_count16(k: int) | Results of round 'k' with at most two terms, by the series (no closed form is claimed). |

## reach

[code/sixteenth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py)

```text
Reachability between results under the sixteenth seed: the mass is carried, never lost.

Derived (paper; the necessity in `lean4/Sixteenth/Reach.lean`)
    Along one change the mass of a pair (both multiplicities plus the
    record) is kept by a removal and by an admission, raised by a direct
    addition, and, on an identification, added up over the pairs that become
    one pair.  A term is never lost except by merging into another.  So a
    sequence of changes from `s` to `t` induces a map of the terms of `s`
    into the terms of `t` under which every pair of `t` receives at most its
    own mass (`carries`); conversely such a map is realised by identifying
    the terms it merges, adding the terms it misses, and then, pair by pair,
    removing every assertion, adding the missing mass directly, removing it,
    and admitting the wanted multiplicities.  Hence

        `t` is reachable from `s` exactly when `s` is empty or some map of
        the terms of `s` into the terms of `t` carries the mass,

    the criterion of this seed.  Its computed form is checked against
    breadth-first search along the changes on every ordered pair of results
    within a small bound (`sixteenth.evidence`).  Necessity of the mass
    (both totals plus the record) is `Reach16.mass_le`.  The diagonal mass
    is computed only (ledger O4; there is no `Reach16.diag_le`).  Sufficiency
    of the carrying criterion is computed (ledger O3); Lean has it from the
    empty state (`reach16_by_additions`) and by admitting every leftover
    (`reach16_admit_all`), not for an arbitrary carrying map.

Cited from the ninth derivation (`ninth.reach`) and re-checked
    The ninth's criterion (a term decides) does not survive: the one-term
    state asserting `ara` once reaches the one-term state asserting nothing
    under the ninth seed and not here, since its mass would fall.  It is
    imported as `reachable_ninth` for the comparison on the state parts:
    wherever the sixteenth's criterion says yes, so does the ninth's (the
    mass condition only refuses), and the pairs the ninth admits and the
    sixteenth refuses are counted.  `reach_graph` and `reachable_in_graph`
    are written again for states with a record.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [mass_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py#L61) | mass_ok(s: RState, t: RState) | The two necessary conditions: neither the mass nor the diagonal mass falls from 's' to 't'. |
| [carrying_maps](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py#L66) | carrying_maps(s: RState, t: RState) | Every map of the terms of 's' into the terms of 't' under which each pair of 't' receives at most its mass. |
| [carries](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py#L81) | carries(s: RState, t: RState) | Is 's' empty, or is there a map of its terms into those of 't' carrying the mass? |
| [reachable16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py#L86) | reachable16(s: RState, t: RState) | Is 't' reachable from 's' by changes of the sixteenth seed?  The criterion: 'carries'. |
| [reachable_ninth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py#L91) | reachable_ninth(s: RState, t: RState) | The ninth's criterion on the state parts: 't' has a term, or 's' is empty. |
| [mutual16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py#L96) | mutual16(s: RState, t: RState) | Do 's' and 't' reach each other? |
| [reachable_by_search16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py#L101) | reachable_by_search16(s: RState, bound: int, rounds: int) | Every result (least writing) reached from 's' within 'bound' terms and 'rounds' changes. |
| [reach_graph16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py#L121) | reach_graph16(expl: Exploration16) | The changes among the results of 'expl', as a graph; outcomes outside it are dropped. |
| [reachable_in_graph16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/reach.py#L138) | reachable_in_graph16(graph: dict[RState, tuple[RState, ...]], s: RState) | Every node of 'graph' reached from 's' along its edges ('s' included). |

## state

[code/sixteenth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py)

```text
States of the sixteenth seed: a two-relation state together with its record of unadmitted leftovers.

Given by the sixteenth seed
    Terms are written with letters.  An assertion is written `xry` or `xsy`;
    it is asserted a number of times, its multiplicity.  Nothing is given.
    After every change, record what that change leaves.  A leftover is
    written neither `xry` nor `xsy`.  A recorded leftover `xℓy` may be
    admitted, adding the assertion `xry` or the assertion `xsy`; an
    unadmitted leftover is not an assertion.  Two results that differ only in
    how their terms are written are the same result.

Chosen here (reading C-R1 of the paper)
    A state is a ninth state (terms, a multiplicity per ordered pair in `r`
    and in `s`, no names) together with its *record*: for every ordered pair
    of its terms, how many leftovers `xℓy` are recorded and not admitted.
    The record is carried by the state because a recorded leftover may
    later be admitted; it is not an assertion of either relation (an
    unadmitted leftover is not an assertion), so it is kept apart from the
    two multiplicity functions and is not counted in the ninth's size.  A
    rewriting of the terms acts on the two relations and on the record
    together: two results are the same when one rewriting carries all three.

Cited from the ninth derivation (`ninth.state`, `eighth.state`) and re-checked
    The two-relation state `DState` (with `names = None`), `canonical`,
    `rewrite`, `identify`, `remove`, `swap`, `has_term` and `written` mention
    no record; they survive as the ninth-state part of a sixteenth state and
    are used through `to_ninth`.  A sixteenth state with an empty record is
    exactly a ninth state (`of_ninth`, `to_ninth`).

Cited from the fourth and fifth derivations (`fourth.state`, `fourth.changes`,
`fifth.state`) and re-checked
    The record is a counted one-relation state on the same terms (`MState`
    with `names = None`), so the fourth's `perform` (a term; raising one
    count), `rewrite` and `_rewritings`, and the fifth's `remove` (lowering
    one count) and `identify` (the counts of the pairs that become one pair
    add up) act on the record exactly as they act on a multiplicity
    function.  They are reused, not reproved: the record is a third function
    on pairs in every respect but one — it is fed by removals, not by
    additions, and it feeds the two relations, not itself.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Reading](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L93) | ; methods: | How the record behaves: the chosen reading and the two unchosen ones kept. |
| [RState](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L102) | state, record; methods: of, n, size, record_total, potential, mass, diagonal_mass, pair_mass, recorded, has_leftover, recorded_pairs, record_empty, key, written | A ninth state and its record: 'record.mult[x \* n + y]' unadmitted leftovers 'xℓy'. |
| [empty16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L182) | empty16() | What is given: no terms, nothing asserted, nothing recorded. |
| [of_ninth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L187) | of_ninth(state: DState) | A ninth state read as a sixteenth state with an empty record. |
| [to_ninth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L194) | to_ninth(rs: RState) | The ninth state of a sixteenth state: the record forgotten. |
| [written16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L199) | written16(rs: RState) | The state written: terms, assertions, then what is recorded with the letter 'ℓ'. |
| [rewrite16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L209) | rewrite16(rs: RState, p: tuple[int, ...]) | The same state with term 't' written as 'p[t]', in both relations and in the record. |
| [canonical16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L217) | canonical16(rs: RState) | The least writing of 'rs'; equal exactly for same states.  The rewriting acts on the 'r' multiplicities, the 's' multiplicities and the record together; the three are compared in that order.  A sixteenth state with an empty record has the ninth's least writing. |
| [same16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L251) | same16(a: RState, b: RState) | Do 'a' and 'b' differ only in how their terms are written? |
| [forget_canonical_forms16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L256) | forget_canonical_forms16() | Empty the cache of least writings; returns how many it held. |
| [swap16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L263) | swap16(rs: RState) | The two relations exchanged; the record, naming no relation, is unchanged. |
| [add_term16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L268) | add_term16(rs: RState) | A new term, with nothing asserted and nothing recorded about it. |
| [add_assertion16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L276) | add_assertion16(rs: RState, rel: str, x: int, y: int) | 'xry' (or 'xsy') asserted once more, directly; the record unchanged. |
| [remove16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L281) | remove16(rs: RState, rel: str, x: int, y: int, reading: Reading=Reading.COUNT) | 'xry' (or 'xsy') asserted once less, and one leftover 'xℓy' recorded.  Under the unchosen reading 'SET' a pair already recorded records nothing new. |
| [admit16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L293) | admit16(rs: RState, rel: str, x: int, y: int) | A recorded leftover 'xℓy' admitted into 'rel': 'xry' (or 'xsy') asserted once more, the record lowered. |
| [identify16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L300) | identify16(rs: RState, x: int, y: int, reading: Reading=Reading.COUNT) | The terms 'x &lt; y' replaced by one term in every assertion and in the record.  The record of the pairs that become one pair adds up (the fifth's reading, reused).  Under the unchosen reading 'DROP' the leftovers naming either merged term are dropped first. |
| [has_term16](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixteenth/state.py#L315) | has_term16(rs: RState) | Does the state have a term? |
