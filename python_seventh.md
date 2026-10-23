# Python package reference: seventh

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/seventh/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/__init__.py)

```text
seventh: the seed of `prompt/seventh/seed_prompt.md`, four kinds of change from nothing.

The seventh seed differs from the sixth (`prompt/sixth/seed_prompt.md`) by one
passage: "Given: `arb` is asserted with multiplicity one. Whether `bra` is
asserted is not given." becomes "Nothing is given: to begin with there are no
terms and nothing is asserted."  The state is the sixth's with the names left
out (`fourth.state.MState` with `names = None`; a state may have no terms);
the changes are the sixth's four kinds; the beginning is the empty state.
This package imports from `xry`, `fourth`, `fifth` and `sixth` only what the
given and the names leave intact and defines afresh what it changes.  Each
module's docstring says which notions are given by the seed, which are cited
from an earlier derivation and re-checked (and whether they survive with
nothing given and no names), and which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/seventh/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/__main__.py)

```text
`python -m seventh`: regenerate the computed files of `evidence/seventh/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one exploration passes (an empty comparison does not count). |
| [reach_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/__main__.py#L47) | reach_ok(reach: dict[str, object]) | The criterion agrees with the search on a non-empty set of pairs, and with the sixth's on results with a term. |
| [census_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/__main__.py#L59) | census_ok(census: dict[str, object]) | The counts-only run agrees with the independent count, the cost formula, and the sixth's. |
| [shared_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/__main__.py#L70) | shared_ok(summary: dict[str, object]) | The checks that are not tied to one exploration pass. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/__main__.py#L83) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/seventh/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/changes.py)

```text
Changes of the seventh seed: the sixth's four kinds, from a state that may be empty.

Given by the seventh seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  Nothing else is a change.  Adding an
    assertion raises its multiplicity by one; removing lowers it by one.
    Identifying two terms replaces both by one term in every assertion.
    Nothing is forbidden.

Cited from the fifth and sixth derivations (`fifth.changes`, `sixth.changes`)
and re-checked
    `Change`, `KINDS`, `is_change`, `changes` (identifications, removals, a
    term, every ordered pair as an addition — fewest additions first) and
    `perform` mention no name and no given: they survive and are imported.
    On the empty state `changes` lists "add a term" alone, which is the
    seed's own remark that the first change can only add a term.
    `makes_some_xrx` and `related_pairs` are functions of a state and a
    change and survive.  The sixth's `attempt_counts` is written again with
    the same formula (it is stated here for `n = 0` too: one change).

Derived (paper, `lean4/Seventh/Step.lean`)
    * A result with `n` terms and `d` asserted pairs (diagonal pairs
      included) has `C(n, 2) + d + 1 + n²` changes, `1 + n²` of them
      additions; the empty state has one change, adding a term.
    * A change on a state with a term leaves a state with a term.

Chosen here (reading C5‴ of the sixth paper, restated)
    * Removing what is not asserted, and identifying a term with itself,
      change nothing and are not changes; adding what is asserted is a change.
    * An identification adds up the multiplicities of the pairs that become
      one pair.
    * Fewest additions first: identifications and removals (no addition),
      then a term, then the assertions — the seed's order among equals.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [is_addition](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/changes.py#L60) | is_addition(change: Change) | Does 'change' add a term or an assertion? |
| [first_changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/changes.py#L65) | first_changes() | The changes of the empty state: adding a term, and nothing else. |
| [attempt_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/changes.py#L70) | attempt_counts(state: MState) | How many changes 'state' has, and how many of them are additions.  'C(n, 2) + d + 1 + n²' changes ('d' asserted pairs, diagonal included), '1 + n²' of them additions.  The empty state has one change, an addition. |

## cost

[code/seventh/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/cost.py)

```text
The fewest changes that reach a result, in closed form, under the seventh seed.

Derived (paper, `lean4/Seventh/Cost.lean`)
    Let `size = terms + Σ multiplicities`.  Every change moves the size by
    exactly one: up for the two additions, down for a removal or an
    identification (the sixth's `Step6.size_step`, re-checked through the
    naming map on states with a term; on the empty state the only change
    adds a term).  The empty state has size 0, so a result of size `k` needs
    at least `k` changes; and `k` additions — the terms, then the assertions
    — reach it.  So the fewest changes from what is given to any well-formed
    state is

        its size,

    with nothing destroyed, since nothing is given to destroy.  Every
    shortest sequence is additions only (`raises_by_one`: a change raises
    the cost by exactly one exactly when it is an addition).  The cost is the
    same in every writing (rewriting keeps the size).

Cited from the fourth and sixth derivations (`fourth.cost`, `sixth.cost`) and
re-checked
    The sixth's `cost_free` (`size − size(given) + 2·lost_free`, measured
    from `arb`) is imported as `cost_sixth` for the comparison only: it is
    the sixth's own formula, cited, and it does *not* survive as the cost of
    this seed (the one-term state asserting nothing costs 2 there, 1 here).
    What survives of the fourth's and sixth's "size difference on states
    containing what is given" is the case `size(given) = 0`: the size itself.
    `given_size` (the first's, `2 + m0`) has no object; `size(given)` is 0.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/cost.py#L44) | cost(state: MState) | Fewest changes from what is given (the empty state) to 'state': its size. |
| [cost_sixth](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/cost.py#L51) | cost_sixth(state: MState, bra: bool) | The sixth seed's fewest changes to a state with a term (any rewriting), cited for the comparison.  'size − size(given) + 2·lost_free', the sixth's own formula; it has no value on the empty state, which the sixth seed never reaches. |
| [raises_by_one](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/cost.py#L63) | raises_by_one(state: MState, change: Change) | Does 'change' raise the cost by exactly one?  Exactly when it is an addition.  A removal or an identification lowers the size by one; 'state' is only there to keep the shape of the earlier derivations' rule. |

## evidence

[code/seventh/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py)

```text
Writes `evidence/seventh/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_seventh.py` from the repository root.  No file
holds a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on which changes there are or on what is given.

Cited from the sixth derivation (`sixth.explore`, `sixth.state`,
`sixth.cost`, `sixth.changes`, `sixth.orbits`, `sixth.reach`) and re-checked
by computation
    The sixth derivation's exploration is run beside the seventh's at the
    same bound on terms, from each of its two beginnings and under each of
    its two readings: under any rewriting, the seventh's results with a term
    whose sixth-seed cost is within the sixth's rounds must be exactly the
    sixth's results, each at the round its sixth-seed cost formula gives;
    with the names kept, the sixth's results with the names forgotten must
    be results of the seventh, and every result of the seventh with a term
    and small enough size must be among them (`compare_with_sixth`); the
    sixth's criterion must agree with the seventh's on every pair of results
    with a term (`write_reach`); the sixth's count of changes making some
    `xrx` asserted must equal the seventh's (`write_run`); the sixth's counts
    by destroyed givens must add up to the seventh's counts (`write_counts`).
    This is the computed form of rule 5 for the sixth's computed claims.

Everything about nothing being given — the empty beginning, what a result
adds, the cost as the size, the one irreversible change (leaving the empty
state), the has-a-term criterion, the two-term closed form — is written
afresh.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L98) | bound, rounds, census_bound, census_rounds, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, reach_bound, reach_rounds, reach_extra, layers_upto, count_upto, count_total_upto; methods: runs | The declared bounds of one evidence run.  Every exploration is bounded in terms and in rounds (the results within a bound on terms are infinite, as under the fourth to sixth seeds).  One beginning and one reading, so three explorations in all: the main one ('bound' terms, 'rounds' rounds), a deeper one with fewer terms ('deep_bound', 'deep_rounds'), and one with two terms and 'two_term_rounds' rounds.  'census_bound', 'census_rounds' give a larger run at which only counts are recorded; 'census_bound = 0' turns it off. Reachability is tested among the results of ('reach_bound', 'reach_rounds') along the changes among the results of ('reach_bound', 'reach_rounds + reach_extra').  The sixth derivation's explorations run beside each run with four rounds fewer, so that every sixth result lies w |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L141) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L146) | attempt_record(rec: Attempt, round_: int) | One attempt as the seed asks: the change and its outcome.  'makes_some_xrx_asserted' says whether the outcome asserts some 'xrx' while the state asserts none (what the fifth seed would have obstructed; a property of the outcome here, as under the sixth). |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L172) | write_given(out: Path) | 'given.json': the empty beginning, its one change, what it reaches, and the sixth's beginnings seen from here. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L211) | result_rows(expl: Exploration, sequences: dict[MState, int]) | One row per result. |
| [added_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L280) | added_rows(expl: Exploration) | Results grouped by (terms added, assertions added), fewest additions first. |
| [frontier_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L289) | frontier_rows(expl: Exploration) | One row per frontier state, with how many of its attempts leave the bound on terms. |
| [ChangeCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L298) | checked, cost_raised_by_more_than_one, size_not_moved_by_one, cost_rule_disagreements, term_lost, lowering, round_raised, round_kept, round_lowered, xrx_made; methods: | What 'check_changes' found on every change within the bound. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L313) | check_changes(expl: Exploration) | On every change within the bound: the cost rises by at most one, and more.  Checks that the outcome's cost is at most the state's plus one; that the size moves by exactly one; that the rule saying which changes raise the cost by exactly one (the additions) agrees with the outcome; that a state with a term leaves a state with a term; and counts the changes on which the earlier derivations' kept counts and properties fall, the changes whose outcome is of a lower, the same, or the next round, and the changes that make some 'xrx' asserted. |
| [one_term_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L358) | one_term_sequences(expl: Exploration, sequences: dict[MState, int]) | Every result with one term is reached by exactly one shortest sequence (add a term, then 'ara'). |
| [compare_with_sixth](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L363) | compare_with_sixth(expl: Exploration, bra: bool) | The seventh's results with a term against the sixth derivation's exploration.  The sixth's explorations (from 'arb' alone or with 'bra', under any rewriting and with the names kept) are run at the seventh's bound on terms with 'SIXTH_ROUNDS_FEWER' rounds fewer, so every sixth result lies within the seventh's rounds.  Under any rewriting: the seventh's results with a term whose sixth-seed cost is within the sixth's rounds must be exactly the sixth's results, each at the round its sixth-seed cost gives. With the names kept: the sixth's results with their names forgotten must all be results of the seventh, and every result of the seventh with a term and size at most the sixth's rounds minus the largest destroyed givens (one without 'bra', two with) must be among them. |
| [sixth_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L402) | sixth_ok(block: dict[str, object]) | Every comparison with the sixth derivation passes. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L421) | write_run(out: Path, bound: int, rounds: int, plan: Plan) | All files of one exploration ('bound' terms, 'rounds' rounds); returns its summary. |
| [write_census](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L554) | write_census(bound: int, rounds: int) | Counts only, at a larger bound: results, completeness, cost formula, the sixth's.  No per-result file is written; the frontier is counted, not exported. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L582) | write_log(out: Path, plan: Plan) | The full attempt log of a small exploration ('plan.log_bound' terms, 'plan.log_rounds' rounds). |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L594) | write_reach(out: Path, plan: Plan) | 'reach_{tag}.csv': what each result reaches, by the has-a-term criterion and by search.  The results are those of ('reach_bound', 'reach_rounds'); the search follows the changes among the results of ('reach_bound', 'reach_rounds + reach_extra'), enough for every sequence the paper's proof of the criterion uses.  Every ordered pair is tested both ways; the file has one row per result with the counts, and the totals are in the summary, with the comparison with the sixth derivation's criterion on the pairs of results with a term. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L696) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms and total multiplicity, by independent count.  All results (every well-formed state, the empty one included) up to rewriting, beside the number of them asserting no 'xrx' (the fifth and sixth derivations' count) and, with two terms, the closed form.  The sixth derivation's counts by destroyed givens (either beginning, either reading) must add up to these counts for every 'n ≥ 1'. |
| [count_results_no_xrx](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L734) | count_results_no_xrx(n: int, degree: int) | Results with 'n' terms asserting no 'xrx', by total multiplicity (the sixth's capped count). |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/evidence.py#L739) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/seventh/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/explore.py)

```text
Attempting every change of the seventh seed from the empty state, round by round.

Given by the seventh seed
    Attempt every change, fewest additions first.  Attempt 100 changes along
    each alternative, finishing earlier changes on every alternative before
    later ones.  Do not invent a change to reach 100.  If the alternatives
    exceed what can be completed, declare a finite bound, export the exact
    frontier, and prove what is complete within it.

Cited from the first, fourth, fifth and sixth derivations (`xry.explore`,
`fourth.explore`, `fifth.explore`, `sixth.explore`) and re-checked
    The protocol is reading C6 of the earlier papers: round `k` attempts
    every change on every result first reached in round `k − 1`; the bound is
    on terms and on rounds together (the fourth's C8′), the frontier in two
    parts.  What does not survive: the sixth's `explore` required a start
    with a term and a bound at least the given terms; here the start is the
    empty state, so `explore` is written again with the start allowed to be
    empty (and required to carry no names).  The sixth's
    `count_shortest_sequences` is written again with the same fields; its
    exactness rule is now unconditional (`sequences_exact`): a shortest
    sequence is additions only, so it never has more terms than its target.
    The two-change cycle (`fifth.explore.cycle`) mentions no name and is
    imported; it returns `None` on the empty state, which has no cycle.

Derived (paper, `lean4/Seventh/Cost.lean`)
    The round of a result is its size: a result is first met by a shortest
    sequence, which is additions only and stays within the bound on terms.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/explore.py#L54) | order(state: MState) | A fixed order on states, for reproducible output. |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/explore.py#L60) | state, change, outcome, beyond, xrx; methods: | One attempted change: the change, its outcome, and whether it makes some 'xrx' asserted.  'outcome' is the result (least writing) of the change within the bound; it is 'None' for an outcome beyond the bound ('beyond').  'xrx' says whether the outcome asserts some 'xrx' while the state asserts none. |
| [Exit](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/explore.py#L76) | state, change; methods: | A frontier entry: an attempt that leaves the bound on terms (always "add a term"). |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/explore.py#L84) | start, bound, rounds, depth, new_per_round, attempts_per_round, xrx_per_round, frontier, log; methods: last_new_round, awaiting | Everything recorded by 'explore'. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/explore.py#L108) | attempt(state: MState, change: Change, bound: int) | Attempt 'change' on 'state' and record what happens.  Every change is performed. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/explore.py#L117) | explore(start: MState, bound: int, rounds: int=100, keep_log: bool=False) | Explore from 'start' for 'rounds' rounds, keeping every result with at most 'bound' terms.  Round 'r' attempts every change on every result first reached in round 'r − 1'; the results first reached in round 'rounds' are kept but their changes are not attempted.  Any well-formed state without names may start, the empty state included. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/explore.py#L175) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted.  Yields the result, the change, and the outcome (least writing), results in the order of their round and then the fixed order.  A result first reached in the last round has not had its changes attempted and is left out.  The outcome may be a result of an earlier round, of the same round, or of the next. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/explore.py#L194) | count_shortest_sequences(expl: Exploration) | How many shortest sequences of changes reach each explored result from the start.  A sequence is counted change by change: two changes on one result that differ (as listed) count as two, even when their outcomes are the same result.  Only the changes that raise the round by one are followed (a shortest sequence has no other); the count is exact for every result within the bound ('sequences_exact', a theorem of the paper).  Every outcome within the bound must be a result of a round at most one higher (the round of a result is its size, which rises by at most one), which is checked here; and every change that raises the round must be an addition, which is checked here too. |
| [sequences_exact](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/explore.py#L219) | sequences_exact(expl: Exploration, state: MState) | Is the count of shortest sequences to 'state' exact within the bound on terms?  Always, for a result within the bound: a shortest sequence is additions only, so no state along it has more terms than the result. |

## follows

[code/seventh/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/follows.py)

```text
Statements about a counted state, and witnesses that they do not follow (seventh seed).

Computed.  A statement *does not follow* when some result satisfies it and
some result violates it.  For each statement the exploration is searched for
the earliest result where it holds and the earliest where it fails.

Cited from the fourth, fifth and sixth derivations (`fourth.follows`,
`fifth.follows`, `sixth.follows`) and re-checked
    The statements that mention no name (`UNNAMED`, `COUNTED`,
    `EXTRA_UNNAMED`, `EXTRA_SIXTH`) are about states, not the given, and
    survive as statements; the named ones (`arb` asserted, `a`, `b` two
    terms, `arb` once, the names one term) have no object and are not
    imported.  Which statements hold in every result changes once more:
    every well-formed state is a result, the empty one included, so the
    sixth's "at least one term" fails at round 0 and *no* tested statement
    holds in every result.  `Verdict` and `verdict` are written again for
    this exploration with the same fields.  New statement: nothing at all
    (no terms and nothing asserted), true of what is given alone.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [nothing_at_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/follows.py#L48) | nothing_at_all(state: MState) | There are no terms and nothing is asserted. |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/follows.py#L61) | statement, wording, in_given, holds_at, holds_round, fails_at, fails_round; methods: follows_within_bound, independent | Where a statement first holds and first fails in an exploration. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/follows.py#L83) | verdict(expl: Exploration, statement: Callable[[MState], bool]) | Earliest results (round, then fixed order) where 'statement' holds / fails. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/follows.py#L103) | verdicts(expl: Exploration) | Verdicts for every statement tested. |

## invariants

[code/seventh/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/invariants.py)

```text
What a change of the seventh seed keeps, and what it does not keep.

Derived (paper, `lean4/Seventh/Step.lean`, `Cost.lean`)
    Along one change the size moves by exactly one (`size_moves_by_one`), so
    the cost rises by at most one; a state with a term leaves a state with a
    term (`term_stays`: the one irreversible change is leaving the empty
    state); well-formedness is kept.

Refuted (witnesses in `seventh.evidence`)
    Every count the earlier derivations kept — terms, every multiplicity,
    the total, the size, the fewest classes of a split, "no `xrx`" — can fall
    along a change, as under the fifth and sixth seeds (`lowered`).  The
    sixth's "the names once one term stay one term" has no object.

Cited from the fourth derivation (`fourth.invariants`) and re-checked
    `fewest_classes` is a function of a state asserting no `xrx` (a term
    related to itself fits in no class) and is compared only between such
    states; it mentions no name and survives as a function (it is 0 on the
    empty state).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [size_moves_by_one](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/invariants.py#L31) | size_moves_by_one(state: MState, out: MState) | Is the size of 'out' exactly one above or one below the size of 'state'? |
| [term_stays](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/invariants.py#L36) | term_stays(state: MState, out: MState) | If 'state' has a term, does 'out' have one? |
| [lowered](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/invariants.py#L41) | lowered(state: MState, out: MState) | Which of the earlier derivations' kept counts and properties 'out' has below 'state'. |

## leanreport

[code/seventh/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/leanreport.py)

```text
`python -m seventh.leanreport`: build `lean4/` and record what the seventh library rests on.

Writes `evidence/seventh/lean_axioms.txt`: the outcome of `lake build` (all
seven libraries), the output of `#print axioms` for every theorem the
seventh paper cites (the file `Seventh/Axioms.lean`), and a scan of all Lean
sources for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on which library is
    reported; `forbidden` scans the whole of `lean4/`.  The report is refused
    on the same grounds as the earlier derivations'.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/leanreport.py#L26) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/leanreport.py#L51) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/seventh/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/orbits.py)

```text
Counting the results of the seventh seed without listing them.

Computed.  Every well-formed counted state is a result, the empty one
included (a theorem of the paper), so the results with `n` terms are all the
counted states with `n` terms up to any rewriting, by total multiplicity:
the sixth derivation's `count_free` (the orbit method with the rewriting
acting on all `n²` ordered pairs, each cycle contributing the series
`1 / (1 − x^L)`), which mentions no name and no given and is imported.  With
`n = 0` it gives the empty state alone.  The cost of a result being its
size, the number of results of each round follows (`layer_counts`), and the
results within a bound on terms and rounds are counted by (terms, total) as
the completeness certificate (`counts_within`).

Derived (paper)
    With two terms the four multiplicities `(p, i, j, q)` of `ara`, `arb`,
    `bra`, `brb` summing to `t`, up to the swap `(p, i, j, q) ↔ (q, j, i, p)`,
    number `(C(t+3, 3) + [t even](t/2 + 1)) / 2` (`two_term_count`): the
    compositions of `t` into four parts, plus the ones the swap fixes
    (`p = q`, `i = j`, so `t` even), halved.  So the results of round `r` with
    at most two terms are `[r = 0] + [r ≥ 1] + [r ≥ 2]·two_term_count(r − 2)`
    (`two_term_round_count`): 1, 1, 2, 3, 7, 11, 20, 29, 45, 61, 86, …

Cited from the first derivation (`xry.orbits`) and re-checked
    `partitions`, `class_size`, `pair_cycles` mention no assertion and
    survive; they are used through `sixth.orbits.count_free`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [count_results](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/orbits.py#L37) | count_results(n: int, degree: int) | Results with 'n' terms by total multiplicity '0..degree', up to rewriting. |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/orbits.py#L44) | layer_counts(upto: int) | How many results need exactly 'k' changes, for 'k = 0..upto', with no bound on terms.  A result of round 'k' has size 'k': at most 'k' terms and total multiplicity at most 'k'. |
| [counts_within](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/orbits.py#L58) | counts_within(bound: int, rounds: int) | The results within 'bound' terms and 'rounds' rounds, by "terms/total" (non-zero counts only). |
| [two_term_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/orbits.py#L68) | two_term_count(t: int) | Results with exactly two terms and total multiplicity 't', in closed form. |
| [two_term_round_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/orbits.py#L76) | two_term_round_count(r: int) | Results of round 'r' with at most two terms, in closed form. |

## reach

[code/seventh/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/reach.py)

```text
Reachability between results under the seventh seed: a term decides.

Derived (paper, `lean4/Seventh/Reach.lean`)
    From a well-formed state with a term every well-formed state with a term
    is reached: the sixth's path (remove everything, identify every other
    term into one, add what the target has), re-checked through the naming
    map — put both names on a term of the start and on a term of the
    target, and the sixth's criterion (`reach6_of_names`) applies with
    nothing to check.  From the empty state every well-formed state is
    reached by additions.  Every change on a state with a term leaves a
    state with a term, so no state with a term reaches the empty state.  So
    `t` is reachable from `s` exactly when `t` has a term or `s` is empty:
    mutual among the states with a term, one-way out of the empty state.

Cited from the sixth derivation (`sixth.reach`) and re-checked
    The sixth's criterion without names (FREE) says "always" for two states
    with a term; it survives there and is imported as `reachable_sixth` for
    the comparison on every pair of results with a term (`seventh.evidence`).
    It has no clause for the empty state, which the sixth never reaches.  The
    sixth's `reach_graph` and `reachable_in_graph` are written again for
    this package's explorations (the same changes, the same least writings).

Computed
    `reachable` is the criterion; `reach_graph` and `reachable_in_graph`
    follow the changes among the results of an exploration, and
    `seventh.evidence` compares the two on every pair of results within a
    small bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/reach.py#L41) | reachable(s: MState, t: MState) | Is 't' reachable from 's' by changes of the seventh seed (both well formed, no names)? |
| [mutual](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/reach.py#L48) | mutual(s: MState, t: MState) | Do 's' and 't' reach each other? |
| [reachable_by_search](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/reach.py#L53) | reachable_by_search(s: MState, bound: int, rounds: int) | Every result (least writing) reached from 's' within 'bound' terms and 'rounds' changes. |
| [reach_graph](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/reach.py#L73) | reach_graph(expl: Exploration) | The changes among the results of 'expl', as a graph.  Every result (the last round's included) gets every change whose outcome is a result of the exploration; outcomes outside it are dropped, so every path in the graph is a sequence of changes. |
| [reachable_in_graph](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/reach.py#L95) | reachable_in_graph(graph: dict[MState, tuple[MState, ...]], s: MState) | Every node of 'graph' reached from 's' along its edges ('s' included). |

## state

[code/seventh/state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/state.py)

```text
Counted states without names, and the empty beginning (seventh seed).

Given by the seventh seed
    Terms are written with letters.  An assertion `xry` is asserted a number
    of times, its multiplicity; adding raises it by one, removing lowers it
    by one.  Nothing is given: to begin with there are no terms and nothing
    is asserted.  Identifying two terms replaces both by one term in every
    assertion.  Two results that differ only in how their terms are written
    are the same result.

Cited from the fourth, fifth and sixth derivations (`fourth.state`,
`fifth.state`, `sixth.state`) and re-checked
    The counted state `MState` carries its names optionally; with
    `names = None` it is a state of this seed, and `canonical`, `same`,
    `rewrite` (sameness under any rewriting), `support`, `of_state`,
    `remove`, `identify` and the cache of least writings mention no given and
    no name: they survive and are imported.  A state with no terms
    (`MState(0, ())`) was always representable and is now the beginning.
    Not imported: `given`, `GIVEN_TERMS`, `GIVEN_ASSERTIONS`, `added`,
    `names_one_term`, `named_xrx` — every one is about the given or the
    names, which the seed does not have.

Derived (paper, `lean4/Seventh/State.lean`)
    With no names, the rewritings "keeping the names" are all rewritings, so
    the two readings of sameness of the earlier derivations coincide: one
    reading, one beginning.

Defined here
    `empty` (the beginning), `has_term`, `added` (what a result adds to what
    is given: its terms and its total multiplicity, nothing being given),
    `written` (the empty state written in words), `forget_names` (the map
    from a sixth state to a seventh state) and `name_terms` (its converse:
    a seventh state with the names put on one term).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [empty](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/state.py#L64) | empty() | What is given: no terms, nothing asserted, no names. |
| [has_term](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/state.py#L69) | has_term(state: MState) | Does 'state' have at least one term? |
| [added](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/state.py#L74) | added(state: MState) | How many terms and assertions (counted with multiplicity) 'state' adds to what is given.  Nothing is given, so a state adds all of its terms and all of its assertions; nothing is ever negative. |
| [written](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/state.py#L83) | written(state: MState) | The state written in the seed's notation; the empty state in words. |
| [forget_names](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/state.py#L90) | forget_names(state: MState) | A state of the sixth seed read as a state of the seventh: the names dropped. |
| [name_terms](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/seventh/state.py#L95) | name_terms(state: MState, c: int) | A state of the seventh seed read as a state of the sixth: both names on the term 'c'. |
