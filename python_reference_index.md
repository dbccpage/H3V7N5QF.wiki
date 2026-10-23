# Python reference index

Every derivation package has a dedicated source reference. Each page lists its modules, attributed module documentation, public top-level definitions, signatures, class fields, methods, and exact source lines. Imported/re-exported names may be implemented in another package.

| Derivations | Python package references |
| --- | --- |
| 1–5 | [xry](python_xry), [second](python_second), [third](python_third), [fourth](python_fourth), [fifth](python_fifth) |
| 6–10 | [sixth](python_sixth), [seventh](python_seventh), [eighth](python_eighth), [ninth](python_ninth), [tenth](python_tenth) |
| 11–15 | [eleventh](python_eleventh), [twelfth](python_twelfth), [thirteenth](python_thirteenth), [fourteenth](python_fourteenth), [fifteenth](python_fifteenth) |
| 16–20 | [sixteenth](python_sixteenth), [seventeenth](python_seventeenth), [eighteenth](python_eighteenth), [nineteenth](python_nineteenth), [twentieth](python_twentieth) |
| 21–25 | [twentyfirst](python_twentyfirst), [twentysecond](python_twentysecond), [twentythird](python_twentythird), [twentyfourth](python_twentyfourth), [twentyfifth](python_twentyfifth) |

## How to use these pages

Start with `state.py` and `changes.py` where present; inspect `cost`, `reach`, `follows`, `explore`, or `evidence` according to your question. Later record/filling packages use specialized names. Definitions are extracted from Python syntax, not from a runtime import or formal refinement proof.

The source documentation explicitly separates givens, choices, derived statements, computed checks, and imported earlier results. Keep that structure when using an API. A function called `same` has the current package's result relation, not a universal relation shared by every package.

These are internal research implementations, not a promised stable external SDK. A source signature is not proof that a call is valid on every representable datatype value. Preconditions, finite plans, error paths, and the task's source boundary remain important.

For the corresponding papers, seed parentage, tests, reports, and open obligations, return to [Derivation index](derivation_index). For launchers outside package directories, consult [Code files](files_code).
