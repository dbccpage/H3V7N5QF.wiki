# Python package reference: twentyfifth

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/twentyfifth/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/__init__.py)

```text
The twenty-fifth derivation: the twenty-third seed with filling three terms made a change.

`prompt/twentyfifth/seed_prompt.md` is the twenty-third seed with a fifth kind
of change, filling three different terms, and one sentence added: three filled
terms balance when, going round them, as many assertions are written with `r`
as with `s`; for every result, record which filled terms balance.  Modules:
`state` (filled triples, the state carrying them, the five kinds of change,
the marks of states and results, balance), `cost`, `explore` (states explored,
results formed afterwards), `told` (which results filled triples that do not
balance tell from a result asserting nothing, the blind results, the sets of
filled triples that decide), `orbits` (counts), `embed` (the twenty-third
mapped in, the map back), `reach`, `readings` (the unchosen readings),
`follows`, `evidence`, `leanreport`.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/twentyfifth/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/__main__.py)

```text
`python -m twentyfifth`: write `evidence/twentyfifth/`, or check that it regenerates.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/__main__.py#L17) | main(argv: Sequence[str] \| None=None, plan: Plan \| None=None) | See implementation. |

## cost

[code/twentyfifth/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/cost.py)

```text
The fewest changes to a result, and what is recorded for it.

Cited from the twenty-third derivation (`twentythird.cost`) and re-checked
    `cost` (terms plus the fewest assertions among the states of a
    twenty-third result, reached by raising sets of terms), `fewest`,
    `fewest_states`, `record` (the terms, and the assertions in `r` and in
    `s` of a state asserting the fewest) and `lower_bound` are about the
    assertions of a result alone, which the fillings do not touch: imported
    (no change) and applied to a state's multiplicities.

Derived (paper, D5; `lean4_core/Twentyfifth/Cost.lean`)
    The fewest changes to a result here is the twenty-third's cost of its
    assertions plus the number of its filled triples: a change raises `phi`
    plus the filled triples by at most one (a filling raises the triples by
    one and leaves `phi`; an identification never adds a triple), and
    additions to a state asserting the fewest, then the fillings, reach the
    result in that many changes.

Chosen here (reading C-R)
    What is recorded for a result: the twenty-third's record (a filled triple
    is neither a term nor an assertion), and which of its filled triples
    balance (`twentyfifth.state.balance_record`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/cost.py#L36) | cost(fs: FState) | The fewest changes from the empty state to the result of 'fs'. |
| [record](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/cost.py#L41) | record(fs: FState) | What the result of 'fs' adds to what is given: terms, assertions in 'r', in 's' (the twenty-third's). |

## embed

[code/twentyfifth/embed.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/embed.py)

```text
The twenty-third mapped in, the map back, and what forgetting the filled triples loses.

Derived (paper, D10; `lean4_core/Twentyfifth/Map.lean`, `Rename.lean`)
    * The twenty-third maps one to one: its states read with nothing filled
      (`embed`) are one result here exactly when they are one result there,
      and each of its changes is carried to the same change.  So its results
      within a bound are exactly the results here with nothing filled, at the
      same rounds (`compare_twentythird`).
    * The seventh's pair and the first seed's pair, merged by the twenty-third
      (23:D9), stay merged: the other seeds of the line do not map one to one
      (`seventh_pairs_merged`).
    * The map back (`read_back`): the twenty-third result of a result with
      nothing filled, "none" otherwise.  On a mapped result it returns the
      original; the first result it answers "none" on is `a b c` with one triple
      filled, at round four (`smallest_none`).
    * Forgetting the filled triples maps results here to twenty-third results;
      how many results here each twenty-third result gathers is counted
      (`forget_fibres`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [read_back](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/embed.py#L43) | read_back(fs: FState) | The map back: the twenty-third result of a result with nothing filled; 'None' ("none") otherwise. |
| [read_back_of_mark](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/embed.py#L50) | read_back_of_mark(mark: Mark) | The map back read from a result's mark: its excess table when nothing is filled. |
| [smallest_none](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/embed.py#L56) | smallest_none(grouped: Grouped) | The first result, in round then fixed order, that the map back answers "none" on. |
| [EmbedReport](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/embed.py#L65) | twentythird_results, results_with_nothing_filled, missing_here, extra_here, rounds_differing, returned_the_original; methods: | The twenty-third's results against the results here with nothing filled. |
| [compare_twentythird](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/embed.py#L76) | compare_twentythird(grouped: Grouped, grouped23: Grouped23) | The twenty-third's exploration at the same bound, mapped in, against the results with nothing filled. |
| [seventh_pairs_merged](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/embed.py#L95) | seventh_pairs_merged() | The seventh's pair and the first seed's pair, embedded with nothing filled: one result each? |
| [forget_fibres](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/embed.py#L105) | forget_fibres(grouped: Grouped) | For every twenty-third result reached, how many results here forget their filled triples onto it. |

## evidence

[code/twentyfifth/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py)

```text
Writes `evidence/twentyfifth/`: every file is a pure function of the code, so it is regenerable.

Run `python code/run_twentyfifth.py` from the repository root.  No file holds a
date, a duration, or a machine name.

Every differential check of this derivation records its disagreements in one
dataclass, `FillingCheck`; every list must be empty on correct code, and each
has an injection test (`tests/test_twentyfifth_evidence.py`) and a mutation in
the twenty-fifth panel of `ci/check_mutation_bite.py`.

Cited from the first derivation (`xry.evidence`) and re-checked (no change)
    The CSV and JSON writers, the manifest and `compare_evidence` do not
    depend on which changes there are or on when two states are one result.

Cited from the twenty-third derivation and re-checked (computed again)
    Its exploration (`twentythird.explore`) is run at the same bounds: its
    results must be exactly the results here with nothing filled, at the same
    rounds (`embed_mismatch`).  Its closed form for the results with at most two
    terms must still hold (`two_term_mismatch`): nothing can be filled there.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L93) | bound, rounds, deep_bound, deep_rounds, two_term_rounds, log_bound, log_rounds, reach_bound, reach_rounds, readings_bound, readings_rounds, decide_terms, search_terms, unseen_terms, unseen_full_upto, keeping_terms, count_runs; methods: runs | The declared bounds of one evidence run.  Three explorations ('runs': terms and rounds); a full attempt log at ('log_bound', 'log_rounds'); reachability among the results of ('reach_bound', 'reach_rounds'); the unchosen readings at ('readings_bound', 'readings_rounds'); the sets of triples that decide, up to rewriting, with at most 'decide_terms' terms, searched over small excess tables with at most 'search_terms'; the sets of terms keeping a result from nothing found by reading every set of terms with at most 'keeping_terms'. |
| [run_tag](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L128) | run_tag(bound: int, rounds: int) | The file-name tag of one exploration. |
| [FillingCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L134) | round_not_cost, plain_mismatch, count_mismatch, two_term_mismatch, record_mismatch, told_mismatch, blind_mismatch, keeping_mismatch, whether_mismatch, decide_mismatch, change_mismatch, embed_mismatch, read_back_mismatch, reach_mismatch, exchange_mismatch, readings_mismatch; methods: clean, as_dict | Every disagreement found by the differential checks; all lists empty on correct code. |
| [mark_text](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L163) | mark_text(mark: Mark) | A result's mark, written: its terms, its normal excess table, its filled triples. |
| [psi](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L173) | psi(fs: FState) | The twenty-second's cost of the assertions ('phi') plus the filled triples. |
| [nothing_mark](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L178) | nothing_mark(fs: FState) | The mark of the result asserting nothing on 'fs''s terms with its filled triples. |
| [check_results](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L187) | check_results(grouped: Grouped, check: FillingCheck, keeping_terms: int) | Every result: its round against its cost; its balance record on every state of it; told against the two records compared; blind against its description and against filling every triple; its least keeping sets by sums and by reading every set of terms; the exchange.  Returns counts of why results are not told. |
| [check_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L224) | check_counts(grouped: Grouped, check: FillingCheck) | The explored results by terms, assertions and filled triples against the independent count; the results with at most two terms against the twenty-third's closed form. |
| [check_changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L248) | check_changes(grouped: Grouped, check: FillingCheck) | Every change of every explored state: the round of a state is 'phi' plus its filled triples; a filling raises the cost of the result by exactly one; a change from a state asserting the fewest raises it by at most one; no change returns a state to its own result.  Returns how each kind moves the cost. |
| [check_embed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L269) | check_embed(grouped: Grouped, check: FillingCheck) | The twenty-third's exploration at the same bound, mapped in with nothing filled, against the results here with nothing filled; the seventh's and the first's pairs stay merged; forgetting the filled triples. |
| [check_read_back](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L290) | check_read_back(grouped: Grouped, check: FillingCheck) | The map back from a result's state against the map back from its mark; the first result answered "none". |
| [check_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L308) | check_reach(grouped: Grouped, check: FillingCheck) | The reachability criterion against a search along the changes, on every ordered pair of results. |
| [check_decide](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L369) | check_decide(plan: Plan, check: FillingCheck) | The sets of three terms, up to rewriting, with at most 'decide_terms' terms: the rank condition against a witness (verified) and, up to 'search_terms' terms, against a search over small excess tables. |
| [unseen_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L405) | unseen_rows(plan: Plan) | For every set of filled triples (each way round) up to rewriting with at most 'unseen_terms' terms: how many independent directions of the results it never tells (the excess tables modulo raising, less the rank of its sums around). |
| [check_readings](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L440) | check_readings(plan: Plan, check: FillingCheck) | Every reading at the small bound: its rounds against its cost formula; C-I2 and fillings last against the chosen reading; the chosen reading against the main exploration; C-F2 against the twenty-third; C-I3's cost and reachability failures. |
| [audit](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L484) | audit(bound: int=3, rounds: int=6, small: Plan \| None=None) | Every differential check at small bounds, writing nothing: the mutation gate's assay. |
| [check_whether](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L503) | check_whether(grouped: Grouped, check: FillingCheck) | The twenty-third's question, on the results with nothing filled: the record shows whether a result is the one asserting nothing (no assertion recorded exactly then); which records are shared by results kept by sets of terms of different sizes. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L536) | write_given(out: Path) | 'given.json': the empty beginning, and the witnesses the paper cites. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L627) | write_run(out: Path, bound: int, rounds: int, plan: Plan, check: FillingCheck) | All files of one exploration; returns its summary and fills 'check'. |
| [write_reach](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L767) | write_reach(out: Path, plan: Plan, check: FillingCheck) | 'reach_{tag}.csv': what each result reaches, by the criterion and by search. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L779) | write_log(out: Path, plan: Plan) | The full attempt log of a small exploration: each outcome state and its result. |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L799) | write_counts(out: Path, plan: Plan) | 'counts.csv': results by terms, assertions and filled triples, by the independent count. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/evidence.py#L812) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/twentyfifth/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/explore.py)

```text
Changes performed on states, the results formed afterwards (the twenty-third's reading C-E, with fillings).

Given by the seed
    Attempt every change, fewest additions first; 100 changes along each
    alternative, earlier changes on every alternative before later ones; a
    finite bound, the exact frontier, and what is complete within it.  The
    task: "Explore by performing changes on states, as the twenty-third's
    exploration does, and form the results afterwards."

Cited from the twenty-third derivation (`twentythird.explore`) and re-checked
    Its exploration runs the twenty-second's: every change of every state
    reached — each state a plain state (no pair asserted in both relations)
    in its least writing — round by round, bounded in terms and rounds, the
    states grouped afterwards into results.  It knows no filled triple, so it
    is written again here with the filled triples carried and the fifth kind
    attempted (`explore`); with at most two terms nothing can be filled and it
    is the twenty-third's (compared in `twentyfifth.evidence`).

Derived (paper, D5 and K2)
    The round of a state reached is its `phi` plus its filled triples: a
    change raises that by at most one, and additions then fillings reach it.
    A state of a result asserting the fewest is plain, so every result with
    at most `N` terms and cost at most `R` is formed, at the round of its
    cost, and its states reached in that round (`fewest_members`) are its
    states asserting the fewest with its filled triples.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/explore.py#L48) | order(fs: FState) | A fixed order on states, for reproducible output. |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/explore.py#L54) | state, change, raw, outcome, beyond; methods: | One attempted change: the state, the change, the state it reaches, and that state as explored. |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/explore.py#L65) | bound, rounds, depth, new_per_round, frontier, log; methods: | Everything recorded by 'explore_states'. |
| [explore_states](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/explore.py#L76) | explore_states(bound: int, rounds: int, keep_log: bool=False) | The states reached from the empty state, round by round, within 'bound' terms and 'rounds' rounds. |
| [Grouped](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/explore.py#L110) | states, round_of, members; methods: fewest_members, representative, ordered_marks, bound, rounds | The exploration of states, and the results formed from it. |
| [group](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/explore.py#L141) | group(states: Exploration) | Form the results from the states an exploration reached. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/explore.py#L151) | explore(bound: int, rounds: int, keep_log: bool=False) | The exploration of states from the empty state, then the results formed. |
| [performed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/explore.py#L156) | performed(expl: Exploration) | Every change within the bound of every state whose changes were attempted: the state, the change, the outcome, and the outcome as explored (plain, least writing). |
| [shortest_sequences](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/explore.py#L170) | shortest_sequences(grouped: Grouped) | Shortest sequences of changes to each result: counted along additions and fillings that raise the round by one, on the explored states, then added over the result's states asserting the fewest. |

## follows

[code/twentyfifth/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/follows.py)

```text
What does not follow: the earlier statements and this seed's, read on the states of a result.

Cited from the twenty-third derivation (`twentythird.follows`) and re-checked
(computed again)
    Its statements (`EARLIER`: the ninth's, about the assertions of a state;
    `HERE`: the result asserting nothing, unchanged by the exchange) are read on
    every state of a result asserting the fewest, with three verdicts: holds on
    all, fails on all, depends on the state.  The filled triples do not touch
    them.

Defined here
    Statements about the filled triples: some triple filled; every filled
    triple balances (not told); blind (no filling could tell the result);
    the exchange keeps the result (its assertions exchanged, its filled triples
    kept).  Each is the same on every state of a result.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [some_triple_filled](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/follows.py#L35) | some_triple_filled(fs: FState) | Some three terms are filled. |
| [every_filled_triple_balances](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/follows.py#L40) | every_filled_triple_balances(fs: FState) | Every filled triple balances: filled triples that do not balance do not tell the result from nothing. |
| [no_filling_tells_it](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/follows.py#L45) | no_filling_tells_it(fs: FState) | Every sum around three different terms is zero both ways round: no filling could tell the result. |
| [unchanged_by_exchange_with_fillings](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/follows.py#L50) | unchanged_by_exchange_with_fillings(fs: FState) | Exchanging the two relations, the filled triples kept, gives the same result. |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/follows.py#L65) | statement, wording, holds_at, fails_at, depends_at, results_where_it_depends; methods: in_every_result, independent | Where a statement first holds, fails, and depends on the state, among the explored results. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/follows.py#L86) | verdict(grouped: Grouped, statement: Callable[[FState], bool], name: str, wording: str) | Read 'statement' on every state asserting the fewest of every explored result. |
| [on_state](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/follows.py#L104) | on_state(statement: Callable[[DState], bool]) | A statement about the assertions, read on a state with filled triples. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/follows.py#L113) | verdicts(grouped: Grouped) | Verdicts for every statement tested: the earlier ones on the assertions, then this seed's. |

## leanreport

[code/twentyfifth/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/leanreport.py)

```text
Build `lean4_core/` (library `Twentyfifth`) and record the axioms of every theorem it proves.

Writes `evidence/twentyfifth/lean_axioms.txt`: the outcome of the build, a
scan of `lean4_core/` for `sorry`, `admit` and declared axioms, and the output
of `#print axioms` for every theorem of the library
(`Twentyfifth/Axioms.lean`).  The task allows only `propext` and
`Quot.sound`: the report is refused, not written, when a theorem depends on
anything else — `Classical.choice` included.

Cited from the twenty-second derivation (`twentysecond.leanreport`) and
re-checked (no change)
    `outside_allowed` (which lines of `#print axioms` fall outside the two
    allowed axioms), the allowed set and the pinned toolchain mention no
    library; `run`, `forbidden` and `_USES_SORRY` come from the first
    derivation's `xry.leanreport`.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/leanreport.py#L33) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build, the scan or the axioms fail. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/leanreport.py#L59) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/twentyfifth/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/orbits.py)

```text
Counting the results of the twenty-fifth seed without the exploration.

Derived (paper, D9)
    A result is a twenty-third result together with a set of filled triples,
    up to one rewriting of both.  Fix a twenty-third result `R` on `n` terms and
    the rewritings that keep it (its stabilizer, found on one of its excess
    tables); the results over `R` with `f` filled triples are the orbits of
    the `f`-sets of triples under that stabilizer, counted by averaging over
    it the sets each rewriting keeps — a set kept by a rewriting is a union of
    its cycles on the triples, so each cycle of length `L` contributes a factor
    `1 + x^L` (`fill_orbits`).  The cost of such a result is `n + w + f`, `w`
    the fewest assertions of `R`.

Cited from the twenty-third derivation (`twentythird.orbits`, `twentythird.state`)
and re-checked (computed again)
    The twenty-third results with `n` terms and fewest `w` are listed from every
    excess table of weight at most `w`, grouped by the twenty-third's mark
    (`classes`): its own listing, independent of the changes.  With at most two
    terms nothing can be filled and the twenty-third's closed form applies
    (`two_term_round_count`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [classes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/orbits.py#L37) | classes(n: int, weight: int) | The twenty-third results with 'n' terms and fewest at most 'weight': mark, fewest, a table of that weight. |
| [stabilizer](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/orbits.py#L48) | stabilizer(n: int, table: Table) | The rewritings of the terms that keep the twenty-third result of 'table'. |
| [fill_orbits](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/orbits.py#L54) | fill_orbits(n: int, group: list[tuple[int, ...]], most: int) | Orbits of the sets of 'f' filled triples, 'f = 0 … most', under the rewritings 'group'. |
| [counts_within](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/orbits.py#L81) | counts_within(bound: int, rounds: int) | The results within 'bound' terms and 'rounds' rounds, by "terms/assertions/filled" (non-zero only). |

## reach

[code/twentyfifth/reach.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/reach.py)

```text
Reachability between results under the twenty-fifth seed.

Derived (paper, D12; `lean4_core/Twentyfifth/Reach.lean`, `reach25_criterion`)
    A result reaches another exactly when the other has a term or the first is
    the empty state: remove every assertion, identify the terms down to one —
    a state with one term has nothing filled, so every filled triple is gone —
    add terms, add the other's plain part, fill its triples.  Every state along
    that path has no more terms, and no larger `phi` plus filled triples, than
    the larger of the two ends, so a search among the states of one
    exploration decides every pair within its bound (`reached_by_search`).

Chosen here
    The search runs on the explored states (plain, least writing): the
    twenty-second's sameness with the filled triples kept is respected by every
    change (the outcomes of one change on two such states are one such state),
    so reachability between them is reachability between states.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [reachable](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/reach.py#L27) | reachable(s: FState, t: FState) | Does the result of 's' reach the result of 't'?  Exactly when 't' has a term or 's' is empty. |
| [search_graph](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/reach.py#L32) | search_graph(grouped: Grouped) | The explored states one change away from each explored state (every change performed, the last round's included). |
| [reached_by_search](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/reach.py#L50) | reached_by_search(grouped: Grouped, graph: dict[FState, tuple[FState, ...]], mark: Mark) | The results reached from any state of the result 'mark', along the explored states, itself included. |

## readings

[code/twentyfifth/readings.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/readings.py)

```text
The unchosen readings of filling and balance, explored at a small bound.

Each reading changes one choice of the paper's §3 (`Reading`):

* C-F2: filling leaves the state as it was (`fill_changes_state=False`) — then
  every result is a twenty-third result, at the twenty-third's round;
* C-O2 / C-O3: three terms filled as a set, balancing both ways round / either
  way round; C-O4: every starting term a different filled triple;
* C-B2: going from `x` to `y` counts the assertions between them either way —
  a triple balances when its three two-way sums add up to zero;
* C-M2: fillings counted, like a multiplicity;
* C-I2: identifying drops every filled triple naming either term; C-I3: it keeps
  the triples left without three different terms;
* fillings attempted last.

`explore_reading` is written independently of `twentyfifth.explore` (it keeps
triples as plain tuples and writes them per reading), so run with the chosen
reading it is a second computation of the chosen exploration.

Derived (paper, D14)
    Under every reading but C-I3 the round of a result is the twenty-third's
    cost of its assertions plus its filled triples (counted under C-M2): a
    change raises that by at most one, and additions then fillings reach it.
    Under C-I2 and with fillings last the results and rounds are the chosen
    reading's; under C-F2 they are the twenty-third's.  Under C-I3 a triple
    left without three different terms is never lost and cannot be filled
    directly, so the cost formula fails and a result with a filled triple never
    reaches one with none (`i3_reach_failures`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Reading](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/readings.py#L62) | name, way_round, along, counted, identify, fills_last, fill_changes_state; methods: | One reading of filling and balance. |
| [balances_under](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/readings.py#L111) | balances_under(reading: Reading, state: DState, t: Trip) | Does the filled triple 't' balance under the reading? |
| [ReadingRun](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/readings.py#L204) | reading, bound, rounds, depth, round_of, first; methods: cost, per_round, told | One reading explored: the states reached, the results formed, their rounds and first states. |
| [explore_reading](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/readings.py#L229) | explore_reading(reading: Reading, bound: int, rounds: int) | The states reached from the empty state under the reading, and the results formed afterwards. |
| [i3_reach_failures](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/readings.py#L256) | i3_reach_failures(run: ReadingRun) | Under C-I3, from every result with a filled triple: how many such results reach a result with none (along the explored states), and how many there are. |

## state

[code/twentyfifth/state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py)

```text
Filled triples, the states that carry them, the five kinds of change, and the balance record.

Given by the twenty-fifth seed
    The twenty-third's sentences, word for word, except that the list of the
    kinds of change gains a fifth — "filling three different terms" — and one
    sentence is added: "Three filled terms `x`, `y`, `z` balance when, going
    from `x` to `y` to `z` and back to `x`, as many assertions are written
    with `r` as with `s`, each counted as often as it is asserted; for every
    result, record which filled terms balance."

Cited from the twenty-second and twenty-third derivations and re-checked
    The two-relation state (`DState`, no names), `plain`, `excess`,
    `written`, raising, `normal_table`, `rewrite_table`, `excess_table`, the
    sum around three terms (`around`), the sums that show a result is not the
    one asserting nothing (`nothing_certificate`) and the twenty-third's mark
    of a result (`result_key`) are about states and the four kinds of change
    or about the twenty-third's sameness, which this seed repeats word for
    word: imported as they are (no change).  The ninth's `Change`, `changes`
    and `perform` are the four kinds on states: imported, and the filled
    triples carried alongside.

Chosen here (readings of the paper)
    * C-F1: a state carries its filled triples; filling three different
      terms makes them a filled triple and changes nothing else; filling a
      triple already filled changes nothing and is not a change.
    * C-O1: a filled triple keeps the order in which its terms are gone round;
      `x, y, z` is `y, z, x` and `z, x, y`, and `x, z, y` is another filled
      triple.  Written from its least term (`way_round`).
    * C-B1: going from `x` to `y` goes along `xry` and `xsy`; the triple
      balances when `e(x, y) + e(y, z) + e(z, x) = 0` (`balances`).
    * C-M1: a triple is filled or not.
    * C-I1: identifying two terms replaces both by one term in every filled
      triple too; a triple left without three different terms is dropped, two
      that become one are one (`carry`).
    * C-A: fillings are attempted with the changes adding nothing — after the
      removals, before a term (`changes`).
    * Sameness: a rewriting of the terms carries the filled triples; pairs
      asserted together and raising do not touch them.  So a result is its
      twenty-third result and its filled triples, up to one rewriting of both
      (`result_mark`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [way_round](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L93) | way_round(x: int, y: int, z: int) | The triple gone round 'x → y → z → x', written from its least term. |
| [oriented_triples](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L102) | oriented_triples(n: int) | Every filled triple possible on 'n' terms: each three terms, both ways round, in order. |
| [FState](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L112) | state, filled; methods: n, key | A state of the seed: the two relations' multiplicities, and the filled triples (sorted, each once). |
| [empty25](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L141) | empty25() | The beginning: no terms, nothing asserted, nothing filled. |
| [embed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L146) | embed(state: DState) | A state of the twenty-third seed read as a state of this seed with nothing filled. |
| [written25](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L151) | written25(fs: FState) | The state in the seed's notation, its filled triples after it ('filled abc' goes a → b → c → a). |
| [Filling](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L161) | x, y, z; methods: written | The fifth kind of change: filling the three different terms 'x', 'y', 'z', gone round in that order. |
| [is_addition](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L178) | is_addition(change: Change25) | Does the change add a term or an assertion?  (A filling adds neither.) |
| [carry](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L183) | carry(n: int, filled: Iterable[Triple], u: int, v: int) | The filled triples after identifying the terms 'u &lt; v' of 'n' (reading C-I1). |
| [changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L194) | changes(fs: FState) | Every change of the state, fewest additions first (reading C-A).  Identifications, removals in 'r', in 's' (the ninth's), then every triple not yet filled, then a term, then the additions in 'r', in 's'. |
| [perform](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L208) | perform(fs: FState, change: Change25) | The outcome of a change. |
| [plain_state](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L221) | plain_state(fs: FState) | The same result's state with every pair asserted together taken out (the filled triples kept). |
| [rename_triples](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L226) | rename_triples(filled: Iterable[Triple], p: Sequence[int]) | The filled triples with term 't' written as 'p[t]'. |
| [rewrite25](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L231) | rewrite25(fs: FState, p: Sequence[int]) | The state with term 't' written as 'p[t]', in both relations and in the filled triples. |
| [canonical_state](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L247) | canonical_state(fs: FState) | The least writing of the state (its multiplicities and filled triples together). |
| [result_mark](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L272) | result_mark(fs: FState) | The mark of the result of 'fs': equal exactly for two states that are one result. |
| [forget_marks](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L293) | forget_marks() | Empty the caches of least writings and marks; returns how many entries they held. |
| [align](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L301) | align(fs: FState, target: FState) | A rewriting of 'fs' that is the same result as 'target' at 'target''s writing. |
| [balances](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L312) | balances(fs: FState, t: Triple) | Going round 't', as many assertions written with 'r' as with 's' (each counted as often as asserted). |
| [balance_record](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L318) | balance_record(fs: FState) | Which filled triples balance: every filled triple with its verdict. |
| [unbalanced](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L323) | unbalanced(fs: FState) | The filled triples that do not balance. |
| [nothing_with](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L328) | nothing_with(fs: FState) | The result asserting nothing on the same terms, with the same filled triples. |
| [swap25](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/state.py#L334) | swap25(fs: FState) | The two relations exchanged; the filled triples kept. |

## told

[code/twentyfifth/told.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py)

```text
Which results filled triples that do not balance tell from a result asserting nothing, and which they cannot.

Derived (paper, D3–D6; `lean4_core/Twentyfifth/Balance.lean`, `Blind.lean`)
    * A result asserting nothing balances every filled triple, so a result is
      told from the result asserting nothing on as many terms (with the same
      filled triples) by filled triples that do not balance exactly when one
      of its filled triples does not balance (`told`).  The direct reading —
      the two records compared — is `record_differs_from_nothing`.
    * Not told: every result with nothing filled; a result differing from
      nothing only at loops (a loop is never gone along); a result whose sums
      around the filled triples are zero while another sum is not
      (`why_not_told`).
    * Blind (no filling tells it): every sum around three different terms,
      both ways round, is zero (`blind`).  What that forces on the two-way
      sums (`blind_by_description`): with three terms, they add up to zero;
      with four, they are equal on the two pairs of each split of the terms
      and the three values add up to zero; with five or more, they are zero.
    * With every loop and two-way sum zero, a set of filled triples decides
      (every such result balancing them all is the one asserting nothing)
      exactly when their sums around have rank `C(n − 1, 2)` on the excesses
      with every two-way sum zero (`decides`); when it does not, an integer
      witness balancing them all and not the result asserting nothing exists
      (`undecided_witness`).
    * The least sets of terms keeping a result from being the one asserting
      nothing (the task's words, reading of the paper): a term with a loop;
      two terms with every loop zero and their two-way sum not; three terms
      with every loop and two-way sum among them zero and their sum around
      not (`keeping_sets`).  Found again by reading the result on every set
      of terms (`keeping_sets_by_restriction`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [told](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L59) | told(fs: FState) | Is some filled triple not balanced? |
| [record_differs_from_nothing](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L64) | record_differs_from_nothing(fs: FState) | Does the record of which filled triples balance differ from that of the result asserting nothing on the same terms with the same filled triples? |
| [blind](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L74) | blind(state: DState) | Every sum around three different terms, both ways round, zero: no filling tells the result. |
| [blind_by_description](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L84) | blind_by_description(state: DState) | Blind, read from what it forces on the two-way sums, and the sums around one way round. |
| [why_not_told](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L100) | why_not_told(fs: FState) | Why a result is not told: it asserts nothing, nothing is filled, it differs from nothing only at loops, it is blind, or its sums around are not zero only off the filled triples.  'told' for a told result. |
| [restrict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L118) | restrict(state: DState, terms: Sequence[int]) | The state read on some of its terms alone (their assertions among themselves), terms renumbered in order. |
| [keeping_sets](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L127) | keeping_sets(state: DState) | The least sets of terms keeping the result from being the one asserting nothing, read from its sums. |
| [keeping_sets_by_restriction](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L143) | keeping_sets_by_restriction(state: DState, most: int \| None=None) | The same sets found by reading the result on every set of terms (up to 'most' terms) and keeping the least ones whose reading is not the result asserting nothing. |
| [rank](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L158) | rank(rows: Sequence[Sequence[int]]) | The rank of whole-number rows over the fractions (exact). |
| [antisymmetric_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L176) | antisymmetric_rows(n: int, triples: Iterable[Triple]) | The sums around the triples, read on excesses with every two-way sum zero (one value per pair 'x &lt; y'). |
| [decides](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L192) | decides(n: int, triples: Iterable[Triple]) | With every loop and two-way sum zero, does balancing these triples force the result asserting nothing? |
| [undecided_witness](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/twentyfifth/told.py#L226) | undecided_witness(n: int, triples: Sequence[Triple]) | A whole-number excess table with every loop and two-way sum zero, balancing every triple given, that is not the result asserting nothing; 'None' when there is none (the triples decide). |
