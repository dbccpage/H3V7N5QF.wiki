# Evidence and provenance

## Ask what each artifact establishes

| Artifact/check | What it supports | What it does not establish alone |
| --- | --- | --- |
| Git commit/blob or SHA-256 | Identity of named source/evidence bytes | Mathematical truth or completeness |
| Repeated deterministic generation | Same output for the actual inputs and algorithm | Independence or correctness of that algorithm |
| Finite search | Enumerated behavior at declared bounds/readings | All larger states or readings |
| Tests and coverage | Executed assertions and configured coverage population | Adequacy of an oracle or a proof of a paper claim |
| Lean build | Formal statements elaborate under dependencies | The informal model matches the seed |
| Axiom report | Named statements' dependency sets | Completeness of all paper citations |
| Citation detector | Its recognized names occur in the own report | The theorem proves the English claim |
| Mutation bite | Registered checks detect their matched perturbations | All defect families or a global mutation score |
| Prediction hash | Expectation bytes were bound to a record | The expectation was correct or hidden from the run |
| Operator score | Recorded comparison with the frozen prediction | A new theorem or automatic launch permission |

## Scope before status

Name the seed, chosen readings, state carrier, changes, sameness, term/round bounds, and relevant source SHA before citing a result. Use the ledger's evidence, axiom, re-check, and falsifier columns. “Derived” can include a paper argument; inspect whether the particular statement is formalized.

## Preserve histories and failures

Historical suite results remain historical. The September review records both a fully passing repair run and a meta-branch run with a failed parallel build plus a partial retry. These cannot be combined into a fictional uninterrupted clean run. Likewise a prediction miss or a formalization gap is not repaired by renaming a field.

## Source versus operator analysis

Meta analysis can compare completed derivations, but those comparisons are fenced from new blind runs. The climbing track is operator-targeted; this fact must travel with any statement of blindness. A history-free launch prevents access to old operator messages differently from a worktree merely omitting a directory.

## This Wiki's receipt

[Review scope](review_scope_and_findings) separates complete source-path/syntax inventory, targeted semantic reading, fresh source-only checks, and small examples from the expensive test/coverage/Lean/evidence suites not rerun. Links bind the reviewed source commit. Wiki publication confers no new proof status or research authority.

Sources: [gate scope](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/gate_scope.md), [detector rationale](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/ci/OEWAS_GATES.md), [blindness record](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/climbing/blindness.md).
