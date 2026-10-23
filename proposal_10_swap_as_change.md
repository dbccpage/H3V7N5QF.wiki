# Fenced meta reference: meta/next_ten/10-swap-as-change

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/)

## Documents and their section maps

- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/adversarial_audit.md): Adversarial Falsification and Invariant Audit: Problem 10 (Swap-As-Change); 1. Executive Summary &amp; Verdict; 2. Adversarial Hypothesis &amp; Falsification Analysis; 2.1 The Two Divergent Reachability Scopes; 2.2 Proof of Root-Relative Invariance (Falsifier Holds); 2.3 Proof of State-to-State Path Reductions (Hypothesis Supported)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/change_log.md): Change Log: Problem 10 (swap-as-change); 2026-09-24 — Derivation Initialization and Completion; 2026-09-24 — Self-Contained Derivation and Claim Hygiene Remediation
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/claim_ledger.md): Claim Ledger: Problem 10 (swap-as-change); 1. Given; 2. Chosen; 3. Derived; 4. Computed
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/paper.md): What Follows When Exchanging the Relations is a Change: Involution as Step, Shortest Path Reductions, and Root-Relative Parity Preservation; 0. Findings in Brief; 1. The Seed, Notions, and Source Status Table; Notion and Source Status Table; 2. The Five Kinds of Change and the Chosen Reading of Swap; Chosen Reading (C2)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/resolution.md): Resolution: Problem 10 (swap-as-change); 1. Candidate Hypothesis and Falsifier; 2. Definitional Scope; 3. Investigation and Findings; A. Root-Relative Setting: Falsifier Holds; B. State-to-State Setting: Hypothesis Supported
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/plan.md): Proposed plan and stopping conditions; Reading and alternatives; Questions to derive or refute; Rule-5 re-check; Phases; Bounds and stopping
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/prompt.md): [opaque repository name]; Task; Folders; Gates; Done
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/seed_prompt.md): Input
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/why.md): Rank 10: swap-as-change

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/evidence.py) | Deterministic evidence generator for Problem 10: swap-as-change.; Names: compute_sha256, write_evidence, verify_evidence, main |
| [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/model.py) | Problem 10: swap-as-change derivation model.; Names: Kind, Change, is_change, is_addition, changes, perform, makes_some_loop, order, Attempt, Exit, Exploration, attempt, explore, count_shortest_sequences, compare_with_ninth, all_canonical_states, transition_graph, all_pairs_shortest_paths, find_cost_reductions, verify_swap_reduction_formula |
| [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/test_derivation.py) | Pytest suite for Problem 10: swap-as-change derivation.; Names: test_swap_involution, test_change_model, test_changes_ordering_and_readings, test_perform_and_loop_detection, test_exploration_comparison_with_ninth, test_cost_reductions_and_formula, test_shortest_sequences_and_cycles, test_attempt_and_exit, test_evidence_generation_and_check |

## Complete tracked-file inventory

- [derivation/Derivation.lean](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/Derivation.lean)
- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/adversarial_audit.md)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/change_log.md)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/claim_ledger.md)
- [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/evidence.py)
- [derivation/evidence/MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/evidence/MANIFEST.sha256)
- [derivation/evidence/comparison_with_ninth.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/evidence/comparison_with_ninth.json)
- [derivation/evidence/cost_reductions_sample.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/evidence/cost_reductions_sample.csv)
- [derivation/evidence/exploration_summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/evidence/exploration_summary.json)
- [derivation/evidence/reachable_states_sample.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/evidence/reachable_states_sample.csv)
- [derivation/evidence/reduction_formula_verification.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/evidence/reduction_formula_verification.json)
- [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/model.py)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/paper.md)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/resolution.md)
- [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/derivation/test_derivation.py)
- [diff.patch](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/diff.patch)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/plan.md)
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/prompt.md)
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/seed_prompt.md)
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/next_ten/10-swap-as-change/why.md)
