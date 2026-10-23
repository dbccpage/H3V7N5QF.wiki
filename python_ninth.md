# Python package reference: ninth

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/ninth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/__init__.py)

```text
ninth: the seed of `prompt/ninth/seed_prompt.md`, two relations and nothing given.

The ninth seed is the eighth (`prompt/eighth/seed_prompt.md`: counted
assertions, four kinds of change, nothing forbidden, a second relation `s`
beside `r`) with the seventh's beginning (`prompt/seventh/seed_prompt.md`:
nothing is given — no terms, nothing asserted).  There is no `a`, no `b`, no
`arb`; the state is the eighth's two-relation state with its names left out
(`eighth.state.DState` with `names = None`), the beginning is the empty
state, and there is one reading of sameness (any rewriting, acting on both
relations at once).  This package imports from `xry`, `fourth`, `fifth`,
`sixth`, `seventh` and `eighth` only what the empty beginning and the second
relation leave intact, and defines afresh what they change together.  Each
module's docstring says which notions are given by the seed, which are cited
from an earlier derivation and re-checked (and whether they survive with
nothing given and two relations), and which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/ninth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/__main__.py)

```text
`python -m ninth`: regenerate the computed files of `evidence/ninth/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one exploration passes (an empty comparison does not count). |
| [reach_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/__main__.py#L53) | reach_ok(reach: dict[str, object]) | The criterion agrees with the search and with the earlier criteria on a non-empty set of pairs. |
| [census_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/__main__.py#L66) | census_ok(census: dict[str, object]) | The counts-only run agrees with the independent count, the cost formula, the seventh's and the eighth's. |
| [shared_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/__main__.py#L80) | shared_ok(summary: dict[str, object]) | The checks that are not tied to one exploration pass. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/__main__.py#L95) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/ninth/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/changes.py)

```text
Changes of the ninth seed: the eighth's four kinds over two relations, from a state that may be empty.

Given by the ninth seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  Nothing else is a change.  Adding an
    assertion raises its multiplicity by one; removing lowers it by one.
    Identifying two terms replaces both by one term in every assertion — of
    either relation.  Nothing is forbidden.

Cited from the eighth derivation (`eighth.changes`) and re-checked
    `Change` (the record of one change, with the relation of an assertion),
    `KINDS`, `is_change`, `changes` (identifications, removals in `r` then
    in `s`, a term, every ordered pair as an addition in `r` then in `s` —
    fewest additions first), `perform` and `makes_some_loop` mention no name
    and no given: they survive and are imported.  On the empty state `changes`
    lists "add a term" alone, which is the seed's own remark that the first
    change can only add a term.  The eighth's `attempt_counts` (the total,
    and per relation how many changes make some loop asserted) survives and
    is extended with the number of additions.

Cited from the seventh derivation (`seventh.changes`) and re-checked
    `is_addition`, `first_changes` and the count of additions are written
    again for two relations: `1 + 2n²` additions instead of `1 + n²`.

Derived (paper §4 D3, computed; a term stays: `lean4/Ninth/Step.lean`)
    * A result with `n` terms and `d_r + d_s` asserted pairs (diagonal pairs
      included) has `C(n, 2) + d_r + d_s + 1 + 2n²` changes, `1 + 2n²` of
      them additions; the empty state has one change, adding a term.  The
      count is the list in this module, not a Lean theorem (`Step9.proj` is
      not a count).
    * A change on a state with a term leaves a state with a term.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [is_addition](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/changes.py#L63) | is_addition(change: Change) | Does 'change' add a term or an assertion (of either relation)? |
| [first_changes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/changes.py#L68) | first_changes() | The changes of the empty state: adding a term, and nothing else. |
| [attempt_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/changes.py#L73) | attempt_counts(state: DState) | How many changes 'state' has; how many are additions; how many make some 'xrx', some 'xsx' asserted.  'C(n, 2) + d_r + d_s + 1 + 2n²' changes ('d_r', 'd_s' asserted pairs, diagonal included), '1 + 2n²' of them additions; on a part asserting no loop, 'n' plus its related pairs make some loop asserted in that relation (the eighth's count on each part).  The empty state has one change, an addition. |

## cost

[code/ninth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/cost.py)

```text
The fewest changes that reach a result, in closed form, under the ninth seed.

Derived (paper, `lean4/Ninth/Cost.lean`)
    Let `size = terms + Σ r-multiplicities + Σ s-multiplicities`.  Every
    change moves the size by exactly one: up for the additions, down for a
    removal or an identification (the eighth's `Step8.size_step`, re-checked
    through the naming map on states with a term; on the empty state the
    only change adds a term).  The empty state has size 0, so a result of
    size `k` needs at least `k` changes; and `k` additions — the terms, then
    the `r` assertions, then the `s` assertions — reach it.  So the fewest
    changes from what is given to any well-formed state is

        its size,

    the seventh's collapse, with both totals counted.  **The eighth's
    additivity survives in the seventh's shape and no other:**

        size  =  cost₇(r part) + Σ s  =  cost₇(s part) + Σ r,

    where `cost₇` is the seventh's cost of a one-relation state (its size);
    but the sum of the two parts' costs is `size + terms`, since each part
    counts the terms the two relations share.  The cost is a sum of the two
    relations' totals and *one* count of terms, not a sum of two
    per-relation costs (`part_costs`).  Every shortest sequence is additions
    only (`raises_by_one`: a change raises the cost by exactly one exactly
    when it is an addition, of either relation).  The cost is the same in
    every writing.

Cited from the seventh and eighth derivations (`seventh.cost`, `eighth.cost`)
and re-checked
    The seventh's `cost` (the size of a one-relation state) is imported as
    `cost_part` and applied to a part; it survives as the cost of each part.
    The eighth's `cost` under any rewriting (the sixth's cost of the `r` part
    measured from `arb` plus the `s` total) is imported as `cost_eighth` for
    the comparison only: it does *not* survive as the cost of this seed
    (the one-term state costs 2 there, 1 here; `ara` once costs 1 there, 2
    here; `asa` once costs 3 there, 2 here).  What survives of the eighth's
    and fourth's "size difference on states containing what is given" is
    the case `size(given) = 0`: the size itself.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/cost.py#L56) | cost(state: DState) | Fewest changes from what is given (the empty state) to 'state': its size. |
| [part_costs](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/cost.py#L63) | part_costs(state: DState) | The seventh's cost of the 'r' part and of the 's' part (each its size: the terms counted in both). |
| [cost_eighth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/cost.py#L68) | cost_eighth(state: DState, bra: bool) | The eighth seed's fewest changes to a state with a term (any rewriting), cited for the comparison.  The sixth's cost of the 'r' part measured from 'arb' (with or without 'bra') plus the 's' total; it has no value on the empty state, which the eighth seed never reaches. |
| [raises_by_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/cost.py#L81) | raises_by_one(state: DState, change: Change) | Does 'change' raise the cost by exactly one?  Exactly when it is an addition, of either relation.  A removal or an identification lowers the size by one; 'state' is only there to keep the shape of the earlier derivations' rule. |

## evidence

[code/ninth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py)

```text
Writes `evidence/ninth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/generate_ninth.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Cited from the first derivation (`xry.evidence`) and re-checked
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on which changes there are, on what is given, or on how many
    relations there are.

Cited from the seventh derivation (`seventh.explore`, `seventh.state`,
`seventh.orbits`, `seventh.reach`, `seventh.cost`) and re-checked by
computation
    The seventh derivation's exploration is run beside the ninth's at the
    same bound on terms and the same rounds: the ninth's results asserting
    nothing with `s`, read as their `r` parts, with their rounds and their
    shortest-sequence counts, must be exactly the seventh's; and so must the
    results asserting nothing with `r`, read as their `s` parts (the exchange
    of the relations); every result's exchange must be a result at the same
    round with the same count (`compare_with_seventh`); the seventh's cost of
    the `r` part plus the `s` total must be the round of every result and the
    sum of the two parts' costs must exceed it by the terms (`write_run`);
    the seventh's criterion on either part must agree with the ninth's on
    every pair (`write_reach`); the seventh's single-relation counts must be
    the counts of results asserting nothing with `s` (`write_counts`).

Cited from the eighth derivation (`eighth.explore`, `eighth.state`,
`eighth.cost`, `eighth.changes`, `eighth.orbits`, `eighth.reach`) and
re-checked by computation
    The eighth derivation's exploration is run beside the ninth's at the same
    bound on terms with `EIGHTH_ROUNDS_FEWER` rounds fewer, from each of its
    two beginnings and under each of its two readings: under any rewriting,
    the ninth's results with a term whose eighth-seed cost is within the
    eighth's rounds must be exactly the eighth's results, each at the round
    its eighth-seed cost formula gives; with the names kept, the eighth's
    results with the names forgotten must be results of the ninth, and every
    result of the ninth with a term and small enough size must be among them
    (`compare_with_eighth`); the eighth's criterion must agree with the
    ninth's on every pair of results with a term (`write_reach`); the
    eighth's count of changes making some `xrx` or `xsx` asserted must equal
    the ninth's (`write_run`); the eighth's counts by destroyed givens must
    add up to the ninth's counts, and the ninth's counts must exceed the
    product of the seventh's for two or more terms and equal it for fewer
    (`write_counts`).  This is the computed form of rule 5 for the seventh's
    and eighth's computed claims.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L138) | bound, rounds, census_bound, census_rounds, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, reach_bound, reach_rounds, reach_extra, layers_upto, count_upto, count_total_upto; methods: runs | The declared bounds of one evidence run.  Every exploration is bounded in terms and in rounds (the results within a bound on terms are infinite, as under the fourth to eighth seeds).  One beginning and one reading, so three explorations in all: the main one ('bound' terms, 'rounds' rounds), a deeper one with fewer terms ('deep_bound', 'deep_rounds'), and one with two terms and 'two_term_rounds' rounds.  'census_bound', 'census_rounds' give a larger run at which only counts are recorded; 'census_bound = 0' turns it off. Reachability is tested among the results of ('reach_bound', 'reach_rounds') along the changes among the results of ('reach_bound', 'reach_rounds + reach_extra').  The seventh derivation's exploration runs beside each run at the same bound and rounds; the eighth derivation's |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L182) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L187) | attempt_record(rec: Attempt, round_: int) | One attempt as the seed asks: the change and its outcome, with the relation of an assertion.  'makes_some_xrx_asserted' and 'makes_some_xsx_asserted' say whether the outcome asserts some loop in that relation while the state asserts none (a property of the outcome, as under the sixth to eighth seeds). |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L216) | write_given(out: Path) | 'given.json': the empty beginning, its one change, what it reaches, the eighth's beginnings seen from here. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L262) | result_rows(expl: Exploration, sequences: dict[DState, int], seventh_sequences: dict[MState, int]) | One row per result. |
| [added_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L357) | added_rows(expl: Exploration) | Results grouped by (terms added, assertions added), fewest additions first. |
| [frontier_rows](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L366) | frontier_rows(expl: Exploration) | One row per frontier state, with how many of its attempts leave the bound on terms. |
| [ChangeCheck](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L375) | checked, cost_raised_by_more_than_one, size_not_moved_by_one, cost_rule_disagreements, term_lost, lowering, round_raised, round_kept, round_lowered, xrx_made, xsx_made; methods: | What 'check_changes' found on every change within the bound. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L391) | check_changes(expl: Exploration) | On every change within the bound: the cost rises by at most one, and more.  Checks that the outcome's cost is at most the state's plus one; that the size moves by exactly one; that the rule saying which changes raise the cost by exactly one (the additions, of either relation) agrees with the outcome; that a state with a term leaves a state with a term; and counts the changes on which the earlier derivations' kept counts and properties fall, the changes whose outcome is of a lower, the same, or the next round, and the changes that make some 'xrx' or some 'xsx' asserted. |
| [one_term_binomial](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L447) | one_term_binomial(expl: Exploration, sequences: dict[DState, int]) | Every result with one term, 'ara' 'p' times and 'asa' 'q' times, is reached by 'C(p + q, p)' shortest sequences. |
| [compare_with_seventh](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L452) | compare_with_seventh(expl: Exploration, sequences: dict[DState, int]) | The ninth's results asserting nothing with one relation against the seventh derivation's exploration.  The seventh's exploration runs at the ninth's bound and rounds.  The ninth's results asserting nothing with 's', read as their 'r' parts, with their rounds, must be exactly the seventh's results with their rounds, and the numbers of shortest sequences must agree (a shortest sequence to such a result never touches 's'); by the exchange of the relations, the same must hold of the results asserting nothing with 'r' read as their 's' parts.  Every result's exchange must be a result at the same round with the same number of shortest sequences. |
| [seventh_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L491) | seventh_ok(block: dict[str, object]) | Every comparison with the seventh derivation passes. |
| [compare_with_eighth](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L503) | compare_with_eighth(expl: Exploration, bra: bool) | The ninth's results with a term against the eighth derivation's exploration.  The eighth's explorations (from 'arb' alone or with 'bra', under any rewriting and with the names kept) are run at the ninth's bound on terms with 'EIGHTH_ROUNDS_FEWER' rounds fewer, so every eighth result lies within the ninth's rounds.  Under any rewriting: the ninth's results with a term whose eighth-seed cost is within the eighth's rounds must be exactly the eighth's results, each at the round its eighth-seed cost gives.  With the names kept: the eighth's results with their names forgotten must all be results of the ninth, and every result of the ninth with a term and size at most the eighth's rounds minus the largest destroyed givens (one without 'bra', two with) must be among them. |
| [eighth_ok](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L543) | eighth_ok(block: dict[str, object]) | Every comparison with the eighth derivation passes. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L562) | write_run(out: Path, bound: int, rounds: int, plan: Plan) | All files of one exploration ('bound' terms, 'rounds' rounds); returns its summary. |
| [write_census](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L730) | write_census(bound: int, rounds: int) | Counts only, at a larger bound: results, completeness, cost formula, the seventh's and the eighth's.  No per-result file is written; the frontier is counted, not exported. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L763) | write_log(out: Path, plan: Plan) | The full attempt log of a small exploration ('plan.log_bound' terms, 'plan.log_rounds' rounds). |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L775) | write_reach(out: Path, plan: Plan) | 'reach_{tag}.csv': what each result reaches, by the has-a-term criterion and by search.  The results are those of ('reach_bound', 'reach_rounds'); the search follows the changes among the results of ('reach_bound', 'reach_rounds + reach_extra'), enough for every sequence the paper's proof of the criterion uses.  Every ordered pair is tested both ways; the file has one row per result with the counts, and the totals are in the summary, with the comparison with the seventh derivation's criterion on each part (every pair) and with the eighth derivation's criterion on the pairs of results with a term. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L886) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms and total multiplicity, by independent count.  All results (every well-formed two-relation state, the empty one included) up to rewriting, beside the seventh derivation's single-relation counts (the results asserting nothing with 's'), their product (which the two-relation count equals for at most one term and exceeds from two terms on: the rewriting acts on both relations at once), the results whose two relations agree everywhere, and, with two terms, the closed form.  The eighth derivation's counts by destroyed givens (either beginning, any rewriting) must add up to these counts for every 'n ≥ 1'. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/evidence.py#L945) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/ninth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py)

```text
Attempting every change of the ninth seed from the empty state, round by round.

Given by the ninth seed
    Attempt every change, fewest additions first.  Attempt 100 changes along
    each alternative, finishing earlier changes on every alternative before
    later ones.  Do not invent a change to reach 100.  If the alternatives
    exceed what can be completed, declare a finite bound, export the exact
    frontier, and prove what is complete within it.

Cited from the seventh and eighth derivations (`seventh.explore`,
`eighth.explore`) and re-checked
    The protocol is reading C6 of the earlier papers: round `k` attempts
    every change on every result first reached in round `k − 1`; the bound is
    on terms and on rounds together, the frontier in two parts.  The record
    of an attempt says whether the outcome asserts some `xrx` while the state
    asserts none, and likewise for `xsx` (the eighth's two flags).  What does
    not survive: the eighth's `explore` required a start with a term; here
    the start is the empty state, so `explore` is written again with the
    start allowed to be empty (and required to carry no names), as the
    seventh's was for one relation.  `count_shortest_sequences` is written
    again with the same fields; its exactness rule is the seventh's,
    unconditional (`sequences_exact`): a shortest sequence is additions only,
    so it never has more terms than its target — the eighth's names clause
    has no object.  The two-change cycle (`eighth.explore.cycle`) mentions no
    name and is imported; it returns `None` on the empty state, which has no
    cycle.

Derived (paper, `lean4/Ninth/Cost.lean`)
    The round of a result is its size: a result is first met by a shortest
    sequence, which is additions only and stays within the bound on terms.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py#L57) | order(state: DState) | A fixed order on states, for reproducible output. |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py#L63) | state, change, outcome, beyond, xrx, xsx; methods: | One attempted change: the change, its outcome, and whether it makes some 'xrx' / 'xsx' asserted.  'outcome' is the result (least writing) of the change within the bound; it is 'None' for an outcome beyond the bound ('beyond').  'xrx' says whether the outcome asserts some 'xrx' while the state asserts none, and 'xsx' likewise for the second relation. |
| [Exit](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py#L81) | state, change; methods: | A frontier entry: an attempt that leaves the bound on terms (always "add a term"). |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py#L89) | start, bound, rounds, depth, new_per_round, attempts_per_round, xrx_per_round, xsx_per_round, frontier, log; methods: last_new_round, awaiting | Everything recorded by 'explore'. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py#L114) | attempt(state: DState, change: Change, bound: int) | Attempt 'change' on 'state' and record what happens.  Every change is performed. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py#L124) | explore(start: DState, bound: int, rounds: int=100, keep_log: bool=False) | Explore from 'start' for 'rounds' rounds, keeping every result with at most 'bound' terms.  Round 'r' attempts every change on every result first reached in round 'r − 1'; the results first reached in round 'rounds' are kept but their changes are not attempted.  Any well-formed state without names may start, the empty state included. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py#L185) | performed(expl: Exploration) | Every change within the bound on every result whose changes were attempted.  Yields the result, the change, and the outcome (least writing), results in the order of their round and then the fixed order.  A result first reached in the last round has not had its changes attempted and is left out.  The outcome may be a result of an earlier round, of the same round, or of the next. |
| [count_shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py#L204) | count_shortest_sequences(expl: Exploration) | How many shortest sequences of changes reach each explored result from the start.  A sequence is counted change by change: two changes on one result that differ (as listed) count as two, even when their outcomes are the same result.  Only the changes that raise the round by one are followed (a shortest sequence has no other); the count is exact for every result within the bound ('sequences_exact', a theorem of the paper).  Every outcome within the bound must be a result of a round at most one higher (the round of a result is its size, which rises by at most one), which is checked here; and every change that raises the round must be an addition, which is checked here too. |
| [sequences_exact](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/explore.py#L229) | sequences_exact(expl: Exploration, state: DState) | Is the count of shortest sequences to 'state' exact within the bound on terms?  Always, for a result within the bound: a shortest sequence is additions only, so no state along it has more terms than the result. |

## follows

[code/ninth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/follows.py)

```text
Statements about a two-relation state, and witnesses that they do not follow (ninth seed).

Computed.  A statement *does not follow* when some result satisfies it and
some result violates it.  For each statement the exploration is searched for
the earliest result where it holds and the earliest where it fails.

Cited from the fourth to eighth derivations (`fourth.follows`,
`fifth.follows`, `sixth.follows`, `seventh.follows`, `eighth.follows`) and
re-checked
    The statements that mention no name (`UNNAMED`, `COUNTED`,
    `EXTRA_UNNAMED`, `EXTRA_SIXTH`) are about one-relation states; each
    survives as a statement about the `r` part and as one about the `s` part
    (the eighth's `on_part`, with the wording rewritten for `s`).  The
    eighth's joint statements (`JOINT`: nothing in `s`; nothing in `r`; some
    pair asserted in both relations; the two relations agree everywhere;
    every `s` assertion has its `r` twin, and the converse) mention no name
    and survive.  The named ones (`arb` asserted, `a`, `b` two terms, the
    names one term) have no object and are not imported.  Which statements
    hold in every result changes once more: every well-formed state is a
    result, the empty one included, so the eighth's "at least one term" (on
    either part) fails at round 0 and *no* tested statement holds in every
    result.  `Verdict` and `verdict` are written again for this exploration
    with the same fields.  New statements: nothing at all (no terms and
    nothing asserted, true of what is given alone, the seventh's); the state
    unchanged by exchanging the two relations (`unchanged_by_exchange`, a
    symmetry the eighth seed did not have).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [nothing_at_all](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/follows.py#L56) | nothing_at_all(state: DState) | There are no terms and nothing is asserted. |
| [unchanged_by_exchange](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/follows.py#L61) | unchanged_by_exchange(state: DState) | Exchanging the two relations gives the same result (up to rewriting the terms). |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/follows.py#L79) | statement, wording, in_given, holds_at, holds_round, fails_at, fails_round; methods: follows_within_bound, independent | Where a statement first holds and first fails in an exploration. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/follows.py#L101) | verdict(expl: Exploration, statement: Statement8) | Earliest results (round, then fixed order) where 'statement' holds / fails. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/follows.py#L121) | verdicts(expl: Exploration) | Verdicts for every statement tested. |

## invariants

[code/ninth/invariants.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/invariants.py)

```text
What a change of the ninth seed keeps, and what it does not keep.

Derived (paper, `lean4/Ninth/Step.lean`, `Cost.lean`)
    Along one change the size (terms plus both totals) moves by exactly one
    (`size_moves_by_one`), so the cost rises by at most one; a state with a
    term leaves a state with a term (`term_stays`: the one irreversible
    change is leaving the empty state); well-formedness is kept.

Refuted (witnesses in `ninth.evidence`)
    Every count the earlier derivations kept — terms, each relation's total,
    every multiplicity, the size, the fewest classes of a split in either
    relation, "no `xrx`", "no `xsx`" — can fall along a change, as under the
    fifth to eighth seeds (`lowered`).  The eighth's "the names once one term
    stay one term" has no object.

Cited from the eighth derivation (`eighth.invariants`) and re-checked
    `lowered` (which of the kept counts and properties an outcome has below
    its state, per relation) and `fewest_classes` (a function of a part
    asserting no loop; 0 on the empty state) mention no name and no given
    and survive; they are imported.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [size_moves_by_one](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/invariants.py#L32) | size_moves_by_one(state: DState, out: DState) | Is the size of 'out' exactly one above or one below the size of 'state'? |
| [term_stays](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/invariants.py#L37) | term_stays(state: DState, out: DState) | If 'state' has a term, does 'out' have one? |

## leanreport

[code/ninth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/leanreport.py)

```text
`python -m ninth.leanreport`: build `lean4/` and record what the ninth library rests on.

Writes `evidence/ninth/lean_axioms.txt`: the outcome of `lake build` (all
nine libraries), the output of `#print axioms` for every theorem the ninth
paper cites (the file `Ninth/Axioms.lean`), and a scan of all Lean sources
for `sorry`, `admit`, and declared axioms.

Cited from the first derivation (`xry.leanreport`) and re-checked
    `run`, `forbidden` and `nonstandard` do not depend on which library is
    reported; `forbidden` scans the whole of `lean4/`.  The report is refused
    on the same grounds as the earlier derivations'.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/leanreport.py#L26) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/leanreport.py#L51) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/ninth/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py)

```text
Counting the results of the ninth seed without listing them.

Computed.  Every well-formed two-relation state is a result, the empty one
included (a theorem of the paper), so the results with `n` terms are all the
two-relation states with `n` terms up to any rewriting, by total multiplicity
of both relations: the eighth derivation's `count_free` (the orbit method
with the rewriting acting on all `n²` ordered pairs twice, every cycle
contributing the series `1 / (1 − x^L)` once for `r` and once for `s`), which
mentions no name and no given and is imported.  With `n = 0` it gives the
empty state alone.  The cost of a result being its size, the number of
results of each round follows (`layer_counts`), and the results within a
bound on terms and rounds are counted by (terms, total) as the completeness
certificate (`counts_within`).

**The count is not a product** (the eighth's D10, surviving verbatim: the
eighth's count under any rewriting *is* this seed's count).  For `n ≥ 2` the
number of results with `n` terms exceeds the product of the seventh's
single-relation counts (`product_count`), since one rewriting must fix both
relations at once; for `n ≤ 1` the two agree.

Derived (paper)
    * With two terms the eight multiplicities (four in `r`, four in `s`)
      summing to `t`, up to the swap of the two terms, number
      `(C(t+7, 7) + [t even]·C(t/2 + 3, 3)) / 2` (`two_term_count`): the
      compositions of `t` into eight parts, plus the ones the swap fixes
      (`ara = brb`, `arb = bra`, and the same in `s`, so `t` even), halved.
      The one-term states of total `t` number `t + 1` (`one_term_count`).  So
      the results of round `r` with at most two terms are
      `[r = 0] + [r ≥ 1]·r + [r ≥ 2]·two_term_count(r − 2)`
      (`two_term_round_count`): 1, 1, 3, 7, 23, 64, 175, 402, 866, …
    * The results whose two relations agree everywhere (`r = s`) with `n`
      terms and total `t` number the seventh's count with `n` terms and
      total `t / 2` for even `t`, none for odd `t` (`agreeing_count`): a
      rewriting fixes `(r, r)` exactly when it fixes `r`.
    * A one-term result asserting `ara` `p` times and `asa` `q` times is
      reached by `C(p + q, p)` shortest sequences (`one_term_sequences`): the
      term, then the `p + q` assertions in any order — where the seventh had
      exactly one.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [count_results](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py#L70) | count_results(n: int, degree: int) | Results with 'n' terms by total multiplicity '0..degree' (both relations), up to rewriting. |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py#L77) | layer_counts(upto: int) | How many results need exactly 'k' changes, for 'k = 0..upto', with no bound on terms.  A result of round 'k' has size 'k': at most 'k' terms and total multiplicity at most 'k'. |
| [counts_within](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py#L91) | counts_within(bound: int, rounds: int) | The results within 'bound' terms and 'rounds' rounds, by "terms/total" (non-zero counts only). |
| [one_term_count](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py#L101) | one_term_count(t: int) | Results with exactly one term and total multiplicity 't': 'ara' 'p' times, 'asa' 't − p' times. |
| [two_term_count](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py#L108) | two_term_count(t: int) | Results with exactly two terms and total multiplicity 't' (both relations), in closed form. |
| [two_term_round_count](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py#L116) | two_term_round_count(r: int) | Results of round 'r' with at most two terms, in closed form. |
| [agreeing_count](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py#L123) | agreeing_count(n: int, t: int) | Results with 'n' terms and total 't' whose two relations agree everywhere: the seventh's count at 't / 2'. |
| [agreeing_within](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py#L132) | agreeing_within(bound: int, rounds: int) | How many results within 'bound' terms and 'rounds' rounds have their two relations agreeing everywhere. |
| [one_term_sequences](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/orbits.py#L137) | one_term_sequences(p: int, q: int) | Shortest sequences reaching the one-term result asserting 'ara' 'p' times and 'asa' 'q' times. |

## reach

[code/ninth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/reach.py)

```text
Reachability between results under the ninth seed: a term decides, whatever either relation says.

Derived (paper, `lean4/Ninth/Reach.lean`)
    From a well-formed state with a term every well-formed state with a term
    is reached: the eighth's path (clear `s`, the sixth's path on the `r`
    part, add the target's `s` assertions), re-checked through the naming
    map — put both names on a term of the start and on a term of the
    target, and the eighth's criterion (`reach8_of_names`) applies with
    nothing to check.  From the empty state every well-formed state is
    reached by additions.  Every change on a state with a term leaves a
    state with a term, so no state with a term reaches the empty state.  So
    `t` is reachable from `s` exactly when `t` has a term or `s` is empty:
    mutual among the states with a term, one-way out of the empty state.
    The eighth's "the `s` part imposes nothing" survives, and so does its
    mirror: the `r` part imposes nothing either, there being no names left
    for it to impose through; the criterion reads the terms the two relations
    share.

Cited from the seventh and eighth derivations (`seventh.reach`,
`eighth.reach`) and re-checked
    The seventh's criterion on a one-relation state ("has a term, or the
    start is empty") applied to either part is this seed's criterion, since
    the parts share their terms; it is imported as `reachable_part` and
    compared on both parts in `ninth.evidence`.  The eighth's criterion
    without names says "always" for two states with a term; it survives
    there and is imported as `reachable_eighth` for the comparison on every
    pair of results with a term.  Neither has a clause for the empty state
    that the other seed reaches — the seventh's does, the eighth's does not.
    `reach_graph` and `reachable_in_graph` are written again for this
    package's explorations (the same changes, the same least writings).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/reach.py#L60) | reachable(s: DState, t: DState) | Is 't' reachable from 's' by changes of the ninth seed (both well formed, no names)? |
| [reachable_on_part](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/reach.py#L67) | reachable_on_part(s: DState, t: DState, rel: str) | The seventh's criterion read on the 'r' parts or the 's' parts (they share the terms). |
| [mutual](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/reach.py#L72) | mutual(s: DState, t: DState) | Do 's' and 't' reach each other? |
| [reachable_by_search](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/reach.py#L77) | reachable_by_search(s: DState, bound: int, rounds: int) | Every result (least writing) reached from 's' within 'bound' terms and 'rounds' changes. |
| [reach_graph](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/reach.py#L97) | reach_graph(expl: Exploration) | The changes among the results of 'expl', as a graph.  Every result (the last round's included) gets every change whose outcome is a result of the exploration; outcomes outside it are dropped, so every path in the graph is a sequence of changes. |
| [reachable_in_graph](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/reach.py#L119) | reachable_in_graph(graph: dict[DState, tuple[DState, ...]], s: DState) | Every node of 'graph' reached from 's' along its edges ('s' included). |

## state

[code/ninth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py)

```text
Two-relation states without names, and the empty beginning (ninth seed).

Given by the ninth seed
    Terms are written with letters.  An assertion is written `xry` or `xsy`,
    where `x` and `y` are terms and `r` and `s` are the two relations; it is
    asserted a number of times, its multiplicity; adding raises it by one,
    removing lowers it by one.  Nothing is given: to begin with there are no
    terms and nothing is asserted.  Identifying two terms replaces both by
    one term in every assertion.  Two results that differ only in how their
    terms are written are the same result.

Cited from the eighth derivation (`eighth.state`) and re-checked
    The two-relation state `DState` carries its names optionally; with
    `names = None` it is a state of this seed, and `canonical`, `same`,
    `rewrite` (sameness under any rewriting, acting on both relations at
    once), `pair`, `of_r`, `remove`, `identify` and the cache of least
    writings mention no given and no name: they survive and are imported.  A
    state with no terms (`DState(0, (), ())`) was always representable and
    is now the beginning.  Not imported: `given`, `GIVEN_TERMS`,
    `GIVEN_ASSERTIONS`, `added`, `names_one_term` — every one is about the
    given or the names, which the seed does not have.

Cited from the seventh derivation (`seventh.state`) and re-checked
    `empty`, `has_term`, `added`, `written`, `forget_names` and `name_terms`
    are written again for two relations with the same meaning; the seventh's
    act on one multiplicity function and are used on a part.

Derived (paper, `lean4/Ninth/State.lean`)
    With no names, the rewritings "keeping the names" are all rewritings, so
    the two readings of sameness coincide (the seventh's collapse), and the
    one rewriting still acts on both relations at once (the eighth's C4).

Defined here
    `empty` (the beginning), `has_term`, `added` (what a result adds to what
    is given: its terms and its total multiplicity in both relations, nothing
    being given), `written` (the empty state written in words), `forget_names`
    (the map from an eighth state to a ninth state) and `name_terms` (its
    converse: a ninth state with the names put on one term), `swap` (the two
    relations exchanged — a symmetry the eighth seed did not have, its given
    living in `r`), `of_s` (a seventh state read as a ninth state asserting
    nothing with `r`), `nothing_in`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [empty](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py#L86) | empty() | What is given: no terms, nothing asserted in either relation, no names. |
| [has_term](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py#L91) | has_term(state: DState) | Does 'state' have at least one term? |
| [added](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py#L96) | added(state: DState) | How many terms and assertions (both relations, with multiplicity) 'state' adds to what is given.  Nothing is given, so a state adds all of its terms and all of its assertions; nothing is ever negative. |
| [written](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py#L105) | written(state: DState) | The state written in the seed's notation; the empty state in words. |
| [forget_names](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py#L112) | forget_names(state: DState) | A state of the eighth seed read as a state of the ninth: the names dropped. |
| [name_terms](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py#L117) | name_terms(state: DState, c: int) | A state of the ninth seed read as a state of the eighth: both names on the term 'c'. |
| [swap](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py#L126) | swap(state: DState) | The same terms with the two relations exchanged: every 'xry' read as 'xsy' and the converse. |
| [of_s](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py#L131) | of_s(part: MState) | A state of the seventh seed read as a two-relation state asserting nothing with 'r'. |
| [nothing_in](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/code/ninth/state.py#L136) | nothing_in(state: DState, rel: str) | Is nothing asserted with 'rel' ('r' or 's')? |
