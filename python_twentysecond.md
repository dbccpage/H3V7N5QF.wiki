# Python package reference: twentysecond

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/twentysecond/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/__init__.py)

```text
The twenty-second derivation: the ninth seed with pairs asserted together made one result.

`prompt/twentysecond/seed_prompt.md` is the ninth seed with one sentence
changed: two results that differ only by an `xry` and an `xsy` asserted
together are now also the same result.  Modules: `state` (the excess, the
plain state, the result, what is recorded, the cost), `changes`, `explore`,
`orbits`, `reach`, `embed` (the seventh's states in, the map back, the
ninth's states merged), `readings` (the unchosen readings C-J2, C-J3),
`follows`, `evidence`, `leanreport`.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/twentysecond/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/__main__.py)

```text
`python -m twentysecond`: write `evidence/twentysecond/`, or check that it regenerates.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/__main__.py#L17) | main(argv: Sequence[str] \| None=None, plan: Plan \| None=None) | See implementation. |

## changes

[code/twentysecond/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/changes.py)

```text
Changes of the twenty-second seed: the ninth's four kinds, attempted on results.

Given by the seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  Nothing else is a change.  (The
    ninth's sentences, word for word.)

Cited from the ninth derivation (`ninth.changes`) and re-checked (no change)
    `Change`, `Kind`, `KINDS`, `changes` (identifications, removals in `r`,
    in `s`, a term, additions in `r`, in `s` — fewest additions first),
    `perform` and `is_addition` act on states and mention no sameness of
    results: they stand.  `identification_map` (`xry.changes`) is where each
    term goes when two are identified.

Chosen here (reading C-X of the paper)
    A change of a result is a change of any state that is that result; its
    outcome is the result of the outcome state.

Derived (paper; `lean4_core/Twentysecond/Same.lean`, `step_of_same`)
    The results one change away do not depend on which state of the result
    is taken: adding and identifying commute with adding a pair asserted
    together, and removing `xry` has the result of adding `xsy`.  So a result
    attempts the changes of its plain state (`result_changes`), and a
    removal from any other of its states (`padded_removals`) lands on one of
    their outcomes (checked in `twentysecond.evidence`).

Derived (paper; `lean4_core/Twentysecond/Record.lean`)
    How a change moves what is recorded for a result (`predicted_move`,
    computed from the excesses alone, independently of the outcome): a term
    `(+1, 0)`; adding `xqy` `(0, −1)` when the result asserts the pair in the
    other relation, else `(0, +1)`; removing `xqy` from a state asserting it
    `(0, −1)` when the result asserts `xqy`, else `(0, +1)`; identifying two
    terms `(−1, −2c)`, `c` the part of the merged excesses that are of
    opposite relations (`merge_loss`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [result_changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/changes.py#L64) | result_changes(state: DState) | The changes attempted for the result of 'state': those of its plain state, fewest additions first. |
| [attempt_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/changes.py#L69) | attempt_count(state: DState) | 'C(n, 2) + d + 1 + 2n²', 'd' the pairs asserted in the plain state (the ninth's count, read there). |
| [merge_loss](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/changes.py#L75) | merge_loss(state: DState, u: int, v: int) | Half the recorded assertions an identification of 'u &lt; v' takes out: 'Σ (Σ\|e\| − \|Σe\|) / 2' over merged pairs. |
| [removal_move](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/changes.py#L87) | removal_move(state: DState, rel: str, x: int, y: int) | How removing 'x rel y' (from a state asserting it) moves the recorded assertions of the result. |
| [pad](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/changes.py#L94) | pad(state: DState, x: int, y: int) | 'state' with one more 'xry' and one more 'xsy': the same result, another state of it. |
| [add_r_then_s](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/changes.py#L104) | add_r_then_s(state: DState, x: int, y: int) | Two additions in a row: 'xry', then 'xsy' (the pair that undoes the first). |
| [padded_removals](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/changes.py#L109) | padded_removals(state: DState) | Removals from states of the result that are not plain: at every pair, pad it, then remove either relation there. |
| [predicted_move](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/changes.py#L120) | predicted_move(state: DState, change: Change) | (terms, assertions) by which 'change' moves what is recorded for the result of 'state'. |

## embed

[code/twentysecond/embed.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/embed.py)

```text
The seventh's states in, the map back, and the ninth's results merged.

Derived (paper; `lean4_core/Twentysecond/Seventh.lean`, `Rename.lean`)
    * A seventh state (one relation, `seventh.state`) read as a state
      asserting nothing with `s` (`ninth.state.of_r`) is its own plain state,
      so two seventh states give the same result here exactly when they are
      the same seventh result (`embed`), and each seventh change is carried
      to a change of the same kind.
    * The map back (`read_back`) reads a result's plain state: its `r` part
      (least writing) if it asserts nothing with `s`, "none" (`None`)
      otherwise.  It returns the original on every embedded seventh result;
      the first result it answers "none" on, in round order, is the one-term
      result asserting `asa` once (`smallest_none`).
    * The ninth's states do not map one to one: two ninth results are one
      result here when their plain states are the same (`ninth_image`).

Cited from the seventh and ninth derivations and re-checked (computed again)
    `seventh.explore` (`explore`, `count_shortest_sequences`) and
    `ninth.explore.explore` are run beside this seed's exploration in
    `twentysecond.evidence`; `fourth.state.canonical` is the seventh's least
    writing.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [embed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/embed.py#L34) | embed(part: MState) | The result of a seventh state read as asserting nothing with 's'. |
| [read_back](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/embed.py#L39) | read_back(state: DState) | The seventh result a result comes from: its plain state's 'r' part, or 'None' if it asserts something with 's'. |
| [smallest_none](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/embed.py#L47) | smallest_none(expl: Exploration) | The first result, in round then fixed order, that the map back answers "none" on. |
| [ninth_image](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/embed.py#L55) | ninth_image(state: DState) | The result here of a ninth state (its plain state's least writing). |

## evidence

[code/twentysecond/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py)

```text
Writes `evidence/twentysecond/`: every file is a pure function of the code, so it is regenerable.

Run `python code/run_twentysecond.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Every differential check of this derivation records its disagreements in one
dataclass, `JointCheck`; every list must be empty on correct code, and each
has an injection test (`tests/test_twentysecond_evidence.py`) and a mutation
in the twenty-second panel of `ci/check_mutation_bite.py`.

Cited from the first derivation (`xry.evidence`) and re-checked (no change)
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on which changes there are or on when two states are one result.

Cited from the seventh and ninth derivations and re-checked (computed again)
    The seventh's exploration (`seventh.explore`) is run beside this seed's
    at the same bound and rounds: its results, read as asserting nothing with
    `s`, must be exactly the results whose plain state asserts nothing with
    `s`, at the same rounds, with the same shortest-sequence counts, and the
    map back must return each of them (`compare_with_seventh`).  The ninth's
    exploration (`ninth.explore`) is run at the same bound with its own
    rounds: every ninth result must be a result here at the round of its
    cost; the ninth results asserting no pair in both relations must be
    exactly the results here of those rounds, one each; the ninth's round
    (its size) must equal the cost here exactly on them (`compare_with_ninth`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L102) | bound, rounds, ninth_rounds, deep_bound, deep_rounds, deep_ninth_rounds, two_term_rounds, two_term_ninth_rounds, log_bound, log_rounds, reach_bound, reach_rounds, same_bound, same_total, readings_bound, readings_rounds, layers_upto, count_upto, count_total_upto, closed_form_upto; methods: runs | The declared bounds of one evidence run.  Three explorations of this seed ('runs'), each bounded in terms and in rounds; beside each, the seventh's exploration at the same bounds and the ninth's at the same bound on terms with its own rounds ('ninth_rounds', at most the run's: every ninth result of round 'k' costs at most 'k' here).  A full attempt log at ('log_bound', 'log_rounds'); reachability among the results of ('reach_bound', 'reach_rounds'); the generated sameness checked on every state of at most 'same_bound' terms and 'same_total' assertions per relation; the unchosen readings at 'readings_bound' terms. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L146) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [JointCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L152) | round_not_cost, cost_raised_by_more_than_one, record_move_mismatch, removal_outside, undo_failed, raising_not_addition, count_mismatch, two_term_mismatch, one_term_not_one_sequence, exchange_mismatch, seventh_mismatch, read_back_mismatch, ninth_mismatch, reach_mismatch, sameness_mismatch, readings_mismatch; methods: clean, as_dict | Every disagreement found by the differential checks; all lists empty on correct code. |
| [one_term_asa](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L185) | one_term_asa() | The one-term result asserting 'asa' once. |
| [check_results](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L193) | check_results(expl: Exploration, sequences: dict[DState, int], check: JointCheck) | Rounds against the cost formula, counts against the orbit count and the two-term closed form, one-term sequences, the exchange, and undoing, on every explored result. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L230) | check_changes(expl: Exploration, check: JointCheck) | On every change within the bound: the cost rises by at most one, the recorded counts move as the rule says, a change raising the round is an addition; and removals from states that are not plain land on an outcome of the plain state's changes (reading C-X).  Returns counts for the summary. |
| [compare_with_seventh](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L275) | compare_with_seventh(expl: Exploration, sequences: dict[DState, int], check: JointCheck) | The seventh's results, read here, against the results whose plain state asserts nothing with 's'. |
| [compare_with_ninth](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L301) | compare_with_ninth(expl: Exploration, ninth_rounds: int, check: JointCheck) | The ninth's results at the same bound on terms, 'ninth_rounds' rounds, merged into this seed's results. |
| [check_sameness](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L337) | check_sameness(bound: int, total: int, check: JointCheck) | The equivalence the changed sentence generates, found by joining states directly, against 'same'.  Every state with at most 'bound' terms and at most 'total' assertions in each relation is joined to each rewriting of it and to itself with one more pair asserted together (when that stays within 'total'); the resulting classes must be exactly those of 'same'. |
| [check_readings](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L399) | check_readings(bound: int, rounds: int, check: JointCheck) | The unchosen readings C-J2 and C-J3 at a small bound: rounds against their cost formulas, counts against their closed form and orbit count, and the C-X witness of C-J3. |
| [check_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L442) | check_reach(expl: Exploration, check: JointCheck) | The reachability criterion against a search along the changes, on every ordered pair of results. |
| [audit](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L470) | audit(bound: int, rounds: int, ninth_rounds: int, same_bound: int=1, same_total: int=2) | Every differential check at small bounds, writing nothing: the mutation gate's assay. |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L488) | attempt_record(rec: Attempt, round_: int) | One attempt: the change, the state it reaches, and that state's result with what it records. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L507) | write_given(out: Path) | 'given.json': the empty beginning, and the witnesses the paper cites. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L601) | write_run(out: Path, bound: int, rounds: int, ninth_rounds: int, plan: Plan, check: JointCheck) | All files of one exploration; returns its summary and fills 'check'. |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L734) | write_reach(out: Path, plan: Plan, check: JointCheck) | 'reach_{tag}.csv': what each result reaches, by the criterion and by search. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L754) | write_log(out: Path, plan: Plan) | The full attempt log of a small exploration. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L764) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms and recorded assertions, by orbit count and closed form. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/evidence.py#L787) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/twentysecond/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/explore.py)

```text
Attempting every change of the twenty-second seed on results, round by round, from the empty state.

Given by the seed
    Attempt every change, fewest additions first.  Attempt 100 changes along
    each alternative, finishing earlier changes on every alternative before
    later ones.  Do not invent a change to reach 100.  If the alternatives
    exceed what can be completed, declare a finite bound, export the exact
    frontier, and prove what is complete within it.

Cited from the ninth derivation (`ninth.explore`) and re-checked
    The protocol is the ninth's (reading C6): round `k` attempts every change
    on every result first reached in round `k − 1`; the bound is on terms and
    rounds together; the frontier is the attempts leaving the bound on terms
    (always "add a term") and the results of the last round.  What changes:
    a result is now the least writing of a *plain* state (`result_of`), and
    its changes are those of that plain state (reading C-X, derived to give
    every result one change away).  Written again with those two
    replacements; the record of an attempt keeps the outcome state as
    reached (`raw`) beside its result.

Derived (paper; `lean4_core/Twentysecond/Cost.lean`)
    The round of a result is its cost `n + Σ |excess|`; a shortest sequence
    is additions only and every state along it is plain, so it never has
    more terms than its end: the shortest-sequence counts are exact within
    the bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/explore.py#L48) | order(state: DState) | A fixed order on states, for reproducible output. |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/explore.py#L54) | state, change, raw, outcome, beyond; methods: | One attempted change on a result: the change, the state it reaches, and that state's result.  'outcome' is 'None' for an outcome beyond the bound on terms ('beyond'). |
| [Exit](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/explore.py#L68) | state, change; methods: | A frontier entry: an attempt that leaves the bound on terms (always "add a term"). |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/explore.py#L76) | start, bound, rounds, depth, new_per_round, attempts_per_round, frontier, log; methods: last_new_round, awaiting | Everything recorded by 'explore'. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/explore.py#L99) | attempt(state: DState, change: Change, bound: int) | Attempt 'change' on the result 'state' and record what happens.  Every change is performed. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/explore.py#L107) | explore(start: DState, bound: int, rounds: int=100, keep_log: bool=False) | Explore results from 'start' for 'rounds' rounds, keeping every result with at most 'bound' terms. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/explore.py#L153) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted.  Yields the result, the change, the outcome state, and its result. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/explore.py#L168) | count_shortest_sequences(expl: Exploration) | How many shortest sequences of changes reach each explored result from the start.  A sequence is counted change by change on the results' plain states; only additions that raise the round by one are followed (a shortest sequence has no other change: 'lean4_core/Twentysecond/Cost.lean', 'shortest_additions').  Exact within the bound: every state along a shortest sequence is plain and has no more terms than its end. |

## follows

[code/twentysecond/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/follows.py)

```text
What does not follow: the ninth's statements about a result, read on its plain state.

Cited from the ninth derivation (`ninth.follows`) and re-checked (computed
again)
    `STATEMENTS` (the earlier unnamed one-relation statements on each part,
    the eighth's joint statements, nothing at all, unchanged by the exchange)
    are predicates on states.  Under reading C-R a statement about a result is
    read on its plain state, so each is evaluated on the explored results
    (least writings of plain states).  One of them, "some pair asserted in
    both relations", is false of every plain state by construction; the
    others are tested for holding and failing within the bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/follows.py#L27) | statement, wording, holds_at, holds_round, fails_at, fails_round; methods: in_every_result, in_no_result, independent | Where a statement first holds and first fails among the explored results. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/follows.py#L53) | verdict(expl: Exploration, statement: Statement8) | Earliest results (round, then fixed order) where 'statement' holds / fails. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/follows.py#L72) | verdicts(expl: Exploration) | Verdicts for every statement tested. |

## leanreport

[code/twentysecond/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/leanreport.py)

```text
Build `lean4_core/` (library `Twentysecond`) and record the axioms of every cited theorem.

Writes `evidence/twentysecond/lean_axioms.txt`: the outcome of the build, a
scan of `lean4_core/` for `sorry`, `admit` and declared axioms, and the output
of `#print axioms` for every theorem the paper cites
(`Twentysecond/Axioms.lean`).  `lean4_core/` has no outside library, and the
task allows only `propext` and `Quot.sound`: the report is refused, not
written, when a cited theorem depends on anything else — `Classical.choice`
included, unlike the earlier derivations' reports.

Cited from the first derivation (`xry.leanreport`) and re-checked (no change)
    `run` (the command runner), `forbidden` (the source scan) and
    `_USES_SORRY` mention no library; the allowed axioms are narrowed here.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [outside_allowed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/leanreport.py#L32) | outside_allowed(axioms: str) | Every line of '#print axioms' output that is not a report within 'ALLOWED_AXIOMS'. |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/leanreport.py#L49) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build, the scan or the axioms fail. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/leanreport.py#L75) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/twentysecond/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/orbits.py)

```text
Counting the results of the twenty-second seed without listing them.

Computed.  A result with `n` terms is an excess function on the `n²` ordered
pairs (a whole number at each, of either sign) up to rewriting the terms
(paper; `lean4_core/Twentysecond/Same.lean`, `Rename.lean`); its cost is
`n + Σ |excess|`.  Orbit counting: average, over the rewritings of `n`
terms, the excess functions a rewriting leaves unchanged — those constant
on every cycle of ordered pairs.  A cycle of length `L` carrying the value
`e` weighs `L·|e|`, so each cycle contributes `1 + 2(x^L + x^{2L} + …) =
(1 + x^L)/(1 − x^L)` (`count_results`).  This is independent of the
exploration (`twentysecond.explore`); agreement between the two is the
completeness certificate within the bound.

Derived (paper)
    * With one term: the one excess `e(0, 0)` is any whole number; total
      `t = |e|`: one result for `t = 0`, two for every `t ≥ 1`
      (`one_term_count`).
    * With two terms: the four excesses with `Σ |e| = t` number
      `8t(t² + 2)/3` for `t ≥ 1` (by how many are non-zero:
      `Σ_k C(4, k)·2^k·C(t − 1, k − 1)`), and the swap of the two terms fixes
      `2t` of them for even `t ≥ 2` (`e00 = e11`, `e01 = e10`); halved:
      `4t(t² + 2)/3 + [t even]·t` for `t ≥ 1`, `1` for `t = 0`
      (`two_term_count`).  So the results of round `r` with at most two
      terms are `[r = 0] + [r ≥ 1]·one(r − 1) + [r ≥ 2]·two(r − 2)`
      (`two_term_round_count`): 1, 1, 3, 6, 20, 46, 102, 182, 312, … — of
      order `r³`, where the ninth's were of order `r⁷`.

Cited from the first derivation (`xry.orbits`) and re-checked (no change)
    `partitions` (cycle types of the rewritings of `n` terms) and
    `class_size` (how many rewritings have a cycle type) mention no state.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [all_pair_cycles](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/orbits.py#L51) | all_pair_cycles(parts: tuple[int, ...]) | Cycle lengths (with multiplicity) of all 'n²' ordered pairs under a rewriting of cycle type 'parts'. |
| [count_results](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/orbits.py#L73) | count_results(n: int, degree: int) | Results with 'n' terms by recorded assertions 't = Σ \|excess\|', 't = 0..degree'. |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/orbits.py#L92) | layer_counts(upto: int) | How many results need exactly 'k' changes, for 'k = 0..upto', with no bound on terms. |
| [counts_within](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/orbits.py#L101) | counts_within(bound: int, rounds: int) | The results within 'bound' terms and 'rounds' rounds, by "terms/assertions" (non-zero counts only). |
| [one_term_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/orbits.py#L111) | one_term_count(t: int) | Results with one term recording 't' assertions: 'e(0, 0) = ±t'. |
| [two_term_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/orbits.py#L118) | two_term_count(t: int) | Results with two terms recording 't' assertions, in closed form. |
| [two_term_count_by_parts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/orbits.py#L127) | two_term_count_by_parts(t: int) | The same count by how many of the four excesses are non-zero (the step of the proof). |
| [two_term_round_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/orbits.py#L138) | two_term_round_count(r: int) | Results of round 'r' with at most two terms, in closed form. |

## reach

[code/twentysecond/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/reach.py)

```text
Reachability between results under the twenty-second seed.

Derived (paper; `lean4_core/Twentysecond/Reach.lean`, `reach_criterion`)
    A result reaches another exactly when the other has a term or the first
    is the empty state — the ninth's criterion (`paper/ninth/`, D8),
    re-proved for this seed's results: remove every assertion, identify the
    terms down to one, add terms, add the plain state of the target.  No
    state along that path has more terms, or a larger cost, than the larger
    of the two ends, so the search among the results of one exploration
    (`reach_graph`) decides every pair within its bound.

Cited from the ninth derivation (`ninth.reach`) and re-checked
    `reachable` is the ninth's criterion with the same wording; it is written
    again here for results (the least writings of plain states) and compared
    with a search, not imported.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/reach.py#L27) | reachable(s: DState, t: DState) | Is the result 't' reachable from the result 's'?  Exactly when 't' has a term or 's' is empty. |
| [reach_graph](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/reach.py#L32) | reach_graph(expl: Exploration) | The explored results one change away from each explored result (its changes performed, whatever its round). |
| [reachable_in_graph](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/reach.py#L46) | reachable_in_graph(graph: dict[DState, tuple[DState, ...]], s: DState) | Every result reached from 's' along the graph, 's' included. |

## readings

[code/twentysecond/readings.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py)

```text
The unchosen readings C-J2 and C-J3 of the changed sentence, computed at a small bound.

Kept because each gives different results (rule 4 of the task).

C-J2 (the letters as placeholders: any `xry` with any `usv`)
    The sameness these steps generate keeps the terms and the difference of
    the two totals `D = Σ M_r − Σ M_s` and nothing else: with a term, any
    two states with equally many terms and the same `D` are joined by adding
    and taking out such pairs (paper).  A result is `(n, D)`, `D = 0` when
    `n = 0`.  Every change moves `n + |D|` by at most one (an identification
    keeps both totals), and additions reach `(n, D)` in `n + |D|`: the cost
    is `n + |D|` (`cost_j2`); the results of round `r` within `N` terms are
    `[r = 0] + [1 ≤ r ≤ N] + 2·min(r − 1, N)` for `r ≥ 1`
    (`round_count_j2`).  The exploration (`explore_j2`) attempts the changes
    of a state of each result that asserts a pair in both relations, so that
    both removals are there; the outcomes of every state of a result are
    among them (paper).

C-J3 (only two different terms: `xrx` and `xsx` are not merged)
    Off the diagonal the excess is kept; on it both multiplicities.  Under
    the chosen C-X′ reading (a result's changes are those of its reduced
    state, `reduce_j3`), the cost is the size of the reduced state
    (`cost_j3`) and the results are counted per cycle of pairs: off the
    diagonal `(1 + x^L)/(1 − x^L)`, on it `1/(1 − x^L)²` (`count_j3`).
    Under C-X (a change of any state of the result), identification depends
    on the state taken: two terms with `k` copies of `0r1` and `0s1` (one
    result with the two terms asserting nothing) identify to one term asserting
    `ara` and `asa` `k` times each — a different result for every `k`, all
    three changes from the empty state (`padding_witness`): round 3 is
    infinite and no bound on terms and rounds makes the rounds finite.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [key_j2](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py#L58) | key_j2(state: DState) | The result of a state under C-J2: its terms and 'Σ M_r − Σ M_s'. |
| [rep_j2](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py#L63) | rep_j2(n: int, d: int) | A state of the C-J2 result '(n, d)' asserting a pair in both relations (when it has a term). |
| [cost_j2](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py#L74) | cost_j2(key: tuple[int, int]) | 'n + \|D\|'. |
| [explore_j2](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py#L79) | explore_j2(bound: int, rounds: int) | Results under C-J2 within 'bound' terms and 'rounds' rounds, with their rounds. |
| [round_count_j2](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py#L99) | round_count_j2(r: int, bound: int) | Results of round 'r' within 'bound' terms under C-J2, in closed form. |
| [reduce_j3](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py#L106) | reduce_j3(state: DState) | Off the diagonal, the pairs asserted in both relations taken out; on it, nothing taken out. |
| [cost_j3](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py#L121) | cost_j3(state: DState) | The size of the reduced state: terms, 'Σ \|excess\|' off the diagonal, both multiplicities on it. |
| [explore_j3](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py#L126) | explore_j3(bound: int, rounds: int) | Results under C-J3 (changes of the reduced state, C-X′) within 'bound' terms and 'rounds' rounds. |
| [count_j3](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py#L146) | count_j3(n: int, degree: int) | Results under C-J3 with 'n' terms by cost minus terms, '0..degree', by orbit counting. |
| [padding_witness](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/readings.py#L172) | padding_witness(k: int) | Under C-J3 and C-X: a state of the two-term result asserting nothing, and its identification.  Returns the padded state (two terms, 'k' copies of '0r1' and of '0s1'), the reduced result of identifying its two terms (one term, 'ara' and 'asa' 'k' times each), and that result's cost under C-X′. |

## state

[code/twentysecond/state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py)

```text
States, the excess, the plain state and the result (twenty-second seed).

Given by the twenty-second seed
    The ninth seed's sentences, word for word, except one: "Two results that
    differ only in how their terms are written, or only by an `xry` and an
    `xsy` asserted together, are the same result."

Cited from the ninth derivation (`ninth.state`) and re-checked (no change)
    The state is the ninth's two-relation state without names (`DState`
    with `names = None`), the beginning its empty state, `canonical` its
    least writing under rewriting (acting on both relations at once), `swap`
    its exchange of the two relations, `rewrite` its rewriting.  None of them
    mentions sameness of results, so they stand as they are.

Chosen here (reading C-J1 of the paper)
    "Differ only by an `xry` and an `xsy` asserted together": one state is
    the other with one more `xry` and one more `xsy` on the same two terms
    (`x = y` allowed); "are the same result" makes the sameness the
    equivalence these steps and rewriting generate.

Derived (paper; `lean4_core/Twentysecond/Same.lean`, `Rename.lean`)
    Two states are the same result exactly when they have equally many terms
    and, under one rewriting, the same *excess* `M_r(x, y) − M_s(x, y)` at
    every ordered pair.  Each result has one *plain state* up to writing: at
    every pair at most one relation asserts (`plain`).  So the least writing
    of the plain state (`result_of`) is a complete invariant of a result.

Chosen here (reading C-R)
    What is recorded for a result (the terms and assertions it adds to what
    is given, nothing being given) is read on its plain state: its terms, its
    assertions in `r` and in `s` (`recorded`).  Their sum is the cost.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [excess](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py#L60) | excess(state: DState, x: int, y: int) | 'M_r(x, y) − M_s(x, y)': how many more times 'xry' is asserted than 'xsy'. |
| [common](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py#L66) | common(state: DState) | At every ordered pair, how many times it is asserted in both relations: 'min(M_r, M_s)'. |
| [together_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py#L71) | together_count(state: DState) | How many pairs asserted together the state holds (each an 'xry' with its 'xsy'). |
| [plain](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py#L76) | plain(state: DState) | The plain state: every pair asserted together taken out, so no pair is asserted in both relations. |
| [is_plain](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py#L83) | is_plain(state: DState) | Is no pair asserted in both relations? |
| [result_of](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py#L88) | result_of(state: DState) | The result of 'state': the least writing of its plain state (equal exactly for same results). |
| [same](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py#L93) | same(s: DState, t: DState) | Are 's' and 't' the same result (rewriting, and pairs asserted together)? |
| [recorded](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py#L98) | recorded(state: DState) | What is recorded for the result of 'state': its terms, its assertions in 'r', in 's' (plain state). |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py#L104) | cost(state: DState) | 'n + Σ \|excess\|': the terms plus the assertions of the plain state. |
| [written](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentysecond/state.py#L110) | written(state: DState) | The state written in the seed's notation; the empty state in words. |
