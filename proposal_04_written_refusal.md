# Fenced meta reference: meta/next_ten/04-written-refusal

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/)

## Documents and their section maps

- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/adversarial_audit.md): Adversarial Audit Report: Problem 04 (Written Refusal); 1. Executive Summary; 2. Remediation Verification Matrix; 3. Independent Empirical Verification Data; 4. Final Verdict
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/change_log.md): Change Log: Problem 04 (Written Refusal)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/claim_ledger.md): Claim Ledger: Problem 04 (Written Refusal)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/paper.md): Written Refusal: Literal Term Identity Under Refusal Semantics; Abstract; 1. Notions and Source Statuses; 2. Theoretical Analysis; 2.1 Refusal Semantics and State Invariance; 2.2 Equivalence with Eighteenth Closure
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/resolution.md): Resolution of Hypothesis and Falsifier: Problem 04 (Written Refusal); 1. Problem Identity and Status; 2. Executive Summary; 3. Mathematical Proof of Equivalence; 4. Empirical Verification Matrix; 5. Quotient and Fiber Structure
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/plan.md): Proposed plan and stopping conditions; Reading and alternatives; Questions to derive or refute; Rule-5 re-check; Phases; Bounds and stopping
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/prompt.md): [opaque repository name]; Task; Folders; Gates; Done
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/seed_prompt.md): Input
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/why.md): Rank 4: written-refusal

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/evidence.py) | Evidence generation and verification for Problem 04 (Written Refusal).; Names: measure_run, write_all, main |
| [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/model.py) | Problem 04 (Written Refusal) Derivation Model.; Names: same_written, orbit, orbit_size, aut_size, orbit_splits_factorial, to_quotient, refusal_result, refused, AttemptRecord, WrittenRefusalExploration, explore_written_refusal, independent_written_census, total_census_count, verify_census, compare_with_eighteenth, compare_with_twentyfirst |
| [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/test_derivation.py) | Comprehensive test suite for Problem 04 (Written Refusal) derivation.; Names: test_written_identity_and_quotient, test_orbit_and_stabilizer, test_refusal_logic, test_exploration_validation, test_exploration_free_closure, test_exploration_anchored_closure, test_independent_census_formulas, test_falsifier_exact_match_with_eighteenth, test_twentyfirst_quotient_projection_and_fiber_splitting, test_measure_run_and_evidence_generation, test_evidence_cli_and_check |

## Complete tracked-file inventory

- [derivation/Derivation.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/Derivation.lean)
- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/adversarial_audit.md)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/change_log.md)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/claim_ledger.md)
- [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/evidence.py)
- [derivation/evidence/MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/evidence/MANIFEST.sha256)
- [derivation/evidence/summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/evidence/summary.json)
- [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/model.py)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/paper.md)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/resolution.md)
- [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/derivation/test_derivation.py)
- [diff.patch](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/diff.patch)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/plan.md)
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/prompt.md)
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/seed_prompt.md)
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/04-written-refusal/why.md)
