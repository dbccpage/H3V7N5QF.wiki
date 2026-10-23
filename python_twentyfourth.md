# Python package reference: twentyfourth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/twentyfourth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/__init__.py)

```text
The twenty-fourth derivation: the twenty-third seed with filling one term made a change.

`prompt/twentyfourth/seed_prompt.md` is the twenty-third seed with a fifth kind
of change — filling one term — and one sentence added: a filled term `x`
balances when `xrx` and `xsx` are asserted equally often, and for every result
it is recorded which filled terms balance.  Modules: `state` (states with
filled terms, the mark of a result, the balance record, how a result stands
against the one asserting nothing), `changes` (the five kinds, the readings of
filling and identifying), `explore` (states explored, results formed
afterwards), `cost`, `orbits` (counts), `embed` (the twenty-third mapped in,
the two maps back, the twenty-third's record question), `reach`, `readings`
(the unchosen readings and the generated sameness), `follows`, `evidence`,
`leanreport`.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/twentyfourth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/__main__.py)

```text
`python -m twentyfourth`: write `evidence/twentyfourth/`, or check that it regenerates.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/__main__.py#L17) | main(argv: Sequence[str] \| None=None, plan: Plan \| None=None) | See implementation. |

## changes

[code/twentyfourth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/changes.py)

```text
Changes of the twenty-fourth seed: the four kinds of the twenty-third, and filling one term.

Given by the seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion; filling one term.  Nothing else is a
    change.  Identifying two terms replaces both by one term in every
    assertion.

Cited from the ninth derivation (`ninth.changes`) and re-checked (no change)
    `Change`, `Kind`, `changes` and `perform` act on the two-relation state
    and mention no filled term: the four kinds are performed on the state's
    `base` as they stand.  `identification_map` (`xry.changes`) says where each
    term goes (the one term written as the smaller); the filled terms follow
    it.

Chosen here (readings C-F1, C-I1, C-O of the paper; unchosen readings kept)
    * Filling `x` makes `x` filled and changes nothing asserted; filling a
      filled term is not a change (`FILL_MARK`).  Unchosen: `FILL_COUNT`
      (C-F2, a count raised by one), `FILL_LOOPS` (C-F3, also asserting `xrx`
      and `xsx` once), `FILL_BALANCE` (C-F4, also adding the missing `xrx` or
      `xsx` until they are asserted equally often).
    * Identifying: the one term is filled when either was (`ID_EITHER`, C-I1);
      unchosen `ID_BOTH` (C-I2) and `ID_NEVER` (C-I3).
    * The order of the attempts, fewest additions first: identifications,
      removals in `r`, in `s`, fillings (they add no term and no assertion), a
      term, additions in `r`, in `s`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Reading](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/changes.py#L69) | fill, identify; methods: tag | What filling does, and what identifying does to filled terms. |
| [Fill](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/changes.py#L92) | x; methods: written | Filling the term 'x'. |
| [kind_of](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/changes.py#L105) | kind_of(change: Move) | The kind of a change, in words. |
| [written](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/changes.py#L110) | written(change: Move, state: FState) | The change in words. |
| [is_raising](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/changes.py#L115) | is_raising(change: Move) | Is 'change' one that a shortest sequence may use: adding a term, adding an assertion, filling? |
| [moves](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/changes.py#L120) | moves(state: FState, reading: Reading=CHOSEN) | Every change of 'state', fewest additions first (reading C-O). |
| [perform24](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/changes.py#L170) | perform24(state: FState, change: Move, reading: Reading=CHOSEN) | The outcome of 'change' under 'reading'. |

## cost

[code/twentyfourth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/cost.py)

```text
The fewest changes to a result, and what is recorded for it.

Cited from the twenty-third derivation (`twentythird.cost`) and re-checked
    The fewest assertions among the states of the result of a twenty-third
    state (`fewest`, by raising sets of terms), its cost `n + fewest`
    (`cost23`), the states asserting the fewest (`fewest_states`) and its
    record (terms, assertions in `r`, in `s` of a state asserting the fewest,
    `record23`) are about the assertions only.  A state here asserts what its
    `base` asserts, so they are read on the base (no change).

Derived (paper, D5; `lean4_core/Twentyfourth/Cost.lean`, `cost24`)
    The fewest changes to a result is the twenty-third's cost of its base plus
    the number of its filled terms: the twenty-second's `phi` plus the filled
    count rises by at most one per change (a filling by exactly one; an
    identification lowers `phi` and keeps or lowers the filled count), and
    additions then fillings reach it.  Under the unchosen C-F2 each filling
    counts (`cost_counted`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/cost.py#L32) | cost(state: FState) | The fewest changes from the empty state to the result of 'state' (reading C-F1). |
| [cost_counted](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/cost.py#L37) | cost_counted(state: FState) | The fewest changes under C-F2: every filling counted. |
| [potential](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/cost.py#L42) | potential(state: FState) | The twenty-second's 'phi' of the base (terms plus the plain state's assertions) plus the filled terms. |

## embed

[code/twentyfourth/embed.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py)

```text
The twenty-third seed mapped in, the two maps back, and the twenty-third's record question.

Derived (paper, D9–D11; `lean4_core/Twentyfourth/Map.lean`)
    * The twenty-third's results map one to one into this seed's results: a
      twenty-third state is read as a state with no term filled (`of_state`),
      two such are one result here exactly when they are one result there, and
      each of the twenty-third's changes is a change here of the same kind (an
      identification of two unfilled terms fills nothing).  So no two
      twenty-third results become one: the merge loses nothing.
    * The map back (`read_back`): a result with no filled term goes to its
      twenty-third result, any other to "none".  It returns the original on
      every mapped result; the smallest result answered "none" is one term,
      filled, nothing asserted, at cost 2, and it is the only one at that cost
      (`smallest_none`).
    * The forgetting map (`forget_key`): every result to the twenty-third
      result of its states; it answers every result, returns the original on
      mapped results, carries each change to a change of the same kind or,
      for a filling, to no change; it loses the filled terms and with them
      the record of which balance.
    * The twenty-third's record (terms, assertions in `r` and in `s`) records
      no assertion exactly for the result asserting nothing, but does not show
      which terms keep a result from being it: results with one record are
      kept by one term, by two, or only by three (`record_question`).

Cited from the twenty-third derivation (`twentythird.explore`) and re-checked
(computed again)
    Its grouped exploration is run at the same bounds: its results must be
    this seed's results with no filled term, at the same rounds, with the same
    numbers of shortest sequences (`compare_with_twentythird`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [lift_key](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py#L59) | lift_key(key: Key) | The mark here of a twenty-third result read with no term filled. |
| [read_back](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py#L65) | read_back(key: Key24) | The map back: the twenty-third result of a result with no filled term, "none" ('None') otherwise. |
| [forget_key](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py#L71) | forget_key(key: Key24) | The forgetting map: the twenty-third result of the states of a result (the least table comes first). |
| [smallest_none](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py#L76) | smallest_none(grouped: Grouped) | The first result, in round then fixed order, that the map back answers "none" on. |
| [Comparison](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py#L85) | twentythird, missing, extra, round_differs, sequences_differ, forgotten_onto, largest_fibre; methods: | This seed's results with no filled term against the twenty-third's run at the same bounds. |
| [compare_with_twentythird](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py#L97) | compare_with_twentythird(grouped: Grouped) | The twenty-third's results, lifted, against the results here with no filled term. |
| [record_witnesses](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py#L118) | record_witnesses() | 'a b; ara' with 'a b; arb', and 'a b c; ara asb' with 'a b c; arb bsa': one record each, kept by different numbers of terms. |
| [RecordQuestion](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py#L128) | records, records_with_several_sizes, records_with_several_term_counts, first, whether_shown; methods: | The twenty-third's results grouped by their record, and how many terms keep each from nothing. |
| [record_question](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py#L138) | record_question(theirs: Grouped23) | Does the twenty-third's record show which terms keep a result from being the one asserting nothing? |
| [unfilled_key](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/embed.py#L166) | unfilled_key(base: DState) | The mark of a twenty-third state read with no term filled (equal to 'lift_key' of its mark there). |

## evidence

[code/twentyfourth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py)

```text
Writes `evidence/twentyfourth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/run_twentyfourth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Every differential check of this derivation records its disagreements in one
dataclass, `FillCheck`; every list must be empty on correct code, and each has
an injection test (`tests/test_twentyfourth_evidence.py`) and a mutation in
the twenty-fourth panel of `ci/check_mutation_bite.py`.

Cited from the first derivation (`xry.evidence`) and re-checked (no change)
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on which changes there are or on when two states are one result.

Cited from the twenty-third derivation and re-checked (computed again)
    Its grouped exploration is run beside each exploration here, at the same
    bounds: its results must be this seed's results with no filled term, at
    the same rounds, with the same numbers of shortest sequences
    (`twentythird_mismatch`).  Its record is asked the task's first question
    over its own results (`record_question_mismatch`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L110) | bound, rounds, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, reach_bound, reach_rounds, same_small, same_large, readings_bound, readings_rounds, layers_upto, closed_form_upto, points_upto; methods: runs | The declared bounds of one evidence run.  Three explorations of states ('runs': terms, rounds), each grouped into results and compared with the twenty-third's run at the same bounds; a full attempt log at ('log_bound', 'log_rounds'); reachability among the results of ('reach_bound', 'reach_rounds') under each reading of identifying; the generated sameness by search on one and two terms, 'same_small' assertions per relation joined within 'same_large'; the unchosen readings at ('readings_bound', 'readings_rounds').  Two preconditions make the searches complete: the joins of the sameness need 'same_large ≥ 3 · same_small' (two same states on two terms differ by raising one term at most '2 · same_small' times, 23:D1); and reachability by search needs 'reach_bound ≥ 2' and 'reach_rounds ≥ 3', s |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L157) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [FillCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L163) | round_not_cost, balance_mismatch, tell_mismatch, record_mismatch, count_mismatch, two_term_mismatch, sequences_mismatch, change_mismatch, respect_mismatch, twentythird_mismatch, read_back_mismatch, forget_mismatch, reach_mismatch, exchange_mismatch, sameness_mismatch, readings_mismatch, record_question_mismatch; methods: clean, as_dict | Every disagreement found by the differential checks; all lists empty on correct code. |
| [key_text](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L193) | key_text(key: Key24) | A result's mark, written: its terms, its normal excess table, its filled terms. |
| [outcome_key](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L203) | outcome_key(state: FState, change: Move, reading: Reading=CHOSEN) | The result of the outcome of 'change' performed on 'state'. |
| [align](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L208) | align(state: FState, target: FState) | A rewriting of 'state' that is the same result as 'target' at 'target''s writing. |
| [class_from_key](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L220) | class_from_key(key: Key24) | The told / not told class read from the mark alone (independently of 'tell_class'). |
| [check_results](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L236) | check_results(grouped: Grouped, check: FillCheck) | Every result: its round against the cost; the balance record of every state against the mark; the told class against the mark; the twenty-third's record on every state asserting the fewest; the exchange; every state's round against its potential; the independent counts and the two-term closed form. |
| [check_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L287) | check_sequences(grouped: Grouped, check: FillCheck) | Shortest sequences: on one-term results the closed form 't + 1' with the term filled, '1' without. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L302) | check_changes(grouped: Grouped, check: FillCheck) | Every change performed on every explored state whose changes were attempted: from a state asserting the fewest the cost rises by at most one; a filling raises it by exactly one; the move is odd except for identifying two filled terms (reading C-I1), which moves it by an even number; no change returns a state to its own result.  Returns counts. |
| [check_respect](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L339) | check_respect(grouped: Grouped, check: FillCheck, most_terms: int=3) | Filling respects the sameness: on results with at most 'most_terms' terms, every filling (and every addition of an assertion) performed on each of the result's reached states lands on one result. |
| [compare_twentythird](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L359) | compare_twentythird(grouped: Grouped, check: FillCheck) | The twenty-third's run at the same bounds: its results are the results here with no filled term. |
| [check_read_back](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L378) | check_read_back(grouped: Grouped, check: FillCheck) | The map back: the original on every result with no filled term; "none" exactly with a filled term; the first "none" is the one-term result, filled, at round 2, and the only "none" of that round. |
| [check_forget](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L399) | check_forget(grouped: Grouped, check: FillCheck) | The forgetting map: every result to the twenty-third result of its states (against the twenty-third's own mark); every change, forgotten, is a change of the twenty-third seed or, for a filling, none: the forgotten outcome is one of the twenty-third's outcomes of the forgotten state, or that state. |
| [check_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L418) | check_reach(grouped: Grouped, check: FillCheck) | The reachability criterion of the exploration's reading against a search along the changes. |
| [check_sameness](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L443) | check_sameness(small: int, large: int, check: FillCheck) | The equivalence the seed's clauses generate on states with filled terms, by search, against the mark. |
| [check_readings](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L460) | check_readings(bound: int, rounds: int, check: FillCheck, chosen: Grouped) | C-F2 (rounds against the counted cost), C-F3, C-F4, C-I2, C-I3, C-E′ (the chosen results and rounds). |
| [check_record_question](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L494) | check_record_question(grouped: Grouped, check: FillCheck) | The twenty-third's record: the witnesses record the same and are kept by different numbers of terms; over the twenty-third's results, it records no assertion exactly for the result asserting nothing. |
| [audit](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L519) | audit(bound: int, rounds: int) | Every differential check at small bounds, writing nothing: the mutation gate's assay. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L541) | write_run(out: Path, bound: int, rounds: int, check: FillCheck) | One exploration: its results, rounds, frontier and statements; every check on it. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L625) | write_counts(out: Path, plan: Plan, check: FillCheck) | The independent counts: by terms, filled terms and assertions; the two-term closed form for every round up to 'closed_form_upto', checked against a listing of points; results per round without a bound on terms. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L646) | write_log(out: Path, plan: Plan) | Every attempt at a small bound, one JSON object per line. |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L667) | write_reach(out: Path, plan: Plan, check: FillCheck) | Reachability under C-I1, C-I2, C-I3 against a search. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L683) | write_given(out: Path, plan: Plan, check: FillCheck) | The witnesses the paper cites, computed. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/evidence.py#L714) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/twentyfourth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py)

```text
Changes performed on states, round by round, from the empty state; the results formed afterwards.

Given by the seed
    Attempt every change, fewest additions first; 100 changes along each
    alternative, earlier changes on every alternative before later ones; a
    finite bound, the exact frontier, and what is complete within it.  The
    task: "Explore by performing changes on states, as the twenty-third's
    exploration does, and form the results afterwards."

Cited from the twenty-third derivation (`twentythird.explore`) and re-checked
    Its exploration is the twenty-second's: every change performed on every
    state reached, a state kept as its plain state at its least writing,
    bounded in terms and rounds, the frontier the attempts leaving the bound on
    terms; the results formed afterwards, the round of a result the first round
    in which one of its states is reached (reading C-E).  Written again here
    for states with filled terms (a fifth kind of change, and the filled
    terms carried by the least writing): re-proved, and compared with the
    twenty-third's own run on the results with no filled term
    (`twentyfourth.embed`).

Chosen here (reading C-E′, unchosen, computed at a small bound)
    `plain_states=False` keeps every state at its least writing instead of its
    plain state: the ninth's exploration of states, with filled terms.

Derived (paper, D5, K2)
    The round of a state is the twenty-second's `phi` (terms plus the plain
    state's assertions) plus its filled terms; the round of a result is its
    cost, and the states of it reached in that round are exactly its states
    asserting the fewest.  A shortest sequence adds terms, adds assertions and
    fills, and never has more terms than its end: the counts are exact within
    the bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py#L56) | order(state: FState) | A fixed order on states, for reproducible output. |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py#L62) | state, change, raw, outcome, beyond; methods: | One attempted change: the state, the change, the state reached and the state kept ('None' beyond). |
| [Exit](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py#L73) | state, change; methods: | A frontier entry: an attempt that leaves the bound on terms (always "add a term"). |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py#L81) | reading, plain_states, bound, rounds, depth, new_per_round, attempts_per_round, frontier, log; methods: keep | Everything recorded by 'explore_states'. |
| [explore_states](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py#L99) | explore_states(bound: int, rounds: int, reading: Reading=CHOSEN, plain_states: bool=True, keep_log: bool=False) | Every state reached from the empty state within 'bound' terms and 'rounds' rounds. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py#L139) | performed(expl: Exploration) | Every change within the bound on every state whose changes were attempted.  Yields the state, the change, the state reached, and the state kept. |
| [Grouped](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py#L155) | states, round_of, members; methods: fewest_members, representative, ordered_keys, bound, rounds | An exploration of states, and this seed's results formed from it. |
| [group](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py#L186) | group(expl: Exploration) | Form the results from the states an exploration reached. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py#L196) | explore(bound: int, rounds: int, reading: Reading=CHOSEN, plain_states: bool=True, keep_log: bool=False) | The exploration of states from the empty state, then the results formed. |
| [shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/explore.py#L207) | shortest_sequences(grouped: Grouped) | Shortest sequences of changes to each result: counted change by change on the states kept.  Only changes that raise the round by one and add a term, add an assertion or fill are followed (a shortest sequence has no other change, D5); a result's count adds up the counts of its states reached in its round. |

## follows

[code/twentyfourth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py)

```text
What does not follow: statements read on the states of a result asserting the fewest.

Cited from the ninth and twenty-third derivations (`ninth.follows`,
`twentythird.follows`) and re-checked (computed again)
    Their statements are predicates on two-relation states; here they are read
    on the base of every state of a result asserting the fewest, with the
    twenty-third's three verdicts: *holds* (on all), *fails* (on all),
    *depends on the state* (on some and not others).

Defined here
    Statements about the filled terms: some term is filled; every term is
    filled; every filled term balances; the result is told apart from the one
    asserting nothing by a filled term that does not balance; a term that does
    not balance is filled (every loop of non-zero excess is at a filled term);
    unchanged by exchanging the two relations, the filled terms kept.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [some_term_filled](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py#L35) | some_term_filled(state: FState) | Some term is filled. |
| [every_term_filled](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py#L40) | every_term_filled(state: FState) | Every term is filled. |
| [every_filled_term_balances](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py#L45) | every_filled_term_balances(state: FState) | Every filled term balances. |
| [told_apart](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py#L50) | told_apart(state: FState) | A filled term that does not balance tells the result apart from the one asserting nothing. |
| [unbalanced_loops_filled](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py#L55) | unbalanced_loops_filled(state: FState) | Every term whose 'xrx' and 'xsx' are asserted unequally often is filled. |
| [unchanged_by_exchange](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py#L61) | unchanged_by_exchange(state: FState) | Exchanging the two relations, the filled terms kept, gives the same result. |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py#L78) | statement, wording, holds_at, fails_at, depends_at, results_where_it_depends; methods: in_every_result | Where a statement first holds, fails, and depends on the state, among the explored results. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py#L94) | verdict(grouped: Grouped, statement: Callable[[FState], bool], name: str, wording: str) | Read 'statement' on every state asserting the fewest of every explored result. |
| [on_base](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py#L112) | on_base(statement: Callable[[DState], bool]) | An earlier statement, read on the base of a state. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/follows.py#L121) | verdicts(grouped: Grouped) | Verdicts for every statement tested: the earlier ones on the base, then this seed's. |

## leanreport

[code/twentyfourth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/leanreport.py)

```text
Build `lean4_core/` (library `Twentyfourth`) and record the axioms of every cited theorem.

Writes `evidence/twentyfourth/lean_axioms.txt`: the outcome of the build, a
scan of `lean4_core/` for `sorry`, `admit` and declared axioms, and the output
of `#print axioms` for every theorem of the library
(`Twentyfourth/Axioms.lean`).  The task allows only `propext` and
`Quot.sound`: the report is refused, not written, when a theorem depends on
anything else — `Classical.choice` included.

Cited from the twenty-second and twenty-third derivations
(`twentysecond.leanreport`, `twentythird.leanreport`) and re-checked (no change)
    `outside_allowed`, the allowed set and the toolchain mention no library;
    `run`, `forbidden` and `_USES_SORRY` come from the first derivation's
    `xry.leanreport`.  The report is the twenty-third's with the library name
    changed.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/leanreport.py#L33) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build, the scan or the axioms fail. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/leanreport.py#L59) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/twentyfourth/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/orbits.py)

```text
Counting the results of the twenty-fourth seed without the exploration.

A result is a result of the twenty-third (its terms and excess up to raising
and rewriting) together with the set of its filled terms, the same rewriting
acting on both; its cost is `n + k + t`, `k` filled terms and `t` the fewest
assertions (D5).  Counted by `n/k/t`:

Derived (paper, D14)
    * No term: one result.
    * One term: the loop's excess `d` and whether the term is filled; `t = |d|`:
      one result for `t = 0`, two for `t ≥ 1`, for `k = 0` and for `k = 1`.
    * Two terms: the two loops' excesses `d0`, `d1`, the two-way sum `S`, and
      the filled terms `f0`, `f1`, up to exchanging the two terms (which
      exchanges `d0, d1` and `f0, f1`); `t = |d0| + |d1| + |S|`.  The points of
      `Z³` at distance `t ≥ 1` number `4t² + 2`; with no term or both terms
      filled the exchange fixes the `2t` points with `d0 = d1`, so
      `2t² + t + 1`; with one term filled it fixes nothing (it moves the filled
      term), so `4t² + 2`; one result each for `t = 0` (`two_term_count`).
    * Three terms: the three loops, the three two-way sums, the sum `T` around
      `0, 1, 2` and the filled terms, up to the rewritings of the three terms,
      with the twenty-third's closed-form cost (`three_term_counts`).
    * Four or more terms (`listing_counts`): every excess table of weight at
      most `t` with every set of filled terms, grouped by `result_key`, each
      result at the least weight among its tables.

Cited from the twenty-third derivation (`twentythird.orbits`) and re-checked
(re-proved)
    `_l1_points` and `tables` list points of `Z^d`; the three-term count is its
    `three_term_counts` with the filled terms added to what the rewritings
    move.  Its one- and two-term counts are the `k = 0` rows here.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [one_term_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/orbits.py#L56) | one_term_count(k: int, t: int) | One-term results with 'k' filled terms recording 't' assertions. |
| [one_term_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/orbits.py#L63) | one_term_sequences(k: int, t: int) | Shortest sequences to a one-term result: the term, then 't' loops, the filling anywhere after the term. |
| [two_term_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/orbits.py#L70) | two_term_count(k: int, t: int) | Two-term results with 'k' filled terms recording 't' assertions, in closed form. |
| [two_term_count_by_points](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/orbits.py#L79) | two_term_count_by_points(k: int, t: int) | The same by listing the points '(d0, d1, S, f0, f1)' and grouping them under the exchange of the terms. |
| [two_term_round_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/orbits.py#L91) | two_term_round_count(r: int) | Results of round 'r' with at most two terms, in closed form. |
| [three_term_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/orbits.py#L107) | three_term_counts(degree: int) | Results with three terms by (filled terms, recorded assertions), 'k + t ≤ degree'. |
| [listing_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/orbits.py#L144) | listing_counts(n: int, degree: int) | Results with 'n' terms by (filled terms, recorded assertions), 'k + t ≤ degree', by listing. |
| [counts_within](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/orbits.py#L175) | counts_within(bound: int, rounds: int) | The results within 'bound' terms and 'rounds' rounds, by "terms/filled/assertions" (every count listed is at least one). |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/orbits.py#L185) | layer_counts(upto: int) | How many results need exactly 'c' changes, 'c = 0..upto', with no bound on terms. |

## reach

[code/twentyfourth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/reach.py)

```text
Reachability between results under the twenty-fourth seed, for each reading of identifying.

Chosen here (reading C-E, the twenty-third's)
    A result reaches another when some state of the first reaches, by changes
    performed on states, some state of the second.

Derived (paper, D12; `lean4_core/Twentyfourth/Reach.lean`)
    * Under C-I1 (the one term of an identification is filled when either
      was) a filled term never goes away: no change turns a state with a
      filled term into one without.  A result reaches another exactly when
      the other has a term or the first is empty, *and* the other has a filled
      term or the first has none (`reachable`).  The twenty-third's criterion
      (23:D12) fails exactly on the pairs from a result with a filled term to
      one without.
    * Under C-I2 and C-I3 a filled term can be merged away (with an unfilled
      term, or always), and the twenty-third's criterion holds.
    The path — remove every assertion, identify the terms down to one, add
    terms, fill, add the assertions of a state asserting the fewest — never has
    more terms, or a larger cost, than the larger of its two ends, except that
    under C-I2 and C-I3 unfilling one term takes a second term; a search among
    the states of one exploration decides every pair within its bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/reach.py#L33) | reachable(s: FState, t: FState, reading: Reading) | Does the result of 's' reach the result of 't' under 'reading'? |
| [search_graph](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/reach.py#L41) | search_graph(grouped: Grouped) | The explored states one change away from each explored state (every change performed, any round). |
| [reached_by_search](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/reach.py#L55) | reached_by_search(grouped: Grouped, graph: dict[FState, tuple[FState, ...]], key: Key24) | The results reached from any state of the result 'key', along the explored states, itself included. |

## readings

[code/twentyfourth/readings.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/readings.py)

```text
The unchosen readings, and the sameness the seed's clauses generate on states with filled terms.

Derived (paper, D1 and D16)
    * The sameness (C-S): rewriting (carrying the filled terms), one more pair
      asserted together, and raising one term generate exactly the classes of
      `result_key`.  Checked by search (`generated_classes`) on one and two
      terms, every pattern of filled terms, as the twenty-third checked its
      own (23:D1).
    * C-F1′ (filling a filled term is a change with its start as outcome):
      it reaches nothing, so the results and rounds are C-F1's (no search
      needed; `moves` under C-F1 simply leaves it out).
    * C-F2 (a count per term): different results; its rounds are
      `cost_counted`.
    * C-F3 (filling also asserts `xrx` and `xsx` once): the pair asserted
      together is taken out, so every outcome is C-F1's result.
    * C-F4 (filling adds the missing loops until the term balances): other
      outcomes (the loop's excess set to zero), the same results and rounds.
    * C-I2, C-I3 (the one term of an identification filled only when both
      were, never): the same results and rounds; other outcomes of some
      identifications (`identification_outcomes`).
    * C-E′ (the ninth's states, not plain, with filled terms): the same
      results and rounds.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [box_fstates](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/readings.py#L42) | box_fstates(n: int, total: int) | Every state on 'n' terms with at most 'total' assertions per relation, and every set of filled terms. |
| [fill_steps](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/readings.py#L47) | fill_steps(state: FState) | The states one step of the seed's clauses away: a rewriting (filled terms carried), one more pair asserted together, one term raised. |
| [generated_classes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/readings.py#L63) | generated_classes(n: int, small: int, large: int) | For every state with at most 'small' assertions per relation, the root of its class under the joins the clauses make among the states with at most 'large' per relation. |
| [identification_outcomes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/readings.py#L84) | identification_outcomes(grouped: Grouped, other: Reading) | Every identification performed in the chosen exploration, performed again under 'other': how many reach another result, and how each reading moves the cost (odd or even). |

## state

[code/twentyfourth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py)

```text
States with filled terms, the results of the twenty-fourth seed, and the record of which filled terms balance.

Given by the twenty-fourth seed
    The twenty-third's sentences, word for word, except two: the list of
    changes gains a fifth kind — "A change is exactly one of: identifying two
    terms; removing an assertion; adding a term; adding an assertion; filling
    one term." — and one sentence is added: "A filled term `x` balances when
    `xrx` and `xsx` are asserted equally often; for every result, record which
    filled terms balance."

Cited from the twenty-third derivation (`twentythird.state`) and re-checked
    The two-relation state `DState` (no names), `excess_table`,
    `normal_table`, `rewrite_table`, the sums kept by its sameness (`two_way`,
    `around`) and `nothing_certificate` are about states and excess tables and
    mention no filled term: imported as they are (no change).  Its mark of a
    result (`result_key`) is extended here by the filled terms, carried by the
    same rewriting.

Chosen here (readings C-F1, C-S, C-B of the paper)
    A state is the twenty-third's state with, for each term, how many times it
    is filled (`fills`): zero or one under C-F1, any number under the unchosen
    C-F2.  A rewriting carries the filled terms with the terms; pairs asserted
    together and raising touch none; two results that differ in which terms
    are filled are two results.  `x` balances when `M_r(x, x) = M_s(x, x)`.

Derived (paper; `lean4_core/Twentyfourth/Same.lean`, `Balance.lean`)
    Two states are one result exactly when they have equally many terms and,
    after one rewriting, excesses differing by `g(x) − g(y)` and the same
    filled terms: the least over the rewritings of (normal table, filled
    terms) is a complete mark (`result_key`).  A loop's excess is kept by the
    sameness, so whether a filled term balances is read on the result
    (`balance_record`, from the mark).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [FState](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L77) | base, fills; methods: n, filled, filled_count, fillings, key, written | A state of this seed: the twenty-third's state and, per term, how many times it is filled. |
| [empty](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L123) | empty() | What is given: no terms, nothing asserted, nothing filled. |
| [of_state](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L128) | of_state(base: DState) | A state of the twenty-third seed read as a state of this one with no term filled. |
| [forget](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L133) | forget(state: FState) | The state with its filled terms forgotten: a state of the twenty-third seed. |
| [plain](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L138) | plain(state: FState) | Every pair asserted together taken out; the filled terms kept. |
| [swap](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L143) | swap(state: FState) | The two relations exchanged; the filled terms kept. |
| [rewrite](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L149) | rewrite(state: FState, p: tuple[int, ...]) | The same state with term 't' written as 'p[t]': both relations and the filled terms. |
| [canonical](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L169) | canonical(state: FState) | The least writing of 'state' (both relations and the filled terms): equal exactly for same states. |
| [state_of](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L194) | state_of(state: FState) | The state an exploration keeps for 'state': its plain state at its least writing. |
| [result_key](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L199) | result_key(state: FState) | The mark of the result of 'state': equal exactly for two states that are one result. |
| [forget_caches](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L223) | forget_caches() | Empty the caches of least writings and marks; returns how many entries they held. |
| [same](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L231) | same(s: FState, t: FState) | Are 's' and 't' one result (rewriting, pairs asserted together, raising; filled terms carried)? |
| [balances](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L236) | balances(state: FState, x: int) | Is 'x' filled and are 'xrx' and 'xsx' asserted equally often? |
| [unbalanced_filled](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L242) | unbalanced_filled(state: FState) | The filled terms that do not balance. |
| [key_balance](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L247) | key_balance(key: Key24) | Which filled terms balance, read from the mark alone (at the result's least writing). |
| [balance_record](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L253) | balance_record(state: FState) | (filled terms that balance, filled terms that do not): the record without the writing. |
| [told](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L259) | told(state: FState) | Is the result told apart from the one asserting nothing by a filled term that does not balance? |
| [tell_class](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L264) | tell_class(state: FState) | How the result stands against the one asserting nothing on as many terms, the same terms filled.  'nothing' (it is that result); 'told' (a filled term does not balance); 'one filling away' (a loop of non-zero excess, at unfilled terms only); 'two terms' (every loop balances, a two-way sum is not zero); 'three terms' (every loop and two-way sum is zero, a sum around three terms is not). |
| [keeping_size](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L283) | keeping_size(base: DState) | The fewest terms that keep a result from being the one asserting nothing (0 for that result).  One when a loop's excess is not zero; else two when a two-way sum is not zero; else three when a sum around three terms is not zero (23:D2). |
| [keeping_terms](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfourth/state.py#L295) | keeping_terms(base: DState) | How many terms lie in some smallest set keeping the result from the one asserting nothing.  The smallest sets: a term whose loop is not zero; two terms whose loops are zero and whose two-way sum is not; three terms whose loops and two-way sums are zero and whose sum around is not.  Their union does not depend on the state of the result or its writing (the sums are kept, 23:D2). |
