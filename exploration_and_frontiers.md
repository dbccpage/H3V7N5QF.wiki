# Exploration, rounds, and frontiers

## First-model breadth-first exploration

`xry.explore.explore(start, bound, rounds=100, keep_log=False)` checks a legal start within the term bound, canonicalizes it, and explores newly reached results round by round. Each change of a result is attempted once, in the round after that result is first reached. Refusals and obstruction answers are recorded without inventing extra primitive changes.

The record includes depths, new results per round, cumulative attempt/obstruction counts, frontier exits, and optionally the full attempt log. An `Attempt.outcome` of `None` can mean obstruction or a bound exit; inspect its accompanying fields, not only the null.

## What the frontier means

A term-bound exit records the source, attempted change, and whether the exit came through the direct change or an answer. It is evidence of the declared unfinished surface, not a proof that no larger legal result exists. Reaching a round horizon is another distinct limit.

The task asks for up to 100 changes without inventing one to reach that number. Large result sets motivate declared finite bounds, exact frontier export, and independent completeness counts. “Complete within the bound” never means all 100 layers were explicitly listed at every size.

## Independent controls

The first implementation compares explored results with orbit counts and closed-form costs. Later multiplicity models compare appropriate finite counting functions, normal forms, and reachability criteria. Differential checks need independent computations; comparing a function with a copy of its own value supplies no control.

## State-first exploration after raising

In the twenty-third and twins, growth can fail to respect sameness. The source therefore distinguishes exact state exploration from later grouping into results. Do not transplant the first model's quotient-node strategy merely because both records use “round.”

## Guarding small audits

The twin change logs record real small-bound pitfalls: a short reachability search missed a required detour, and a short sameness audit missed joins. Their plans now declare preconditions. An apparently small smoke run can report a false mismatch if it cannot witness the phenomenon it is testing.

This Wiki's examples intentionally use small, fully specified operations. They are not replacements for each derivation's chosen evidence plan.

Sources: [first explorer](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/code/xry/explore.py), [twenty-third](derivation_twentythird), [twenty-fourth change log](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/twentyfourth/change_log.md), [twenty-fifth change log](https://github.com/dbccpage/H3V7N5QF/blob/9da20199101160aadf0aa3f66ec51e6652cdc008/paper/twentyfifth/change_log.md).
