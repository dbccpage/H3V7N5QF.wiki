# Fenced meta reference: meta/next_ten/07-two-term-readings

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/)

## Documents and their section maps

- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/adversarial_audit.md): Adversarial Audit Report: Problem 07 (Two-Term Readings); 1. Executive Summary; 2. Verification of Remediations; 2.1 Single Claim Status Discipline in 'claim_ledger.md'; 2.2 Prose Watchlist Compliance; 3. Empirical Verification Results
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/change_log.md): Change Log — Problem 07: Two-Term Readings
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/claim_ledger.md): Claim Ledger — Problem 07: Two-Term Readings; Given; Chosen; Derived; Computed; Refuted
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/paper.md): What follows when two results are the same if every two-term reading gives the same record; 0. Findings in brief; 1. Readings and Source Statuses; 2. Local Reading Extraction and Record Sets; 3. Bounded Exploration and Partition Hierarchy; 4. Colliding Witnesses
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/resolution.md): Resolution of Hypothesis — Problem 07: Two-Term Readings; 1. Candidate Hypothesis and Falsifier; 2. Definitive Status; 3. Quantitative Evidence; 4. Key Structural Findings; 5. Claim Discipline Summary
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/plan.md): Proposed plan and stopping conditions; Reading and alternatives; Questions to derive or refute; Rule-5 re-check; Phases; Bounds and stopping
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/prompt.md): [opaque repository name]; Task; Folders; Gates; Done
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/seed_prompt.md): Input
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/why.md): Rank 7: two-term-readings

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/evidence.py) | Problem 07 (Two-Term Readings) Evidence Script.; Names: generate_evidence_data, main |
| [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/model.py) | Problem 07 (Two-Term Readings) Derivation Model.; Names: extract_records, record_set, record_multiset, same_local, same_local_multiset, StepCongruenceFailure, check_step_congruence, QuotientExploration, explore_quotient, find_smallest_written_collision, find_smallest_free_collision |
| [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/test_derivation.py) | Unit tests for Problem 07 (Two-Term Readings) Derivation.; Names: test_extract_records_basic, test_extract_records_count_formula, test_equivalence_relation_properties, test_smallest_written_collision, test_smallest_free_collision, test_partition_hierarchy_bound_3, test_anchored_partition_bound_3, test_hypothesis_resolution, test_step_congruence_fails, test_explore_quotient, test_edge_cases_and_empty_pool, test_evidence_data_and_cli |

## Complete tracked-file inventory

- [derivation/Derivation.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/Derivation.lean)
- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/adversarial_audit.md)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/change_log.md)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/claim_ledger.md)
- [derivation/evidence.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/evidence.json)
- [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/evidence.py)
- [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/model.py)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/paper.md)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/resolution.md)
- [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/derivation/test_derivation.py)
- [diff.patch](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/diff.patch)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/plan.md)
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/prompt.md)
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/seed_prompt.md)
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/07-two-term-readings/why.md)
