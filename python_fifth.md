# Python package reference: fifth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/fifth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/__init__.py)

```text
fifth: the seed of `prompt/fifth/seed_prompt.md`, four kinds of change on counted states.

The fifth seed differs from the fourth (`prompt/fourth/seed_prompt.md`) in two
sentences: removing an assertion lowers its multiplicity by one, and a change is
one of four kinds — identifying two terms, removing an assertion, adding a term,
adding an assertion (identifying replaces both terms by one in every assertion).
The state is the fourth's (`fourth.state`, imported unchanged); the changes are
the first seed's four kinds on it.  This package imports from `xry`, `second`,
`third` and `fourth` only what removal and identification leave intact and
defines afresh what they change.  Each module's docstring says which notions
are given by the seed, which are cited from an earlier derivation and
re-checked (and whether they survive a multiplicity going down and terms being
merged), and which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/fifth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/__main__.py)

```text
`python -m fifth`: regenerate the computed files of `evidence/fifth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/__main__.py#L20) | run_ok(run: dict[str, object]) | Every check of one exploration passes (an empty comparison does not count). |
| [reach_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/__main__.py#L46) | reach_ok(reach: dict[str, object]) | The criterion agrees with the search on a non-empty set of pairs, and the fourth's implies it. |
| [census_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/__main__.py#L57) | census_ok(census: dict[str, object]) | The counts-only run agrees with the independent count, the cost formula, and the fourth's. |
| [shared_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/__main__.py#L67) | shared_ok(summary: dict[str, object]) | The checks that are not tied to one exploration pass. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/__main__.py#L79) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/fifth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py)

```text
Changes of the fifth seed, obstructions, and the answers to an obstructed change.

Given by the fifth seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  Nothing else is a change.  Adding an
    assertion raises its multiplicity by one; removing lowers it by one.
    Identifying two terms replaces both by one term in every assertion.  A
    change that makes some `xrx` asserted is obstructed.  An obstructed
    change must be answered: remove the obstruction, or build structure by
    further changes.  A refused change is recorded and changes nothing.

Cited from the first derivation (`xry.changes`) and re-checked
    `Kind` (the four kinds, in the seed's order) and `AnswerKind` name things
    and mention no multiplicity: they survive and are imported.  The list of
    changes and the obstruction rule are the first derivation's, restated for
    multiplicities: every asserted pair has one removal (it lowers by one);
    every ordered pair has one addition, asserted already or not.

Cited from the fourth derivation (`fourth.changes`) and re-checked
    `image` (reading a state through a map with multiplicities adding up),
    `one_term_builds` and `is_build_of` for an obstructed addition are about
    additions and a map only; they mention no removal or identification and
    survive.  `is_build_of` gains the identification case of the first
    derivation (the state itself is the build).

Derived (paper, `lean4/Fifth/`)
    * The obstructed changes are exactly the additions of some `xrx` and the
      identifications of two related terms; removal and adding a term are
      never obstructed; adding an asserted `xry` with `x ≠ y` is not.
    * The obstruction of an identification is the assertions between the two
      terms with their multiplicities; removing it is `M(u,v) + M(v,u)`
      removals and then the identification — a sequence of performed changes.
    * The obstruction of adding `xrx` is that assertion itself; removing it is
      not adding it, which is refusal (recorded as such).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Change](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py#L86) | kind, x, y; methods: additions, written | One change.  'x', 'y' are the terms it mentions (none for ADD_TERM). |
| [is_change](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py#L113) | is_change(change: Change) | Is 'change' one of the four kinds? |
| [changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py#L118) | changes(state: MState) | Every change of the fifth seed on 'state', fewest additions first.  Identifications (each unordered pair of terms once), removals (each asserted pair once — one removal lowers by one), a term, then every ordered pair as an addition, asserted already or not, 'xrx' included. |
| [attempt_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py#L133) | attempt_counts(state: MState) | How many changes 'state' has, and how many are obstructed.  'C(n, 2) + d + 1 + n²' changes ('d' asserted pairs); obstructed are the 'n' additions of some 'xrx' and the identifications of related pairs. |
| [perform](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py#L144) | perform(state: MState, change: Change) | The outcome of 'change', legal or not. |
| [obstruction](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py#L153) | obstruction(state: MState, change: Change) | The assertions that would become some 'xrx'; empty when unobstructed.  For an identification of 'x' and 'y': those of 'xry', 'yrx' that are asserted.  For adding 'xrx': that assertion itself. |
| [obstruction_counted](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py#L167) | obstruction_counted(state: MState, change: Change) | The obstruction with multiplicities: '(x, y, k)' for each obstructing assertion.  For adding 'xrx' the multiplicity is the one the change would give it. |
| [Answer](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py#L178) | kind, further, completes, result; methods: performed | One way to deal with an obstructed change.  'further' are the further changes, in order, each unobstructed where it is performed.  'completes' says whether the obstructed change itself is then performed.  'result' is the legal state reached. |
| [answers](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py#L197) | answers(state: MState, change: Change) | Every answer kept for an obstructed 'change' on a legal 'state'.  Refusal is always there.  For an identification: remove the obstruction (lower each obstructing assertion to zero, then identify) and build (the state itself).  For adding 'xrx': the two one-term builds; "remove the obstruction" is refusal and is not listed twice. |
| [is_build_of](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/changes.py#L223) | is_build_of(built: MState, state: MState, change: Change) | Is 'built' a build answering the obstructed 'change' on 'state'?  For adding 'xrx': the fourth derivation's criterion (additions only; the added terms read as 'x', multiplicities adding up, give the would-be outcome).  For an identification: nothing is added and reading the state through the identification gives the would-be outcome — the state itself. |

## cost

[code/fifth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/cost.py)

```text
The fewest changes that reach a result, in closed form, under the fifth seed.

Derived (paper, `lean4/Fifth/Cost.lean`)
    Let `size = terms + Σ multiplicities` and let `lost` count the destroyed
    givens as the first derivation did: with `a ≠ b`, the given assertions
    (`arb`; `bra` too if given) whose multiplicity is zero; with `a = b`, one
    more than the number of given assertions.  Then `size + 2·lost` rises by
    at most one per change and the fewest changes from what is given to a
    legal state is

        size − size(given) + 2·lost,

    the first derivation's formula with size counting multiplicities.  Under
    FREE the names may be placed at will and `lost` takes the first's closed
    form: `m0 + 1` for one term, `m0` for nothing asserted, `1` with `bra`
    given and no pair asserted both ways, `0` otherwise.  A change raises the
    cost by exactly one (names kept) exactly when it adds a term, adds an
    assertion that restores no given, removes a given assertion, or
    identifies `a` with `b` (`raises_by_one`).

Cited from the first derivation (`xry.cost`) and re-checked
    `given_size` counts what is given (two terms, one or two assertions of
    multiplicity one) and survives.  The formula, `destroyed` and the FREE
    closed form are the first's, re-proved for multiplicities (the proofs
    change where a multiplicity falls by one instead of an assertion
    vanishing).  Under the fourth seed the same formula had `lost = 0` on
    every result (4:D8): that is what survives, and only on results
    containing what is given.

Cited from the fourth derivation (`fourth.cost`) and re-checked
    `has_two_way` and `contains_given` are about a state and survive.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [lost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/cost.py#L57) | lost(state: MState, bra: bool) | How many givens a state with names has destroyed. |
| [lost_free](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/cost.py#L68) | lost_free(state: MState, bra: bool) | The least 'lost' over all placements of the names, in closed form. |
| [cost_anchored](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/cost.py#L80) | cost_anchored(state: MState, bra: bool) | Fewest changes from what is given to 'state', names kept; 'None' if it is not a result. |
| [cost_free](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/cost.py#L87) | cost_free(state: MState, bra: bool) | Fewest changes to 'state', any rewriting allowed; 'None' if it is not a result. |
| [cost_free_by_placement](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/cost.py#L94) | cost_free_by_placement(state: MState, bra: bool) | 'cost_free' computed the long way: the best placement of the names. |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/cost.py#L105) | cost(state: MState, bra: bool) | Fewest changes to 'state' under the sameness its names imply. |
| [raises_by_one](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/cost.py#L112) | raises_by_one(state: MState, change: Change, bra: bool) | Does 'change' (unobstructed, names kept) raise the cost by exactly one?  A term always; an assertion unless it restores a given; a removal only of a given asserted once; an identification only of 'a' with 'b'. |

## evidence

[code/fifth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py)

```text
Writes `evidence/fifth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_fifth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest, `compare_evidence` and
    `alternative` do not depend on which changes there are.

Cited from the fourth derivation (`fourth.explore`, `fourth.reach`,
`fourth.orbits`) and re-checked by computation
    The fourth derivation's exploration is run beside the fifth's at the same
    bound and rounds; the fifth's results with no destroyed given must be the
    fourth's results, at the same rounds, with the same numbers of shortest
    sequences (`compare_with_fourth`); the fourth's reachability (containment)
    must imply the fifth's on every pair of the fourth's results, and the
    pairs reachable now that were not then are counted (`write_reach`); the
    fourth's counts by terms and total multiplicity must be the lost = 0
    part of the fifth's (`write_counts`).  This is the computed form of rule
    5 for the fourth's computed claims.

Everything about the four kinds — the attempt records, the result rows, the
checks on changes, the counts by destroyed givens, the reachability by the
names criterion and by graph search — is written afresh.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L100) | free_bound, anchored_bound, rounds, census_bound, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, reach_bound, reach_rounds, reach_extra, layers_upto, count_upto, count_total_upto; methods: bound, runs | The declared bounds of one evidence run.  Every exploration is bounded in terms and in rounds (the results within a bound on terms are infinite, as under the fourth seed).  Three explorations per beginning and reading: the main one ('free_bound' / 'anchored_bound' terms, 'rounds' rounds), a deeper one with fewer terms ('deep_bound', 'deep_rounds'), and one with the given terms only and all 'two_term_rounds' rounds.  'census_bound' is a larger bound for the ANCHORED runs at which only counts are recorded; '0' turns the census off.  Reachability is tested among the results of ('reach_bound', 'reach_rounds') along the changes among the results of ('reach_bound', 'reach_rounds + reach_extra'), enough rounds for every sequence the paper's proof uses. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L141) | run_tag(sameness: Sameness, bra: bool, bound: int, rounds: int) | The file-name tag of one exploration. |
| [destroyed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L146) | destroyed(state: MState, bra: bool) | The destroyed givens of a result under the sameness its names imply. |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L156) | attempt_record(rec: Attempt, round_: int) | One attempt as the seed asks: the change, the obstruction (with multiplicities), the answers.  For an obstructed addition of 'xrx' the record also says what "remove the obstruction" comes to under this seed. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L195) | write_given(out: Path) | 'given.json': the alternatives for what is given, every attempt on them, what they reach. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L243) | result_rows(expl: Exploration, bra: bool, sequences: dict[MState, int]) | One row per result. |
| [added_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L305) | added_rows(expl: Exploration) | Results grouped by (terms added, assertions added), fewest additions first. |
| [frontier_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L314) | frontier_rows(expl: Exploration) | One row per frontier state, with how many of its attempts leave the bound on terms. |
| [ChangeCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L333) | checked, cost_raised_by_more_than_one, cost_rule_disagreements, names_told_apart_again, lowering, round_raised, round_kept, round_lowered; methods: | What 'check_changes' found on every unobstructed change within the bound. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L346) | check_changes(expl: Exploration, bra: bool) | On every unobstructed change within the bound: the cost rises by at most one, and more.  Checks that the outcome's cost is at most the state's plus one; with names, that the rule saying which changes raise it by exactly one agrees with the outcome; that names once one term stay one term; and counts the changes on which the fourth's never-decreasing counts decrease and the changes whose outcome is of a lower, the same, or the next round. |
| [compare_with_fourth](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L383) | compare_with_fourth(expl: Exploration, fourth: ExplorationFourth, sequences: dict[MState, int], bra: bool) | The results with no destroyed given against the fourth derivation's exploration.  Both explorations must have the same bound on terms and the same rounds. The results with no destroyed given, with their rounds, must be exactly the fourth's results with their rounds, and the number of shortest sequences reaching each must be the fourth's number of sequences. |
| [two_term_round_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L424) | two_term_round_count(bra: bool, r: int) | Results of round 'r' with at most the given terms, names kept, in closed form.  Without 'bra': 'arb' '1 + i' times and 'bra' 'j' times with 'i + j = r' ('r + 1'); 'arb' missing and 'bra' 'r − 1' times (one, 'r ≥ 1'); the one-term state (round 2); 'a = b' with a second term and 'r − 3' units of multiplicity between them ('r − 2', 'r ≥ 3').  With 'bra': both at least once with 'i + j = r + 2' ('r + 1'); one of them missing (two, 'r ≥ 1'); nothing asserted (round 2); the one-term state (round 3); 'a = b' with a second term ('r − 3', 'r ≥ 4'). |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L456) | write_run(out: Path, sameness: Sameness, bra: bool, bound: int, rounds: int, plan: Plan) | All files of one exploration ('bound' terms, 'rounds' rounds); returns its summary. |
| [write_census](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L604) | write_census(sameness: Sameness, bra: bool, bound: int, rounds: int) | Counts only, at a larger bound: results, completeness, cost formula, the fourth's.  No per-result file is written; the frontier is counted, not exported. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L634) | write_log(out: Path, sameness: Sameness, bra: bool, plan: Plan) | The full attempt log of a small exploration ('plan.log_bound' terms, 'plan.log_rounds' rounds). |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L646) | write_reach(out: Path, sameness: Sameness, bra: bool, plan: Plan) | 'reach_{tag}.csv': what each result reaches, by the names criterion and by search.  The results are those of ('reach_bound', 'reach_rounds'); the search follows the changes among the results of ('reach_bound', 'reach_rounds + reach_extra'), enough for every sequence the paper's proof of the criterion uses.  Every ordered pair is tested both ways; the file has one row per result with the counts, and the totals are in the summary, with the comparison with the fourth derivation's containment on the fourth's results. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L750) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms and total multiplicity, by independent count.  All results (every legal state) under each reading, split by how the named terms stand and by the one-way property, beside the fourth derivation's counts of states containing what is given, which must be the lost = 0 part. |
| [check_free_cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L800) | check_free_cost(bound: int, most: int) | Compare the closed form for FREE cost with the best placement of names.  Every legal state with at most 'bound' terms and no multiplicity above 'most' is compared. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/evidence.py#L825) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/fifth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py)

```text
Attempting every change of the fifth seed on every alternative, round by round.

Given by the fifth seed
    Attempt every change, fewest additions first.  Attempt 100 changes along
    each alternative, finishing earlier changes on every alternative before
    later ones.  Do not invent a change to reach 100.  If the alternatives
    exceed what can be completed, declare a finite bound, export the exact
    frontier, and prove what is complete within it.

Cited from the first and fourth derivations (`xry.explore`, `fourth.explore`)
and re-checked
    The protocol is reading C6 of the earlier papers: round `k` attempts
    every change on every result first reached in round `k − 1`; a refused
    change is an attempt of its round that changes nothing; the bound is on
    terms and on rounds together (the fourth's C8′), the frontier in two
    parts.  The records are written again with the same fields.  What does
    not survive: the fourth's `count_sequences` relied on every change
    raising the round by one; here a change can lower the round, so what is
    counted is the number of *shortest* sequences (`count_shortest_sequences`),
    exact within the bound for the results the paper says (`sequences_exact`),
    and every result is reached by sequences of unbounded length (`cycle`).

Derived (paper, `lean4/Fifth/`)
    The round of a result is its cost (size difference plus twice the
    destroyed givens): a result is first met by a shortest sequence, whose
    states stay within the bound on terms.  Every answer is a sequence of
    performed changes, so answers reach nothing the changes do not reach
    (`check_answers`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L58) | order(state: MState) | A fixed order on states, for reproducible output. |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L65) | state, change, obstruction, outcome, beyond, answers; methods: | One attempted change: the change, the obstruction, the outcome or answers.  'outcome' is the result (least writing) of an unobstructed change within the bound; it is 'None' for an obstructed change and for an outcome beyond the bound ('beyond'). |
| [Exit](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L82) | state, change, by; methods: | A frontier entry: an attempt that leaves the bound on terms, and how. |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L91) | start, bound, rounds, depth, new_per_round, attempts_per_round, obstructed_per_round, frontier, log; methods: last_new_round, awaiting | Everything recorded by 'explore'. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L115) | attempt(state: MState, change: Change, bound: int) | Attempt 'change' on the legal 'state' and record what happens. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L126) | explore(start: MState, bound: int, rounds: int=100, keep_log: bool=False) | Explore from 'start' for 'rounds' rounds, keeping every result with at most 'bound' terms.  Round 'r' attempts every change on every result first reached in round 'r − 1'; the results first reached in round 'rounds' are kept but their changes are not attempted. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L184) | performed(expl: Exploration) | Every unobstructed change within the bound on every result whose changes were attempted.  Yields the result, the change, and the outcome (least writing), results in the order of their round and then the fixed order.  A result first reached in the last round has not had its changes attempted and is left out.  The outcome may be a result of an earlier round (a removal or an identification can go back), of the same round, or of the next. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L205) | count_shortest_sequences(expl: Exploration) | How many shortest sequences of changes reach each explored result from what is given.  A sequence is counted change by change: two changes on one result that differ (as listed) count as two, even when their outcomes are the same result.  Only the changes that raise the round by one are followed (a shortest sequence has no other); the count is exact for the results 'sequences_exact' says (a theorem of the paper).  Every outcome within the bound must be a result of a round at most one higher (the round of a result is its cost, which rises by at most one), which is checked here. |
| [sequences_exact](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L226) | sequences_exact(expl: Exploration, state: MState) | Is the count of shortest sequences to 'state' exact within the bound on terms?  A shortest sequence never has more terms than its target, except that a target with 'a' and 'b' one term may be built with them apart and merged last: one term more. |
| [cycle](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L236) | cycle(state: MState) | Two changes that lead from 'state' back to itself, if there are (there always are).  With two terms 'x ≠ y': add 'xry', remove 'xry'.  With one term: add a term, identify it with the one there. |
| [AnswerCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L253) | obstructed, answers_within, answers_beyond, failures; methods: | Totals of 'check_answers'. |
| [check_answers](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L262) | check_answers(expl: Exploration) | Check that no answer reaches anything the changes do not.  For every obstructed attempt on every result whose changes were attempted and every answer within the bound (terms and rounds): the answer's result is an explored result, reached no later than the round of the state plus the changes the answer performs. |
| [removal_answers](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/explore.py#L290) | removal_answers(expl: Exploration) | How many recorded answers remove the obstruction (one per obstructed identification). |

## follows

[code/fifth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/follows.py)

```text
Statements about a counted state, and witnesses that they do not follow (fifth seed).

Computed.  A statement *does not follow* when some result satisfies it and
some result violates it.  For each statement the exploration is searched for
the earliest result where it holds and the earliest where it fails.

Cited from the fourth derivation (`fourth.follows`) and re-checked
    The statements are about states, not changes, and survive as statements;
    which of them hold in every result changes: every legal state with at
    least one term is now a result, so only "no `xrx`" and "at least one
    term" can hold everywhere (the fourth's `arb` asserted, `a`, `b` two
    terms, something asserted, at least two terms fall).  `Verdict` and
    `verdict` are written again for this exploration with the same fields.
    New statements: the names are one term; nothing is asserted.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [names_merged](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/follows.py#L30) | names_merged(state: MState) | 'a' and 'b' are one term. |
| [nothing_asserted](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/follows.py#L37) | nothing_asserted(state: MState) | Nothing is asserted. |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/follows.py#L48) | statement, wording, in_given, holds_at, holds_round, fails_at, fails_round; methods: follows_within_bound, independent | Where a statement first holds and first fails in an exploration. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/follows.py#L70) | verdict(expl: Exploration, statement: Callable[[MState], bool]) | Earliest results (round, then fixed order) where 'statement' holds / fails. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/follows.py#L90) | verdicts(expl: Exploration) | Verdicts for every statement that makes sense for the exploration. |

## invariants

[code/fifth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/invariants.py)

```text
What a change of the fifth seed keeps, and what it no longer keeps.

Derived (paper, `lean4/Fifth/Cost.lean`, `Step.lean`)
    Along one change the cost (size plus twice the destroyed givens) rises
    by at most one (`cost_rises_by_at_most_one`); the names, once one term,
    stay one term (`names_stay_merged`); legality and at least one term are
    kept.

Refuted (witnesses in `fifth.evidence`)
    The fourth derivation's counts that never decreased — the number of
    terms, every multiplicity, the total, the size, the fewest classes of a
    split — can all decrease now.  `never_decreases` is the fourth's test,
    imported so that the changes on which it fails can be counted; the
    fewest-classes count is the second's through the fourth, kept only for
    the same purpose.

Cited from the fourth derivation (`fourth.invariants`) and re-checked
    `fewest_classes` is a function of a state and survives as such; its
    monotonicity (4:D13) does not survive.  `never_decreases` is a test on a
    pair of states; its truth on every change (4:D6) does not survive.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [cost_rises_by_at_most_one](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/invariants.py#L33) | cost_rises_by_at_most_one(state: MState, out: MState, bra: bool) | Is the cost of 'out' at most the cost of 'state' plus one (both being results)? |
| [names_stay_merged](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/invariants.py#L39) | names_stay_merged(state: MState, out: MState) | If 'a' and 'b' are one term in 'state', are they one term in 'out'? |
| [lowered](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/invariants.py#L44) | lowered(state: MState, out: MState) | Which of the fourth's never-decreasing counts 'out' has below 'state'. |

## leanreport

[code/fifth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/leanreport.py)

```text
`python -m fifth.leanreport`: build `lean4/` and record what the fifth library rests on.

Writes `evidence/fifth/lean_axioms.txt`: the outcome of `lake build` (all
five libraries), the output of `#print axioms` for every theorem the fifth
paper cites (the file `Fifth/Axioms.lean`), and a scan of all Lean sources
for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on which library is
    reported; `forbidden` scans the whole of `lean4/`.  The report is refused
    on the same grounds as the earlier derivations'.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/leanreport.py#L26) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/leanreport.py#L51) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/fifth/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/orbits.py)

```text
Counting the results of the fifth seed without listing them.

Computed.  Every legal counted state with at least one term is a result (a
theorem of the paper), so the results with `n` terms are counted as the first
derivation counted legal states — by terms and by how the named terms stand
(`NAMED_KINDS`: one term; neither; `arb` only; `bra` only; both) — with the
fourth derivation's series `1 / (1 − x^L)` per cycle of the rewriting's action
on ordered pairs, by total multiplicity.  The cost of a result is its size
minus that of what is given plus twice its destroyed givens (`_LOST` per
kind), so the number of results of each round follows (`layer_counts`), and
the results within a bound on terms and rounds are counted by (terms, total,
lost) as the completeness certificate (`counts_by_lost`).

Cited from the first derivation (`xry.orbits`) and re-checked
    `partitions`, `class_size`, `pair_cycles` and the way the names are
    handled (`count_named`: a rewriting keeps the names only if it fixes the
    named terms; the pairs `ab`, `ba` are then cycles of length one) mention
    no change and survive.  `NAMED_KINDS` and the destroyed givens per kind
    are the first's.

Cited from the fourth derivation (`fourth.orbits`) and re-checked
    `series` (the generating series per cycle, with the one-way variant) is
    about states and survives; `counts_upto` there counts the states
    containing what is given, which are the kinds `arb only` and `arb and
    bra` (names kept) or the positive totals (FREE) here — the lost = 0 part,
    compared in `counts.csv`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [lost_of_kind](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/orbits.py#L57) | lost_of_kind(bra: bool, kind: str) | The destroyed givens of a state whose names stand as 'kind'. |
| [count_free_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/orbits.py#L69) | count_free_all(n: int, degree: int) | Legal states with 'n' terms up to any rewriting, by total multiplicity '0..degree'. |
| [count_one_way](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/orbits.py#L79) | count_one_way(n: int, degree: int) | As 'count_free_all', keeping only states with no pair asserted both ways. |
| [count_named](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/orbits.py#L98) | count_named(n: int, degree: int) | Legal states with 'n' terms and names, up to rewritings keeping the names.  Split by how 'a' and 'b' stand to each other, then by total multiplicity. |
| [counts_by_lost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/orbits.py#L122) | counts_by_lost(sameness: Sameness, bra: bool, n: int, degree: int) | Results with 'n' terms by destroyed givens, then by total multiplicity '0..degree'. |
| [counts_upto](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/orbits.py#L150) | counts_upto(sameness: Sameness, bra: bool, n: int, degree: int) | Results with 'n' terms by total multiplicity '0..degree' (all destroyed-given values). |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/orbits.py#L159) | layer_counts(sameness: Sameness, bra: bool, upto: int) | How many results need exactly 'k' changes, for 'k = 0..upto', with no bound.  A result needing 'k' changes has at most 'k + 2' terms and total multiplicity at most 'k + 2'. |

## reach

[code/fifth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/reach.py)

```text
Reachability between results under the fifth seed: the names decide.

Derived (paper, `lean4/Fifth/Reach.lean`)
    From a legal state with `a ≠ b` every legal state with at least one term
    is reached, with its names anywhere: remove every assertion, identify
    every other term into `a`, move the names onto the target's named terms
    (identifying a new term with an old one leaves the new one, carrying the
    name), add the missing terms, raise the multiplicities.  From a state with
    `a = b` the names stay one term (no change tells them apart), and every
    state with `a = b` is reached the same way.  So `t` is reachable from `s`
    exactly when: the names, if one term in `s`, are one term in `t`
    (ANCHORED); always (FREE).  Reachability is mutual within these two
    classes and one-way from the first to the second.

Cited from the fourth derivation (`fourth.reach`) and re-checked
    Containment with multiplicities (`fourth.reach.contains`, `embedding`) is
    still sufficient — additions are changes of the fifth seed — but no
    longer necessary: `fifth.evidence` counts the pairs reachable now that
    were not reachable then.  The fourth's criterion does not survive removal
    and identification.

Computed
    `reachable` is the criterion; `reach_graph` and `reachable_in_graph`
    follow the changes among the results of an exploration, and
    `fifth.evidence` compares the two on every pair of results within a
    small bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/reach.py#L50) | reachable(s: MState, t: MState) | Is 't' reachable from 's' by changes of the fifth seed (both legal, with terms)? |
| [mutual](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/reach.py#L59) | mutual(s: MState, t: MState) | Do 's' and 't' reach each other? |
| [reachable_by_search](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/reach.py#L64) | reachable_by_search(s: MState, bound: int, rounds: int) | Every result (least writing) reached from 's' within 'bound' terms and 'rounds' changes. |
| [reach_graph](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/reach.py#L86) | reach_graph(expl: Exploration) | The performed changes among the results of 'expl', as a graph.  Every result (the last round's included) gets every unobstructed change whose outcome is a result of the exploration; outcomes outside it are dropped, so every path in the graph is a sequence of changes. |
| [reachable_in_graph](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/reach.py#L110) | reachable_in_graph(graph: dict[MState, tuple[MState, ...]], s: MState) | Every node of 'graph' reached from 's' along its edges ('s' included). |

## state

[code/fifth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/state.py)

```text
Counted states under the fifth seed: the fourth's, plus removal and identification.

Given by the fifth seed
    Terms are written with letters.  An assertion `xry` is asserted a number
    of times, its multiplicity; adding raises it by one, removing lowers it by
    one.  `arb` is asserted with multiplicity one.  For no term `x` may `xrx`
    be asserted.  Whether `bra` is asserted is not given.  Identifying two
    terms replaces both by one term in every assertion.  Two results that
    differ only in how their terms are written are the same result.

Cited from the fourth derivation (`fourth.state`) and re-checked
    The counted state `MState`, its sameness under both readings
    (`canonical`, `same`, `rewrite`), the support and the indicator, what is
    given and `added` mention no change; they survive removal and
    identification unchanged and are imported.

Cited from the first derivation (`xry.changes.identification_map`) and re-checked
    Where each written term goes when two are replaced by one is a function
    of the writing alone; it survives.

Defined here
    `remove` (lowers one multiplicity by one; removing what is not asserted
    is not a change), `identify` (the multiplicities of the pairs that become
    one pair add up — the reading chosen in the paper, C5″; the fourth's
    `image` does exactly this), `names_one_term`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [remove](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/state.py#L71) | remove(state: MState, x: int, y: int) | The state with the multiplicity of 'xry' lowered by one. |
| [identify](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/state.py#L83) | identify(state: MState, x: int, y: int) | The state with the terms 'x &lt; y' replaced by one term (written 'x') in every assertion.  The multiplicities of the pairs that become one pair add up.  The names follow their terms.  The outcome may be illegal (some 'xrx' asserted). |
| [names_one_term](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/state.py#L94) | names_one_term(state: MState) | Are the names 'a' and 'b' carried by one term?  (False without names.) |
| [forget_canonical_forms](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/fifth/state.py#L99) | forget_canonical_forms() | Empty the cache of least writings ('fourth.state'); returns how many it held.  The cache is an optimisation only; emptying it between explorations keeps the memory of a long run bounded and changes no result. |
