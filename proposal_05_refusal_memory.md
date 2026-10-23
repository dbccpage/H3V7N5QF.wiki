# Fenced meta reference: meta/next_ten/05-refusal-memory

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/)

## Documents and their section maps

- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/adversarial_audit.md): Adversarial Audit Report: Problem 05 (Refusal Memory); 1. Executive Summary; 2. Remediation Verification Matrix; 3. Falsification and Invariant Analysis; 3.1 The Declared Hypothesis and Falsifier; 3.2 Empirical Falsification Data
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/change_log.md): Change Log — Problem 05 (Refusal Memory) Derivation; 1. Initial State and Problem Definition; 2. Python Modeling ('model.py'); 3. Test Suite Implementation ('test_derivation.py'); 4. Evidence Pipeline ('evidence.py'); 5. Formal Verification in Lean 4 ('Derivation.lean')
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/claim_ledger.md): Claim Ledger — Problem 05 (Refusal Memory) Derivation; Given; Chosen; Derived; Computed; Refuted
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/paper.md): What follows when a refused change is kept with a result and performed on the next attempt; 0. Findings in brief; 1. What the seed gives; 2. Notions and their sources; 3. Refusal memory and state representation; 4. Override execution and two-attempt difference
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/resolution.md): Resolution of Hypothesis and Falsifier for Problem 05 (Refusal Memory); 1. Candidate Context and Stated Stakes; 2. Definitional Clarification of Terms; 3. Empirical and Formal Verification; 3.1 Refutation of the Falsifier; 3.2 Formal Lean 4 Derivation
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/plan.md): Proposed plan and stopping conditions; Reading and alternatives; Questions to derive or refute; Rule-5 re-check; Phases; Bounds and stopping
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/prompt.md): [opaque repository name]; Task; Folders; Gates; Done
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/seed_prompt.md): Input
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/why.md): Rank 5: refusal-memory

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [derivation/**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/__init__.py) | Derivation package for Problem 05: Refusal Memory. |
| [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/evidence.py) | Deterministic evidence generator for Problem 05: Refusal Memory.; Names: compute_sha256, generate_all_evidence, verify_check, main |
| [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/model.py) | Typed Python model for Problem 05: Refusal Memory.; Names: RecordScope, RefusalState, rewrite_change, rewrite_refusal_state, canonical_refusal, StepOutcome, attempt_step, StepRecord, Closure, closure, independent_census, loopfree_census |
| [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/test_derivation.py) | Pytest suite for Problem 05: Refusal Memory.; Names: test_refusal_state_properties, test_rewrite_change_all_kinds, test_refusal_recording_on_first_attempt, test_override_step_on_second_attempt_creates_loop, test_override_for_add_loop_assertion, test_unobstructed_step_performs_normally, test_enter_obstructed_reading, test_canonical_refusal_free_and_anchored, test_closure_exploration_and_falsifier_resolution, test_closure_validation_errors, test_independent_census, test_both_beginnings_and_sameness_options, test_evidence_generation_and_check |

## Complete tracked-file inventory

- [derivation/Derivation.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/Derivation.lean)
- [derivation/**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/__init__.py)
- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/adversarial_audit.md)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/change_log.md)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/claim_ledger.md)
- [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/evidence.py)
- [derivation/evidence/MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/evidence/MANIFEST.sha256)
- [derivation/evidence/census.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/evidence/census.json)
- [derivation/evidence/comparison.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/evidence/comparison.json)
- [derivation/evidence/frontier.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/evidence/frontier.json)
- [derivation/evidence/summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/evidence/summary.json)
- [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/model.py)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/paper.md)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/resolution.md)
- [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/derivation/test_derivation.py)
- [diff.patch](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/diff.patch)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/plan.md)
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/prompt.md)
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/seed_prompt.md)
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/05-refusal-memory/why.md)
