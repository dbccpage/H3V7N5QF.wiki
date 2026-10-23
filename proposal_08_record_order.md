# Fenced meta reference: meta/next_ten/08-record-order

Source edition: [`9da201991011`](https://github.com/dbccpage/H3V7N5QF/commit/9da20199101160aadf0aa3f66ec51e6652cdc008), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/)

## Documents and their section maps

- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/adversarial_audit.md): Adversarial Audit Report: Problem 08 (Record-Order); 1. Executive Summary; 2. Falsification and Invariant Analysis; 2.1 The Stated Hypothesis and Falsifier; 2.2 Independent Empirical Falsification Results; 3. Verification Check Matrix
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/change_log.md): Change Log: Problem 08 (Record-Order); Item 1: Package Initialization and Objective Scoping; Item 2: Seed Parsing and Semantics Definition; Item 3: Typed Python Model ('model.py'); Item 4: Pytest Suite ('test_derivation.py'); Item 5: Lean 4 Formalization ('Derivation.lean')
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/claim_ledger.md): Claim Ledger: Problem 08 (Record-Order)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/paper.md): Derivation of Problem 08: Record-Order; 1. Reading of the Seed; Notions and Source Statuses; 2. What Follows; 2.1 The Ordered Record and LIFO Admission; 2.2 Term Rewritings and Canonical Form
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/resolution.md): Resolution of Problem 08: Record-Order; Question and Target Hypotheses; Verdict; Detailed Evidence Chain; 1. Concrete Non-Isomorphic Witness; 2. Disjoint Next-Step Admissions
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/plan.md): Proposed plan and stopping conditions; Reading and alternatives; Questions to derive or refute; Rule-5 re-check; Phases; Bounds and stopping
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/prompt.md): [opaque repository name]; Task; Folders; Gates; Done
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/seed_prompt.md): Input
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/why.md): Rank 8: record-order

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [derivation/**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/__init__.py) | Problem 08 derivation package: record-order. |
| [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/evidence.py) | Deterministic evidence generation and verification script for Problem 08 (record-order).; Names: generate_evidence_data, write_evidence, check_evidence, main |
| [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/model.py) | Typed Python model for Problem 08 (record-order).; Names: ChangeKind, Change, OrderedState, empty_state, make_state, add_term, add_assertion, remove_assertion, admit_top, identify_terms, perform, rewrite, canonical, same, clear_canonical_cache, changes, attempt_counts, ExplorationResult, explore, compare_quotients, find_minimal_quotient_witness |
| [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/test_derivation.py) | Tests for Problem 08 derivation (record-order).; Names: test_empty_and_basic_state, test_make_state_and_properties, test_changes_dataclass, test_transitions_add_remove_admit, test_lifo_admission_blocking, test_identify_preserves_leftover_order_and_remaps, test_rewrite_and_canonical, test_minimal_quotient_witness, test_attempt_counts_and_order, test_exploration_and_quotient_comparison, test_evidence_generation_and_check |

## Complete tracked-file inventory

- [derivation/Derivation.lean](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/Derivation.lean)
- [derivation/**init**.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/__init__.py)
- [derivation/adversarial_audit.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/adversarial_audit.md)
- [derivation/change_log.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/change_log.md)
- [derivation/claim_ledger.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/claim_ledger.md)
- [derivation/evidence.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/evidence.py)
- [derivation/evidence/branches.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/evidence/branches.json)
- [derivation/evidence/summary.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/evidence/summary.json)
- [derivation/evidence/witness.json](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/evidence/witness.json)
- [derivation/model.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/model.py)
- [derivation/paper.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/paper.md)
- [derivation/resolution.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/resolution.md)
- [derivation/test_derivation.py](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/derivation/test_derivation.py)
- [diff.patch](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/diff.patch)
- [plan.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/plan.md)
- [prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/prompt.md)
- [seed_prompt.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/seed_prompt.md)
- [why.md](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/meta/next_ten/08-record-order/why.md)
