# Python package reference: xry

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

This page inventories syntax-level definitions and source documentation. It does not promise a stable external API or identify Python with Lean. Imported/re-exported names may be defined in a parent package; follow those links and the derivation's re-check column.

## __init__

[code/xry/__init__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/__init__.py)

```text
xry: terms, assertions `xry`, changes, obstructions, and their exploration.

The vocabulary follows `prompt/seed_prompt.md`. Each module's docstring says
which of its notions are given by the seed and which are readings chosen here.
```

No public top-level function or class is defined in this module; inspect imports, exports, and module entry behavior in its source.

## __main__

[code/xry/__main__.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/__main__.py)

```text
`python -m xry`: regenerate the computed files of `evidence/`.

With `--check`, regenerate into a temporary folder instead and compare the
result with `--out`, byte for byte, in both directions.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/__main__.py#L17) | run_ok(run: dict[str, object]) | Every check of one exploration passes (an empty comparison does not count). |
| [shared_ok](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/__main__.py#L31) | shared_ok(summary: dict[str, object]) | The checks that are not tied to one exploration pass. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/__main__.py#L41) | main(argv: Sequence[str] \| None=None) | Write (or check) the evidence and print the one-line outcome of every check. |

## changes

[code/xry/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py)

```text
Changes, obstructions, and the ways an obstructed change can be answered.

Given by the seed
    A change is exactly one of: identifying two terms; removing an assertion;
    adding a term; adding an assertion.  Identifying two terms replaces both
    by one term in every assertion.  A change that makes some `xrx` asserted
    is obstructed.  An obstructed change must be answered: remove the
    obstruction, or build structure by further changes.  A refused change is
    recorded and changes nothing.

Derived (proofs in the paper and in `lean4/`)
    * Only two kinds of change can be obstructed: adding `xrx` itself, and
      identifying two terms `x`, `y` while `xry` or `yrx` is asserted.
    * Removing the obstruction is possible only for an identification, and
      only by removing the assertions between the two terms.

Chosen here
    * Adding an assertion that is already asserted, removing one that is
      not, and identifying a term with itself change nothing, so they are
      not changes.
    * A new term comes with no assertion; an added assertion is between
      terms that are already there.
    * "Build structure" is read as: by additions only, reach a legal state
      from which identifying the added terms back would give exactly the
      would-be outcome of the obstructed change (`is_build_of` checks this).
      Fewest additions first.  For an obstructed identification the state
      itself is such a build, with no addition.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Kind](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L39) | ; methods: | The four kinds of change, in the seed's order. |
| [Change](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L49) | kind, x, y; methods: additions, written | One change.  'x', 'y' are the terms it mentions (none for ADD_TERM). |
| [changes](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L76) | changes(state: State) | Every change that can be attempted on 'state', fewest additions first.  Order: identifications, removals (no addition); then adding a term; then adding an assertion (one addition each) -- the seed's own order of kinds. |
| [identification_map](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L95) | identification_map(n: int, x: int, y: int) | Where each of 'n' terms goes when 'x &lt; y' are replaced by one term.  The one term is written 'x'; terms after 'y' move down by one. |
| [perform](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L105) | perform(state: State, change: Change) | The outcome of 'change', legal or not.  Nothing else is a change. |
| [obstruction](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L125) | obstruction(state: State, change: Change) | The assertions that would become some 'xrx'; empty when unobstructed.  For an identification of 'x' and 'y': those of 'xry', 'yrx' that are asserted.  For adding 'xrx': that assertion itself. |
| [AnswerKind](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L139) | ; methods: | What can be done about an obstructed change. |
| [Answer](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L148) | kind, further, completes, result; methods: performed | One way to deal with an obstructed change.  'further' are the further changes, in order, each unobstructed where it is performed.  'completes' says whether the obstructed change itself is then performed.  'result' is the legal state reached. |
| [answers](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L167) | answers(state: State, change: Change) | Every answer kept for an obstructed 'change' on a legal 'state'.  Refusal is always there.  Removing the obstruction exists only for an identification.  Building: for an identification, the state itself; for adding 'xrx', the two builds with fewest additions (one term and one assertion), 'x r x'' and 'x' r x'. |
| [one_term_builds](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L199) | one_term_builds(state: State, x: int) | Every build answering 'add 'xrx'' that adds exactly one term 'x''.  'x'' is written 'state.n'.  At least one of 'x r x'', 'x' r x' is asserted; each assertion of 'x' with another term may be repeated for 'x''; nothing else is added.  There are '3 \* 2\*\*d' of them, 'd' being the number of assertions that mention 'x'. |
| [is_build_of](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py#L225) | is_build_of(built: State, state: State, change: Change) | Is 'built' a build answering the obstructed 'change' on 'state'?  It must be legal, contain 'state' unchanged, and identifying each added term with the term it stands for must give exactly the would-be outcome of 'change'.  For adding 'xrx' the added terms stand for 'x'; for an identification nothing is added and the map is the identification. |

## cost

[code/xry/cost.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/cost.py)

```text
The fewest changes that reach a result, in closed form.

Derived (paper, Theorem on cost; lower bound also in `lean4/`)
    Let a state have `n` terms and `m` assertions, and let what is given have
    `n0 = 2` terms and `m0` assertions (`m0 = 1` without `bra`, `2` with).
    Count the *destroyed givens* of the state: each given assertion between
    the named terms that is no longer asserted, plus one if `a` and `b` have
    been identified (then every given assertion is destroyed too).  Then

        fewest changes = (n + m) - (n0 + m0) + 2 * destroyed.

    Under FREE sameness the names may be placed at will, so the fewest
    changes is the least value over all placements; `cost_free` gives it
    in closed form and `cost_free_by_placement` by trying every placement.

Computed
    `xry.evidence` compares these formulas with the explored rounds.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [given_size](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/cost.py#L25) | given_size(bra: bool) | Terms plus assertions of what is given, under the alternative for 'bra'. |
| [destroyed](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/cost.py#L30) | destroyed(state: State, bra: bool) | How many givens a state with names has destroyed. |
| [cost_anchored](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/cost.py#L41) | cost_anchored(state: State, bra: bool) | Fewest changes from what is given to 'state', names kept. |
| [has_two_way](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/cost.py#L46) | has_two_way(state: State) | Are some 'xry' and 'yrx' both asserted? |
| [cost_free](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/cost.py#L51) | cost_free(state: State, bra: bool) | Fewest changes from what is given to 'state', any rewriting allowed. |
| [cost_free_by_placement](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/cost.py#L67) | cost_free_by_placement(state: State, bra: bool) | 'cost_free' computed the long way: the best placement of the names. |
| [cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/cost.py#L78) | cost(state: State, bra: bool) | Fewest changes to 'state' under the sameness its names imply. |

## evidence

[code/xry/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py)

```text
Writes `evidence/`: every file is a pure function of the code, so it is regenerable.

Run `python -m xry` from the repository root (with `code/` on the path).
No file holds a date, a duration, or a machine name.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Plan](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L25) | free_bound, anchored_bound, log_bound, rounds, layers_upto, count_upto; methods: bound | The declared bounds of one evidence run. |
| [alternative](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L40) | alternative(bra: bool) | The name of an initial alternative in file names and tables. |
| [states_on_given_terms](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L57) | states_on_given_terms() | Every legal state on the terms 'a', 'b' alone in which 'arb' is asserted. |
| [attempt_record](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L78) | attempt_record(rec: Attempt, round_: int) | One attempt as the seed asks: the change, the obstruction, the answer. |
| [write_given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L103) | write_given(out: Path) | 'given.json': the alternatives for what is given, and every attempt on them. |
| [result_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L145) | result_rows(expl: Exploration, bra: bool) | One row per result: what it adds to what is given, when it appears, its cost. |
| [added_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L189) | added_rows(expl: Exploration) | Results grouped by (terms added, assertions added), fewest additions first. |
| [frontier_rows](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L198) | frontier_rows(expl: Exploration) | One row per frontier state, with how many of its attempts leave the bound. |
| [write_run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L216) | write_run(out: Path, sameness: Sameness, bra: bool, plan: Plan) | All files of one exploration; returns its summary. |
| [write_log](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L323) | write_log(out: Path, sameness: Sameness, bra: bool, plan: Plan) | The full attempt log of a small exploration (bound 'plan.log_bound'). |
| [write_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L334) | write_counts(out: Path, plan: Plan) | 'counts.csv': legal states by terms and assertions, by independent count. |
| [check_free_cost](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L355) | check_free_cost(bound: int) | Compare the closed form for FREE cost with the best placement of names.  Returns how many (state, alternative) pairs were compared, and the keys of those where the two disagree. |
| [compare_evidence](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L372) | compare_evidence(committed: Path, fresh: Path) | How a committed evidence folder differs from a fresh regeneration of it.  'lean_axioms.txt' is written by 'xry.leanreport', not by this module, so it and its manifest line are left out of the comparison. |
| [write_manifest](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L399) | write_manifest(out: Path) | 'MANIFEST.sha256': a hash for every other file in 'out'. |
| [write_all](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/evidence.py#L410) | write_all(out: Path, plan: Plan) | Write every computed evidence file into 'out'; return the summary. |

## explore

[code/xry/explore.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py)

```text
Attempting every change on every alternative, round by round.

Given by the seed
    Attempt every change, fewest additions first.  Attempt 100 changes along
    each alternative, finishing earlier changes on every alternative before
    later ones.  Do not invent a change to reach 100.  If the alternatives
    exceed what can be completed, declare a finite bound, export the exact
    frontier, and prove what is complete within it.

Chosen here
    * An alternative is a result (a legal state, up to sameness) together
      with the changes that can be attempted on it.
    * Round `k` attempts every change on every result first reached in
      round `k - 1`, so each change on each result is attempted exactly once,
      in the round after the result is reached.  Attempting it again in a
      later round would repeat a known outcome.  Within a result, changes are
      taken fewest additions first; results are taken in a fixed order.
      Each performed change counts one; a refused change is an attempt of its
      round and changes nothing.
    * The declared bound is on the number of terms.  The frontier lists,
      for every attempt whose outcome or whose answer has more terms than the
      bound, one entry for the outcome and one for each such answer.

Derived (paper, Theorem on answers)
    Every answer to an obstructed change is a sequence of unobstructed
    changes, so answers reach no result that unobstructed changes do not
    reach.  The exploration therefore spreads along unobstructed changes and
    *checks* the answers afterwards (`check_answers`).
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [order](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py#L39) | order(state: State) | A fixed order on states, for reproducible output. |
| [Attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py#L46) | state, change, obstruction, outcome, beyond, answers; methods: | One attempted change: the change, the obstruction, the outcome or answers.  'outcome' is the result (least writing) of an unobstructed change within the bound; it is 'None' for an obstructed change and for an outcome beyond the bound ('beyond'). |
| [Exit](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py#L63) | state, change, by; methods: | A frontier entry: an attempt that leaves the bound, and how. |
| [Exploration](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py#L72) | start, bound, rounds, depth, new_per_round, attempts_per_round, obstructed_per_round, frontier, log; methods: last_new_round | Everything recorded by 'explore'. |
| [attempt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py#L91) | attempt(state: State, change: Change, bound: int) | Attempt 'change' on the legal 'state' and record what happens. |
| [explore](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py#L102) | explore(start: State, bound: int, rounds: int=100, keep_log: bool=False) | Explore from 'start', keeping every result with at most 'bound' terms. |
| [AnswerCheck](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py#L154) | obstructed, answers_within, answers_beyond, failures; methods: | Totals of 'check_answers'. |
| [check_answers](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py#L163) | check_answers(expl: Exploration) | Check that no answer reaches anything the unobstructed changes do not.  For every obstructed attempt on every explored result and every answer within the bound: the answer's result is an explored result, reached no later than the round of the state plus the changes the answer performs. |
| [rigid](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py#L188) | rigid(state: State) | Is every identification on 'state' obstructed (and is there one)? |

## follows

[code/xry/follows.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py)

```text
Statements about a state, and witnesses that they do not follow.

Computed.  A statement *does not follow* when some result satisfies it and
some result violates it.  For each statement below the exploration is
searched for the earliest result where it holds and the earliest where it
fails.  A statement found to hold in every explored result is only reported
as such; whether it holds in every result at all needs a proof (paper).

The statements are about the asserting of `xry` only.  None of them is
given by the seed; they are candidates a reader might expect.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [bra_asserted](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L28) | bra_asserted(state: State) | 'bra' is asserted. |
| [arb_asserted](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L34) | arb_asserted(state: State) | 'arb' is asserted. |
| [names_apart](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L40) | names_apart(state: State) | 'a' and 'b' are two terms. |
| [both_ways_always](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L46) | both_ways_always(state: State) | Whenever 'xry' is asserted, 'yrx' is asserted. |
| [both_ways_never](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L51) | both_ways_never(state: State) | Never are 'xry' and 'yrx' both asserted. |
| [passes_on](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L56) | passes_on(state: State) | Whenever 'xry' and 'yrz' are asserted, 'xrz' is asserted. |
| [any_two_related](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L63) | any_two_related(state: State) | For any two terms 'x', 'y': 'xry' or 'yrx' is asserted. |
| [every_term_first](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L69) | every_term_first(state: State) | Every term 'x' has some 'xry' asserted. |
| [every_term_mentioned](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L75) | every_term_mentioned(state: State) | Every term occurs in some asserted assertion. |
| [exactly_two_terms](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L81) | exactly_two_terms(state: State) | There are exactly two terms. |
| [something_asserted](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L86) | something_asserted(state: State) | Some assertion is asserted. |
| [at_least_one_term](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L91) | at_least_one_term(state: State) | There is at least one term. |
| [no_xrx](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L96) | no_xrx(state: State) | No 'xrx' is asserted. |
| [Verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L122) | statement, wording, in_given, holds_at, holds_round, fails_at, fails_round; methods: follows_within_bound, independent | Where a statement first holds and first fails in an exploration. |
| [verdict](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L144) | verdict(expl: Exploration, statement: Statement) | Earliest results (round, then fixed order) where 'statement' holds / fails. |
| [verdicts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/follows.py#L164) | verdicts(expl: Exploration) | Verdicts for every statement that makes sense for the exploration. |

## gate

[code/xry/gate.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/gate.py)

```text
`python -m xry.gate coverage.json`: line and branch coverage, and evidence fully covered.

Line and branch coverage each at least 95% -- `coverage` reports one combined
figure, and the task asks for both, so they are read separately from the JSON
report.

On top of the 95% floor, every `code/**/evidence.py` must be *fully* covered,
line and branch.  Each derivation's `evidence.py` holds families of
differential checks: a computed value against a closed form, a criterion
against a search, one derivation against the last.  Each such check has a
branch that records a disagreement, and on correct code that branch never
runs -- so it is dead, and a regression that makes the check vacuous passes
green.  The guard against that is an injection test that forces the
disagreement and proves the branch fires; the discipline is that every check
has one.  It slipped in three successive derivations, each shipping a check
whose failure branch no test drove, caught only by a reader watching the
coverage of one file.  This gate makes that a hard failure instead: a dead
branch is an uncovered line, and an evidence module is not allowed to have
one.  A line that is genuinely unreachable is exempted deliberately with
`# pragma: no cover`, never left silently uncovered.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [rates](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/gate.py#L34) | rates(totals: Mapping[str, int]) | (line %, branch %) from the 'totals' of a coverage JSON report. |
| [uncovered_evidence](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/gate.py#L41) | uncovered_evidence(report: Mapping[str, Any]) | 'code/\*\*/evidence.py' modules with a line or branch no test ran, path -&gt; what is missing.  A dead differential-check branch -- a disagreement or mismatch path that no input triggers -- is exactly such a line.  Requiring the evidence modules to be fully covered turns it into a gate failure until an injection test drives the branch, or a deliberate '# pragma: no cover' marks it unreachable. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/gate.py#L62) | main(argv: Sequence[str] \| None=None) | Print both rates; fail if either is below the threshold or an evidence module is not fully covered. |

## leanreport

[code/xry/leanreport.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/leanreport.py)

```text
`python -m xry.leanreport`: build `lean4/` and record what its theorems rest on.

Writes `evidence/lean_axioms.txt`: the outcome of `lake build`, the output of
`#print axioms` for every cited theorem (the file `H3V7N5QF/Axioms.lean`), and
a scan of the Lean sources for `sorry`, `admit`, and declared axioms.

The report is refused, not written, when the build warns that a declaration
uses `sorry`, or when a cited theorem depends on anything outside
`STANDARD_AXIOMS`: the axiom output itself is checked, not only the sources.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [run](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/leanreport.py#L37) | run(cmd: Sequence[str], cwd: Path) | Run a command; return its exit code and combined output (decoded as UTF-8). |
| [nonstandard](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/leanreport.py#L45) | nonstandard(axioms: str) | Every line of '#print axioms' output that is not a report within 'STANDARD_AXIOMS'. |
| [forbidden](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/leanreport.py#L62) | forbidden(lean_dir: Path) | 'file: word' for every 'sorry', 'admit', or declared axiom outside comments. |
| [report](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/leanreport.py#L74) | report(lean_dir: Path, runner: Runner=run) | The text of 'lean_axioms.txt'.  Raises if the build or the scan fails. |
| [main](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/leanreport.py#L99) | main(argv: Sequence[str] \| None=None, runner: Runner=run) | Write the report and refresh the manifest. |

## orbits

[code/xry/orbits.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/orbits.py)

```text
Counting legal states up to sameness without listing them.

Computed.  The method (orbit counting: average, over all rewritings of `n`
terms, the number of legal states a rewriting leaves unchanged) is independent
of the exploration in `xry.explore`; agreement between the two is the
completeness certificate for the exploration within its bound.

A rewriting with cycle lengths `parts` permutes the ordered pairs of distinct
terms; a legal state is left unchanged exactly when its asserted pairs are a
union of cycles of that permutation.  So the states left unchanged, counted
by number of assertions, are the coefficients of a product of `(1 + t**L)`
over the pair cycles, `L` being the cycle length.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [partitions](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/orbits.py#L26) | partitions(n: int) | Cycle-length lists of rewritings of 'n' terms (non-increasing). |
| [class_size](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/orbits.py#L40) | class_size(parts: tuple[int, ...]) | How many rewritings have exactly these cycle lengths. |
| [pair_cycles](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/orbits.py#L49) | pair_cycles(parts: tuple[int, ...], one_way: bool) | Cycle lengths (with multiplicity) of the pairs under a rewriting.  'one_way=False': cycles of ordered pairs of distinct terms. 'one_way=True': cycles of unordered pairs that can carry an assertion one way only and stay unchanged (a pair turned around by the rewriting cannot, and is left out). |
| [expand](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/orbits.py#L69) | expand(cycles: dict[int, int], weight: int, degree: int) | Coefficients up to 'degree' of the product of '(1 + weight \* t\*\*L)\*\*e'. |
| [count_free](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/orbits.py#L97) | count_free(n: int, degree: int \| None=None) | Legal states with 'n' terms up to FREE sameness, by assertions 'm'. |
| [count_one_way](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/orbits.py#L108) | count_one_way(n: int, degree: int \| None=None) | As 'count_free', keeping only states with no 'xry' and 'yrx' together. |
| [count_named](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/orbits.py#L119) | count_named(n: int, degree: int \| None=None) | Legal states with 'n' terms and names, up to ANCHORED sameness.  Split by how 'a' and 'b' stand to each other ('NAMED_KINDS'), then by number of assertions.  A rewriting keeps the names only if it keeps the named terms; the pairs 'ab', 'ba' are then cycles of length one. |
| [count_states](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/orbits.py#L146) | count_states(sameness: Sameness, n: int) | All legal states with 'n' terms up to 'sameness', by assertions. |
| [layer_counts](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/orbits.py#L161) | layer_counts(sameness: Sameness, bra: bool, upto: int) | How many results need exactly 'k' changes, for 'k = 0..upto'.  Uses the closed form of 'xry.cost' (a theorem), not an exploration, so it is exact with no bound on the number of terms: a result needing 'k' changes has at most 'k + 2' terms and at most 'k + 4' assertions. |

## state

[code/xry/state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/state.py)

```text
States and sameness.

Given by the seed
    Terms are written with letters.  An assertion `xry` has a first term `x`
    and a second term `y`.  `arb` is asserted.  For no term `x` may `xrx` be
    asserted.  Whether `bra` is asserted is not given.  Two results that
    differ only in how their terms are written are the same result.

Chosen here (the seed is silent; the unchosen readings are in the paper)
    * An assertion is either asserted or not (no multiplicity).
    * What is given has exactly the terms `a` and `b`.
    * Sameness is computed under two readings, both kept:
      FREE      any rewriting of terms, `a` and `b` included;
      ANCHORED  rewritings that keep the writing of `a` and of `b`.
      Under ANCHORED a state remembers which terms carry the names `a`, `b`
      (one term may carry both after an identification).

A `State` may hold some `xrx`; then it is not legal.  Illegal states only
appear as the would-be outcome of an obstructed change, never as a result.
```

| Definition | Signature or fields | Source documentation |
| --- | --- | --- |
| [Sameness](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/state.py#L37) | ; methods: | The two readings of 'differ only in how their terms are written'. |
| [letter](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/state.py#L44) | letter(index: int) | Write the 'index'-th term with letters (bijective base 25, no 'r'). |
| [State](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/state.py#L58) | n, mask, names; methods: of, pairs, m, has, loops, legal, related, key, term_writing, written | 'n' terms written 0..n-1, asserted pairs as a bit mask, optional names.  Bit 'x \* n + y' of 'mask' is set exactly when 'xry' is asserted. 'names', when present, gives the terms that carry the names 'a' and 'b'. |
| [rewrite](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/state.py#L190) | rewrite(state: State, p: tuple[int, ...]) | The same state with term 't' written as 'p[t]'. |
| [canonical](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/state.py#L201) | canonical(state: State) | The least writing of 'state'; equal exactly for same states.  With 'names' the rewriting carries the names along (ANCHORED); without names every rewriting counts (FREE). |
| [same](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/state.py#L223) | same(s: State, t: State) | Do 's' and 't' differ only in how their terms are written? |
| [given](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/state.py#L230) | given(bra: bool, sameness: Sameness) | What is given, under one of the two alternatives for 'bra'.  Terms 'a' (written 0) and 'b' (written 1); 'arb' asserted; 'bra' asserted or not according to the alternative. |
| [added](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/state.py#L246) | added(state: State) | How many terms and assertions 'state' adds to what is given.  A negative number means that the state has fewer than what is given. |
