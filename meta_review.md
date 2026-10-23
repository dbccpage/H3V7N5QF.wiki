# Fenced meta reference: meta/review

Source edition: [`e850806c8369`](https://github.com/dbccpage/H3V7N5QF/commit/e850806c83696d298db5c1aa9b2af65d886c0e62), reviewed 2026-10-23. Source inventory, not a fresh proof or full-suite receipt. [Review scope](review_scope_and_findings).

**Outside the derivation.** These operator/review/proposal files are not inputs to a clean-room run, do not supply a native theorem, and do not authorize another attempt. Historical launch/status wording must be read with later papers and records, not assumed current.

[Meta guide](meta_review_and_proposals) | [Climbing track](climbing_and_operator_targeting) | [Source directory](https://github.com/dbccpage/H3V7N5QF/tree/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/)

## Documents and their section maps

- [PR_A_BODY.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/PR_A_BODY.md): Repair cited axiom receipts and evidence custody; Scope; Repairs; Validation receipts; Limits
- [PR_B_BODY.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/PR_B_BODY.md): Fenced correspondence audit and ten blind-seed proposals; Scope; Findings; Validation receipts; Integration after PR #43; Limits
- [README.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/README.md): Operator review tools; Current replay recipe; Historical recipe and focused regression; Reading older status text, 2026-10-23
- [SUMMARY.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/SUMMARY.md): Whole-repo review and next-ten summary; Findings and repairs; Correspondence results; Ten selected proposals; Remaining boundary
- [derivation_review.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/derivation_review.md): Derivation-by-derivation review; Cross-cutting tests of the defect panel; What this audit does not establish
- [detector_design_notes.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/detector_design_notes.md): Anti-skills are detectors, not encyclopedia entries; On growing this into OEWAS without forcing it
- [findings.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/findings.md): Whole-repo review findings; F001 — seventeenth axiom report omits cited parent theorems; F003 — second report omits cited base theorems; F004 — third report omits the cited second size bound; F005 — fourth report omits cited parent theorems; F006 — fifth report omits a cited base potential bound
- [gate_scope.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/gate_scope.md): What the green baseline and repair gates establish
- [plan_2026-09-23.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/plan_2026-09-23.md): Whole-repo review and the next ten derivations: plan and stopping conditions; Plan; Phase 0 — this section, committed alone; Phase 1 — baseline receipts; Phase 2 — review all 21 derivations; Phase 3 — repairs and repair pull request
- [reading_index.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/reading_index.md): Derivation reading index; base; second; third; fourth; fifth
- [watchlist_decision.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/watchlist_decision.md): Prose watchlist decision for the fenced analysis

## Python tools and prototypes

An inventory is not permission to run generators, write pins, or launch derivations. Read each tool's parser and write surfaces first.

| File | Description and definitions |
| --- | --- |
| [audit_ledger.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/audit_ledger.py) | List citation candidates for human review; this is not a proof gate.; Names: local_paths, theorem_names, cited_names, file_candidates, report_names, main |
| [check_claim_links.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/check_claim_links.py) | Find unresolved ledger evidence links and summary keys for human review.; Names: all_keys, exists, main |
| [check_paper_pins.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/check_paper_pins.py) | Compare existing paper watchlist pins with the pre-review local main.; Names: paper_path, main |
| [claim_audit.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/claim_audit.py) | Make a per-row evidence index for review; textual links are not proof.; Names: ledger, split_row, resolve_path, rows, main |
| [inventory.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/inventory.py) | Make a compact reading index for the 21 derivations.; Names: location, check_fields, main |
| [run_baseline.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/run_baseline.py) | Run every requested baseline gate and keep exact output and exit codes.; Names: now, commands, main |
| [run_full_suite.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/run_full_suite.py) | Run the full native gate/evidence/report suite and save exact local receipts.; Names: commands, now, git, main |
| [test_run_full_suite.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/test_run_full_suite.py) | Focused regressions for the operator runner, without running its heavy jobs.; Names: CommandCoverageTests |

## Complete tracked-file inventory

- [PR_A_BODY.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/PR_A_BODY.md)
- [PR_B_BODY.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/PR_B_BODY.md)
- [README.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/README.md)
- [SUMMARY.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/SUMMARY.md)
- [audit_ledger.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/audit_ledger.py)
- [baseline/01-pytest.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/01-pytest.log)
- [baseline/02-coverage_gate.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/02-coverage_gate.log)
- [baseline/03-mypy.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/03-mypy.log)
- [baseline/04-prose_watchlist.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/04-prose_watchlist.log)
- [baseline/05-vacuous_checks.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/05-vacuous_checks.log)
- [baseline/06-definitional_citations.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/06-definitional_citations.log)
- [baseline/07-mutation_bite.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/07-mutation_bite.log)
- [baseline/08-lean_build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/08-lean_build.log)
- [baseline/09-evidence_base.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/09-evidence_base.log)
- [baseline/10-evidence_second.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/10-evidence_second.log)
- [baseline/11-evidence_third.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/11-evidence_third.log)
- [baseline/12-evidence_fourth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/12-evidence_fourth.log)
- [baseline/13-evidence_fifth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/13-evidence_fifth.log)
- [baseline/14-evidence_sixth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/14-evidence_sixth.log)
- [baseline/15-evidence_seventh.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/15-evidence_seventh.log)
- [baseline/16-evidence_eighth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/16-evidence_eighth.log)
- [baseline/17-evidence_ninth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/17-evidence_ninth.log)
- [baseline/18-evidence_tenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/18-evidence_tenth.log)
- [baseline/19-evidence_eleventh.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/19-evidence_eleventh.log)
- [baseline/20-evidence_twelfth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/20-evidence_twelfth.log)
- [baseline/21-evidence_thirteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/21-evidence_thirteenth.log)
- [baseline/22-evidence_fourteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/22-evidence_fourteenth.log)
- [baseline/23-evidence_fifteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/23-evidence_fifteenth.log)
- [baseline/24-evidence_sixteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/24-evidence_sixteenth.log)
- [baseline/25-evidence_seventeenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/25-evidence_seventeenth.log)
- [baseline/26-evidence_eighteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/26-evidence_eighteenth.log)
- [baseline/27-evidence_nineteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/27-evidence_nineteenth.log)
- [baseline/28-evidence_twentieth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/28-evidence_twentieth.log)
- [baseline/29-evidence_twentyfirst.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/29-evidence_twentyfirst.log)
- [baseline/30-axioms_base.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/30-axioms_base.log)
- [baseline/31-axioms_second.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/31-axioms_second.log)
- [baseline/32-axioms_third.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/32-axioms_third.log)
- [baseline/33-axioms_fourth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/33-axioms_fourth.log)
- [baseline/34-axioms_fifth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/34-axioms_fifth.log)
- [baseline/35-axioms_sixth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/35-axioms_sixth.log)
- [baseline/36-axioms_seventh.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/36-axioms_seventh.log)
- [baseline/37-axioms_eighth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/37-axioms_eighth.log)
- [baseline/38-axioms_ninth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/38-axioms_ninth.log)
- [baseline/39-axioms_tenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/39-axioms_tenth.log)
- [baseline/40-axioms_eleventh.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/40-axioms_eleventh.log)
- [baseline/41-axioms_twelfth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/41-axioms_twelfth.log)
- [baseline/42-axioms_thirteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/42-axioms_thirteenth.log)
- [baseline/43-axioms_fourteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/43-axioms_fourteenth.log)
- [baseline/44-axioms_fifteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/44-axioms_fifteenth.log)
- [baseline/45-axioms_sixteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/45-axioms_sixteenth.log)
- [baseline/46-axioms_seventeenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/46-axioms_seventeenth.log)
- [baseline/47-axioms_eighteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/47-axioms_eighteenth.log)
- [baseline/48-axioms_nineteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/48-axioms_nineteenth.log)
- [baseline/49-axioms_twentieth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/49-axioms_twentieth.log)
- [baseline/50-axioms_twentyfirst.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/50-axioms_twentyfirst.log)
- [baseline/51-git_status.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/51-git_status.log)
- [baseline/summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/baseline/summary.json)
- [check_claim_links.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/check_claim_links.py)
- [check_paper_pins.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/check_paper_pins.py)
- [claim_audit.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/claim_audit.csv)
- [claim_audit.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/claim_audit.py)
- [claim_audit_repair.csv](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/claim_audit_repair.csv)
- [derivation_review.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/derivation_review.md)
- [detector_design_notes.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/detector_design_notes.md)
- [findings.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/findings.md)
- [gate_scope.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/gate_scope.md)
- [inventory.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/inventory.py)
- [meta_suite_first_summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/meta_suite_first_summary.json)
- [meta_suite_retry_summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/meta_suite_retry_summary.json)
- [paper_pins_check.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/paper_pins_check.json)
- [plan_2026-09-23.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/plan_2026-09-23.md)
- [reading_index.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/reading_index.md)
- [repair_logs/Eighth-build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/Eighth-build.log)
- [repair_logs/Fifteenth-build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/Fifteenth-build.log)
- [repair_logs/Fifth-build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/Fifth-build.log)
- [repair_logs/Fourth-build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/Fourth-build.log)
- [repair_logs/Ninth-build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/Ninth-build.log)
- [repair_logs/Seventeenth-build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/Seventeenth-build.log)
- [repair_logs/Sixteenth-build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/Sixteenth-build.log)
- [repair_logs/Sixth-build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/Sixth-build.log)
- [repair_logs/Third-build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/Third-build.log)
- [repair_logs/eighth-evidence.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/eighth-evidence.log)
- [repair_logs/eighth-report.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/eighth-report.log)
- [repair_logs/fifteenth-evidence.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/fifteenth-evidence.log)
- [repair_logs/fifteenth-report.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/fifteenth-report.log)
- [repair_logs/fifth-report.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/fifth-report.log)
- [repair_logs/fourth-report.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/fourth-report.log)
- [repair_logs/full-build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/full-build.log)
- [repair_logs/ninth-report-recheck.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/ninth-report-recheck.log)
- [repair_logs/ninth-report.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/ninth-report.log)
- [repair_logs/second-report.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/second-report.log)
- [repair_logs/seventeenth-report.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/seventeenth-report.log)
- [repair_logs/sixteenth-report.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/sixteenth-report.log)
- [repair_logs/sixth-report.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/sixth-report.log)
- [repair_logs/third-report.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_logs/third-report.log)
- [repair_suite/01-pytest.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/01-pytest.log)
- [repair_suite/02-coverage_gate.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/02-coverage_gate.log)
- [repair_suite/03-mypy.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/03-mypy.log)
- [repair_suite/04-prose_watchlist.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/04-prose_watchlist.log)
- [repair_suite/05-vacuous_checks.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/05-vacuous_checks.log)
- [repair_suite/06-definitional_citations.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/06-definitional_citations.log)
- [repair_suite/07-mutation_bite.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/07-mutation_bite.log)
- [repair_suite/08-axiom_citations.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/08-axiom_citations.log)
- [repair_suite/09-lean_build.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/09-lean_build.log)
- [repair_suite/10-evidence_base.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/10-evidence_base.log)
- [repair_suite/11-evidence_second.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/11-evidence_second.log)
- [repair_suite/12-evidence_third.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/12-evidence_third.log)
- [repair_suite/13-evidence_fourth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/13-evidence_fourth.log)
- [repair_suite/14-evidence_fifth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/14-evidence_fifth.log)
- [repair_suite/15-evidence_sixth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/15-evidence_sixth.log)
- [repair_suite/16-evidence_seventh.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/16-evidence_seventh.log)
- [repair_suite/17-evidence_eighth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/17-evidence_eighth.log)
- [repair_suite/18-evidence_ninth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/18-evidence_ninth.log)
- [repair_suite/19-evidence_tenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/19-evidence_tenth.log)
- [repair_suite/20-evidence_eleventh.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/20-evidence_eleventh.log)
- [repair_suite/21-evidence_twelfth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/21-evidence_twelfth.log)
- [repair_suite/22-evidence_thirteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/22-evidence_thirteenth.log)
- [repair_suite/23-evidence_fourteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/23-evidence_fourteenth.log)
- [repair_suite/24-evidence_fifteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/24-evidence_fifteenth.log)
- [repair_suite/25-evidence_sixteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/25-evidence_sixteenth.log)
- [repair_suite/26-evidence_seventeenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/26-evidence_seventeenth.log)
- [repair_suite/27-evidence_eighteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/27-evidence_eighteenth.log)
- [repair_suite/28-evidence_nineteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/28-evidence_nineteenth.log)
- [repair_suite/29-evidence_twentieth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/29-evidence_twentieth.log)
- [repair_suite/30-evidence_twentyfirst.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/30-evidence_twentyfirst.log)
- [repair_suite/31-axioms_base.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/31-axioms_base.log)
- [repair_suite/32-axioms_second.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/32-axioms_second.log)
- [repair_suite/33-axioms_third.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/33-axioms_third.log)
- [repair_suite/34-axioms_fourth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/34-axioms_fourth.log)
- [repair_suite/35-axioms_fifth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/35-axioms_fifth.log)
- [repair_suite/36-axioms_sixth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/36-axioms_sixth.log)
- [repair_suite/37-axioms_seventh.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/37-axioms_seventh.log)
- [repair_suite/38-axioms_eighth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/38-axioms_eighth.log)
- [repair_suite/39-axioms_ninth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/39-axioms_ninth.log)
- [repair_suite/40-axioms_tenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/40-axioms_tenth.log)
- [repair_suite/41-axioms_eleventh.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/41-axioms_eleventh.log)
- [repair_suite/42-axioms_twelfth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/42-axioms_twelfth.log)
- [repair_suite/43-axioms_thirteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/43-axioms_thirteenth.log)
- [repair_suite/44-axioms_fourteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/44-axioms_fourteenth.log)
- [repair_suite/45-axioms_fifteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/45-axioms_fifteenth.log)
- [repair_suite/46-axioms_sixteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/46-axioms_sixteenth.log)
- [repair_suite/47-axioms_seventeenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/47-axioms_seventeenth.log)
- [repair_suite/48-axioms_eighteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/48-axioms_eighteenth.log)
- [repair_suite/49-axioms_nineteenth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/49-axioms_nineteenth.log)
- [repair_suite/50-axioms_twentieth.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/50-axioms_twentieth.log)
- [repair_suite/51-axioms_twentyfirst.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/51-axioms_twentyfirst.log)
- [repair_suite/52-git_status.log](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/52-git_status.log)
- [repair_suite/summary.json](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/repair_suite/summary.json)
- [run_baseline.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/run_baseline.py)
- [run_full_suite.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/run_full_suite.py)
- [test_run_full_suite.py](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/test_run_full_suite.py)
- [watchlist_decision.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/meta/review/watchlist_decision.md)
