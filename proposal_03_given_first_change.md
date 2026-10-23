# Fenced meta reference: meta/next_ten/03-given-first-change

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/)

## Documents and their section maps

- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/adversarial_audit.md): Adversarial Audit Report: Problem 03 (Given First Change); 1. Executive Summary; 2. Falsification and Invariant Audit; 2.1 The Stated Stakes; 2.2 Empirical and Mathematical Findings; 3. Formal Proof Audit ('Derivation.lean')
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/change_log.md): Change Log: Problem 03 (Given First Change); 1. Initial Inspection and Foundation; 2. Transition Semantics and Model Design ('model.py'); 3. Test Suite Implementation and Coverage ('test_derivation.py'); 4. Formalization in Lean 4 ('Derivation.lean'); 5. Evidence Generation and Verification ('evidence.py')
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/claim_ledger.md): Claim Ledger: Problem 03 (Given First Change)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/paper.md): Problem 03: Given First Change — Derivation Report; Abstract; 1. What the Seed Gives; 2. Notions and Source Statuses; 3. The Given First Change: Semantics and Beginning State; 3.1 Initial Conditions
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/resolution.md): Resolution of Hypothesis and Falsifier for Problem 03 (Given First Change); 1. Candidate Context and Stated Stakes; 2. Definitional Clarification and Background; 3. Analysis of Reachability and Cost; 3.1 Unreachability of the Empty State; 3.2 Exact Reachability Characterization
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/plan.md): Proposed plan and stopping conditions; Reading and alternatives; Questions to derive or refute; Rule-5 re-check; Phases; Bounds and stopping
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/prompt.md): [opaque repository name]; Task; Folders; Gates; Done
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/seed_prompt.md): Input
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/why.md): Rank 3: given-first-change

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/evidence.py) | Deterministic evidence generator for Problem 03: given first change adding a term.; Names: compute_sha256, write_evidence, verify_evidence, main |
| [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/model.py) | Typed Python model for Problem 03: given first change adding a term.; Names: beginning, is_beginning, added, attempt_counts, cost, cost_ninth, cost_shift, reachable, reachable_from_beginning, mutual, explore, layer_counts, counts_within, verify_exploration_completeness, ComparisonResult, compare_with_ninth |
| [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/test_derivation.py) | Unit and property tests for Problem 03 derivation.; Names: test_beginning_properties, test_added_metrics, test_attempt_counts, test_reachability, test_cost_and_cost_shift, test_explore_validation, test_exploration_results_and_completeness, test_verify_exploration_completeness_mismatch, test_layer_counts, test_counts_within, test_compare_with_ninth, test_evidence_workflow |

## Complete tracked-file inventory

- [derivation/Derivation.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/Derivation.lean)
- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/adversarial_audit.md)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/change_log.md)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/claim_ledger.md)
- [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/evidence.py)
- [derivation/evidence/MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/evidence/MANIFEST.sha256)
- [derivation/evidence/census_counts.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/evidence/census_counts.csv)
- [derivation/evidence/comparison_with_ninth.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/evidence/comparison_with_ninth.json)
- [derivation/evidence/exploration_summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/evidence/exploration_summary.json)
- [derivation/evidence/reachable_states_sample.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/evidence/reachable_states_sample.csv)
- [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/model.py)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/paper.md)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/resolution.md)
- [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/derivation/test_derivation.py)
- [diff.patch](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/diff.patch)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/plan.md)
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/prompt.md)
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/seed_prompt.md)
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/03-given-first-change/why.md)
