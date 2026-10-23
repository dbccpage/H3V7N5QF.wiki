# Generated evidence and replay

## File families

Each derivation keeps generated output under its own evidence directory, except the first which uses root-level evidence files. Typical files include a declared plan, summaries, result CSVs, frontier/attempt JSONL, property checks, a SHA-256 manifest, and a Lean axiom report. Actual files differ; every [derivation reference](derivation_index) lists its complete evidence population.

A summary key named “mismatches” is meaningful only if the independent check actually ran. A literal empty list is not evidence of a comparison. The historical review found and repaired examples of literal fields, which is why source and mutation tests matter alongside byte regeneration.

## Generation modes

```powershell
python code/generate.py --check
python code/run_twentysecond.py --check
python code/run_twentythird.py --check
python code/run_twentyfourth.py --check
python code/run_twentyfifth.py --check
```

These are examples of existing launchers, not a claim that the Wiki reran them. The default plans can be expensive. Inspect the actual module parser and source plan. Without `--check`, generation can rewrite tracked evidence. Axiom-report writers can likewise refresh reports/manifests.

## Determinism and manifests

The evidence writer uses deterministic formatting and hashes its declared files. A check regenerates and compares the appropriate family rather than accepting the presence of an old manifest. Line endings matter for byte custody; compare committed blobs when a source record explicitly requires them.

Do not use a failed regeneration as permission to adopt new bytes automatically. A changed source or plan requires its authorized change history and re-verification, not merely a refreshed checksum.

## Replaying earlier derivations

Rule-5 re-checks can compare an earlier generator with the current one under a scoped domain. This is distinct from a proof that their states or results are equivalent. The latest twin change logs describe rerunning earlier evidence checks, but those are attributed historical run records, not fresh Wiki execution.

The old meta suite enumerates the first 21 evidence/report families. It cannot by itself be called a full current 25-family replay. Core-only libraries and their four launchers require separately named scope. See [Local validation](local_validation).

## Useful reader questions

Which source and seed generated the file? Which plan bounded it? Is it a state or a result table? Were alternatives grouped before or after exploration? Which frontier exits are preserved? Does the oracle compute independently? Are nonempty disagreement branches tested? These are stronger questions than whether the file's name contains “verified.”
