# Source contract and derivational isolation

[AGENTS.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/AGENTS.md) delegates to [CLAUDE.md](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/CLAUDE.md), the append-only sequence of plans, readings, stopping conditions, and operator notes. Read the section for the particular derivation, not just the initial plan.

## Inputs and statuses

A derivation starts from its own `prompt.md` and `seed_prompt.md`. Earlier results are used only with the task's required citation and re-check. Every notion carries one status: **given**, **chosen**, **derived**, **computed**, **refuted**, or **open**. Unchosen readings that yield different results are retained or eliminated by explicit evidence.

The derivation's rules prohibit network research, outside files, questions, and steering toward a known theory. Outside names belong only in the paper's final comparison section. `prompt/` is immutable, and `.lake/` is never committed. Shared files have specified append-only requirements for later derivations.

## Clean-room operator boundary

The September 24/26 isolation note distinguishes a run from its operator. Later runs start from a history-free one-commit clone without `meta/`, with outside settings, memory, skills, connectors, and browser access disabled. The run commits locally; the operator handles landing and remote publication. A sparse worktree alone proved insufficient to hide Git history.

This Wiki is an **operator-side explanation of the already published record**, not a clean-room continuation. Its source review and Wiki network publication are not inputs to any new derivation. It changes no prompt, source, proof, prediction, or pin.

## Meta fence

`meta/` may analyze finished work and propose seeds, but does not authorize a paper claim or a further attempt. Climbing seeds are chosen with an operator target in view. The source explicitly forbids describing the track as independent discovery of an outside structure. Prediction files are frozen before runs; scoring must not rewrite them.

## Stopping and verification

Each section defines its required proofs, test/coverage/type checks, regeneration, axiom reports, bounds, open outcomes, and commit/landing scope. A later section saying “commit, no push” is a run boundary, not an invitation to bypass it with an automatic PR. An inability to build offline is reported; it is not permission to fetch a new dependency or weaken a theorem.

No Wiki page overrides these requirements. Source changes need their own explicit scope. The separate Wiki repository can be documented and versioned without changing the derivational corpus.
