# Fenced meta reference: meta/next_ten/02-relation-cross-guard

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/)

## Documents and their section maps

- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/adversarial_audit.md): Adversarial Audit Report: Problem 02 (relation-cross-guard); 1. Executive Summary; Artifact Evaluation Summary (Claim Hygiene); 2. Hypothesis and Falsifier Adversarial Verification; Empirical Falsification Check; Identification Bypass Check
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/change_log.md): Change Log: Problem 02 (relation-cross-guard)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/claim_ledger.md): Claim Ledger: Problem 02 (relation-cross-guard); Given; Chosen; Derived; Computed; Refuted
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/paper.md): Derivation Report: Problem 02 (relation-cross-guard); 1. Reading the Seed; Notion Table with Source Statuses; 2. Guarded Step Semantics and Embeddings; Embedding into Ninth Derivation; 3. What Follows
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/resolution.md): Resolution: Problem 02 (relation-cross-guard); 1. Summary of Hypothesis and Falsifier; 2. Falsifier Status: Falsified; 3. Hypothesis Status: Confirmed; 3.1 Breaking Independent Addition (Disjoint Support Invariant); 3.2 Bypass by Identification and Cost Elevation
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/plan.md): Proposed plan and stopping conditions; Reading and alternatives; Questions to derive or refute; Rule-5 re-check; Phases; Bounds and stopping
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/prompt.md): [opaque repository name]; Task; Folders; Gates; Done
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/seed_prompt.md): Input
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/why.md): Rank 2: relation-cross-guard

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/evidence.py) | Deterministic evidence generator for Problem 02 (relation-cross-guard).; Names: sha256_text, generate_run_evidence, generate_frontier_evidence, generate_witnesses_evidence, generate_differential_checks, build_all_artifacts, write_evidence, check_evidence, main |
| [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/model.py) | Typed model of Problem 02: two-relation state exploration with cross-relation guard.; Names: other_relation, is_cross_guarded, can_add_assertion, is_guarded_change, guarded_changes, guarded_additions, perform, is_disjoint_support, Exit, GuardedExploration, attempt_change, explore, count_disjoint_results, compare_with_ninth, witness_blocked_pair, witness_identification_bypass, witness_two_term_bypass |
| [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/test_derivation.py) | Comprehensive test suite for Problem 02 derivation.; Names: test_other_relation, test_cross_guard_semantics, test_removals_and_identifications, test_guarded_changes_ordering, test_witness_blocked_pair, test_one_term_identification_bypass, test_two_term_identification_bypass, test_disjoint_support_invariant, test_comparison_with_ninth_and_falsifier, test_evidence_generation_and_check, test_evidence_main_cli |

## Complete tracked-file inventory

- [derivation/Derivation.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/Derivation.lean)
- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/adversarial_audit.md)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/change_log.md)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/claim_ledger.md)
- [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/evidence.py)
- [derivation/evidence/MANIFEST.sha256](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/evidence/MANIFEST.sha256)
- [derivation/evidence/differential.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/evidence/differential.json)
- [derivation/evidence/disjoint_counts.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/evidence/disjoint_counts.json)
- [derivation/evidence/frontier.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/evidence/frontier.json)
- [derivation/evidence/lean_axioms.txt](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/evidence/lean_axioms.txt)
- [derivation/evidence/run.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/evidence/run.json)
- [derivation/evidence/witnesses.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/evidence/witnesses.json)
- [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/model.py)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/paper.md)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/resolution.md)
- [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/derivation/test_derivation.py)
- [diff.patch](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/diff.patch)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/plan.md)
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/prompt.md)
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/seed_prompt.md)
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/02-relation-cross-guard/why.md)
