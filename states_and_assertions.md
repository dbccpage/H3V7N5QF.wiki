# States and assertions

## The first Python state

`xry.state.State` is a frozen dataclass containing a term count `n`, an assertion bit mask, and optional designated names. Bit `x*n+y` says whether `xry` is asserted. `State.of` builds a state from pairs; `pairs`, `m`, `has`, `loops`, and `legal` inspect it.

The datatype can represent an illegal state. That is useful for a would-be obstructed outcome. Such a representation is not automatically a legal reached result. Legality in the first model means no diagonal assertion `xrx`.

| Field | Meaning | Boundary |
| --- | --- | --- |
| `n` | Number of terms | Representation may permit zero even where the first seed's reachable results do not |
| `mask` | Asserted ordered pairs | Must fit the term range |
| `names` | Terms carrying `a`, `b`, when retained | One term may carry both after identification |

The first seed has two initial alternatives: `arb` without `bra`, and `arb` with `bra`. They remain separate starting cases. `given(bra, sameness)` constructs the appropriate model state.

## Writing and internal representation

Integer indices implement the finite model; `letter` and `written` render its terms and assertions. A change of writing is not necessarily a change in the seed's list. FREE and ANCHORED sameness determine which writings represent one result.

The plain bit-mask state is not the representation used by every later derivation. Multiplicity packages use count tuples; two-relation states carry separate `r` and `s` tables; later filling/feedback packages add state fields.

## Later distinctions

An empty beginning is introduced explicitly in the seventh and ninth seeds. The sixth removes the earlier ban rather than proving illegal states legal in the old model. The twenty-second changes sameness through paired cancellation, not the underlying two-relation state datatype. The twenty-third adds raising to sameness. The twins add filling to state and changes.

These are different experiments, not silent reinterpretations of `State.legal`. An implementation can import a parent datatype while proving new results about a different `Step`, `Same`, or reachability relation.

Source: [xry/state.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/state.py), [first derivation](derivation_first), [Python xry reference](python_xry).
