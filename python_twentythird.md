# Python package reference: twentythird

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/twentythird/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/__init__.py)

```text
The twenty-third derivation: the twenty-second seed with raising a term made part of sameness.

`prompt/twentythird/seed_prompt.md` is the twenty-second seed with its
sameness sentence extended — two results that differ only by raising terms
are also the same result — and one sentence added: raising a term `x` adds
`xry` and `ysx` once for every other term `y`.  Modules: `state` (raising,
the normal form of a result, the sums that show a result is not the one
asserting nothing, what is recorded), `cost` (the fewest assertions of a
result, the states asserting them), `explore` (the twenty-second's
exploration of states, grouped into results afterwards), `orbits` (counts),
`embed` (the earlier seeds mapped in, the map back), `reach`, `readings` (the
unchosen readings), `follows`, `evidence`, `leanreport`.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/twentythird/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/__main__.py)

```text
`python -m twentythird`: write `evidence/twentythird/`, or check that it regenerates.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/__main__.py#L17) | main(argv: Sequence[str] \| None=None, plan: Plan \| None=None) | See implementation. |

## cost

[code/twentythird/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py)

```text
The fewest changes to a result, and the states of a result asserting the fewest.

Derived (paper; `lean4_core/Twentythird/Cost.lean`)
    Every state is reached from the empty state, the fewest changes to a
    state being its size (the ninth's, re-proved by the twenty-second), so the
    fewest changes to a result is the least size among its states: its terms
    plus the fewest assertions among its states.  A state asserting the
    fewest asserts no pair in both relations (taking a pair out keeps the
    result), so the fewest assertions is `min_g Σ |e(x, y) + g(x) − g(y)|`
    over whole numbers `g(x)`, the excess moved by raising (`fewest`).

    *Raising sets of terms reaches it.*  Raising every term of a set `X` once
    moves `e(x, y)` by `+1` for `x ∈ X`, `y ∉ X` and by `−1` the other way.  A
    table from which raising no set lowers `Σ |e|` is a least one (paper,
    D5: take a least `g*` nearest to `g`, the set where `g* − g` is largest,
    and the per-pair inequality of a sum of two absolute values); so raising
    sets while the count falls (`descend`) reaches the fewest, and the tables
    of least count are connected by raisings of sets that keep the count
    (`least_tables`, the same inequality).

    *Closed forms.*  With at most two terms the fewest is
    `Σ |loops| + |e(0, 1) + e(1, 0)|`; with three terms
    `Σ |loops| + Σ |two-way| + 2 · dist(T, [−N, P])`, `T` the sum around
    `0, 1, 2`, `P` and `N` the positive and negative parts of the two-way sums
    added up (`cost_closed`).  In general the loops and two-way sums give a
    lower bound (`lower_bound`), not always reached (three terms, `T` outside).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [table_weight](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L60) | table_weight(table: Table) | 'Σ \|e\|': the assertions of the state with that excess asserting no pair in both relations. |
| [masks](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L65) | masks(n: int) | The sets of terms that can be raised to some effect: every set but none and all (as bit masks). |
| [raise_set](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L70) | raise_set(n: int, table: Table, mask: int) | The table after raising every term of the set 'mask' once. |
| [descend](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L75) | descend(n: int, table: Table) | Raise sets of terms, the first that lowers the count each time, until none does. |
| [fewest](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L90) | fewest(state: DState) | The fewest assertions among the states of the result of 'state'. |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L95) | cost(state: DState) | The fewest changes from the empty state to the result of 'state': terms plus the fewest assertions. |
| [record](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L100) | record(state: DState) | What is recorded for the result of 'state' (reading C-R): terms, and the assertions in 'r' and in 's' of a state asserting the fewest — the same for all of them, '(w ± Σ e) / 2'. |
| [set_moves_least](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L108) | set_moves_least(n: int, table: Table) | Does raising no set of terms lower the count? |
| [single_moves_least](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L114) | single_moves_least(n: int, table: Table) | Does raising no single term, and no set of all terms but one, lower the count? |
| [together_free_of_opposites](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L122) | together_free_of_opposites(n: int, table: Table) | No 'xry' asserted together with 'ysx' (read on the table): for two terms, the whole condition. |
| [least_tables](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L129) | least_tables(n: int, table: Table) | Every table of least count reached from 'table' by raising: the fewest states' excesses.  Starts from 'descend', then follows raisings of sets that keep the least count (the least tables are connected that way, paper D5).  Sorted. |
| [fewest_states](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L149) | fewest_states(state: DState) | The states of the result of 'state' asserting the fewest, at the state's writing. |
| [lower_bound](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L154) | lower_bound(state: DState) | Terms plus 'Σ \|loops\| + Σ \|two-way sums\|': kept by the sameness, never above the cost. |
| [cost_closed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L163) | cost_closed(state: DState) | The cost in closed form, with at most three terms; 'None' beyond. |
| [search_box](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L179) | search_box(n: int, table: Table) | A box holding a least 'g' with 'g(0) = 0': '(n − 1)' times the largest excess between two terms.  (Paper D5: where two neighbouring values of 'g', sorted, are further apart than every excess between two terms, raising every term of the lower part lowers the count; so a least 'g' has no such gap.) |
| [search_fewest](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/cost.py#L195) | search_fewest(state: DState) | The fewest assertions by trying every 'g' in the box (small tables only). |

## embed

[code/twentythird/embed.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py)

```text
The earlier seeds mapped in, what the merge loses, and the map back.

Derived (paper, D8; `lean4_core/Twentythird/Map.lean`)
    * No earlier seed of the line maps its states one to one into this seed's
      results.  `a b; arb arb` and `a b; arb bra` are two seventh results (one
      relation), two ninth states and two twenty-second results, and one
      result here: raise `a` in the second, then take out `bra bsa`
      (`seventh_pair`).  The first seed's states (one relation, each pair at
      most once, no `xrx`, names `a`, `b`) do not either: `a b c; arb arc` and
      `a b c; bra cra` differ in every writing (in the first a term is the
      left term of two pairs, in the second none is) and are one result here,
      the first being the second raised at `a` (`first_pair`).
    * The map back (`read_back`) goes to the twenty-second's results: the
      result's state asserting the fewest when there is exactly one up to
      writing, "none" (`None`) otherwise.  On a twenty-second result mapped in
      it returns that result exactly when it is the only state of its result
      asserting the fewest; it answers another twenty-second result, or
      "none", on the others (`returns_on_mapped`).  The first result it
      answers "none" on has cost 4 (`smallest_none`).

Cited from the seventh derivation (`seventh.explore`, `seventh.state`) and
re-checked (computed again)
    The seventh's exploration is run at the same bounds and its results mapped
    in by `of_r` (the ninth's reading of a seventh state as asserting nothing
    with `s`): how many of them merge here, and the first merge in round order.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [seventh_pair](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py#L55) | seventh_pair() | 'a b; arb arb' and 'a b; arb bra': two seventh results (and ninth states, twenty-second results). |
| [first_pair](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py#L60) | first_pair() | 'a b c; arb arc' and 'a b c; bra cra': two states of the first seed, one relation, no loops. |
| [read_back](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py#L65) | read_back(grouped: Grouped, key: Key) | The map back: the result's one state asserting the fewest, up to writing, or 'None'. |
| [read_back_direct](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py#L71) | read_back_direct(state: DState) | The map back computed from one state, without the exploration: its result's states asserting the fewest, found by raising sets of terms, up to writing. |
| [smallest_none](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py#L78) | smallest_none(grouped: Grouped) | The first result, in round then fixed order, that the map back answers "none" on. |
| [returns_on_mapped](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py#L86) | returns_on_mapped(grouped: Grouped) | On every twenty-second result reached, mapped in: does the map back return it, another, or none? |
| [Merges](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py#L102) | seventh_results, results_here, largest_merge, first_merge, first_merge_round; methods: | The seventh's results mapped in: how many, into how many results, and the first merge. |
| [seventh_merges](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py#L112) | seventh_merges(bound: int, rounds: int) | Map the seventh's results within the bound in, and find where two of them become one result. |
| [order_part](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py#L135) | order_part(state: MState) | A fixed order on one-relation states. |
| [canonical_seventh](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/embed.py#L140) | canonical_seventh(state: MState) | The seventh's least writing (one relation). |

## evidence

[code/twentythird/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py)

```text
Writes `evidence/twentythird/`: every file is a pure function of the code, so it is regenerable.

Run `python code/run_twentythird.py` from the repository root.  No file holds
a date, a duration, or a machine name.

Every differential check of this derivation records its disagreements in one
dataclass, `RaisingCheck`; every list must be empty on correct code, and each
has an injection test (`tests/test_twentythird_evidence.py`) and a mutation in
the twenty-third panel of `ci/check_mutation_bite.py`.

Cited from the first derivation (`xry.evidence`) and re-checked (no change)
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on which changes there are or on when two states are one result.

Cited from the twenty-second derivation and re-checked (computed again)
    Its exploration (`twentysecond.explore`) is the exploration of states here
    (reading C-E); its round of every state must still be the state's size
    `n + Σ |e|` (22:D4, `plain_mismatch`), and its frontier is this seed's.
    Its reachability graph (`twentysecond.reach`) is searched for D9.

Cited from the ninth and seventh derivations and re-checked (computed again)
    The ninth's exploration of every state, grouped the same way (reading
    C-E′), must give the same results at the same rounds (`ninth_mismatch`).
    The seventh's exploration, mapped in by `of_r`, must merge (D8).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L114) | bound, rounds, ninth_rounds, deep_bound, deep_rounds, deep_ninth_rounds, two_term_rounds, two_term_ninth_rounds, log_bound, log_rounds, reach_bound, reach_rounds, same_small, same_large, readings_bound, readings_rounds, search_terms, layers_upto, count_upto, closed_form_upto, witness_weight; methods: runs | The declared bounds of one evidence run.  Three explorations of states ('runs': terms, rounds, and the ninth's rounds for the comparison of reading C-E′), each grouped into results; a full attempt log at ('log_bound', 'log_rounds'); reachability among the results of ('reach_bound', 'reach_rounds'); the generated sameness by search on two terms, 'same_small' assertions per relation joined within 'same_large'; the unchosen readings at ('readings_bound', 'readings_rounds'); the cost searched over 'g' for results of at most 'search_terms' terms of the first run. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L158) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [RaisingCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L164) | round_not_cost, closed_form_mismatch, fewest_mismatch, characterization_mismatch, record_mismatch, nothing_mismatch, count_mismatch, two_term_mismatch, change_mismatch, respect_mismatch, plain_mismatch, ninth_mismatch, seventh_mismatch, read_back_mismatch, reach_mismatch, exchange_mismatch, sameness_mismatch, readings_mismatch; methods: clean, as_dict | Every disagreement found by the differential checks; all lists empty on correct code. |
| [key_text](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L195) | key_text(key: Key) | A result's mark, written: its terms, then its normal excess table. |
| [outcome_key](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L205) | outcome_key(state: DState, change: Change) | The result of the outcome of 'change' performed on 'state'. |
| [check_results](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L213) | check_results(grouped: Grouped, check: RaisingCheck, search_terms: int=0) | Every result: its round against its cost, the closed forms and the search; its states asserting the fewest against those found by raising; the characterization on every state reached; the record; the sums; the exchange; the independent counts and the two-term closed form. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L276) | check_changes(grouped: Grouped, check: RaisingCheck) | Every change performed on every explored state whose changes were attempted: the cost of the result changes by an odd number; from a state asserting the fewest, by at most one.  Returns counts. |
| [check_respect](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L307) | check_respect(grouped: Grouped, check: RaisingCheck, most_terms: int=3) | Which changes respect the sameness: on results with at most 'most_terms' terms, every addition of an assertion and every identification performed on each of the result's reached states lands on one result; adding a term does so only with at most one term (witnesses in 'given.json'). |
| [compare_with_plain](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L329) | compare_with_plain(grouped: Grouped, check: RaisingCheck) | The twenty-second's round of every state reached is its size; the round of its result here is at most that, by an even number; how many twenty-second results each result takes in. |
| [compare_with_ninth](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L352) | compare_with_ninth(grouped: Grouped, ninth_rounds: int, check: RaisingCheck) | Reading C-E′: the ninth's exploration of every state, grouped, against the grouping here. |
| [compare_with_seventh](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L369) | compare_with_seventh(grouped: Grouped, check: RaisingCheck) | The seventh's results mapped in: they merge, the first merge is found, and the witness pairs hold. |
| [check_read_back](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L390) | check_read_back(grouped: Grouped, check: RaisingCheck) | The map back from the exploration against the map back computed from one state; its first "none". |
| [check_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L424) | check_reach(grouped: Grouped, check: RaisingCheck) | The reachability criterion against a search along the changes, on every ordered pair of results. |
| [check_sameness](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L449) | check_sameness(small: int, large: int, check: RaisingCheck) | The equivalence the seed's three clauses generate, found by search on one and two terms, against 'result_key'. |
| [check_readings](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L467) | check_readings(bound: int, rounds: int, check: RaisingCheck, sample: Grouped) | C-H2 (every term raised at once is pairs asserted together), C-J2 with raising (its mark is kept), C-J3 with raising (rounds against its cost). |
| [audit](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L496) | audit(bound: int, rounds: int, ninth_rounds: int, small: int=1, large: int=3) | Every differential check at small bounds, writing nothing: the mutation gate's assay. |
| [four_term_witness](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L516) | four_term_witness(weight: int) | The first four-term table (weight order, then fixed order) from which raising no single term, and no set of all terms but one, lowers the count, while raising some set does. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L534) | write_given(out: Path, plan: Plan) | 'given.json': the empty beginning, and the witnesses the paper cites. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L655) | write_run(out: Path, bound: int, rounds: int, ninth_rounds: int, plan: Plan, check: RaisingCheck) | All files of one exploration; returns its summary and fills 'check'. |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L790) | write_reach(out: Path, plan: Plan, check: RaisingCheck) | 'reach_{tag}.csv': what each result reaches, by the criterion and by search. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L802) | write_log(out: Path, plan: Plan) | The full attempt log of a small exploration: each outcome state, its twenty-second result, and its result here. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L826) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms and recorded assertions, by the independent counts. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/evidence.py#L848) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/twentythird/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/explore.py)

```text
Changes performed on states, the results formed afterwards (reading C-E).

Given by the seed
    Attempt every change, fewest additions first; 100 changes along each
    alternative, earlier changes on every alternative before later ones; a
    finite bound, the exact frontier, and what is complete within it.  The
    task: "Explore by performing changes on states, as the twenty-second's
    exploration does, and form the results afterwards."

Cited from the twenty-second derivation (`twentysecond.explore`) and re-checked
    Its exploration performs every change on every state it has reached (its
    plain states, least writings), fewest additions first, round by round,
    bounded in terms and rounds, and records the round each state is first
    reached (its size: 22:D4).  It mentions this seed's sameness nowhere, so it
    is run as it stands (no change) and its states are grouped afterwards by
    `result_key`.

Chosen here (reading C-E)
    The round of a result is the first round in which one of its states is
    reached.  The unchosen C-E′ groups the ninth's exploration of every state
    (`group_depths` on `ninth.explore`): compared in `twentythird.evidence`.

Derived (paper, D4 and D13)
    Every state of a result asserting the fewest asserts no pair in both
    relations, so it is one of the twenty-second's states, reached at the round
    of its size — the cost of the result.  So the round of a result is its
    cost, and the states of it reached in that round (`fewest_members`) are
    exactly its states asserting the fewest, up to writing; within a bound of
    `N` terms and `R` rounds every result with at most `N` terms and cost at
    most `R` is formed.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Grouped](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/explore.py#L56) | plain, round_of, members; methods: fewest_members, representative, ordered_keys, bound, rounds | The twenty-second's exploration of states, and this seed's results formed from it. |
| [group_depths](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/explore.py#L87) | group_depths(depth: Mapping[DState, int]) | The rounds of the results formed from states with their rounds: the least round of each result. |
| [group](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/explore.py#L97) | group(plain: PlainExploration) | Form the results from the states an exploration reached. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/explore.py#L107) | explore(bound: int, rounds: int, keep_log: bool=False) | The twenty-second's exploration from the empty state, then the results formed. |
| [shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/explore.py#L112) | shortest_sequences(grouped: Grouped) | Shortest sequences to each result: the twenty-second's counts to its states asserting the fewest, added.  A shortest sequence to a result ends at a state of it of size its cost, so at a state asserting the fewest (22:D4, 'shortest_additions'). |

## follows

[code/twentythird/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/follows.py)

```text
What does not follow: the earlier statements, read on the states of a result asserting the fewest.

Cited from the ninth derivation (`ninth.follows`) and re-checked (computed
again)
    `STATEMENTS` are predicates on states.  A result here has several states
    asserting the fewest (up to writing), so a statement is read on each of
    them: it *holds* of a result when it holds of all of them, *fails* when it
    fails of all, and *depends on the state* when some satisfy it and some do
    not — a verdict the twenty-second, with one plain state per result, could
    not give.

Defined here
    Three statements about results: the result asserting nothing on its terms
    (`nothing_asserted_up_to_raising`); the result unchanged by exchanging the
    two relations (`unchanged_by_exchange_here`); one state asserting the
    fewest (`one_state_asserting_the_fewest`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [nothing_asserted_up_to_raising](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/follows.py#L32) | nothing_asserted_up_to_raising(state: DState) | The result is the one asserting nothing on its terms. |
| [unchanged_by_exchange_here](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/follows.py#L37) | unchanged_by_exchange_here(state: DState) | Exchanging the two relations gives the same result here. |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/follows.py#L47) | statement, wording, holds_at, fails_at, depends_at, results_where_it_depends; methods: in_every_result, independent | Where a statement first holds, fails, and depends on the state, among the explored results. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/follows.py#L68) | verdict(grouped: Grouped, statement: Callable[[DState], bool], name: str, wording: str) | Read 'statement' on every state asserting the fewest of every explored result. |
| [one_state_asserting_the_fewest](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/follows.py#L86) | one_state_asserting_the_fewest(grouped: Grouped) | The statement "one state asserting the fewest", read on the result. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/follows.py#L99) | verdicts(grouped: Grouped) | Verdicts for every statement tested: the earlier ones, then this seed's. |

## leanreport

[code/twentythird/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/leanreport.py)

```text
Build `lean4_core/` (library `Twentythird`) and record the axioms of every cited theorem.

Writes `evidence/twentythird/lean_axioms.txt`: the outcome of the build, a
scan of `lean4_core/` for `sorry`, `admit` and declared axioms, and the output
of `#print axioms` for every theorem of the library
(`Twentythird/Axioms.lean`).  The task allows only `propext` and
`Quot.sound`: the report is refused, not written, when a theorem depends on
anything else — `Classical.choice` included.

Cited from the twenty-second derivation (`twentysecond.leanreport`) and
re-checked (no change)
    `outside_allowed` (which lines of `#print axioms` fall outside the two
    allowed axioms) and the allowed set mention no library; `run`, `forbidden`
    and `_USES_SORRY` come from the first derivation's `xry.leanreport`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/leanreport.py#L32) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build, the scan or the axioms fail. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/leanreport.py#L58) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/twentythird/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py)

```text
Counting the results of the twenty-third seed without the exploration.

Derived (paper, D11)
    * One term: raising adds nothing (there is no other term), so the results
      are the twenty-second's: one recording no assertion, two for every
      `t ≥ 1` (`one_term_count`).
    * Two terms: a result is its two loops' excesses and the two-way sum
      `e(0, 1) + e(1, 0)` (raising moves the two pair excesses in opposite
      directions), up to exchanging the two terms, which exchanges the loops;
      its fewest assertions is `t = |d0| + |d1| + |S|`.  The points of `Z³`
      with `|d0| + |d1| + |S| = t` number `4t² + 2`, the exchange fixes `2t`
      of them (`d0 = d1`), so `two_term_count(t) = 2t² + t + 1` for `t ≥ 1`,
      one for `t = 0`; the results of round `r` with at most two terms are
      `[r = 0] + [r ≥ 1]·one(r − 1) + [r ≥ 2]·two(r − 2)`
      (`two_term_round_count`): of order `2r²`, where the twenty-second's were
      of order `(4/3)r³`.
    * Three terms: a result is its three loops' excesses, its three two-way
      sums and its sum `T` around `0, 1, 2`, up to the rewritings of the three
      terms (a rewriting that turns the three terms around the other way turns
      `T` into `ΣS − T`), with the closed-form cost of `twentythird.cost`
      (`three_term_counts`: listed from these numbers, not from states).
    * Any number of terms (`listing_counts`): every excess table of weight at
      most `t`, grouped by `result_key`, each result counted at the least
      weight among its tables — which is its fewest, since a state asserting
      the fewest is one of the tables.  Independent of the changes.

Unlike the twenty-second's (`twentysecond.orbits`), these counts are not a
factor per cycle of pairs: the cost of a result is not a sum over pairs.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [one_term_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py#L53) | one_term_count(t: int) | Results with one term recording 't' assertions: the loop's excess is '±t'. |
| [two_term_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py#L60) | two_term_count(t: int) | Results with two terms recording 't' assertions, in closed form. |
| [two_term_count_by_points](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py#L67) | two_term_count_by_points(t: int) | The same count by listing: the points '(d0, d1, S)' of 'Z³' at distance 't', and those the exchange fixes ('d0 = d1'), halved. |
| [two_term_round_count](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py#L77) | two_term_round_count(r: int) | Results of round 'r' with at most two terms, in closed form. |
| [three_term_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py#L94) | three_term_counts(degree: int) | Results with three terms by recorded assertions '0..degree', from the loops, two-way sums and 'T'. |
| [tables](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py#L129) | tables(n: int, radius: int) | Every excess table on 'n' terms of weight at most 'radius'. |
| [off_diagonal_tables](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py#L134) | off_diagonal_tables(n: int, weight: int) | Every excess table on 'n' terms with nothing on the loops and weight exactly 'weight', in a fixed order. |
| [listing_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py#L146) | listing_counts(n: int, degree: int) | Results with 'n' terms by recorded assertions '0..degree', from every excess table of weight ≤ degree. |
| [counts_within](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py#L172) | counts_within(bound: int, rounds: int) | The results within 'bound' terms and 'rounds' rounds, by "terms/assertions" (non-zero counts only). |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/orbits.py#L182) | layer_counts(upto: int) | How many results need exactly 'k' changes, 'k = 0..upto', with no bound on terms. |

## reach

[code/twentythird/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/reach.py)

```text
Reachability between results under the twenty-third seed.

Chosen here (reading C-E)
    A result reaches another when some state of the first reaches, by changes
    performed on states, some state of the second.

Derived (paper, D9; `lean4_core/Twentythird/Reach.lean`, `reach3_criterion`)
    A result reaches another exactly when the other has a term or the first is
    the empty state: the twenty-second's criterion (22:D9) holds, since it is
    decided by the number of terms, which every clause of this seed's sameness
    keeps.  From any state of the first the path — remove every assertion,
    identify the terms down to one, add terms, add a state of the second
    asserting the fewest — never has more terms, or a larger size, than the
    larger of its two ends, so a search among the states of one exploration
    decides every pair within its bound.

Cited from the twenty-second derivation (`twentysecond.reach`) and re-checked
(no change)
    `reach_graph` (every change of every explored state, performed) and
    `reachable_in_graph` act on states and mention no sameness of results.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/reach.py#L33) | reachable(s: DState, t: DState) | Does the result of 's' reach the result of 't'?  Exactly when 't' has a term or 's' is empty. |
| [search_graph](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/reach.py#L38) | search_graph(grouped: Grouped) | The explored states one change away from each explored state. |
| [reached_by_search](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/reach.py#L43) | reached_by_search(grouped: Grouped, graph: dict[DState, tuple[DState, ...]], key: Key) | The results reached from any state of the result 'key', along the explored states, itself included. |

## readings

[code/twentythird/readings.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/readings.py)

```text
The unchosen readings, and the sameness the seed's clauses generate, found by search.

Derived (paper, D1 and D15)
    * C-H1 (chosen): the equivalence generated by rewriting, one more pair
      asserted together, and raising one term is `result_key`'s.  Checked by
      search (`generated_classes`): every state with at most `n` terms and
      `small` assertions in each relation is joined to its rewritings, to
      itself with one more pair asserted together, and to itself raised at a
      term, the joins made among states of at most `large` assertions per
      relation — with two terms `large = 3 · small` is enough, since two
      same states on two terms differ by raising one term at most `2 · small`
      times.
    * C-H2 (raising every term at once): raising every term once adds `xry`
      and `xsy` at every ordered pair of two different terms — pairs asserted
      together — so the results are the twenty-second's (`raise_all`).
    * C-J2 with raising (letters as placeholders): raising adds as many `r`
      assertions as `s` assertions, so it keeps the twenty-second's C-J2 mark
      `(n, Σ M_r − Σ M_s)`, and the results are C-J2's.
    * C-J3 with raising (loops not taken out): raising touches no loop; a
      result is its loops' two multiplicities and its excess between two
      different terms moved by `g(x) − g(y)`; its cost is the terms, the
      loops' multiplicities in both relations, and the fewest `Σ |e|` between
      two different terms (`key_j3`, `cost_j3`), computed by grouping the
      ninth's exploration of states.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [raise_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/readings.py#L50) | raise_all(state: DState) | Every term raised once (reading C-H2's step). |
| [box_states](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/readings.py#L67) | box_states(n: int, total: int) | Every state on 'n' terms with at most 'total' assertions in each relation. |
| [steps_h1](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/readings.py#L73) | steps_h1(state: DState) | The states one step of the seed's three clauses away: a rewriting, one more pair asserted together, one term raised. |
| [generated_classes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/readings.py#L89) | generated_classes(n: int, small: int, large: int, steps: Callable[[DState], Iterable[DState]]) | For every state with at most 'small' assertions per relation, the root of its class under the joins 'steps' makes among the states with at most 'large' per relation. |
| [key_j3](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/readings.py#L112) | key_j3(state: DState) | The result of a state under C-J3 with raising: loops' two multiplicities, and the excess between two different terms (loops set to zero) in normal form; least over the rewritings. |
| [cost_j3](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/readings.py#L131) | cost_j3(state: DState) | C-J3 with raising: terms, both loop multiplicities, and the fewest 'Σ \|e\|' between different terms. |
| [explore_j3](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/readings.py#L139) | explore_j3(bound: int, rounds: int) | C-J3 with raising: the ninth's exploration of states, grouped; each result's round and first state. |

## state

[code/twentythird/state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py)

```text
Raising, the results of the twenty-third seed, and the sums that tell them apart.

Given by the twenty-third seed
    The twenty-second's sentences, word for word, except the sameness
    sentence, which gains a clause — "Two results that differ only in how
    their terms are written, only by an `xry` and an `xsy` asserted together,
    or only by raising terms, are the same result." — and one new sentence:
    "Raising a term `x` adds `xry` and `ysx` once for every other term `y`."

Cited from the twenty-second derivation (`twentysecond.state`) and re-checked
    The state (`DState`, no names), the empty beginning, `canonical` (the least
    writing), `rewrite`, `swap`, `excess`, `plain` and `written` are about
    states and mention no sameness of results: imported as they are (no
    change).  The twenty-second's result of a state (the least writing of its
    plain state, `plain_result`) and its cost (`plain_cost`, the terms plus the
    plain state's assertions) are used as what they are: a state of the
    exploration, and the size of that state.

Chosen here (reading C-H1 of the paper)
    Raising `x` gives the state with one more `xry` and one more `ysx` for
    every term `y ≠ x` (`raise_term`); "differ only by raising terms": one
    state is the other with terms raised, any number of times each; "are the
    same result": the equivalence the three clauses generate.

Derived (paper; `lean4_core/Twentythird/Same.lean`)
    Raising `x` moves the excess `e(x, y) = M_r(x, y) − M_s(x, y)` by `+1` and
    `e(y, x)` by `−1` for every `y ≠ x`, and nothing else.  Two states are the
    same result exactly when they have equally many terms and, after one
    rewriting, their excesses differ by `g(x) − g(y)` at every ordered pair,
    for whole numbers `g`.  Such a difference is determined by its values at
    the pairs `(x, 0)`, so an excess table made zero there (`normal_table`),
    least over the rewritings, is a complete mark of a result (`result_key`).
    Kept by the sameness: every loop's excess, every two-way sum
    `e(x, y) + e(y, x)`, every sum around three terms
    `e(x, y) + e(y, z) + e(z, x)`; a result is the one asserting nothing on
    its terms exactly when all of these are zero (`nothing_certificate` finds
    the first that is not).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [excess_table](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L95) | excess_table(state: DState) | The excess 'M_r(x, y) − M_s(x, y)' at every ordered pair. |
| [plain_of](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L100) | plain_of(n: int, table: Table) | The state on 'n' terms asserting no pair in both relations whose excess is 'table'. |
| [raise_term](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L107) | raise_term(state: DState, x: int) | Raising 'x': one more 'xry' and one more 'ysx' for every term 'y' other than 'x'. |
| [raise_terms](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L121) | raise_terms(state: DState, counts: Sequence[int]) | Every term 'x' raised 'counts[x]' times. |
| [shifted](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L132) | shifted(n: int, table: Table, g: Sequence[int]) | 'table' moved by 'g(x) − g(y)' at every ordered pair (raising each 'x' 'g(x)' times, read on the excess). |
| [normal_table](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L137) | normal_table(n: int, table: Table) | The table moved so that its excess is zero at every pair '(x, 0)', 'x ≠ 0'.  With 'g(0) = 0' and 'g(x) = −e(x, 0)'; two tables differ by some 'g(x) − g(y)' exactly when their normal tables are equal. |
| [rewrite_table](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L149) | rewrite_table(n: int, table: Table, p: Sequence[int]) | The table with term 't' written as 'p[t]'. |
| [result_key](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L161) | result_key(state: DState) | The mark of the result of 'state': equal exactly for two states that are one result. |
| [align](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L182) | align(state: DState, target: DState) | A rewriting of 'state' that is the same result as 'target' at 'target''s writing. |
| [forget_keys](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L193) | forget_keys() | Empty the cache of marks; returns how many it held. |
| [same](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L200) | same(s: DState, t: DState) | Are 's' and 't' one result (rewriting, pairs asserted together, raising)? |
| [nothing_key](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L205) | nothing_key(n: int) | The mark of the result asserting nothing on 'n' terms. |
| [two_way](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L210) | two_way(n: int, table: Table, x: int, y: int) | 'e(x, y) + e(y, x)': kept by raising (the two moves cancel). |
| [around](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L215) | around(n: int, table: Table, x: int, y: int, z: int) | 'e(x, y) + e(y, z) + e(z, x)': the sum around three terms, kept by raising. |
| [total_excess](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L220) | total_excess(state: DState) | 'Σ e' over all ordered pairs: 'Σ M_r − Σ M_s', kept by raising. |
| [nothing_certificate](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L225) | nothing_certificate(state: DState) | The first loop, two terms or three terms whose sum is not zero; 'None' exactly for the result asserting nothing on the state's terms. |
| [is_nothing](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L247) | is_nothing(state: DState) | Is the state's result the one asserting nothing on its terms? |
| [sum_profile](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentythird/state.py#L252) | sum_profile(state: DState) | The loops, two-way sums and sums around three terms (both ways round), each sorted, and 'Σ e'.  Computed from the excess alone, without 'result_key': two states of one result have the same profile (the sums are kept by every clause of the sameness, and sorting forgets the writing). |
