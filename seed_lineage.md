# Seed lineage versus implementation dependency

## Experimental parentage

```text
first -> second -> third -> fourth -> fifth -> sixth -> seventh -> eighth -> ninth
  |                                                                         |
  +-> seventeenth ... twentyfirst                                            +-> tenth
                                                                            +-> eleventh
                                                                            +-> twelfth
                                                                            +-> thirteenth
                                                                            +-> fourteenth -> sixteenth
                                                                            +-> fifteenth
                                                                            +-> twentysecond -> twentythird
                                                                                                   |       |
                                                                                         twentyfourth   twentyfifth
```

The diagram is a seed-parent reading map, not the Lean import graph. In particular, the tenth through fifteenth are sibling seed edits around the ninth; the sixteenth's seed parent is the fourteenth. The later first-seed variants are also siblings, not a sequence that cumulatively includes every preceding edit.

Each [derivation reference](derivation_index) includes the actual parent-seed text diff. For the first 21, the source meta reading-index generator explicitly records this parent map. The later plans and papers name the ninth, twenty-second, and twenty-third parent relationships directly.

## Three graphs

| Graph | Edge means | What must not be inferred |
| --- | --- | --- |
| Seed lineage | The declared seed/task parent of an experiment | All earlier ordinals are inputs |
| Python import graph | A module uses or re-exports implementation from another package | The imported theorem was re-checked for the new seed |
| Lean import graph | A compiled library/module dependency | The seed is the previous ordinal's seed |

`lean4/lakefile.toml` comments often describe sequential library imports even where seed parentage branches. These facts can both be true. An import re-elaborates code but does not by itself establish that its statement applies to a new change alphabet.

## Rule-5 re-checks

Later ledgers name earlier results using prefixed IDs such as `23:D4`, `22:D4`, or `9:D4`. Their re-check fields distinguish no change, imported, re-proved, computed again, or a more specific map-based argument. The wording depends on the task; a blanket “reused from the parent” is insufficient.

The twins explicitly do not use one another as input. They start from the twenty-third and are compared from the operator side. A Wiki can describe both without becoming an input to either completed run.

Sources: [reading-index generator](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/inventory.py), [contract](source_contract), [derivation index](derivation_index).
