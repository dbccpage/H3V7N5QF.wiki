# Fenced meta reference: meta/next_ten/06-written-budget

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/)

## Documents and their section maps

- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/adversarial_audit.md): Adversarial Audit Report: Problem 06 (Written Budget); 1. Executive Summary; 2. Verification Scorecard; 3. Falsification and Theoretical Findings; 3.1 Falsifier Resolution; 3.2 Key Invariants Verified
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/change_log.md): Change Log — Problem 06 (Written Budget) Derivation; 1. Initial State and Problem Definition; 2. Python Modeling ('model.py'); 3. Test Suite Implementation ('test_derivation.py'); 4. Evidence Pipeline ('evidence.py'); 5. Formal Verification in Lean 4 ('Derivation.lean')
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/claim_ledger.md): Claim Ledger — Problem 06 (Written Budget) Derivation; Given; Chosen; Derived; Computed; Refuted
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/paper.md): What follows from a state-carried budget: four available changes, strictly decreasing budget, and bounded reachability from nothing; 0. Findings in brief; 1. The Seed and the Readings; Notion Table with Source Statuses; 2. States and Sameness; 3. Changes and Step Consumption
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/resolution.md): Resolution of Hypothesis and Falsifier for Problem 06 (Written Budget); 1. Candidate Context and Stated Stakes; 2. Definitional Clarification of Terms; 3. Empirical and Formal Verification; 3.1 Refutation of the Falsifier Under Reading W (Wave Discovery); 3.2 Refutation of the Falsifier Beyond the Budget Horizon ($k \ge 5$)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/plan.md): Proposed plan and stopping conditions; Reading and alternatives; Questions to derive or refute; Rule-5 re-check; Phases; Bounds and stopping
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/prompt.md): [opaque repository name]; Task; Folders; Gates; Done
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/seed_prompt.md): Input
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/why.md): Rank 6: written-budget

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/evidence.py) | Deterministic evidence generator for Problem 06 (Written Budget).; Names: compute_sha256, write_evidence, verify_evidence, main |
| [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/model.py) | Problem 06 (Written Budget) Derivation Model.; Names: BudgetedState, canonical_budgeted, initial_state, available_changes, perform_change, AttemptRecord, attempt, ExplorationResult, explore, independent_census_counts, census_by_budget, compare_with_parent |
| [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/test_derivation.py) | Unit tests for Problem 06 (Written Budget) Derivation.; Names: test_initial_state, test_budgeted_state_validation, test_budgeted_state_canonical, test_available_changes, test_step_consumption_and_budget_decrement, test_attempt_at_budget_zero_changes_nothing, test_canonical_budgeted_helper, test_full_exploration, test_exploration_with_tight_term_bound, test_exploration_with_max_rounds, test_independent_census, test_comparison_with_parent, test_falsifier_vs_hypothesis_resolution, test_evidence_generation_and_check, test_evidence_cli |

## Complete tracked-file inventory

- [derivation/Derivation.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/Derivation.lean)
- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/adversarial_audit.md)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/change_log.md)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/claim_ledger.md)
- [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/evidence.py)
- [derivation/evidence/MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/evidence/MANIFEST.sha256)
- [derivation/evidence/budget_census.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/evidence/budget_census.json)
- [derivation/evidence/budgeted_states.csv](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/evidence/budgeted_states.csv)
- [derivation/evidence/parent_comparison.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/evidence/parent_comparison.json)
- [derivation/evidence/summary.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/evidence/summary.json)
- [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/model.py)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/paper.md)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/resolution.md)
- [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/derivation/test_derivation.py)
- [diff.patch](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/diff.patch)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/plan.md)
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/prompt.md)
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/seed_prompt.md)
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/06-written-budget/why.md)
