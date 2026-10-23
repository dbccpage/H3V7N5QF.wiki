# Derivation index

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

The published source contains 25 derivation families. Each page links the seed/task, exact parent-seed diff, paper, ledger, implementation, evidence, tests, and Lean files. Counts are static source facts, never current pass counts.

| No. | Derivation | Seed parent | Paper title | Lean root |
| ---: | --- | --- | --- | --- |
| 1 | [first](derivation_first) | none | What follows from 'arb', no 'xrx', and four kinds of change | `lean4` |
| 2 | [second](derivation_second) | first | What follows from 'arb', no 'xrx', and three kinds of change | `lean4` |
| 3 | [third](derivation_third) | second | What follows from 'arb', no 'xrx', and two kinds of change | `lean4` |
| 4 | [fourth](derivation_fourth) | third | What follows from 'arb' once, no 'xrx', and assertions that are counted | `lean4` |
| 5 | [fifth](derivation_fifth) | fourth | What follows from 'arb' once, no 'xrx', counted assertions, and four kinds of change | `lean4` |
| 6 | [sixth](derivation_sixth) | fifth | What follows from 'arb' once, counted assertions, four kinds of change, and nothing forbidden | `lean4` |
| 7 | [seventh](derivation_seventh) | sixth | What follows from nothing: counted assertions, four kinds of change, and an empty beginning | `lean4` |
| 8 | [eighth](derivation_eighth) | seventh | What follows from 'arb' once with a second relation 's': counted assertions, four kinds of change, nothing forbidden | `lean4` |
| 9 | [ninth](derivation_ninth) | eighth | What follows from nothing with two relations: counted assertions, four kinds of change, and an empty beginning | `lean4` |
| 10 | [tenth](derivation_tenth) | ninth | What follows once every change records a leftover | `lean4` |
| 11 | [eleventh](derivation_eleventh) | ninth | What follows once a writing can collide terms it does not identify | `lean4` |
| 12 | [twelfth](derivation_twelfth) | ninth | What follows once identifying keeps a per-relation record | `lean4` |
| 13 | [thirteenth](derivation_thirteenth) | ninth | What follows once a coarser writing forgets which relation asserted | `lean4` |
| 14 | [fourteenth](derivation_fourteenth) | ninth | What follows once leftover is a writing that is not an assertion | `lean4` |
| 15 | [fifteenth](derivation_fifteenth) | ninth | What follows once reaching a result does not make it admitted | `lean4` |
| 16 | [sixteenth](derivation_sixteenth) | fourteenth | What follows once a recorded leftover feeds back into the state | `lean4` |
| 17 | [seventeenth](derivation_seventeenth) | first | What follows when 'xrx' is not forbidden, and is still obstructed | `lean4` |
| 18 | [eighteenth](derivation_eighteenth) | first | What follows when a different writing is a different result | `lean4` |
| 19 | [nineteenth](derivation_nineteenth) | first | Identification in one chosen assertion | `lean4` |
| 20 | [twentieth](derivation_twentieth) | first | Fewest total changes first | `lean4` |
| 21 | [twentyfirst](derivation_twentyfirst) | first | An obstructed change is refused | `lean4` |
| 22 | [twentysecond](derivation_twentysecond) | ninth | Two relations, nothing given, and a pair asserted in both relations taken out: what follows | `lean4_core` |
| 23 | [twentythird](derivation_twentythird) | twentysecond | Two relations, nothing given, pairs asserted together taken out, and raising: what follows | `lean4_core` |
| 24 | [twentyfourth](derivation_twentyfourth) | twentythird | Two relations, nothing given, raising, and filled terms: what follows | `lean4_core` |
| 25 | [twentyfifth](derivation_twentyfifth) | twentythird | Two relations, nothing given, raising, and filled triples that balance: what follows | `lean4_core` |
