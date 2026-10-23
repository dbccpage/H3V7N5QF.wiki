# Costs and potentials

## Cost is model-specific

The first model proves a formula for the fewest changes to a result. With `n` terms, `m` assertions, initial size `n0+m0`, and `d` destroyed givens, its anchored formula is:

```math
\operatorname{cost}=(n+m)-(n_0+m_0)+2d.
```

Destroyed givens include missing given assertions and, where the designated names merge, the destroyed distinction between `a` and `b`. FREE cost minimizes over allowed placements of the names. `cost_free_by_placement` provides a separate finite control for the closed expression.

This is not the cost formula for every derivation. Removing a change, changing multiplicity, allowing loops, starting empty, or changing sameness can invalidate an earlier lower bound or shortest-path construction.

## Proof pattern

1. Define a potential from the actual state/result data.
2. Prove how far one legal change can raise it.
3. Obtain a lower bound on sequence length.
4. Construct a matching path, or leave that upper bound explicitly open in Lean.
5. Compare finite explored depths with the claimed cost as an independent computation.

A statement for one step does not automatically supply a formal theorem for every path. A source may prove a conclusion on paper and retain its Lean version as open; the ledger states that distinction.

## Later formulas

The twenty-second's chosen cancellation reading uses the plain excess state and cost `n + sum(abs(excess))`. The twenty-third minimizes assertions within raising sameness; it retains a closed-form obligation for larger term counts. The twin costs add the number of filled terms/triples to the corresponding base cost under their declared readings.

The twenty-fifth explicitly refutes carrying over an earlier odd-cost-change property unchanged: identifying a filled triple can change cost by an even amount. Do not infer path parity merely because it held before filling was introduced.

## Records are not automatically costs

A record of term/assertion counts can show whether a result is empty of assertions without identifying which terms carry its residual distinction. A score, record, minimum, or potential is not an authorization mechanism. Read [Records and feedback](records_and_feedback) and [Twin fills](filled_terms_and_triples).

Sources: [first cost module](python_xry), [twenty-second](derivation_twentysecond), [twenty-third](derivation_twentythird), [twenty-fifth](derivation_twentyfifth).
