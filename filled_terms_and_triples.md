# Twin fills: individual terms and oriented triples

Both twins start from the twenty-third seed. Neither is an input to the other. Their shared question asks whether the parent's count record identifies which terms keep a result distinct from nothing, what the new filled observations can distinguish, and the fewest changes to each result.

| Experiment | Added state/change | Balance observation | Important blindness |
| --- | --- | --- | --- |
| Twenty-fourth | Fill one term; store its filling | Loop excess `e(x,x)=0` | Off-diagonal residuals can be invisible to every individual-term fill |
| Twenty-fifth | Fill three distinct terms with cyclic orientation | `e(x,y)+e(y,z)+e(z,x)=0` | Loops are never traversed; missing/insufficient triples can hide other residuals |

## The parent record shows whether, not which

The count record can distinguish whether the chosen minimum-assertion state has no assertion. It cannot distinguish all shapes of supporting terms: equal counts can occur for a loop, a pair relation, or a three-term residual. The papers give explicit witnesses and bounded record-group comparisons.

## Filling is not merely reading

The seed adds a fifth change and state data. Chosen readings fix what repeated filling means, how identification carries filling, and how sameness transports it. Unchosen readings are retained and checked. Adding a probe does not silently settle those choices.

Twenty-fifth triples are stored once, cyclically normalized from their least term; reverse orientation remains distinct. The same rewriting acts on both the base state and triples. A malformed, duplicated, or non-normal triple is rejected by `FState`.

## Told versus blind

In the twenty-fifth, `told` means some **currently filled** triple is unbalanced. `blind` means no possible triple filling of the named kind tells it apart. An unfilled observation can therefore produce “not told” without the stronger blindness conclusion.

The paper distinguishes three-, four-, and at-least-five-term consequences and gives a rank criterion under explicit loop/two-way-zero hypotheses. The general rank criterion and some other results remain open **as Lean statements**, even where the paper and computations support them. Do not label the entire package mathematically unproved, or formally complete, from that one fact.

## Costs and maps

Each twin adds filling cost to the parent's assertion cost under its reading. Their forgetful/read-back maps record information loss and “none” outcomes instead of treating them as inverse equivalences. A parent result embedded with no filling is not the whole new state space.

Sources: [twenty-fourth paper and ledger](derivation_twentyfourth), [twenty-fifth paper and ledger](derivation_twentyfifth), [twin launch packet](climbing_h3_twin_fills). The packet's historical “not launched” wording predates the published run papers and must not be presented as today's absence of implementations.
