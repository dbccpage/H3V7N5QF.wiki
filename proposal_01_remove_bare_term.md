# Fenced meta reference: meta/next_ten/01-remove-bare-term

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/)

## Documents and their section maps

- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/adversarial_audit.md): Adversarial Audit Report: Problem 01 (Remove Bare Term); 1. Executive Summary; 2. Falsification and Cycle Stress-Test; 2.1 The Stated Stakes; 2.2 Empirical and Formal Findings; 3. Formal Proof Audit ('Derivation.lean')
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/change_log.md): Change Log: Problem 01 (Remove Bare Term); 1. Initial Inspection and Foundation; 2. Model Design and Transition Semantics ('model.py'); 3. Test Suite Implementation and Coverage ('test_derivation.py'); 4. Formalization in Lean 4 ('Derivation.lean'); 5. Evidence Generation and Verification ('evidence.py')
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/claim_ledger.md): Claim Ledger: Problem 01 (Remove Bare Term)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/paper.md): Problem 01: Remove Bare Term — Derivation Report; Abstract; 1. What the Seed Gives; 2. Notions and Source Statuses; 3. The Fifth Change: Semantics and Invariants; 3.1 Formal Definition of a Bare Term
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/resolution.md): Resolution of Hypothesis and Falsifier for Problem 01 (Remove Bare Term); 1. Candidate Context and Stated Stakes; 2. Definitional Clarification of Terms; 3. Empirical and Formal Verification; 3.1 The Concrete Witness State; 3.2 One-Step Transition to Empty
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/plan.md): Proposed plan and stopping conditions; Reading and alternatives; Questions to derive or refute; Rule-5 re-check; Phases; Bounds and stopping
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/prompt.md): [opaque repository name]; Task; Folders; Gates; Done
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/seed_prompt.md): Input
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/why.md): Rank 1: remove-bare-term

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/evidence.py) | Deterministic evidence generator and verifier for Problem 01 (Remove Bare Term).; Names: generate_frontier_text, generate_waves_data, generate_cycle_witness, generate_resolution_data, run_differential_checks, compute_manifest, generate_all, verify_check, main |
| [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/model.py) | Problem 01 (Remove Bare Term) Derivation Model.; Names: Kind, Change, State, empty, is_bare, changes, attempt_counts, perform, AttemptRecord, Exit, Exploration, attempt, explore, two_step_cycle, cost, reachable, two_term_count, canonical_orbits_count, burnside_orbits |
| [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/test_derivation.py) | Comprehensive Pytest test suite for Problem 01 (Remove Bare Term).; Names: test_state_basic_and_validation, test_state_canonical_and_bare, test_kind_written, test_change_validation_and_methods, test_perform_and_changes, test_perform_identify_and_bare_term_multi, test_two_step_cycle_verification, test_explore_basic_and_frontier, test_reachability_and_cost, test_two_term_count, test_burnside_helpers_and_orbits, test_differential_bfs_vs_orbits, test_mutation_forbidding_bare_term_removal_restores_one_way_reachability, test_mutation_illegal_bare_term_removal_fails, test_evidence_generation_and_check, test_evidence_cli |

## Complete tracked-file inventory

- [derivation/Derivation.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/Derivation.lean)
- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/adversarial_audit.md)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/change_log.md)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/claim_ledger.md)
- [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/evidence.py)
- [derivation/evidence/MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/evidence/MANIFEST.sha256)
- [derivation/evidence/cycle_witness.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/evidence/cycle_witness.json)
- [derivation/evidence/differential_checks.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/evidence/differential_checks.json)
- [derivation/evidence/frontier.txt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/evidence/frontier.txt)
- [derivation/evidence/resolution.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/evidence/resolution.json)
- [derivation/evidence/waves.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/evidence/waves.json)
- [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/model.py)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/paper.md)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/resolution.md)
- [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/derivation/test_derivation.py)
- [diff.patch](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/diff.patch)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/plan.md)
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/prompt.md)
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/seed_prompt.md)
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/01-remove-bare-term/why.md)
