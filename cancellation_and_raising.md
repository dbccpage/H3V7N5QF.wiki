# Cancellation and raising

## Twenty-second: paired cancellation

The seed adds a sameness clause for an `xry` and an `xsy` asserted together. Under chosen reading C-J1, this acts on one ordered pair, including a loop. Two states represent one result when they have the same term count and, after one rewriting, identical pairwise excesses.

The plain representative subtracts the common count at every pair. It keeps the positive part in `r` and negative part in `s`. This loses common multiplicity; it does not claim the ninth's raw states were equal. Other readings remain separately computed.

## Twenty-third: raising belongs to sameness

Raising term `x` adds one `xry` and one `ysx` for every other term `y`. On the excess table, repeated raisings shift entries by `g(x)-g(y)`. The normal table fixes a reference normalization, then a single term rewriting is minimized to obtain the result key.

Loops, two-way sums, and sums around three terms are retained by this sameness. The paper uses these to detect when a result differs from the one asserting nothing. This is an exact local result structure, not an imported external-theory identification.

## Growth changes the quotient problem

Two states can be the same result on two terms, but adding a third term can create a surviving sum around three terms. Thus growth does not respect sameness in general. Some identifications also fail once enough terms remain. Exploration therefore cannot safely expand only one arbitrary quotient representative.

The source distinguishes its state-first exploration and the reading of a result's changes as changes of any member. Costs and bounded rounds depend on that distinction. An operator prediction about these readings is scored separately from the run's actual formal/computed result.

## Scope of formalization

The last four derivations use `lean4_core/` and allow only `propext` and `Quot.sound` in their printed axiom reports. Some larger-cost formulas, counts, readings, and map questions remain open in Lean or generally. The per-derivation ledger is the authority on which statement has which kind of backing.

Sources: [twenty-second](derivation_twentysecond), [twenty-third](derivation_twentythird), [Python 22](python_twentysecond), [Python 23](python_twentythird).
