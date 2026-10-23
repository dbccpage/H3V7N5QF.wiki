# Python package reference: third

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/third/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/__init__.py)

```text
third: the seed of `prompt/third/seed_prompt.md`, two kinds of change.

The third seed differs from the second (`prompt/second/seed_prompt.md`) in one
sentence: identifying two terms is not a change, so the kinds of change are
adding a term and adding an assertion.  This package imports from `xry` (the
first derivation) and `second` (the second) what still applies and defines
afresh what that sentence changes.  Each module's docstring says which notions
are given by the seed, which are cited from an earlier derivation and
re-checked, and which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/third/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/__main__.py)

```text
`python -m third`: regenerate the computed files of `evidence/third/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/__main__.py#L19) | run_ok(run: dict[str, object]) | Every check of one exploration passes (an empty comparison does not count). |
| [reach_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/__main__.py#L42) | reach_ok(reach: dict[str, object]) | Containment agrees with the search on a non-empty set of pairs, one way only, within the second's. |
| [census_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/__main__.py#L52) | census_ok(census: dict[str, object]) | The counts-only run agrees with the independent count, the cost formula, and the second's. |
| [shared_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/__main__.py#L61) | shared_ok(summary: dict[str, object]) | The checks that are not tied to one exploration pass. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/__main__.py#L71) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/third/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/changes.py)

```text
Changes of the third seed, obstructions, and the answers that remain.

Given by the third seed
    A change is exactly one of: adding a term; adding an assertion.  Nothing
    else is a change.  A change that makes some `xrx` asserted is obstructed.
    An obstructed change must be answered: remove the obstruction, or build
    structure by further changes.  A refused change is recorded and changes
    nothing.

Cited from the first derivation (`xry.changes`) and re-checked
    `Change`, `Kind`, `perform`, `obstruction`, `is_build_of` and
    `one_term_builds` are functions of one change and its kind; none of them
    depends on removal or identification being a change.  They are used here
    only with the two kinds in `KINDS`; `perform` below refuses the others.
    `is_build_of` reads a build through the map that sends the added term to
    the term it stands for; under this seed that map is a relation between
    states, not a change, and the reading is kept as a relation.

Cited from the second derivation (`second.changes`) and re-checked
    `changes` below is the second derivation's list without its
    identifications (`tests/test_third_changes.py` checks that), and the
    answers to adding `xrx` are the same two builds.

Derived (paper, `lean4/Third/`)
    * The obstructed changes are exactly the additions of some `xrx`; adding
      a term, or `xry` with `x` and `y` two terms, is never obstructed.
    * The obstruction of adding `xrx` is that assertion itself.  "Remove the
      obstruction" is impossible: no change un-asserts, and not asserting it
      is refusal.  An obstructed change has two answers: refuse, or build.

Chosen here (readings C5 and C7 of the earlier papers, restricted)
    * Adding what is asserted changes nothing, so it is not a change; a new
      term comes with no assertion; an added assertion is between terms that
      are there.
    * Both kinds add one; "fewest additions first" does not order them, and
      the seed's own order of kinds (a term, then an assertion) is taken.
    * A build for `xrx` adds a term `t` and `xrt` or `trx` (fewest additions).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [is_change](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/changes.py#L81) | is_change(change: Change) | Is 'change' a change of the third seed? |
| [changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/changes.py#L86) | changes(state: State) | Every change of the third seed on 'state': adding a term, then adding an assertion.  Both kinds add one, so "fewest additions first" leaves the seed's own order of kinds.  This is the second derivation's list without its identifications ('tests/test_third_changes.py' checks that). |
| [attempt_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/changes.py#L104) | attempt_counts(state: State) | How many changes 'state' has, and how many of them are obstructed.  '1 + n² − m' changes (a term; every pair not asserted, 'xrx' included), of which the 'n' additions of some 'xrx' are obstructed. |
| [perform](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/changes.py#L114) | perform(state: State, change: Change) | The outcome of 'change', legal or not.  Only the two kinds are changes. |
| [answers](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/changes.py#L121) | answers(state: State, change: Change) | Every answer that remains for an obstructed 'change' on a legal 'state'.  Refusal is always there.  The only obstructed change is adding 'xrx', and its two builds with fewest additions add a term 't' and 'xrt' or 'trx'. "Remove the obstruction" is never among them. |

## cost

[code/third/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/cost.py)

```text
The fewest changes that reach a result, in closed form, under the third seed.

Derived (paper, `lean4/Third/Cost.lean`)
    Let what is given have `n0 = 2` terms and `m0` assertions (`1` without
    `bra`, `2` with).  A state with names is a result exactly when `a` and
    `b` are two terms and every given assertion is asserted between them;
    the fewest changes to it is `(n + m) - (n0 + m0)`, its size minus that of
    what is given — and under this seed *every* sequence of changes reaching
    it has exactly that length, since each change raises the size by one.
    Without names a state is a result exactly when some assertion is asserted
    (without `bra`) or some pair is asserted both ways (with `bra`).

Cited from the second derivation (`second.cost`) and re-checked
    The functions below are the second derivation's: each is a function of
    one state and the alternative for `bra`, and mentions no change.  The
    closed form they compute is proved again from the third seed
    (`fewest_changes2_A`, `fewest_changes2_B`, `Reach2.length_unique`), and
    `third.evidence` compares it with the round of every explored result.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## evidence

[code/third/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py)

```text
Writes `evidence/third/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_third.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest, `compare_evidence`,
    `states_on_given_terms`, `alternative`, `added_rows` and `frontier_rows`
    do not depend on the kinds of change.

Cited from the second derivation (`second.evidence`) and re-checked
    `Plan` (the same bounds), `write_counts` (the independent counts of the
    results, the same set under both seeds) and `check_free_cost` (the FREE
    closed form against the best placement; the same functions) mention no
    change.  The second derivation's exploration with identifications left
    out is run here beside the third exploration and the two are compared
    result by result and round by round (`write_run`, `write_census`); its
    carrying-map reachability is compared pair by pair with reachability by
    containment (`write_reach`).  `attempt_record`, `result_rows`,
    `write_given`, `write_run`, `check_changes` and `write_reach` are written
    afresh because they list changes, answers and reachability.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L89) | attempt_record(rec: Attempt, round_: int) | One attempt as the seed asks: the change, the obstruction, the answers.  For an obstructed change the record also declares why "remove the obstruction" is not an answer under this seed. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L119) | write_given(out: Path) | 'given.json': the alternatives for what is given, and every attempt on them. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L156) | result_rows(expl: Exploration, bra: bool, sequences: dict[State, int]) | One row per result: additions, round, cost, classes, attempts, sequences, return. |
| [ChangeCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L201) | checked, round_not_raised_by_one, counts_lowered_by, fewest_classes_lowered_by; methods: | What 'check_changes' found on every unobstructed change within the bound. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L210) | check_changes(expl: Exploration) | On every unobstructed change within the bound: the round rises by one, no count falls.  Checks that the outcome's round is the state's plus one, that terms and assertions do not decrease while the size rises by one, and that the fewest classes do not decrease. |
| [same_as_second](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L240) | same_as_second(expl: Exploration, second: Exploration) | Do two explorations agree on results, rounds, attempts and obstructions? |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L256) | write_run(out: Path, sameness: Sameness, bra: bool, plan: Plan) | All files of one exploration; returns its summary. |
| [write_census](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L376) | write_census(sameness: Sameness, bra: bool, bound: int, rounds: int) | Counts only, at a larger bound: results by terms, completeness, cost formula.  No per-result file is written; the frontier is counted, not exported. The second derivation's exploration without identifications is run at the same bound and compared. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L405) | write_log(out: Path, sameness: Sameness, bra: bool, plan: Plan) | The full attempt log of a small exploration (bound 'plan.log_bound'). |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L416) | write_reach(out: Path, sameness: Sameness, bra: bool, plan: Plan) | 'reach_bound{B}_{tag}.csv': which result reaches which, by containment and by search.  Every ordered pair is also tested with the second derivation's carrying map: what the third seed reaches the second reaches too, and the pairs the second reaches and the third does not are counted. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/evidence.py#L474) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/third/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/explore.py)

```text
Attempting every change of the third seed on every alternative, round by round.

Given by the third seed
    Attempt every change, fewest additions first.  Attempt 100 changes along
    each alternative, finishing earlier changes on every alternative before
    later ones.  Do not invent a change to reach 100.  If the alternatives
    exceed what can be completed, declare a finite bound, export the exact
    frontier, and prove what is complete within it.

Cited from the first derivation (`xry.explore`) and re-checked
    The records (`Attempt`, `Exit`, `Exploration`, `AnswerCheck`) and the
    fixed order on states do not depend on which kinds of change there are.
    The protocol is reading C6 of the earlier papers: round `k` attempts
    every change on every result first reached in round `k - 1`; a refused
    change is an attempt of its round that changes nothing.  The declared
    bound is on the number of terms; the frontier lists every attempt whose
    outcome or whose answer has more terms than the bound.

Cited from the second derivation (`second.explore`) and re-checked
    The second derivation ran its exploration with identifications left out
    as a check; under the third seed that run is the whole exploration.
    `third.evidence` compares the two, result by result and round by round.

Derived (paper, `lean4/Third/`)
    Every change raises the size by exactly one, so every sequence of
    changes from what is given to a result has the same length: a result is
    met in one round only, and the number of sequences reaching it is exact
    within any bound that holds it (`count_sequences`).  Every answer is
    nothing (refusal) or two additions (a build), so answers reach nothing
    that the changes do not reach (`check_answers`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/explore.py#L58) | attempt(state: State, change: Change, bound: int) | Attempt 'change' on the legal 'state' and record what happens. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/explore.py#L69) | explore(start: State, bound: int, rounds: int=100, keep_log: bool=False) | Explore from 'start', keeping every result with at most 'bound' terms. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/explore.py#L120) | performed(expl: Exploration) | Every unobstructed change within the bound on every result whose changes were attempted.  Yields the result, the change, and the outcome (least writing), results in the order of their round and then the fixed order.  A result first reached in the last round has not had its changes attempted (its outcomes are not results of the exploration) and is left out; with 100 rounds no result is left out. |
| [count_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/explore.py#L141) | count_sequences(expl: Exploration) | How many sequences of changes reach each explored result from what is given.  A sequence is counted change by change: two changes on one result that differ (as listed) count as two, even when their outcomes are the same result.  The count is exact for every result within the bound, since no sequence has more terms than the result it reaches.  It relies on every change raising the round by one, which is checked here and is a theorem of the paper. |
| [check_answers](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/explore.py#L160) | check_answers(expl: Exploration) | Check that no answer reaches anything the changes do not.  For every obstructed attempt on every explored result and every answer within the bound: the answer's result is an explored result, reached no later than the round of the state plus the changes the answer performs. |
| [removal_answers](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/explore.py#L185) | removal_answers(expl: Exploration) | How many recorded answers remove the obstruction (none can, under this seed). |

## follows

[code/third/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/follows.py)

```text
Statements about a state, and witnesses that they do not follow (third seed).

Cited from the first and second derivations (`xry.follows`, `second.follows`)
and re-checked
    The statements and `verdict` are about states, not changes; they apply to
    any exploration.  The results of the third seed are those of the second
    (a theorem of the paper), so the same statements hold in every result;
    the verdicts are computed again from the third exploration.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## invariants

[code/third/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/invariants.py)

```text
What no change of the third seed lowers.

Derived (paper, `lean4/Third/Contain.lean`, `Cost.lean`)
    A change adds one term or one assertion and takes nothing away.  So along
    a change the number of terms and the number of assertions never decrease,
    and the size (terms plus assertions) rises by exactly one
    (`never_decreases`).  The fewest classes of a split of the terms with no
    two related terms in one class never decreases either.

Cited from the second derivation (`second.invariants`) and re-checked
    `fewest_classes` is a function of one state.  Its monotonicity was
    derived there from the carrying map; under this seed the map is the
    identity, and the statement restricts (Lean: `Reach2.split_mono`, through
    the embedding of the third seed's changes into the second's).

Computed
    `third.evidence` checks both on every unobstructed change within the bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [never_decreases](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/invariants.py#L28) | never_decreases(state: State, out: State) | Terms and assertions did not decrease from 'state' to 'out', and the size rose by one. |

## leanreport

[code/third/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/leanreport.py)

```text
`python -m third.leanreport`: build `lean4/` and record what the third library rests on.

Writes `evidence/third/lean_axioms.txt`: the outcome of `lake build` (all
three libraries), the output of `#print axioms` for every theorem the third
paper cites (the file `Third/Axioms.lean`), and a scan of all Lean sources for
`sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on which library is
    reported; `forbidden` scans the whole of `lean4/`.  The report is refused
    on the same grounds as the earlier derivations'.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/leanreport.py#L26) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/leanreport.py#L51) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/third/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/orbits.py)

```text
Counting the results of the third seed without listing them.

Computed.  The results within a bound are the legal states with at most that
many terms that contain what is given — the same set as under the second seed
(a theorem of the paper, proved again from the third seed: `result2_iff_A`,
`result2_iff_B`).  So their number by terms and assertions, and the number of
results of each round without any bound, are the second derivation's.

Cited from the second derivation (`second.orbits`) and re-checked
    `count_results` and `layer_counts` count states up to sameness by the
    orbit method; they mention no change.  `layer_counts` uses that the round
    of a result is its size minus the size of what is given, which holds
    again (`Reach2.length_unique`, `fewest_changes2_A`, `fewest_changes2_B`).
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## reach

[code/third/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/reach.py)

```text
Reachability between results under the third seed: containment.

Derived (paper, `lean4/Third/Contain.lean` and `Cost.lean`)
    A change adds and takes nothing away, so a sequence of changes from `s`
    to `t` leaves every term, every asserted `xry` and both names of `s` in
    place: `s` is contained in `t`.  Conversely a state that contains `s` is
    reached from `s` by adding the missing terms, then the missing
    assertions.  So `t` is reachable from `s` exactly when `s` is contained
    in `t`; the sequence never has more terms than `t`.  Up to sameness the
    containment is up to a rewriting of the terms of `s`: a one-to-one map of
    its terms into those of `t` that carries assertions to assertions and,
    with names, the names to the names — an embedding.  Reachability is
    one-way: two results reachable from each other are the same result.

Cited from the second derivation (`second.reach`) and re-checked
    An embedding is a carrying map that is one-to-one, so every pair
    reachable under the third seed is reachable under the second;
    `third.evidence` counts the pairs the second reaches and the third does
    not.

Computed
    `embedding` searches for such a map by backtracking; `reachable_by_search`
    follows the changes breadth-first within a bound.  `third.evidence`
    compares the two on every pair of results within a small bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [contains](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/reach.py#L39) | contains(s: State, t: State) | Is 's' contained in 't' as written: terms, assertions and names in place? |
| [embeds](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/reach.py#L46) | embeds(q: Sequence[int], s: State, t: State) | Does 'q' embed 's' in 't': one-to-one, carrying assertions and names? |
| [embedding](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/reach.py#L51) | embedding(s: State, t: State) | A one-to-one map of the terms of 's' into those of 't' embedding 's' in 't', or 'None'.  Backtracking over the terms of 's' in order; the names are placed first. |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/reach.py#L101) | reachable(s: State, t: State) | Is 't' reachable from 's' by changes of the third seed? |
| [reachable_by_search](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/third/reach.py#L106) | reachable_by_search(s: State, bound: int) | Every result (least writing) reached from 's' within 'bound' terms. |
