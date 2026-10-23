# Python package reference: fourth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/fourth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/__init__.py)

```text
fourth: the seed of `prompt/fourth/seed_prompt.md`, assertions counted.

The fourth seed differs from the third (`prompt/third/seed_prompt.md`) in two
sentences: an assertion is asserted a number of times, its multiplicity, and
adding an assertion raises its multiplicity by one; `arb` is asserted with
multiplicity one.  The state model changes (`fourth.state`), so this package
imports from `xry`, `second` and `third` only what the multiplicity leaves
intact and defines afresh what it changes.  Each module's docstring says which
notions are given by the seed, which are cited from an earlier derivation and
re-checked (and whether they survive the assertion being counted), and which
are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/fourth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/__main__.py)

```text
`python -m fourth`: regenerate the computed files of `evidence/fourth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/__main__.py#L20) | run_ok(run: dict[str, object]) | Every check of one exploration passes (an empty comparison does not count). |
| [reach_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/__main__.py#L45) | reach_ok(reach: dict[str, object]) | Containment agrees with the search on a non-empty set of pairs, one way only, and with the third's. |
| [census_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/__main__.py#L56) | census_ok(census: dict[str, object]) | The counts-only run agrees with the independent count, the cost formula, and the third's. |
| [shared_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/__main__.py#L66) | shared_ok(summary: dict[str, object]) | The checks that are not tied to one exploration pass. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/__main__.py#L76) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/fourth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py)

```text
Changes of the fourth seed, obstructions, and the answers that remain.

Given by the fourth seed
    A change is exactly one of: adding a term; adding an assertion.  Nothing
    else is a change.  Adding an assertion raises its multiplicity by one.  A
    change that makes some `xrx` asserted is obstructed.  An obstructed change
    must be answered: remove the obstruction, or build structure by further
    changes.  A refused change is recorded and changes nothing.

Cited from the first derivation (`xry.changes`) and re-checked
    `Kind` (the kinds of change) and `AnswerKind` (refuse, remove the
    obstruction, build) name things and mention no multiplicity; they survive
    the counting and are imported.  `Change`, `perform`, `obstruction`,
    `answers`, `one_term_builds` and `is_build_of` are written afresh: the
    outcome of adding an assertion is now a multiplicity, so adding what is
    asserted is a change (it was not, under the earlier reading C5).

Cited from the third derivation (`third.changes`) and re-checked
    The third's list of changes on a state is the list below without the
    additions of what is asserted (`tests/test_fourth_changes.py` checks
    that); the third's `1 + n² − m` attempts become `1 + n²`.  The answers to
    adding `xrx` are the same two builds; the third's `REMOVAL_IMPOSSIBLE`
    wording is restated for multiplicities.

Derived (paper, `lean4/Fourth/`)
    * The obstructed changes are exactly the additions of some `xrx`; adding
      a term, or `xry` with `x` and `y` two terms — asserted already or not —
      is never obstructed.
    * The obstruction of adding `xrx` is that assertion itself.  "Remove the
      obstruction" is impossible: no change lowers a multiplicity, and not
      asserting it is refusal.  An obstructed change has two answers: refuse,
      or build.
    * Exactly two builds add one term (`xrt`, `trx`): with multiplicities
      counted, a copy of an assertion of `x` for the added term would make
      the build stand for something other than the would-be outcome.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Change](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L84) | kind, x, y; methods: additions, written | One change.  'x', 'y' are the terms it mentions (none for ADD_TERM). |
| [is_change](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L104) | is_change(change: Change) | Is 'change' a change of the fourth seed? |
| [changes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L109) | changes(state: MState) | Every change of the fourth seed on 'state': adding a term, then adding each assertion.  Every ordered pair is listed, asserted already or not, 'xrx' included: '1 + n²' changes.  Both kinds add one, so "fewest additions first" leaves the seed's own order of kinds. |
| [attempt_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L120) | attempt_counts(state: MState) | How many changes 'state' has, and how many of them are obstructed: '1 + n²', 'n'. |
| [perform](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L126) | perform(state: MState, change: Change) | The outcome of 'change', legal or not.  Only the two kinds are changes. |
| [obstruction](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L143) | obstruction(state: MState, change: Change) | The assertions that would become some 'xrx'; empty when unobstructed.  For adding 'xrx': that assertion itself.  Nothing else is obstructed. |
| [Answer](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L154) | kind, further, completes, result; methods: performed | One way to deal with an obstructed change.  'further' are the further changes, in order, each unobstructed where it is performed.  'completes' says whether the obstructed change itself is then performed.  'result' is the legal state reached. |
| [answers](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L173) | answers(state: MState, change: Change) | Every answer that remains for an obstructed 'change' on a legal 'state'.  Refusal is always there.  The only obstructed change is adding 'xrx', and its two builds with fewest additions add a term 't' and 'xrt' or 'trx'. "Remove the obstruction" is never among them. |
| [image](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L195) | image(state: MState, q: tuple[int, ...], n: int, names: Names \| None) | The state read with each term 't' as 'q[t]': multiplicities of pairs that become one pair add up. |
| [one_term_builds](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L203) | one_term_builds(state: MState, x: int) | The builds answering 'add 'xrx'' that add exactly one term 't' (written 'state.n').  Exactly two: 'xrt' and 'trx'.  Both together would stand for 'xrx' asserted twice, and a copy 'try' or 'yrt' of an asserted 'xry' or 'yrx' would stand for one more 'xry' or 'yrx' than the would-be outcome has ('tests/test_fourth_changes.py' checks this against every candidate with small multiplicities). |
| [is_build_of](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/changes.py#L219) | is_build_of(built: MState, state: MState, change: Change) | Is 'built' a build answering the obstructed 'change' on 'state'?  It must be legal, contain 'state' unchanged (multiplicities included), and reading each added term as 'x' — the multiplicities of the pairs that become one pair adding up — must give exactly the would-be outcome of 'change'. |

## cost

[code/fourth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/cost.py)

```text
The fewest changes that reach a result, in closed form, under the fourth seed.

Derived (paper, `lean4/Fourth/Cost.lean`)
    Let what is given have `n0 = 2` terms and total multiplicity `m0` (`1`
    without `bra`, `2` with).  A state with names is a result exactly when
    `a` and `b` are two terms and every given assertion is asserted between
    them (`contains_given`); the fewest changes to it is `(n + m) - (n0 + m0)`,
    its size minus that of what is given, `m` being the sum of the
    multiplicities — and every sequence of changes reaching it has exactly
    that length, since each change raises the size by one.  Without names a
    state is a result exactly when some assertion is asserted (without `bra`)
    or some pair is asserted both ways (with `bra`).

Cited from the first, second and third derivations (`xry.cost`, `second.cost`,
`third.cost`) and re-checked
    `given_size` counts what is given: two terms and one or two assertions,
    each with multiplicity one, so the number survives the counting and is
    imported.  The closed form is the third's with `m` read as the sum of
    the multiplicities (the third's `m` counted each assertion once, which is
    the same number on states asserting nothing twice); it is proved again
    from the fourth seed (`fewest_changes4_A`, `fewest_changes4_B`,
    `Reach4.length_unique`), and `fourth.evidence` compares it with the round
    of every explored result.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [contains_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/cost.py#L43) | contains_given(state: MState, bra: bool) | Are 'a', 'b' two terms with 'arb' (and 'bra', if given) asserted between them? |
| [has_two_way](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/cost.py#L51) | has_two_way(state: MState) | Are some 'xry' and 'yrx' both asserted? |
| [cost_anchored](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/cost.py#L56) | cost_anchored(state: MState, bra: bool) | Fewest changes from what is given to 'state', names kept; 'None' if unreachable.  An illegal state (some 'xrx' asserted) is never a result, so it is unreachable and its cost is 'None', whatever it asserts between 'a' and 'b'. |
| [cost_free](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/cost.py#L67) | cost_free(state: MState, bra: bool) | Fewest changes to 'state', any rewriting allowed; 'None' if unreachable. |
| [cost_free_by_placement](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/cost.py#L75) | cost_free_by_placement(state: MState, bra: bool) | 'cost_free' computed the long way: the best placement of the names. |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/cost.py#L86) | cost(state: MState, bra: bool) | Fewest changes to 'state' under the sameness its names imply. |

## evidence

[code/fourth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py)

```text
Writes `evidence/fourth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_fourth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest, `compare_evidence`, `alternative`
    and `states_on_given_terms` do not depend on how assertions are counted
    (`states_on_given_terms` lists the states on the given terms asserting
    nothing twice, which is what it always listed).

Cited from the third derivation (`third.explore`, `third.reach`) and
re-checked by computation
    The third derivation's exploration is run beside the fourth's at the same
    bound and rounds, and the fourth's results asserting nothing twice, their
    rounds and their sequence counts must be the third's (`compare_with_third`);
    the third's reachability is compared pair by pair on those results
    (`write_reach`).  This is the computed form of rule 5 for the third's
    computed claims.

Everything that lists counted states — the attempt records, the result
rows, the frontier and added-rows tables, the checks on changes, the
independent counts and the FREE cost check — is written afresh.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L101) | free_bound, anchored_bound, rounds, census_bound, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, reach_bound, reach_rounds, layers_upto, count_upto, count_total_upto; methods: bound, runs | The declared bounds of one evidence run.  The results within any bound on terms are infinite, so every exploration is bounded in terms and in rounds.  Three explorations per beginning and reading: the main one ('free_bound' / 'anchored_bound' terms, 'rounds' rounds), a deeper one with fewer terms ('deep_bound', 'deep_rounds'), and one with the given terms only and all 'two_term_rounds' rounds — the only setting in which the seed's 100 rounds complete.  'census_bound' is a larger bound for the ANCHORED runs at which only counts are recorded; '0' turns the census off. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L138) | run_tag(sameness: Sameness, bra: bool, bound: int, rounds: int) | The file-name tag of one exploration. |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L150) | attempt_record(rec: Attempt, round_: int) | One attempt as the seed asks: the change, the obstruction, the answers.  For an obstructed change the record also declares why "remove the obstruction" is not an answer under this seed. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L194) | write_given(out: Path) | 'given.json': the alternatives for what is given, and every attempt on them. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L243) | result_rows(expl: Exploration, bra: bool, sequences: dict[MState, int]) | One row per result: counts, additions, round, cost, classes, attempts, sequences, return. |
| [added_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L295) | added_rows(expl: Exploration) | Results grouped by (terms added, assertions added), fewest additions first. |
| [frontier_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L304) | frontier_rows(expl: Exploration) | One row per frontier state, with how many of its attempts leave the bound on terms. |
| [ChangeCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L323) | checked, round_not_raised_by_one, counts_lowered_by, fewest_classes_lowered_by; methods: | What 'check_changes' found on every unobstructed change within the bound. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L332) | check_changes(expl: Exploration) | On every unobstructed change within the bound: the round rises by one, no count falls.  Checks that the outcome's round is the state's plus one, that terms and every multiplicity do not decrease while the size rises by one, and that the fewest classes do not decrease. |
| [compare_with_third](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L363) | compare_with_third(expl: Exploration, third: ExplorationThird, sequences: dict[MState, int]) | The results asserting nothing twice against the third derivation's exploration.  Both explorations must have the same bound on terms and the same rounds. The supports of the results asserting nothing twice, with their rounds, must be exactly the third's results with their rounds, and the number of sequences reaching each must agree. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L428) | write_run(out: Path, sameness: Sameness, bra: bool, bound: int, rounds: int, plan: Plan) | All files of one exploration ('bound' terms, 'rounds' rounds); returns its summary. |
| [write_census](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L556) | write_census(sameness: Sameness, bra: bool, bound: int, rounds: int) | Counts only, at a larger bound: results by terms, completeness, cost formula, the third's.  No per-result file is written; the frontier is counted, not exported. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L584) | write_log(out: Path, sameness: Sameness, bra: bool, plan: Plan) | The full attempt log of a small exploration ('plan.log_bound' terms, 'plan.log_rounds' rounds). |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L596) | write_reach(out: Path, sameness: Sameness, bra: bool, plan: Plan) | 'reach_{tag}.csv': which result reaches which, by containment and by search.  Every ordered pair of results is tested both ways and the totals are in the summary; the file lists the pairs that carry information: every reachable pair with its embedding, and every pair of results asserting nothing twice, reachable or not, with the third derivation's verdict on it (which must agree).  An ordered pair of results absent from the file is unreachable and has a multiplicity above one on at least one side. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L671) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms and total multiplicity, by independent count.  Beside each count, the results asserting nothing twice with that many assertions (the third derivation's count, 'second.orbits.count_results'). |
| [check_free_cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L702) | check_free_cost(bound: int, most: int) | Compare the closed form for FREE cost with the best placement of names.  Every legal state with at most 'bound' terms and no multiplicity above 'most' is compared, results and non-results alike (both formulas say 'None' for the latter). |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/evidence.py#L728) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/fourth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py)

```text
Attempting every change of the fourth seed on every alternative, round by round.

Given by the fourth seed
    Attempt every change, fewest additions first.  Attempt 100 changes along
    each alternative, finishing earlier changes on every alternative before
    later ones.  Do not invent a change to reach 100.  If the alternatives
    exceed what can be completed, declare a finite bound, export the exact
    frontier, and prove what is complete within it.

Cited from the first and third derivations (`xry.explore`, `third.explore`)
and re-checked
    The protocol is reading C6 of the earlier papers: round `k` attempts
    every change on every result first reached in round `k - 1`; a refused
    change is an attempt of its round that changes nothing.  The records
    (`Attempt`, `Exit`, `Exploration`, `AnswerCheck`) are written again for
    counted states, with the same fields.  What does not survive the counting:
    a bound on the terms alone no longer makes the results finite (a
    multiplicity can be anything), so the declared bound is on the terms and
    on the rounds together, and the frontier has two parts — the attempts
    whose outcome or answer has more terms than the bound (listed as before),
    and the results of the last round, whose changes await the next round
    (listed in the results file with their round).

Derived (paper, `lean4/Fourth/`)
    Every change raises the size (terms plus multiplicities) by exactly one,
    so every sequence of changes from what is given to a result has the same
    length: a result is met in one round only, and the number of sequences
    reaching it is exact within any bound that holds it (`count_sequences`).
    Every answer is nothing (refusal) or two additions (a build), so answers
    reach nothing that the changes do not reach (`check_answers`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L58) | order(state: MState) | A fixed order on states, for reproducible output. |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L65) | state, change, obstruction, outcome, beyond, answers; methods: | One attempted change: the change, the obstruction, the outcome or answers.  'outcome' is the result (least writing) of an unobstructed change within the bound; it is 'None' for an obstructed change and for an outcome beyond the bound ('beyond'). |
| [Exit](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L82) | state, change, by; methods: | A frontier entry: an attempt that leaves the bound on terms, and how. |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L91) | start, bound, rounds, depth, new_per_round, attempts_per_round, obstructed_per_round, frontier, log; methods: last_new_round, awaiting | Everything recorded by 'explore'. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L115) | attempt(state: MState, change: Change, bound: int) | Attempt 'change' on the legal 'state' and record what happens. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L126) | explore(start: MState, bound: int, rounds: int=100, keep_log: bool=False) | Explore from 'start' for 'rounds' rounds, keeping every result with at most 'bound' terms.  Round 'r' attempts every change on every result first reached in round 'r - 1'; the results first reached in round 'rounds' are kept but their changes are not attempted. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L184) | performed(expl: Exploration) | Every unobstructed change within the bound on every result whose changes were attempted.  Yields the result, the change, and the outcome (least writing), results in the order of their round and then the fixed order.  A result first reached in the last round has not had its changes attempted and is left out. |
| [count_sequences](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L204) | count_sequences(expl: Exploration) | How many sequences of changes reach each explored result from what is given.  A sequence is counted change by change: two changes on one result that differ (as listed) count as two, even when their outcomes are the same result.  The count is exact for every result within the bound, since no sequence has more terms or more rounds than the result it reaches.  It relies on every change raising the round by one, which is checked here and is a theorem of the paper. |
| [AnswerCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L224) | obstructed, answers_within, answers_beyond, failures; methods: | Totals of 'check_answers'. |
| [check_answers](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L233) | check_answers(expl: Exploration) | Check that no answer reaches anything the changes do not.  For every obstructed attempt on every result whose changes were attempted and every answer within the bound (terms and rounds): the answer's result is an explored result, reached no later than the round of the state plus the changes the answer performs. |
| [removal_answers](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/explore.py#L261) | removal_answers(expl: Exploration) | How many recorded answers remove the obstruction (none can, under this seed). |

## follows

[code/fourth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/follows.py)

```text
Statements about a counted state, and witnesses that they do not follow (fourth seed).

Computed.  A statement *does not follow* when some result satisfies it and
some result violates it.  For each statement below the exploration is
searched for the earliest result where it holds and the earliest where it
fails.  A statement found to hold in every explored result is only reported
as such; whether it holds in every result at all needs a proof (paper).

Cited from the first and second derivations (`xry.follows`, `second.follows`)
and re-checked
    The earlier statements are about which `xry` are asserted; each survives
    the counting as a statement about the support of a counted state and is
    tested on it (`lifted`).  `Verdict` and `verdict` are written again for
    counted states with the same fields.  Statements about multiplicity are
    new (`COUNTED`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [lifted](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/follows.py#L36) | lifted(statement: Callable[[State], bool]) | The earlier statement, read on the support of a counted state. |
| [nothing_twice](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/follows.py#L47) | nothing_twice(state: MState) | No assertion is asserted more than once. |
| [something_twice](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/follows.py#L52) | something_twice(state: MState) | Some assertion is asserted at least twice. |
| [arb_once](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/follows.py#L57) | arb_once(state: MState) | 'arb' is asserted exactly once. |
| [same_multiplicity](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/follows.py#L65) | same_multiplicity(state: MState) | Every asserted assertion is asserted equally often. |
| [both_ways_equal](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/follows.py#L70) | both_ways_equal(state: MState) | Whenever 'xry' and 'yrx' are both asserted, they are asserted equally often. |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/follows.py#L90) | statement, wording, in_given, holds_at, holds_round, fails_at, fails_round; methods: follows_within_bound, independent | Where a statement first holds and first fails in an exploration. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/follows.py#L112) | verdict(expl: Exploration, statement: Statement) | Earliest results (round, then fixed order) where 'statement' holds / fails. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/follows.py#L132) | verdicts(expl: Exploration) | Verdicts for every statement that makes sense for the exploration. |

## invariants

[code/fourth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/invariants.py)

```text
What no change of the fourth seed lowers.

Derived (paper, `lean4/Fourth/Contain.lean`, `Cost.lean`)
    A change adds one term or raises one multiplicity by one and takes
    nothing away.  So along a change the number of terms and every
    multiplicity never decrease (hence neither the total multiplicity nor
    the number of asserted assertions), and the size (terms plus total
    multiplicity) rises by exactly one (`never_decreases`).  The fewest
    classes of a split of the terms with no two related terms in one class
    never decreases either.

Cited from the second and third derivations (`second.invariants`) and re-checked
    `fewest_classes` is a function of which pairs are related, which the
    multiplicity does not change; it survives the counting as a function of
    the support.  Its monotonicity was derived there from the carrying map;
    under this seed the support of a state is contained in the support of the
    outcome, and the statement restricts (Lean: `Reach4.split_mono`).

Computed
    `fourth.evidence` checks both on every unobstructed change within the bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [fewest_classes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/invariants.py#L32) | fewest_classes(state: MState) | The fewest classes of a split with no two related terms in one class. |
| [never_decreases](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/invariants.py#L37) | never_decreases(state: MState, out: MState) | Terms and every multiplicity did not decrease from 'state' to 'out', and the size rose by one. |

## leanreport

[code/fourth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/leanreport.py)

```text
`python -m fourth.leanreport`: build `lean4/` and record what the fourth library rests on.

Writes `evidence/fourth/lean_axioms.txt`: the outcome of `lake build` (all
four libraries), the output of `#print axioms` for every theorem the fourth
paper cites (the file `Fourth/Axioms.lean`), and a scan of all Lean sources
for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on which library is
    reported; `forbidden` scans the whole of `lean4/`.  The report is refused
    on the same grounds as the earlier derivations'.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/leanreport.py#L26) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/leanreport.py#L51) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/fourth/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/orbits.py)

```text
Counting the results of the fourth seed without listing them.

Computed.  The results with `n` terms and total multiplicity `t` are the
legal counted states with `n` terms, multiplicities adding up to `t`, that
contain what is given (a theorem of the paper), up to sameness.  They are
counted by the orbit method: average, over all rewritings of `n` terms, the
number of such states a rewriting leaves unchanged.  A rewriting leaves a
counted state unchanged exactly when the multiplicity is the same all along
each cycle of the rewriting's action on ordered pairs of distinct terms; so
the unchanged states, counted by total multiplicity, are the coefficients of
a product of series `1 / (1 - x**L)` over the pair cycles, `L` being the cycle
length — where the earlier derivations had the polynomial `(1 + t**L)`.

Cited from the first derivation (`xry.orbits`) and re-checked
    `partitions`, `class_size` and `pair_cycles` describe the rewritings and
    their cycles on pairs; they mention no assertion and survive the
    counting.  The names are handled as in `count_named`: a rewriting keeps
    the names only if it fixes the two named terms, and the pairs `ab`, `ba`
    are then cycles of length one.

Cited from the second and third derivations (`second.orbits`) and re-checked
    `count_results` there counts the results asserting nothing twice; it is
    imported as `count_simple` and its numbers must agree with the sum, over
    all multiplicity patterns with every multiplicity at most one, of the
    counts here (`tests/test_fourth_orbits.py` and `counts.csv`).

Derived (paper)
    The number of results at round `r` is the number of results of size
    `size(given) + r`, so `layer_counts` is exact with no bound on the terms:
    a result of round `r` has at most `r + 2` terms.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [series](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/orbits.py#L44) | series(cycles: dict[int, int], degree: int, both_ways_excluded: bool=False) | Coefficients up to 'degree' of the product over cycles of '1 / (1 - x\*\*L)'.  With 'both_ways_excluded', each cycle is a cycle of unordered pairs that can carry one direction and stay unchanged, and the factor is '(1 + x\*\*L) / (1 - x\*\*L)': the pair is asserted in neither direction, or in exactly one (any positive multiplicity, either direction). |
| [counts_upto](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/orbits.py#L115) | counts_upto(sameness: Sameness, bra: bool, n: int, degree: int) | Results with 'n' terms by total multiplicity '0..degree'. |
| [count_results](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/orbits.py#L122) | count_results(sameness: Sameness, bra: bool, n: int, total: int) | Results with 'n' terms and total multiplicity 'total'. |
| [count_simple](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/orbits.py#L127) | count_simple(sameness: Sameness, bra: bool, n: int, degree: int) | Results with 'n' terms asserting nothing twice, by number of assertions '0..degree'.  The earlier derivations' count ('second.orbits.count_results'), padded or cut to 'degree'. |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/orbits.py#L137) | layer_counts(sameness: Sameness, bra: bool, upto: int) | How many results need exactly 'k' changes, for 'k = 0..upto', with no bound.  A result needing 'k' changes has size 'size(given) + k', so at most 'k + 2' terms and total multiplicity at most 'k + 2'. |

## reach

[code/fourth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/reach.py)

```text
Reachability between results under the fourth seed: containment with multiplicities.

Derived (paper, `lean4/Fourth/Contain.lean` and `Cost.lean`)
    A change adds a term or raises one multiplicity and takes nothing away,
    so a sequence of changes from `s` to `t` leaves every term and both
    names of `s` in place and every multiplicity of `s` the same or higher:
    `s` is contained in `t`.  Conversely a state that contains `s` is reached
    from `s` by adding the missing terms, then raising each multiplicity as
    often as it falls short.  So `t` is reachable from `s` exactly when `s`
    is contained in `t`; the sequence never has more terms than `t`.  Up to
    sameness the containment is up to a rewriting of the terms of `s`: a
    one-to-one map of its terms into those of `t` that carries names to
    names and each multiplicity to one at least as large — an embedding.
    Reachability is one-way: two results reachable from each other are the
    same result.

Cited from the third derivation (`third.reach`) and re-checked
    On states asserting nothing twice, "each multiplicity at most the
    image's" is "each asserted pair carried to an asserted pair", so the
    third's embeddings are the embeddings between the supports; the third's
    criterion survives on those states and `fourth.evidence` compares the two
    pair by pair.  The search (`embedding`) is written again for
    multiplicities.

Computed
    `embedding` searches for such a map by backtracking; `reachable_by_search`
    follows the changes breadth-first within a bound on terms and rounds.
    `fourth.evidence` compares the two on every pair of results within a
    small bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [contains](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/reach.py#L42) | contains(s: MState, t: MState) | Is 's' contained in 't' as written: terms, names in place, every multiplicity not above 't''s? |
| [embeds](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/reach.py#L49) | embeds(q: Sequence[int], s: MState, t: MState) | Does 'q' embed 's' in 't': one-to-one, carrying names and every multiplicity to one at least as large? |
| [embedding](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/reach.py#L61) | embedding(s: MState, t: MState) | A one-to-one map of the terms of 's' into those of 't' embedding 's' in 't', or 'None'.  Backtracking over the terms of 's' in order; the names are placed first. |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/reach.py#L111) | reachable(s: MState, t: MState) | Is 't' reachable from 's' by changes of the fourth seed? |
| [reachable_by_search](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/reach.py#L116) | reachable_by_search(s: MState, bound: int, rounds: int) | Every result (least writing) reached from 's' within 'bound' terms and 'rounds' changes. |

## state

[code/fourth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/state.py)

```text
States with counted assertions, and sameness (fourth seed).

Given by the fourth seed
    Terms are written with letters.  An assertion `xry` has a first term `x`
    and a second term `y`; it is asserted a number of times, its
    multiplicity.  `arb` is asserted with multiplicity one.  For no term `x`
    may `xrx` be asserted.  Whether `bra` is asserted is not given.  Two
    results that differ only in how their terms are written are the same
    result.

Cited from the first derivation (`xry.state`) and re-checked
    `Sameness` (the two readings of "differ only in how their terms are
    written"), `letter` and `LETTERS` (how terms are written) mention no
    assertion, so they survive the counting and are imported.  `State` is the
    earlier model (asserted or not); it is kept as the *support* of a counted
    state (`support`), and a `State` is read as a counted state asserting
    everything once (`of_state`).  Everything else is defined afresh: what a
    state is, its size, sameness, what is given.

Chosen here (the earlier readings, restated; the unchosen readings are in the paper)
    * "Asserted" means multiplicity at least one (the seed says "is asserted"
      of an assertion with a multiplicity).
    * What is given has exactly the terms `a` and `b`; `arb` once; `bra`
      not at all or once (a beginning with `bra` more than once is a result
      of the latter, so it adds no result).
    * Sameness under two readings, both kept: FREE (any rewriting) and
      ANCHORED (rewritings keeping `a` and `b`).

A `MState` may hold some `xrx`; then it is not legal.  Illegal states only
appear as the would-be outcome of an obstructed change, never as a result.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [MState](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/state.py#L60) | n, mult, names; methods: of, mult_of, has, pairs, counted, m, distinct, size, loops, legal, simple, most, related, key, term_writing, written | 'n' terms written 0..n-1, a multiplicity for each ordered pair, optional names.  'mult[x \* n + y]' is the multiplicity of 'xry'.  'names', when present, gives the terms that carry the names 'a' and 'b'. |
| [support](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/state.py#L186) | support(state: MState) | The earlier derivations' state asserting exactly what 'state' asserts (once each). |
| [of_state](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/state.py#L191) | of_state(state: State) | The counted state asserting everything 'state' asserts, once each. |
| [rewrite](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/state.py#L206) | rewrite(state: MState, p: tuple[int, ...]) | The same state with term 't' written as 'p[t]'. |
| [canonical](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/state.py#L222) | canonical(state: MState) | The least writing of 'state'; equal exactly for same states.  With 'names' the rewriting carries the names along (ANCHORED) and the names come first in the comparison, so 'a' is written '0' and 'b' is written '1' whenever they are two terms; without names every rewriting counts (FREE). |
| [same](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/state.py#L250) | same(s: MState, t: MState) | Do 's' and 't' differ only in how their terms are written? |
| [given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/state.py#L257) | given(bra: bool, sameness: Sameness) | What is given, under one of the two alternatives for 'bra'.  Terms 'a' (written 0) and 'b' (written 1); 'arb' asserted once; 'bra' asserted once or not at all according to the alternative. |
| [added](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/fourth/state.py#L273) | added(state: MState) | How many terms and assertions (counted with multiplicity) 'state' adds to what is given.  A negative number means that the state has fewer than what is given. |
