# Lean packages and axiom reporting

All three tracked toolchain files pin **`leanprover/lean4:v4.33.1`**. This is distinct from the original Genesis repository and from companion paper toolchains. Wiki work does not migrate it.

## Two package roots

| Root | Libraries | Dependency policy | Printed report allowance |
| --- | --- | --- | --- |
| `lean4/` | `H3V7N5QF`, Second through Twentyfirst | Mathlib pinned at `0df444a360eaa60ab8c11dca51a86af692955474` | Standard set includes `propext`, `Classical.choice`, `Quot.sound` |
| `lean4_core/` | Twentysecond through Twentyfifth | No external `require` | `propext`, `Quot.sound`; `Classical.choice` refused |

The allowance comes from the report writers' actual checks. It is not a global assertion that all code in the repository has identical dependencies or axioms. In particular, the core-only restriction must not be exported backward to the Mathlib-backed package.

## Build versus report versus citation

1. A pinned Lake build elaborates its target libraries.
2. Each derivation's report writer builds/runs its axiom inventory and refuses forbidden tokens or unallowed report dependencies.
3. `ci/check_axiom_citations.py` separately checks that identified paper/ledger theorem citations appear in that derivation's own report.
4. Semantic review checks whether the exact theorem and hypotheses support the English claim.

None replaces the others. A successful report writer does not imply every cited name was requested. The citation detector reads a limited population of backticked local theorem/lemma names; it accepts suffix matches for short names and cannot prove the sentence.

## Running builds

```powershell
lake +leanprover/lean4:v4.33.1 -d lean4 build
lake +leanprover/lean4:v4.33.1 -d lean4_core build
```

Read each command's exit code on its own line. Use the existing, preprovisioned pinned dependencies. A clean-room derivation must stop if Lake tries to fetch unavailable dependencies. Do not use an ambient default toolchain or `lake update` as an incidental repair.

Report launchers are listed in the [derivation index](derivation_index). They can write evidence and manifests; they are not no-write inspection commands.

## Formal scope is claim-specific

Some ledgers explicitly retain a paper proof or bounded computation while the corresponding Lean statement remains open. Conversely, an imported theorem can be fully formal but irrelevant to a changed seed unless re-checked. Counted report names, authored declarations, generated declarations, and theorem coverage are different populations.

The Wiki inventories 191 tracked `.lean` files overall, including probes/meta sources, but did not build all packages or certify every declaration. Source: [main Lakefile](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4/lakefile.toml), [core Lakefile](https://github.com/dbccpage/H3V7N5QF/blob/e850806c83696d298db5c1aa9b2af65d886c0e62/lean4_core/lakefile.toml), [report implementations](python_reference_index).
