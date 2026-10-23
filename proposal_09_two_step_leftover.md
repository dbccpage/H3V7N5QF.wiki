# Fenced meta reference: meta/next_ten/09-two-step-leftover

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/)

## Documents and their section maps

- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/adversarial_audit.md): Adversarial Falsification and Invariant Audit: Problem 09 (Two-Step Leftover); 1. Executive Summary &amp; Audit Verdict; 2. Adversarial Falsification &amp; Invariant Verification; 2.1 The Two-Step Clearance Question; 2.2 The Size Parity Invariant; 2.3 Algebraic Impossibility of Length-Two Identification Restoration
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/change_log.md): Change log, Problem 09 (Two-Step Leftover)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/claim_ledger.md): Claim ledger, Problem 09 (Two-Step Leftover); Given; Chosen; Derived; Refuted; Open
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/paper.md): What follows from two-step leftover clearing; 0. Findings in brief; 1. What the seed gives; Notion Table; 2. Readings and alternatives kept; 3. The Size Parity Invariant and Classification Coincidence
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/resolution.md): Resolution: Problem 09 (Two-Step Leftover); 1. The Core Question; 2. Verdict: Hypothesis Refuted, Falsifier Confirmed; 3. Mathematical Proof of Resolution (Size Parity Invariant); 4. Empirical Falsification Evidence; 5. What Does Not Follow (Sharp Boundary at Three Steps)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/plan.md): Proposed plan and stopping conditions; Reading and alternatives; Questions to derive or refute; Rule-5 re-check; Phases; Bounds and stopping
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/prompt.md): [opaque repository name]; Task; Folders; Gates; Done
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/seed_prompt.md): Input
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/why.md): Rank 9: two-step-leftover

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/evidence.py) | Problem 09 (Two-Step Leftover) Evidence Generator.; Names: build_evidence, write_evidence, compare_files, main |
| [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/model.py) | Problem 09 (Two-Step Leftover) Derivation Model.; Names: LeftOver, RestorationResult, restores_in_k_steps, clearing_sequence_one, clearing_sequence_two, clearing_sequence_three, leftover_of_two_step, leftover_of_one_step, ParityCheck, parity_analysis, three_step_restoration_witness, compare_all_leftovers, explore_two_step, generate_edge_case_states, independent_classification_census, verify_falsifier |
| [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/test_derivation.py) | Tests for Problem 09 (Two-Step Leftover) Derivation.; Names: test_leftover_enum_values, test_restores_in_k_steps_base_cases, test_addition_leaves_nothing, test_removal_always_clearable, test_identification_bare_term, test_identification_non_bare_terms_and_three_step_witness, test_parity_analysis, test_compare_all_leftovers_on_edge_cases, test_independent_classification_census, test_verify_falsifier, test_step3_failure_unrestorable, test_differential_injections, test_evidence_build_structure, test_evidence_compare_files, test_evidence_write_and_cli_out, test_evidence_cli_check_success_and_failures, test_evidence_main_dunder |

## Complete tracked-file inventory

- [derivation/Derivation.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/Derivation.lean)
- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/adversarial_audit.md)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/change_log.md)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/claim_ledger.md)
- [derivation/evidence.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/evidence.json)
- [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/evidence.py)
- [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/model.py)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/paper.md)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/resolution.md)
- [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/derivation/test_derivation.py)
- [diff.patch](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/diff.patch)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/plan.md)
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/prompt.md)
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/seed_prompt.md)
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/09-two-step-leftover/why.md)
