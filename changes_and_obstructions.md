# Changes, obstructions, and answers

## The first four kinds

| Kind | Operation | Typical boundary |
| --- | --- | --- |
| Identify | Replace two terms by one throughout assertions | Can turn a connecting assertion into forbidden `xrx` |
| Remove assertion | Delete an asserted pair | Removing an absent pair is not a change |
| Add term | Add a fresh term with no assertion | May exceed the exploration's term bound |
| Add assertion | Assert a previously absent pair | Adding `xrx` is obstructed in the first seed |

`changes(state)` enumerates attempts in a deterministic “fewest additions first” order. `perform` computes the would-be outcome, **legal or not**. `obstruction` identifies the assertions causing the first model's obstruction. Calling `perform` is therefore not equivalent to accepting a legal transition.

## Answer records

`Answer` records an answer kind, further changes, whether the original attempt completes, and the resulting legal state. Refusal is always an available record in the first implementation; it changes nothing. Clearing an identification removes the assertions between the two terms before performing it. The chosen build reading supplies legal constructions whose subsequent identification recovers the would-be outcome.

The first paper proves the scoped answer/result relationship: answers add records but do not enlarge the set of results beyond sequences of unobstructed changes. That conclusion is about its answer interpretation, not every later seed's response mechanism.

```text
attempt a named change
       |
  obstructed? ---- no ---> legal outcome / bound exit
       |
      yes
       |
refusal | clear obstruction | chosen build
       |
explicit record of further performed changes and completion
```

## Changes across the sequence

The second removes removal; the third further restricts the alphabet. Later seeds reinstate changes on counted assertions, permit loops, add another relation, or alter obstruction handling. The twenty-first explicitly refuses an obstructed change. Filling becomes an additional change only when the twin seeds name it.

One seed's no-op convention, persistence theorem, or impossibility result cannot be carried into another without the required re-check. In particular, the counterfactual state of an obstructed attempt is not an automatically reached state, and a refused attempt is not a performed change.

Source: [xry/changes.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/changes.py), [first paper](derivation_first), [seed diffs](derivation_index).
