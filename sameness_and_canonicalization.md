# Sameness and canonicalization

## A state is not yet a result

The first seed identifies results differing only in term writing. FREE and ANCHORED readings differ on whether the distinguished names may move. Canonicalization minimizes over allowed rewritings, carrying the relevant name information. A state key for one exact writing is not its result key.

The implementation cross-checks finite canonical/orbit computations. Their source populations and formal re-checks must still be read separately; a fast canonical form is not a theorem about every future quotient.

## Sameness changes later

| Experiment | Added or changed sameness | Consequence to inspect |
| --- | --- | --- |
| First | FREE versus ANCHORED term rewriting | Different identifications of initially named states |
| Eighteenth | Different writing is a different result | No automatic quotient by rewriting |
| Twenty-second | A pair asserted in `r` and `s` together may cancel in a result | Excess, not both raw multiplicity tables, classifies results under the chosen reading |
| Twenty-third | Raising terms also counts as sameness | Normal excess tables and small-cycle sums detect residual distinctions |
| Twenty-fourth/fifth | Filling state travels under the same rewriting | Normalize the base and filling together, not independently |

## A change need not descend to a quotient

If two states represent the same result, applying the same named change to them may produce different results. The twenty-third explicitly finds this problem for growth and certain identifications. A valid result key does not solve it.

```text
state s  ----- change -----> outcome
  |                           |
 same?                     same?
  |                           |
state t  ----- change -----> outcome
```

The right-hand agreement needs a theorem or a restricted scope. Without it, exploring one representative per quotient node can silently lose reachable results. The twenty-third's declared exploration runs on states and forms results afterward; the alternative reading “a change of a result is a change of any member” is a separate issue.

## One rewriting, not two independent choices

Two relations share the same term rewriting. In the twins, the same rewriting must carry the excess table and filled terms/triples. Choosing a separate best writing for each component can identify objects the model keeps distinct.

See [raising](cancellation_and_raising), [exploration](exploration_and_frontiers), and [derivation references](derivation_index). Sources: [xry canonicalization](python_xry), [twenty-third state](python_twentythird), [twenty-fifth state](python_twentyfifth).
