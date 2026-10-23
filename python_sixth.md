# Python package reference: sixth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/sixth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/__init__.py)

```text
sixth: the seed of `prompt/sixth/seed_prompt.md`, four kinds of change with nothing forbidden.

The sixth seed differs from the fifth (`prompt/fifth/seed_prompt.md`) by two
passages that are gone: "For no term `x` may `xrx` be asserted." and the
paragraph on obstruction, answers and refusal.  The state is the fifth's
(`fourth.state`, imported unchanged: a state asserting some `xrx` was always
representable and is now a result like any other); the changes are the
fifth's four kinds with every attempt performed.  This package imports from
`xry`, `second`, `third`, `fourth` and `fifth` only what legality leaves
intact and defines afresh what it changes.  Each module's docstring says which
notions are given by the seed, which are cited from an earlier derivation and
re-checked (and whether they survive `xrx` being allowed), and which are
readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/sixth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/__main__.py)

```text
`python -m sixth`: regenerate the computed files of `evidence/sixth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/__main__.py#L20) | run_ok(run: dict[str, object]) | Every check of one exploration passes (an empty comparison does not count). |
| [reach_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/__main__.py#L50) | reach_ok(reach: dict[str, object]) | The criterion agrees with the search on a non-empty set of pairs, and with the fifth's on its results. |
| [census_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/__main__.py#L61) | census_ok(census: dict[str, object]) | The counts-only run agrees with the independent count, the cost formula, and the fifth's. |
| [shared_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/__main__.py#L72) | shared_ok(summary: dict[str, object]) | The checks that are not tied to one exploration pass. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/__main__.py#L85) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/sixth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/changes.py)

```text
Changes of the sixth seed: the fifth's four kinds, every one performed.

Given by the sixth seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  Nothing else is a change.  Adding an
    assertion raises its multiplicity by one; removing lowers it by one.
    Identifying two terms replaces both by one term in every assertion.
    Nothing is forbidden, so nothing is obstructed, answered, refused or
    built.

Cited from the fifth derivation (`fifth.changes`) and re-checked
    `Change` (the record of one change), `KINDS`, `is_change`, `changes` (the
    list of changes of a state, fewest additions first: identifications,
    removals, a term, every ordered pair as an addition — `xrx` included, as
    the fifth already listed it) and `perform` (the outcome of a change) look
    at no legality: the fifth attempted every change and refused the
    obstructed ones *after* listing them.  They survive and are imported.
    The fifth's `obstruction`, `answers`, `is_build_of`, `one_term_builds`
    and `REMOVAL_IS_REFUSAL` are not imported: the sixth seed has nothing
    they are about.

Derived (paper, `lean4/Sixth/`)
    * A result with `n` terms and `d` asserted pairs (diagonal pairs
      included) has `C(n, 2) + d + 1 + n²` changes, every one performed.
    * A change makes some `xrx` asserted, on a state asserting none, exactly
      when it adds some `xrx` or identifies two related terms (the fifth's
      obstruction characterisation, now a fact about the outcome): `n` plus
      the number of related pairs of the changes of such a state.

Chosen here (reading C5″ of the paper, restated)
    * Removing what is not asserted, and identifying a term with itself,
      change nothing and are not changes; adding what is asserted is a change.
    * An identification adds up the multiplicities of the pairs that become
      one pair; `urv`, `vru`, `uru`, `vrv` all become `uru`.
    * Fewest additions first: identifications and removals (no addition),
      then a term, then the assertions — the seed's order among equals.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [makes_some_xrx](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/changes.py#L60) | makes_some_xrx(state: MState, change: Change) | Does 'change' make some 'xrx' asserted, on a state asserting none?  This is exactly what the fifth seed called obstructed; under the sixth seed it is a property of the outcome and the change is performed. |
| [related_pairs](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/changes.py#L69) | related_pairs(state: MState) | How many unordered pairs of two terms are related ('xry' or 'yrx' asserted). |
| [attempt_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/changes.py#L75) | attempt_counts(state: MState) | How many changes 'state' has, and how many make some 'xrx' asserted on a state asserting none.  'C(n, 2) + d + 1 + n²' changes ('d' asserted pairs, diagonal included); on a state asserting no 'xrx', the 'n' additions of some 'xrx' and the identifications of related pairs make some 'xrx' asserted; on a state asserting some 'xrx' the second number is zero by definition. |

## cost

[code/sixth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py)

```text
The fewest changes that reach a result, in closed form, under the sixth seed.

Derived (paper, `lean4/Sixth/Cost.lean`)
    Let `size = terms + Σ multiplicities` and let `lost` count the destroyed
    givens: with `a ≠ b`, the given assertions (`arb`; `bra` too if given)
    whose multiplicity is zero, as the first and fifth derivations; with `a`
    and `b` one term `c`, `m0 + 1 − min(M(c,c), m0)` — the merge itself, plus
    the given assertions the merge did not carry into `crc`.  Then
    `size + 2·lost` rises by at most one per change (the identification of
    `a` with `b` no longer needs nothing asserted between them: its outcome
    asserts `crc` at least as often as the givens were present) and the
    fewest changes from what is given to any well-formed state with a term
    is

        size − size(given) + 2·lost.

    Under FREE the names may be placed at will: `lost_free` is the least of
    the names-apart closed form (`lost_apart_free`, the first derivation's:
    `m0` with nothing off-diagonal, `1` with `bra` given and no pair asserted
    both ways, `0` otherwise) and the names-one-term form at the term with
    the largest `crc` (`lost_merged_free`).  A change raises the cost by
    exactly one (names kept) exactly as `raises_by_one` says.

Cited from the fifth derivation (`fifth.cost`) and re-checked
    `lost` there is the destroyed givens with `m0 + 1` for the names one
    term: it agrees with this module's on every state asserting no `xrx` and
    on every state with the names apart (`lost_fifth`, compared in
    `sixth.evidence`), and disagrees on a state with the names one term and
    `crc` asserted.  Its cost therefore survives on those states only.
    `contains_given` (the fourth's) and `given_size` (the first's) mention
    no legality and survive.  The fourth's `has_two_way` does *not* survive:
    it takes a pair `(x, y)` with `(y, x)` asserted as asserted both ways,
    which counts `xrx` once it is allowed; it is written again for pairs of
    two terms.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [lost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L65) | lost(state: MState, bra: bool) | How many givens a state with names has destroyed. |
| [has_off_diagonal](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L77) | has_off_diagonal(state: MState) | Is some 'xry' with 'x ≠ y' asserted? |
| [has_two_way](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L82) | has_two_way(state: MState) | Are some 'xry' and 'yrx' with 'x ≠ y' both asserted? |
| [lost_apart_free](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L87) | lost_apart_free(state: MState, bra: bool) | The least 'lost' over placements of the names on two terms; 'None' with fewer than two. |
| [lost_merged_free](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L96) | lost_merged_free(state: MState, bra: bool) | The least 'lost' over placements of both names on one term. |
| [lost_free](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L104) | lost_free(state: MState, bra: bool) | The least 'lost' over all placements of the names, in closed form. |
| [merged_optimal](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L111) | merged_optimal(state: MState, bra: bool) | Does some optimal placement of the names put them on one term? |
| [cost_anchored](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L116) | cost_anchored(state: MState, bra: bool) | Fewest changes from what is given to 'state', names kept; 'None' if it is not a result. |
| [cost_free](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L123) | cost_free(state: MState, bra: bool) | Fewest changes to 'state', any rewriting allowed; 'None' if it is not a result. |
| [cost_free_by_placement](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L130) | cost_free_by_placement(state: MState, bra: bool) | 'cost_free' computed the long way: the best placement of the names. |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L141) | cost(state: MState, bra: bool) | Fewest changes to 'state' under the sameness its names imply. |
| [raises_by_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/cost.py#L148) | raises_by_one(state: MState, change: Change, bra: bool) | Does 'change' (names kept) raise the cost by exactly one?  A term always.  An assertion unless it restores a given (names apart) or is 'crc' with 'crc' asserted fewer than 'm0' times (names one term).  A removal only of a given asserted once (names apart) or of 'crc' asserted at most 'm0' times (names one term).  An identification only of 'a' with 'b', and only when 'min(S, m0) = p', where 'S' is what 'crc' will be asserted ('arb + bra + ara + brb') and 'p' the number of givens present. |

## evidence

[code/sixth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py)

```text
Writes `evidence/sixth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_sixth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest, `compare_evidence` and
    `alternative` do not depend on which changes there are.

Cited from the fifth derivation (`fifth.explore`, `fifth.reach`,
`fifth.cost`, `fifth.orbits`) and re-checked by computation
    The fifth derivation's exploration is run beside the sixth's at the same
    bound and rounds; the sixth's results asserting no `xrx` must be the
    fifth's results, at the same rounds, with the same numbers of shortest
    sequences on those with the names apart (FREE: with two or more terms)
    and more on the others (`compare_with_fifth`); the fifth's reachability
    criterion must agree with the sixth's on every pair of the fifth's
    results (`write_reach`); the fifth's destroyed givens must agree with the
    sixth's on every result asserting no `xrx` and on every result with the
    names apart (`write_run`); the fifth's counts by terms, total multiplicity
    and destroyed givens must be the `xrx`-free part of the sixth's
    (`write_counts`).  This is the computed form of rule 5 for the fifth's
    computed claims.

Everything about nothing being forbidden — the attempt records (every change
performed; whether the outcome asserts some `xrx`), the result rows, the
checks on changes, the counts with the diagonal pairs, the two-term closed
forms — is written afresh.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L88) | free_bound, anchored_bound, rounds, census_bound, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, reach_bound, reach_rounds, reach_extra, layers_upto, count_upto, count_total_upto; methods: bound, runs | The declared bounds of one evidence run.  Every exploration is bounded in terms and in rounds (the results within a bound on terms are infinite, as under the fourth and fifth seeds).  Three explorations per beginning and reading: the main one ('free_bound' / 'anchored_bound' terms, 'rounds' rounds), a deeper one with fewer terms ('deep_bound', 'deep_rounds'), and one with the given terms only and 'two_term_rounds' rounds.  'census_bound' is a larger bound for the ANCHORED runs at which only counts are recorded; '0' turns the census off.  Reachability is tested among the results of ('reach_bound', 'reach_rounds') along the changes among the results of ('reach_bound', 'reach_rounds + reach_extra'), enough rounds for every sequence the paper's proof uses. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L129) | run_tag(sameness: Sameness, bra: bool, bound: int, rounds: int) | The file-name tag of one exploration. |
| [destroyed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L134) | destroyed(state: MState, bra: bool) | The destroyed givens of a result under the sameness its names imply. |
| [destroyed_fifth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L139) | destroyed_fifth(state: MState, bra: bool) | The fifth derivation's destroyed givens of the same state (its formula, as it stood). |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L144) | attempt_record(rec: Attempt, round_: int) | One attempt as the seed asks: the change and its outcome.  'makes_some_xrx_asserted' says whether the outcome asserts some 'xrx' while the state asserts none — what the fifth seed would have obstructed; under this seed the change is performed like any other. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L170) | write_given(out: Path) | 'given.json': the alternatives for what is given, every attempt on them, what they reach. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L217) | result_rows(expl: Exploration, bra: bool, sequences: dict[MState, int], fifth: dict[MState, int]) | One row per result. |
| [added_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L285) | added_rows(expl: Exploration) | Results grouped by (terms added, assertions added), fewest additions first. |
| [frontier_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L294) | frontier_rows(expl: Exploration) | One row per frontier state, with how many of its attempts leave the bound on terms. |
| [ChangeCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L303) | checked, cost_raised_by_more_than_one, cost_rule_disagreements, names_told_apart_again, lowering, round_raised, round_kept, round_lowered, xrx_made; methods: | What 'check_changes' found on every change within the bound. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L317) | check_changes(expl: Exploration, bra: bool) | On every change within the bound: the cost rises by at most one, and more.  Checks that the outcome's cost is at most the state's plus one; with names, that the rule saying which changes raise it by exactly one agrees with the outcome; that names once one term stay one term; and counts the changes on which the earlier derivations' kept counts and properties fall, the changes whose outcome is of a lower, the same, or the next round, and the changes that make some 'xrx' asserted. |
| [names_apart_or_two_terms](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L356) | names_apart_or_two_terms(state: MState) | The results on which the fifth's shortest-sequence counts must be the sixth's. |
| [compare_with_fifth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L363) | compare_with_fifth(expl: Exploration, fifth: ExplorationFifth, sequences: dict[MState, int], fifth_sequences: dict[MState, int]) | The results asserting no 'xrx' against the fifth derivation's exploration.  Both explorations must have the same bound on terms and the same rounds. The results asserting no 'xrx', with their rounds, must be exactly the fifth's results with their rounds; the number of shortest sequences reaching each must be the fifth's on the results with the names apart (FREE: with two or more terms) and larger on every other one. |
| [two_term_round_count](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L416) | two_term_round_count(bra: bool, r: int) | Results of round 'r' with at most the given terms, names kept, in closed form.  Without 'bra': the names apart with 'arb' '1 + i' times, 'bra' 'j', 'ara' 'p', 'brb' 'q', 'i + j + p + q = r' ('C(r+3, 3)'); 'arb' missing, 'j + p + q = r − 1' ('C(r+1, 2)'); the one-term state with 'ara' 'K' times, of cost 2 for 'K = 0' and 'K' otherwise (one in every round 'r ≥ 1', two in round 2); the names one term with a second term, 'crc' 'K' times: 'K = 0', 'C(r−1, 2)'; 'K ≥ 1', 'C(r+1, 3)'.  With 'bra': both givens present, 'C(r+3, 3)'; one missing, '2·C(r+1, 2)'; both missing, 'r − 1' for 'r ≥ 2'; the one-term state with 'crc' 'K' times (cost 3, 2, then 'K − 1': none in round 0, one in round 1, two in rounds 2 and 3, one after); with a second term: 'K = 0', 'C(r−2, 2)'; 'K = 1', 'C(r−1, 2)'; 'K ≥ 2', ' |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L466) | write_run(out: Path, sameness: Sameness, bra: bool, bound: int, rounds: int, plan: Plan) | All files of one exploration ('bound' terms, 'rounds' rounds); returns its summary. |
| [write_census](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L619) | write_census(sameness: Sameness, bra: bool, bound: int, rounds: int) | Counts only, at a larger bound: results, completeness, cost formula, the fifth's.  No per-result file is written; the frontier is counted, not exported. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L651) | write_log(out: Path, sameness: Sameness, bra: bool, plan: Plan) | The full attempt log of a small exploration ('plan.log_bound' terms, 'plan.log_rounds' rounds). |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L663) | write_reach(out: Path, sameness: Sameness, bra: bool, plan: Plan) | 'reach_{tag}.csv': what each result reaches, by the names criterion and by search.  The results are those of ('reach_bound', 'reach_rounds'); the search follows the changes among the results of ('reach_bound', 'reach_rounds + reach_extra'), enough for every sequence the paper's proof of the criterion uses.  Every ordered pair is tested both ways; the file has one row per result with the counts, and the totals are in the summary, with the comparison with the fifth derivation's criterion on the fifth's results. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L773) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms and total multiplicity, by independent count.  All results (every well-formed state) under each reading, split by how the named terms stand, by the one-way property and by "nothing off-diagonal", beside the fifth derivation's counts of states asserting no 'xrx', which must be the part of these counts with every 'xrx' at multiplicity zero. |
| [check_free_cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L831) | check_free_cost(bound: int, most: int) | Compare the closed form for FREE cost with the best placement of names.  Every state with at most 'bound' terms and no multiplicity above 'most' is compared, 'xrx' multiplicities included. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/evidence.py#L853) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/sixth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py)

```text
Attempting every change of the sixth seed on every alternative, round by round.

Given by the sixth seed
    Attempt every change, fewest additions first.  Attempt 100 changes along
    each alternative, finishing earlier changes on every alternative before
    later ones.  Do not invent a change to reach 100.  If the alternatives
    exceed what can be completed, declare a finite bound, export the exact
    frontier, and prove what is complete within it.

Cited from the first, fourth and fifth derivations (`xry.explore`,
`fourth.explore`, `fifth.explore`) and re-checked
    The protocol is reading C6 of the earlier papers: round `k` attempts
    every change on every result first reached in round `k − 1`; the bound is
    on terms and on rounds together (the fourth's C8′), the frontier in two
    parts.  What does not survive: an attempt can no longer be obstructed,
    so the record of an attempt has no obstruction and no answers; instead it
    says whether the outcome asserts some `xrx` while the state does not (what
    the fifth would have obstructed).  The fifth's `count_shortest_sequences`
    (a dynamic programme over the changes that raise the round by one) is
    written again with the same fields; its exactness rule changes under FREE
    (`sequences_exact`).  The two-change cycle at every state
    (`fifth.explore.cycle`: add `xry`, remove it; or add a term, identify it
    back) mentions no legality and is imported.

Derived (paper, `lean4/Sixth/`)
    The round of a result is its cost (size difference plus twice the
    destroyed givens, with the sixth seed's destroyed givens): a result is
    first met by a shortest sequence, whose states stay within the bound on
    terms.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py#L57) | order(state: MState) | A fixed order on states, for reproducible output. |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py#L64) | state, change, outcome, beyond, xrx; methods: | One attempted change: the change, its outcome, and whether it makes some 'xrx' asserted.  'outcome' is the result (least writing) of the change within the bound; it is 'None' for an outcome beyond the bound ('beyond').  'xrx' says whether the outcome asserts some 'xrx' while the state asserts none. |
| [Exit](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py#L80) | state, change; methods: | A frontier entry: an attempt that leaves the bound on terms (always "add a term"). |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py#L88) | start, bound, rounds, depth, new_per_round, attempts_per_round, xrx_per_round, frontier, log; methods: last_new_round, awaiting | Everything recorded by 'explore'. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py#L112) | attempt(state: MState, change: Change, bound: int) | Attempt 'change' on 'state' and record what happens.  Every change is performed. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py#L121) | explore(start: MState, bound: int, rounds: int=100, keep_log: bool=False) | Explore from 'start' for 'rounds' rounds, keeping every result with at most 'bound' terms.  Round 'r' attempts every change on every result first reached in round 'r − 1'; the results first reached in round 'rounds' are kept but their changes are not attempted.  Any well-formed state with a term may start. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py#L176) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted.  Yields the result, the change, and the outcome (least writing), results in the order of their round and then the fixed order.  A result first reached in the last round has not had its changes attempted and is left out.  The outcome may be a result of an earlier round, of the same round, or of the next. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py#L195) | count_shortest_sequences(expl: Exploration) | How many shortest sequences of changes reach each explored result from what is given.  A sequence is counted change by change: two changes on one result that differ (as listed) count as two, even when their outcomes are the same result.  Only the changes that raise the round by one are followed (a shortest sequence has no other); the count is exact for the results 'sequences_exact' says (a theorem of the paper).  Every outcome within the bound must be a result of a round at most one higher (the round of a result is its cost, which rises by at most one), which is checked here. |
| [sequences_exact](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/explore.py#L216) | sequences_exact(expl: Exploration, state: MState, bra: bool) | Is the count of shortest sequences to 'state' exact within the bound on terms?  Names kept: a shortest sequence to a result with the names apart never has more terms than the result; to a result with the names one term, at most one more (built with them apart and merged last).  Without names: at most one more term exactly when some optimal placement of the names puts them on one term ('merged_optimal'). |

## follows

[code/sixth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/follows.py)

```text
Statements about a counted state, and witnesses that they do not follow (sixth seed).

Computed.  A statement *does not follow* when some result satisfies it and
some result violates it.  For each statement the exploration is searched for
the earliest result where it holds and the earliest where it fails.

Cited from the fourth and fifth derivations (`fourth.follows`,
`fifth.follows`) and re-checked
    The statements are about states, not changes, and survive as statements;
    which of them hold in every result changes again: every well-formed state
    with at least one term is now a result, so only "at least one term" can
    hold everywhere — the fifth's "no `xrx`" falls (`a b; arb ara` is a
    result).  `Verdict` and `verdict` are written again for this exploration
    with the same fields.  New statement: some `xrx` is asserted.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [some_xrx](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/follows.py#L43) | some_xrx(state: MState) | Some 'xrx' is asserted. |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/follows.py#L53) | statement, wording, in_given, holds_at, holds_round, fails_at, fails_round; methods: follows_within_bound, independent | Where a statement first holds and first fails in an exploration. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/follows.py#L75) | verdict(expl: Exploration, statement: Callable[[MState], bool]) | Earliest results (round, then fixed order) where 'statement' holds / fails. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/follows.py#L95) | verdicts(expl: Exploration) | Verdicts for every statement that makes sense for the exploration. |

## invariants

[code/sixth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/invariants.py)

```text
What a change of the sixth seed keeps, and what it no longer keeps.

Derived (paper, `lean4/Sixth/Cost.lean`, `Step.lean`)
    Along one change the cost (size plus twice the destroyed givens, with the
    sixth seed's destroyed givens) rises by at most one
    (`cost_rises_by_at_most_one`); the names, once one term, stay one term
    (`names_stay_merged`); well-formedness and at least one term are kept.

Refuted (witnesses in `sixth.evidence`)
    The fifth's "every result asserts no `xrx`" falls: a change can make some
    `xrx` asserted (`lowered` reports it as `no_xrx`).  The fourth's counts
    that never decreased — terms, every multiplicity, the total, the size,
    the fewest classes of a split — can decrease, as under the fifth.

Cited from the fourth and fifth derivations (`fourth.invariants`) and re-checked
    `fewest_classes` is a function of a state asserting no `xrx` (a term
    related to itself fits in no class) and is compared only between such
    states; `never_decreases` is a test on a pair of states; both mention no
    change and survive as functions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [cost_rises_by_at_most_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/invariants.py#L32) | cost_rises_by_at_most_one(state: MState, out: MState, bra: bool) | Is the cost of 'out' at most the cost of 'state' plus one (both being results)? |
| [names_stay_merged](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/invariants.py#L38) | names_stay_merged(state: MState, out: MState) | If 'a' and 'b' are one term in 'state', are they one term in 'out'? |
| [lowered](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/invariants.py#L43) | lowered(state: MState, out: MState) | Which of the earlier derivations' kept counts and properties 'out' has below 'state'. |

## leanreport

[code/sixth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/leanreport.py)

```text
`python -m sixth.leanreport`: build `lean4/` and record what the sixth library rests on.

Writes `evidence/sixth/lean_axioms.txt`: the outcome of `lake build` (all
six libraries), the output of `#print axioms` for every theorem the sixth
paper cites (the file `Sixth/Axioms.lean`), and a scan of all Lean sources
for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on which library is
    reported; `forbidden` scans the whole of `lean4/`.  The report is refused
    on the same grounds as the earlier derivations'.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/leanreport.py#L26) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/leanreport.py#L51) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/sixth/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/orbits.py)

```text
Counting the results of the sixth seed without listing them.

Computed.  Every well-formed counted state with at least one term is a result
(a theorem of the paper), `xrx` included, so the results with `n` terms are
counted by the orbit method with the rewriting acting on *all* `n²` ordered
pairs: the earlier derivations' cycles of off-diagonal pairs plus, for every
cycle of the rewriting of length `p`, one cycle of length `p` of diagonal
pairs (`diag_cycles`).  Each cycle contributes the fourth derivation's series
`1 / (1 − x^L)` by total multiplicity; a diagonal cycle may instead be capped
(`1 + x^L + … + x^{cL}`, every `xrx` on it asserted at most `c` times), which
gives the counts by the largest `xrx` multiplicity that the destroyed givens
depend on, and with `c = 0` the fifth derivation's counts of states asserting
no `xrx` (compared in `counts.csv`).

With names (ANCHORED): the first derivation's kinds for the names apart —
neither given asserted; `arb` only; `bra` only; both — and the names one
term split by how often `crc` is asserted at the named term (not at all,
once, twice or more), since the destroyed givens are `m0 + 1 − min(M(c,c),
m0)` (`NAMED_KINDS`, `lost_of_kind`).  Without names (FREE): the least over
placements, by the series for "some pair asserted both ways", "some `xry`
with `x ≠ y` asserted", "every `xrx` asserted fewer than `m` times"
(`counts_by_lost`).  The cost of a result being its size minus that of what
is given plus twice its destroyed givens, the number of results of each
round follows (`layer_counts`), and the results within a bound on terms and
rounds are counted by (terms, total, destroyed givens) as the completeness
certificate.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [lost_of_kind](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/orbits.py#L89) | lost_of_kind(bra: bool, kind: str) | The destroyed givens of a state whose names stand as 'kind'. |
| [diag_cycles](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/orbits.py#L94) | diag_cycles(parts: tuple[int, ...]) | Cycle lengths (with multiplicity) of the diagonal pairs '(x, x)' under a rewriting.  A cycle of the rewriting of length 'p' carries its 'p' diagonal pairs around in one cycle of length 'p'. |
| [count_free](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/orbits.py#L155) | count_free(n: int, degree: int, one_way: bool=False, cap: int \| None=None, off: bool=True) | States with 'n' terms up to any rewriting, by total multiplicity '0..degree'.  Optionally restricted to no pair asserted both ways ('one_way'), nothing off-diagonal asserted ('off=False'), every 'xrx' at most 'cap' times. |
| [count_named](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/orbits.py#L197) | count_named(n: int, degree: int, cap: int \| None=None) | States with 'n' terms and names, up to rewritings keeping the names, by kind and total.  A rewriting keeps the names only if it fixes the named terms; the pairs it fixes among 'ab', 'ba', 'aa', 'bb' (or 'cc') are then cycles of length one handled apart.  'cap' bounds every 'xrx' multiplicity ('0': the fifth derivation's states). |
| [counts_by_lost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/orbits.py#L237) | counts_by_lost(sameness: Sameness, bra: bool, n: int, degree: int, cap: int \| None=None) | Results with 'n' terms by destroyed givens, then by total multiplicity '0..degree'.  'cap' bounds every 'xrx' multiplicity; with 'cap = 0' this is the fifth derivation's count. |
| [counts_upto](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/orbits.py#L274) | counts_upto(sameness: Sameness, bra: bool, n: int, degree: int) | Results with 'n' terms by total multiplicity '0..degree' (all destroyed-given values). |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/orbits.py#L283) | layer_counts(sameness: Sameness, bra: bool, upto: int) | How many results need exactly 'k' changes, for 'k = 0..upto', with no bound.  A result needing 'k' changes has at most 'k + 2' terms and total multiplicity at most 'k + 3'. |

## reach

[code/sixth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/reach.py)

```text
Reachability between results under the sixth seed: the names decide, as under the fifth.

Derived (paper, `lean4/Sixth/Reach.lean`)
    From a well-formed state with `a ≠ b` every well-formed state with at
    least one term is reached, with its names anywhere: remove every
    assertion, identify every other term into `a` (no identification is
    barred now), move the names onto the target's named terms, add the missing
    terms, raise the multiplicities — `xrx` like any other pair.  From a state
    with `a = b` the names stay one term.  So `t` is reachable from `s`
    exactly when: the names, if one term in `s`, are one term in `t`
    (ANCHORED); always (FREE).  Reachability is mutual within these two
    classes and one-way from the first to the second.

Cited from the fifth derivation (`fifth.reach`) and re-checked
    The criterion is the fifth's statement with "legal" dropped from both
    states; its proof is re-done without legality.  `fifth.reach.reachable`
    is imported as `reachable_fifth` and compared with this module's on every
    pair of the fifth's results (`sixth.evidence`): they must agree there.
    The fifth's `reach_graph` and `reachable_by_search` filtered obstructed
    changes out; they are written again without the filter.

Computed
    `reachable` is the criterion; `reach_graph` and `reachable_in_graph`
    follow the changes among the results of an exploration, and
    `sixth.evidence` compares the two on every pair of results within a
    small bound.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/reach.py#L47) | reachable(s: MState, t: MState) | Is 't' reachable from 's' by changes of the sixth seed (both with terms)? |
| [mutual](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/reach.py#L56) | mutual(s: MState, t: MState) | Do 's' and 't' reach each other? |
| [reachable_by_search](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/reach.py#L61) | reachable_by_search(s: MState, bound: int, rounds: int) | Every result (least writing) reached from 's' within 'bound' terms and 'rounds' changes. |
| [reach_graph](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/reach.py#L81) | reach_graph(expl: Exploration) | The changes among the results of 'expl', as a graph.  Every result (the last round's included) gets every change whose outcome is a result of the exploration; outcomes outside it are dropped, so every path in the graph is a sequence of changes. |
| [reachable_in_graph](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/reach.py#L103) | reachable_in_graph(graph: dict[MState, tuple[MState, ...]], s: MState) | Every node of 'graph' reached from 's' along its edges ('s' included). |

## state

[code/sixth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/state.py)

```text
Counted states under the sixth seed: the fifth's, with `xrx` a pair like any other.

Given by the sixth seed
    Terms are written with letters.  An assertion `xry` is asserted a number
    of times, its multiplicity; adding raises it by one, removing lowers it by
    one.  `arb` is asserted with multiplicity one.  Whether `bra` is asserted
    is not given.  Identifying two terms replaces both by one term in every
    assertion.  Two results that differ only in how their terms are written
    are the same result.  Nothing forbids `xrx`.

Cited from the fourth and fifth derivations (`fourth.state`, `fifth.state`)
and re-checked
    The counted state `MState`, its sameness under both readings
    (`canonical`, `same`, `rewrite`), the support and the indicator, what is
    given, `added`, `remove`, `identify` (multiplicities of the pairs that
    become one pair add up: `urv`, `vru`, `uru`, `vrv` all become `uru`),
    `names_one_term` and the cache of least writings mention no legality;
    they survive `xrx` being allowed and are imported.  `MState.legal` is
    kept as a *property* a state may have ("no `xrx` asserted"), no longer a
    condition on results.

Defined here
    `asserts_some_xrx`, `largest_xrx` (the largest multiplicity of any `xrx`)
    and `named_xrx` (how often `crc` is asserted at the one term carrying
    both names), which the cost of a state with the names one term depends
    on.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [asserts_some_xrx](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/state.py#L77) | asserts_some_xrx(state: MState) | Is some 'xrx' asserted?  (The fifth seed's "illegal"; now a property like any other.) |
| [largest_xrx](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/state.py#L82) | largest_xrx(state: MState) | The largest multiplicity of any 'xrx' (0 when none is asserted, or without terms). |
| [named_xrx](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/sixth/state.py#L87) | named_xrx(state: MState) | How often 'crc' is asserted at the one term 'c' carrying both names.  Raises when the names are two terms or absent: the number is only meant for a state with the names one term. |
