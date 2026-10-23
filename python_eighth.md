# Python package reference: eighth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/eighth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/__init__.py)

```text
eighth: the seed of `prompt/eighth/seed_prompt.md`, two relations `r` and `s`.

The eighth seed differs from the sixth (`prompt/sixth/seed_prompt.md`) by two
passages: an assertion is written `xry` or `xsy`, `r` and `s` being the two
relations, and whether `bra` or anything written with `s` is asserted is not
given.  The state gains a second multiplicity function (`eighth.state`
`DState`), whose two parts are each a state of the sixth seed with the same
terms and names; the changes are the sixth's four kinds over both relations.
This package imports from `xry`, `fourth`, `fifth` and `sixth` only what one
relation leaves intact — applied to a part — and defines afresh what the
second relation changes.  Each module's docstring says which notions are
given by the seed, which are cited from an earlier derivation and re-checked
(and whether they survive the second relation), and which are readings
chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/eighth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/__main__.py)

```text
`python -m eighth`: regenerate the computed files of `evidence/eighth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/__main__.py#L20) | run_ok(run: dict[str, object]) | Every check of one exploration passes (an empty comparison does not count). |
| [reach_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/__main__.py#L48) | reach_ok(reach: dict[str, object]) | The criterion agrees with the search on a non-empty set of pairs; the 's' part imposes nothing. |
| [census_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/__main__.py#L58) | census_ok(census: dict[str, object]) | The counts-only run agrees with the independent count, the cost formula, and the sixth's. |
| [shared_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/__main__.py#L68) | shared_ok(summary: dict[str, object]) | The checks that are not tied to one exploration pass. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/__main__.py#L82) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/eighth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/changes.py)

```text
Changes of the eighth seed: the sixth's four kinds over two relations, every one performed.

Given by the eighth seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  Nothing else is a change.  Adding an
    assertion raises its multiplicity by one; removing lowers it by one.
    Identifying two terms replaces both by one term in every assertion — of
    either relation.  Nothing is forbidden.

Cited from the first, fourth, fifth and sixth derivations and re-checked
    `Kind` (the four kinds) mentions no relation and survives.  The sixth's
    `changes` listed one relation's pairs; the list is written again with
    both.  `fourth.changes.perform` (a term; an assertion) and the fifth's
    `remove`, `identify` act on one projection and are used through the
    parts (`eighth.state`).  The sixth's `attempt_counts` gives, on each
    part, the number of changes of that part making some `xrx` (or `xsx`)
    asserted; it survives per relation and is imported.

Derived (paper, `lean4/Eighth/`)
    * A result with `n` terms and `d_r + d_s` asserted pairs (diagonal pairs
      included) has `C(n, 2) + d_r + d_s + 1 + 2n²` changes, every one
      performed.
    * On a result asserting no `xrx`, `n` plus the related pairs in `r` of
      its changes make some `xrx` asserted (the sixth's count on the `r`
      part); likewise for `s`.

Chosen here (readings C5⁗ and C6 of the paper)
    * Removing what is not asserted, and identifying a term with itself,
      change nothing and are not changes; adding what is asserted is a change.
    * An identification adds up the multiplicities of the merged pairs in
      each relation separately.
    * Fewest additions first: identifications, removals in `r`, removals in
      `s` (no addition), then a term, then the additions in `r`, then in `s`
      — the seed's order of kinds and of relations among equals.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Change](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/changes.py#L56) | kind, rel, x, y; methods: additions, part, written | One change.  'rel' is the relation of an assertion added or removed; 'x', 'y' the terms it mentions. |
| [is_change](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/changes.py#L94) | is_change(change: Change) | Is 'change' one of the four kinds? |
| [changes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/changes.py#L99) | changes(state: DState) | Every change of the eighth seed on 'state', fewest additions first.  Identifications (each unordered pair of terms once), removals in 'r' then in 's' (each asserted pair once), a term, then every ordered pair as an addition in 'r' then in 's', asserted already or not, diagonal pairs included. |
| [attempt_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/changes.py#L117) | attempt_counts(state: DState) | How many changes 'state' has; how many make some 'xrx' asserted; how many make some 'xsx' asserted.  'C(n, 2) + d_r + d_s + 1 + 2n²' changes; on a part asserting no loop, 'n' plus its related pairs (the sixth's count on that part), else zero. |
| [perform](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/changes.py#L128) | perform(state: DState, change: Change) | The outcome of 'change'. |
| [makes_some_loop](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/changes.py#L141) | makes_some_loop(state: DState, change: Change, rel: str) | Does 'change' make some 'xrx' (or 'xsx') asserted, on a state asserting none in that relation? |

## cost

[code/eighth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/cost.py)

```text
The fewest changes that reach a result, in closed form, under the eighth seed.

Derived (paper, `lean4/Eighth/Cost.lean`)
    Let `size = terms + Σ r-multiplicities + Σ s-multiplicities` and let
    `lost` be the sixth's destroyed givens read on the `r` part (the given
    lives in `r` alone).  Then `size + 2·lost` rises by at most one per
    change — an `s` addition or removal moves the `s` total by one and the
    `r` part not at all; an identification keeps both totals and lowers the
    terms by one, and destroys at most one given (the sixth's lemma on the `r`
    part); the `r` changes are the sixth's — and the fewest changes from what
    is given to any well-formed state is

        size − size(given) + 2·lost  =  the sixth's cost of the `r` part + the `s` total.

    So the cost is additive per relation: the `r` part costs what it cost
    under the sixth seed, the `s` part costs exactly its total (as under the
    seventh seed, where nothing is given).  Under FREE the names are placed
    to make the `r` part's destroyed givens least; the `s` part has no say.

Cited from the sixth derivation (`sixth.cost`) and re-checked
    `cost`, `cost_free`, `lost`, `lost_free`, `merged_optimal` and
    `raises_by_one` are the sixth's on one multiplicity function; applied to
    the `r` part they give the `r` half of this seed's cost and rule, and
    survive there.  `given_size` (the first's) is the size of what is given
    (nothing in `s`): no change.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [destroyed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/cost.py#L43) | destroyed(state: DState, bra: bool) | The destroyed givens of a result under the sameness its names imply (read on the 'r' part). |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/cost.py#L49) | cost(state: DState, bra: bool) | Fewest changes from what is given to 'state' under the sameness its names imply; 'None' if not a result. |
| [cost_free_by_placement](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/cost.py#L55) | cost_free_by_placement(state: DState, bra: bool) | 'cost' under FREE computed the long way: the best placement of the names on the 'r' part. |
| [raises_by_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/cost.py#L61) | raises_by_one(state: DState, change: Change, bra: bool) | Does 'change' (names kept) raise the cost by exactly one?  An 's' addition always; an 's' removal never; a term always; an 'r' change or an identification exactly when the sixth's rule says so on the 'r' part. |

## evidence

[code/eighth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py)

```text
Writes `evidence/eighth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_eighth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest, `compare_evidence` and
    `alternative` do not depend on which changes there are.

Cited from the sixth derivation (`sixth.explore`, `sixth.cost`,
`sixth.orbits`, `sixth.reach`) and re-checked by computation
    The sixth derivation's exploration is run beside the eighth's at the same
    bound and rounds; the eighth's results asserting nothing with `s` must be
    the sixth's results, at the same rounds, with the same numbers of
    shortest sequences (`compare_with_sixth`); the sixth's cost of the `r`
    part plus the `s` total must be the round of every result (`write_run`);
    the sixth's count of changes making some `xrx` asserted must equal the
    eighth's per relation (`write_run`); the sixth's counts must be the
    eighth's with the `s` factor removed, and must differ from the eighth's
    counts by more than a product for two or more terms (`write_counts`).
    This is the computed form of rule 5 for the sixth's computed claims.

Everything about the second relation — the attempt records (whether the
outcome asserts some `xrx`, some `xsx`), the result rows with both totals,
the joint statements, the two-term closed forms with the `s` items, the
product count — is written afresh.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L78) | free_bound, anchored_bound, rounds, census_bound, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, reach_bound, reach_rounds, reach_extra, layers_upto, count_upto, count_total_upto; methods: bound, runs | The declared bounds of one evidence run.  Every exploration is bounded in terms and in rounds.  Three explorations per beginning and reading: the main one ('free_bound' / 'anchored_bound' terms, 'rounds' rounds), a deeper one with fewer terms ('deep_bound', 'deep_rounds'), and one with the given terms only and 'two_term_rounds' rounds.  'census_bound' is a larger bound for the ANCHORED runs at which only counts are recorded; '0' turns the census off.  Reachability is tested among the results of ('reach_bound', 'reach_rounds') along the changes among the results of ('reach_bound', 'reach_rounds + reach_extra'). |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L116) | run_tag(sameness: Sameness, bra: bool, bound: int, rounds: int) | The file-name tag of one exploration. |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L121) | attempt_record(rec: Attempt, round_: int) | One attempt as the seed asks: the change and its outcome, with the relation of an assertion. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L145) | write_given(out: Path) | 'given.json': the alternatives for what is given, every attempt on them, what they reach. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L190) | result_rows(expl: Exploration, bra: bool, sequences: dict[DState, int], sixth: dict[MState, int]) | One row per result. |
| [added_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L266) | added_rows(expl: Exploration) | Results grouped by (terms added, assertions added), fewest additions first. |
| [frontier_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L275) | frontier_rows(expl: Exploration) | One row per frontier state, with how many of its attempts leave the bound on terms. |
| [ChangeCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L284) | checked, cost_raised_by_more_than_one, cost_rule_disagreements, names_told_apart_again, lowering, round_raised, round_kept, round_lowered, xrx_made, xsx_made; methods: | What 'check_changes' found on every change within the bound. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L299) | check_changes(expl: Exploration, bra: bool) | On every change within the bound: the cost rises by at most one, and more. |
| [compare_with_sixth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L331) | compare_with_sixth(expl: Exploration, sixth: ExplorationSixth, sequences: dict[DState, int], sixth_sequences: dict[MState, int]) | The results asserting nothing with 's' against the sixth derivation's exploration.  Both explorations must have the same bound on terms and the same rounds. The results asserting nothing with 's', read as their 'r' parts, with their rounds, must be exactly the sixth's results with their rounds; the number of shortest sequences reaching each must be the sixth's (a shortest sequence to such a result never touches 's'). |
| [two_term_multinomial](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L364) | two_term_multinomial(expl: Exploration, sequences: dict[DState, int], bra: bool) | On two-term results with names apart: the shortest sequences are the arrangements of the cost-raising changes.  The sixth's four 'r' items (each given: 'M − 1' additions if asserted, one removal if not; 'bra' when not given, 'ara', 'brb': their multiplicities) and the four 's' items ('asa', 'asb', 'bsa', 'bsb': their multiplicities); the count is the multinomial coefficient. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L392) | write_run(out: Path, sameness: Sameness, bra: bool, bound: int, rounds: int, plan: Plan) | All files of one exploration ('bound' terms, 'rounds' rounds); returns its summary. |
| [write_census](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L539) | write_census(sameness: Sameness, bra: bool, bound: int, rounds: int) | Counts only, at a larger bound: results, completeness, cost formula, the sixth's. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L567) | write_log(out: Path, sameness: Sameness, bra: bool, plan: Plan) | The full attempt log of a small exploration ('plan.log_bound' terms, 'plan.log_rounds' rounds). |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L579) | write_reach(out: Path, sameness: Sameness, bra: bool, plan: Plan) | 'reach_{tag}.csv': what each result reaches, by the names criterion on the 'r' part and by search.  Every ordered pair of results of ('reach_bound', 'reach_rounds') is tested both ways along the changes among the results of ('reach_bound', 'reach_rounds + reach_extra'); the pairs whose 'r' parts are the same are counted apart (they must all reach each other: the 's' part imposes nothing). |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L670) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms and total multiplicity, by independent count.  All results under each reading, split by how the named terms stand, beside the sixth derivation's single-relation counts and their product (which the two-relation count exceeds for two or more terms: the rewriting acts on both relations at once). |
| [check_free_cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L717) | check_free_cost(bound: int, most: int) | Compare the closed form for FREE cost with the best placement of names, both relations filled. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/evidence.py#L736) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/eighth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py)

```text
Attempting every change of the eighth seed on every alternative, round by round.

Given by the eighth seed
    Attempt every change, fewest additions first.  Attempt 100 changes along
    each alternative, finishing earlier changes on every alternative before
    later ones.  Do not invent a change to reach 100.  If the alternatives
    exceed what can be completed, declare a finite bound, export the exact
    frontier, and prove what is complete within it.

Cited from the first, fourth, fifth, sixth and seventh derivations and
re-checked
    The protocol is reading C6 of the earlier papers: round `k` attempts
    every change on every result first reached in round `k − 1`; the bound is
    on terms and on rounds together, the frontier in two parts.  The record
    of an attempt says whether the outcome asserts some `xrx` while the state
    asserts none, and likewise for `xsx` (the sixth's flag, once per
    relation).  `count_shortest_sequences` is the sixth's dynamic programme
    written again with the same fields; the exactness rule is the sixth's on
    the `r` part (`sequences_exact`): an `s` addition never adds a term, so
    only the `r` part's names decide whether a shortest sequence passes
    through one more term than the result.  The two-change cycle is written
    again for two relations (`cycle`).

Derived (paper, `lean4/Eighth/`)
    The round of a result is its cost (the sixth's cost of its `r` part plus
    its `s` total): a result is first met by a shortest sequence, whose
    states stay within the bound on terms.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py#L54) | order(state: DState) | A fixed order on states, for reproducible output. |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py#L61) | state, change, outcome, beyond, xrx, xsx; methods: | One attempted change: the change, its outcome, and whether it makes some 'xrx' / 'xsx' asserted. |
| [Exit](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py#L73) | state, change; methods: | A frontier entry: an attempt that leaves the bound on terms (always "add a term"). |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py#L81) | start, bound, rounds, depth, new_per_round, attempts_per_round, xrx_per_round, xsx_per_round, frontier, log; methods: last_new_round, awaiting | Everything recorded by 'explore'. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py#L106) | attempt(state: DState, change: Change, bound: int) | Attempt 'change' on 'state' and record what happens.  Every change is performed. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py#L116) | explore(start: DState, bound: int, rounds: int=100, keep_log: bool=False) | Explore from 'start' for 'rounds' rounds, keeping every result with at most 'bound' terms. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py#L168) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py#L180) | count_shortest_sequences(expl: Exploration) | How many shortest sequences of changes reach each explored result from what is given.  Counted change by change on the least writings, following only the changes that raise the round by one; exact where 'sequences_exact' says. Every outcome within the bound must be a result of a round at most one higher, which is checked here. |
| [sequences_exact](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py#L198) | sequences_exact(expl: Exploration, state: DState, bra: bool) | Is the count of shortest sequences to 'state' exact within the bound on terms?  The sixth's rule on the 'r' part: names kept, exact unless the names are one term and the result has as many terms as the bound; without names, unless some optimal placement of the names on the 'r' part puts them on one term.  An 's' addition never adds a term. |
| [cycle](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/explore.py#L213) | cycle(state: DState) | Two changes that lead from 'state' back to itself, if there are (there always are, given a term).  With two terms 'x ≠ y': add 'xry', remove 'xry'.  With one term: add a term, identify it with the one there. |

## follows

[code/eighth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py)

```text
Statements about a two-relation state, and witnesses that they do not follow (eighth seed).

Computed.  A statement *does not follow* when some result satisfies it and
some result violates it.  For each statement the exploration is searched for
the earliest result where it holds and the earliest where it fails.

Cited from the fourth, fifth and sixth derivations (`fourth.follows`,
`fifth.follows`, `sixth.follows`) and re-checked
    The statements are about one multiplicity function; each survives as a
    statement about the `r` part and as one about the `s` part (`on_part`,
    with the wording rewritten for `s`).  New are the joint statements
    (`JOINT`): nothing in `s`; nothing in `r`; some pair asserted in both
    relations; the two relations agree everywhere; every `s` assertion has
    its `r` twin, and the converse.  `Verdict` and `verdict` are written
    again with the same fields.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [on_part](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L37) | on_part(statement: Statement, rel: str) | The earlier statement, read on the 'r' part or the 's' part. |
| [nothing_in_s](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L52) | nothing_in_s(state: DState) | Nothing is asserted with 's'. |
| [nothing_in_r](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L57) | nothing_in_r(state: DState) | Nothing is asserted with 'r'. |
| [some_pair_in_both](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L62) | some_pair_in_both(state: DState) | Some 'xry' and 'xsy' are both asserted. |
| [relations_agree](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L67) | relations_agree(state: DState) | Every 'xry' is asserted exactly as often as 'xsy'. |
| [s_within_r](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L72) | s_within_r(state: DState) | Whenever 'xsy' is asserted, 'xry' is asserted. |
| [r_within_s](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L77) | r_within_s(state: DState) | Whenever 'xry' is asserted, 'xsy' is asserted. |
| [statements](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L86) | statements(named: bool) | Every statement tested: the earlier ones on each part, then the joint ones. |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L93) | statement, wording, in_given, holds_at, holds_round, fails_at, fails_round; methods: follows_within_bound, independent | Where a statement first holds and first fails in an exploration. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L115) | verdict(expl: Exploration, statement: Statement8) | Earliest results (round, then fixed order) where 'statement' holds / fails. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/follows.py#L135) | verdicts(expl: Exploration) | Verdicts for every statement that makes sense for the exploration. |

## invariants

[code/eighth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/invariants.py)

```text
What a change of the eighth seed keeps, and what it does not keep.

Derived (paper, `lean4/Eighth/Cost.lean`, `Step.lean`)
    Along one change the cost (the sixth's on the `r` part plus the `s`
    total) rises by at most one (`cost_rises_by_at_most_one`); the names,
    once one term, stay one term (`names_stay_merged`); well-formedness and
    at least one term are kept.

Refuted (witnesses in `eighth.evidence`)
    The counts the earlier derivations kept — terms, each relation's total,
    every multiplicity, the size, the fewest classes of a split in either
    relation, "no `xrx`", "no `xsx`" — can fall along a change (`lowered`).

Cited from the fourth and fifth derivations (`fourth.invariants`) and re-checked
    `fewest_classes` is a function of one relation's part asserting no loop;
    it survives per relation.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [cost_rises_by_at_most_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/invariants.py#L29) | cost_rises_by_at_most_one(state: DState, out: DState, bra: bool) | Is the cost of 'out' at most the cost of 'state' plus one (both being results)? |
| [names_stay_merged](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/invariants.py#L35) | names_stay_merged(state: DState, out: DState) | If 'a' and 'b' are one term in 'state', are they one term in 'out'? |
| [lowered](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/invariants.py#L40) | lowered(state: DState, out: DState) | Which of the earlier derivations' kept counts and properties 'out' has below 'state'. |

## leanreport

[code/eighth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/leanreport.py)

```text
`python -m eighth.leanreport`: build `lean4/` and record what the eighth library rests on.

Writes `evidence/eighth/lean_axioms.txt`: the outcome of `lake build` (all
eight libraries), the output of `#print axioms` for every theorem the eighth
paper cites (the file `Eighth/Axioms.lean`), and a scan of all Lean sources
for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on which library is
    reported; `forbidden` scans the whole of `lean4/`.  The report is refused
    on the same grounds as the earlier derivations'.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/leanreport.py#L26) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/leanreport.py#L51) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/eighth/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/orbits.py)

```text
Counting the results of the eighth seed without listing them.

Computed.  Every well-formed two-relation state with at least one term is a
result (a theorem of the paper), so the results with `n` terms are counted by
the orbit method with the rewriting acting on all `n²` ordered pairs *twice*
— once for each relation.  A rewriting leaves a state unchanged exactly when
each relation's multiplicity is the same all along each cycle of pairs; so
every cycle of length `L` (off-diagonal or diagonal, `sixth.orbits`)
contributes the series `1 / (1 − x^L)` once for `r` and once for `s`.  The
destroyed givens depend on the `r` part alone, so the `r` factor is the
sixth's (by kind of the named terms, capped where the largest `xrx`
multiplicity matters) and the `s` factor is free (`_s_factor`).  The
results within a bound on terms and rounds are counted by (terms, total,
destroyed givens) as the completeness certificate (`counts_within`).

The number of results with `n ≥ 2` terms is *not* the product of the
single-relation counts (`product_count`): the rewriting acts on both
relations at once, so two states that are the same relation by relation up
to separate rewritings may differ up to one rewriting.  With one term the two
agree.

Cited from the fourth, sixth and seventh derivations (`fourth.orbits`,
`sixth.orbits`) and re-checked
    `series`, `partitions`, `class_size`, `pair_cycles`, `diag_cycles` and
    the sixth's helpers on one multiplicity function (`_unchanged`,
    `_with_diagonal`, `_shifted`, `_exactly`, `_at_least`, `_averaged`,
    `lost_of_kind`, the kinds) mention no second relation and survive: each
    is applied to the `r` part and multiplied by the `s` factor.  The sixth's
    `count_free` (imported as `count_free_part`) is the count of one relation
    and gives the product and the `s` factor's check.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [count_free](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/orbits.py#L93) | count_free(n: int, degree: int, one_way: bool=False, cap: int \| None=None, off: bool=True) | States with 'n' terms up to any rewriting, by total multiplicity of both relations.  The restrictions ('one_way', 'cap', 'off') apply to the 'r' part; the 's' part is free. |
| [count_named](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/orbits.py#L108) | count_named(n: int, degree: int, cap: int \| None=None) | States with 'n' terms and names, up to rewritings keeping the names, by kind and total.  The sixth's 'count_named' with every inner polynomial multiplied by the 's' factor of the rewriting; 'cap' bounds the 'xrx' multiplicities. |
| [counts_by_lost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/orbits.py#L145) | counts_by_lost(sameness: Sameness, bra: bool, n: int, degree: int, cap: int \| None=None) | Results with 'n' terms by destroyed givens, then by total multiplicity '0..degree'. |
| [counts_upto](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/orbits.py#L180) | counts_upto(sameness: Sameness, bra: bool, n: int, degree: int) | Results with 'n' terms by total multiplicity '0..degree' (all destroyed-given values). |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/orbits.py#L189) | layer_counts(sameness: Sameness, bra: bool, upto: int) | How many results need exactly 'k' changes, for 'k = 0..upto', with no bound.  A result needing 'k' changes has at most 'k + 2' terms and total multiplicity at most 'k + 3', as under the sixth seed. |
| [counts_within](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/orbits.py#L206) | counts_within(sameness: Sameness, bra: bool, bound: int, rounds: int) | The independent count by "terms/total/destroyed givens", restricted to cost within 'rounds'. |
| [product_count](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/orbits.py#L218) | product_count(n: int, degree: int) | The product of the single-relation counts, by total: what 'count_free' would be if the relations were counted apart. |
| [two_term_round_count](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/orbits.py#L246) | two_term_round_count(bra: bool, r: int) | Results of round 'r' with at most the given terms, names kept, in closed form.  The sixth's two-term kinds of round 'k' ('_two_term_r_kinds'), each with an 's' part of total 'r − k' on two terms ('C(r − k + 3, 3)' ways), summed over 'k'; plus the one-term states. |

## reach

[code/eighth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/reach.py)

```text
Reachability between results under the eighth seed: the names on the `r` part decide.

Derived (paper, `lean4/Eighth/Reach.lean`)
    From a well-formed state whose names, if one term, are one term in the
    target, the target is reached: remove every `s` assertion, follow the
    sixth's path on the `r` part (remove everything, identify every other
    term into the named one, move the names, add what the target's `r` part
    has — with nothing in `s` all along, since an identification keeps an
    empty relation empty), then add the target's `s` assertions.  Once the
    names are one term they stay one term.  So `t` is reachable from `s`
    exactly when the sixth's criterion holds for the `r` parts; the `s` parts
    impose nothing.  Under FREE every result reaches every result.

Cited from the sixth derivation (`sixth.reach`) and re-checked
    `reachable` is the sixth's criterion; applied to the `r` parts it is this
    seed's criterion, and it survives as such (the `s` part enters nowhere).
    `reach_graph` and `reachable_in_graph` are written again for this
    package's explorations.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/reach.py#L32) | reachable(s: DState, t: DState) | Is 't' reachable from 's' by changes of the eighth seed (both with terms)? |
| [mutual](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/reach.py#L37) | mutual(s: DState, t: DState) | Do 's' and 't' reach each other? |
| [reachable_by_search](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/reach.py#L42) | reachable_by_search(s: DState, bound: int, rounds: int) | Every result (least writing) reached from 's' within 'bound' terms and 'rounds' changes. |
| [reach_graph](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/reach.py#L62) | reach_graph(expl: Exploration) | The changes among the results of 'expl', as a graph (outcomes outside it dropped). |
| [reachable_in_graph](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/reach.py#L79) | reachable_in_graph(graph: dict[DState, tuple[DState, ...]], s: DState) | Every node of 'graph' reached from 's' along its edges ('s' included). |

## state

[code/eighth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py)

```text
States with two relations, and sameness (eighth seed).

Given by the eighth seed
    Terms are written with letters.  An assertion is written `xry` or `xsy`,
    where `x` and `y` are terms and `r` and `s` are the two relations; it is
    asserted a number of times, its multiplicity.  `arb` is asserted with
    multiplicity one.  Whether `bra`, or anything written with `s`, is
    asserted is not given.  Identifying two terms replaces both by one term
    in every assertion.  Two results that differ only in how their terms are
    written are the same result.  Nothing forbids `xrx` or `xsx`.

Cited from the fourth, fifth and sixth derivations (`fourth.state`,
`fifth.state`, `sixth.state`) and re-checked
    The counted state `MState` (one multiplicity function) is the model of
    each *projection* of a two-relation state: its `r` part and its `s`
    part share the terms and the names.  `canonical`'s rewritings
    (`_rewritings`), `Sameness`, the names, `identify` and `remove` on a
    projection mention one relation only and survive as the parts of the
    two-relation operations.  Everything else is defined afresh: the state
    `DState`, its sameness (a rewriting acts on both relations at once), its
    size (terms plus both totals), what is given (`arb` once in `r`, `bra`
    once or not at all, nothing in `s`), `added`.

Chosen here (readings C2″, C4, C5⁗ of the paper)
    * What is given asserts nothing with `s` (the unchosen beginnings, with
      something in `s`, are results of it with the same results).
    * Sameness under two readings, both kept: FREE and ANCHORED; either way
      the rewriting rewrites both relations.
    * An identification adds up the multiplicities of the merged pairs in
      each relation separately.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [DState](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L70) | n, r, s, names; methods: of, part, r_part, s_part, mult_of, has, total_r, total_s, m, distinct, size, most, legal_r, legal_s, simple, nothing_in_s, key, term_writing, written | 'n' terms written 0..n-1, a multiplicity for each ordered pair in 'r' and in 's', optional names.  'r[x \* n + y]' is the multiplicity of 'xry', 's[x \* n + y]' that of 'xsy'. 'names', when present, gives the terms that carry the names 'a' and 'b'. |
| [pair](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L193) | pair(r_part: MState, s_part: MState) | The two-relation state with the given parts (same terms, same names). |
| [of_r](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L200) | of_r(state: MState) | A state of the sixth seed read as a two-relation state asserting nothing with 's'. |
| [rewrite](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L205) | rewrite(state: DState, p: tuple[int, ...]) | The same state with term 't' written as 'p[t]', in both relations. |
| [canonical](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L215) | canonical(state: DState) | The least writing of 'state'; equal exactly for same states.  With 'names' the rewriting carries the names along (ANCHORED) and the names come first in the comparison; without names every rewriting counts (FREE).  The rewriting acts on both relations at once: the 'r' multiplicities are compared first, then the 's' ones. |
| [same](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L247) | same(s: DState, t: DState) | Do 's' and 't' differ only in how their terms are written? |
| [forget_canonical_forms](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L254) | forget_canonical_forms() | Empty the cache of least writings; returns how many it held. |
| [given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L261) | given(bra: bool, sameness: Sameness) | What is given: 'a', 'b'; 'arb' once; 'bra' once or not at all; nothing with 's'. |
| [added](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L271) | added(state: DState) | How many terms and assertions (both relations, with multiplicity) 'state' adds to what is given. |
| [remove](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L276) | remove(state: DState, rel: str, x: int, y: int) | The state with the multiplicity of 'xry' (or 'xsy') lowered by one. |
| [identify](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L285) | identify(state: DState, x: int, y: int) | The state with the terms 'x &lt; y' replaced by one term (written 'x') in every assertion of both relations. |
| [names_one_term](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/eighth/state.py#L290) | names_one_term(state: DState) | Are the names 'a' and 'b' carried by one term?  (False without names.) |
