# Papers, ledgers, and re-checks

## Every derivation has three reporting files

There are 75 tracked files under `paper/`: one paper, claim ledger, and change log for each of 25 derivations. The first trio is at the root of `paper/`; later trios are under ordinal folders. [Derivation index](derivation_index) links each trio and its source inputs.

## How to read a claim

1. Read the seed sentence and chosen interpretation.
2. Find the exact claim ID in the local ledger.
3. Read status, evidence, axiom report, inherited-result re-check, and falsifier.
4. Inspect the cited Lean statement or written argument; do not infer strength from the theorem's name.
5. Inspect the computational domain and declared bounds separately.
6. Read open items and later change-log corrections before repeating the headline.

IDs are local to a derivation. `23:D4` denotes the twenty-third's D4, not the current paper's D4. A short theorem name can resolve by suffix in a detector while still being ambiguous to a reader. Fully qualified names and exact report provenance are preferable.

## Re-check columns

| Label | Intended use |
| --- | --- |
| No change | The statement does not mention the altered seed feature; the paper explains why |
| Imported | An earlier formal theorem is used as it stands under the new task's scope |
| Re-proved | A new proof handles the changed model |
| Computed again | An earlier finite calculation is rerun and compared |
| Through maps / conditional embedding | A specific projection, embedding, or step correspondence with stated premises |

These labels are bookkeeping whose substantive justification must still be inspected. They are not a detector that automatically proves all inherited claims survive.

## Open in Lean versus open generally

Some rows say a statement is proved on paper and computed but remains open in Lean. Others are unresolved beyond a finite bound or under an unchosen reading. Keep these distinctions. The automatic derivation references reproduce rows selected for OPEN/formal-limitation wording and link the full ledger; they are not an exhaustive semantic disposition of every claim.

## Corrections and historical integrity

Change logs preserve discovered errors and narrowed statements. The fenced September review identifies repeated citation/report omissions and two literal computation fields; its repair receipt binds a specific historical commit. A source change-log assertion that all “Done” checks passed is attributed to that run, not independently reconfirmed by this Wiki.

Sources: [Paper files](files_paper), [historical review](historical_review_and_receipts), [evidence scope](evidence_and_provenance).
