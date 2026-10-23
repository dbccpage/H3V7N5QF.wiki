# Genesis Ongoing

Genesis Ongoing (`H3V7N5QF`) is a sequence of **25 explicit seed-based derivations**. Each asks what follows, what does not, and what changes when a sentence, a permitted change, a reading of sameness, or a recorded observation changes. The repository keeps typed Python models, bounded explorations, Lean formalizations, reproducible evidence, papers, and claim ledgers.

This Wiki explains the published record. It is not a new blind derivation, a continuation request, or certification of every mathematical claim. Source snapshot: [`e850806c83696d298db5c1aa9b2af65d886c0e62`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23.

## Choose a reading route

| Your question | Start here | Next |
| --- | --- | --- |
| What is this project? | [Overview](project_overview) | [Concepts and glossary](concepts_and_glossary) |
| How do I run a small example? | [Getting started](getting_started) | [Worked examples](worked_examples) |
| What are the 25 derivations? | [Derivation index](derivation_index) | [Seed lineage](seed_lineage), [Family guide](derivation_families) |
| How does the first model work? | [States and assertions](states_and_assertions) | [Changes and obstructions](changes_and_obstructions), [Sameness](sameness_and_canonicalization) |
| Why do later results differ? | [Two relations](multiplicity_and_two_relations) | [Records and feedback](records_and_feedback), [Cancellation and raising](cancellation_and_raising) |
| What do filled terms/triples observe? | [Twin fills](filled_terms_and_triples) | [Derivation 24](derivation_twentyfourth), [Derivation 25](derivation_twentyfifth) |
| How strong is a proof or receipt? | [Papers and claim ledgers](papers_and_claim_ledgers) | [Lean](lean_verification), [Evidence](evidence_and_provenance), [Limitations](limitations_and_open_obligations) |
| How do I verify or contribute? | [Local validation](local_validation) | [Contribution workflow](contribution_workflow), [Source contract](source_contract) |
| What is the meta/climbing work? | [Fenced meta area](meta_review_and_proposals) | [Operator-targeted climbing](climbing_and_operator_targeting) |

## The organizing idea

```text
seed + explicit chosen readings
              |
       state and change model
              |
     Python / Lean / bounded evidence
              |
      claim ledger and paper

next seed --> re-check each earlier result actually used
```

Seed parentage, Python imports, and Lean imports are different relationships. A later ordinal is not automatically a stronger version of every earlier result. Changing sameness can change costs and can even make “a change of a result” depend on which state represents it.

## Browse the record

- [Derivation index](derivation_index): source-backed references for all 25 families, including exact seed diffs and explicit open/formal-limitation rows.
- [Python reference index](python_reference_index): every derivation package, its definitions, fields, and source documentation.
- [Repository map](repository_map): complete navigation across all **1,901 tracked files**.
- [Exploration and frontier](exploration_and_frontiers), [costs](costs_and_potentials), and [evidence regeneration](evidence_generation): practical interpretation of computed outputs.
- [Historical review](historical_review_and_receipts), [troubleshooting](troubleshooting), and [FAQ](faq).

## Evidence boundaries

All three tracked toolchain files pin **Lean 4.33.1**. `lean4/` is Mathlib-backed; `lean4_core/` has no external package requirement. Their axiom policies differ. The fenced `meta/` area is not input to a clean-room run, and the climbing track is explicitly operator-targeted.

The Wiki's [review record](review_scope_and_findings) states the repository-wide structural coverage, targeted semantic reading, checks actually run, and suites not rerun. No source, prompt, gate, proof, evidence record, or research permission is changed by Wiki publication.
