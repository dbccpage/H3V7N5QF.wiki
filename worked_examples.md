# Worked examples

These small snippets use the published source without writing evidence, prompts, or proofs. Run from the source repository root with `code/` importable:

```powershell
$env:PYTHONPATH = "code"
```

They are documentation smoke checks, not the root coverage suite or a new mathematical proof.

## 1. An obstructed attempt is not a legal result

```python
from xry.state import State, Sameness, given
from xry.changes import Change, Kind, obstruction, perform, answers, AnswerKind

start = given(False, Sameness.FREE)
change = Change(Kind.IDENTIFY, 0, 1)
assert obstruction(start, change) == ((0, 1),)
assert not perform(start, change).legal
choices = answers(start, change)
assert all(answer.result.legal for answer in choices)
refusal = next(answer for answer in choices if answer.kind is AnswerKind.REFUSE)
assert refusal.result == start and refusal.performed == 0
print("obstructed identification; legal answers; refusal performs no change")
```

`perform` computes a would-be outcome; obstruction/answer handling determines its legal disposition.

## 2. A bounded search against two independent controls

```python
from xry.state import Sameness, given
from xry.explore import explore
from xry.cost import cost
from xry.orbits import count_states

run = explore(given(False, Sameness.FREE), bound=2, rounds=8)
assert all(depth == cost(state, False) for state, depth in run.depth.items())
expected = sum(sum(count_states(Sameness.FREE, n)) for n in (1, 2))
assert len(run.depth) == expected == 4
print("two-term search: 4 results; depths agree with cost and orbit count")
```

This checks one small domain and initial alternative. It is not the first family's full five/four-term evidence plan or a result about all 100 rounds.

## 3. Paired cancellation changes results, not raw states

```python
from twentysecond.state import DState, plain, same, cost

both = DState(1, (1,), (1,))
nothing = DState(1, (0,), (0,))
assert both != nothing
assert plain(both) == nothing
assert same(both, nothing)
assert cost(both) == 1
print("different raw states; one cancellation result; cost 1")
```

The assertion pair cancels under this seed's chosen sameness. Do not call the ninth's raw states equal.

## 4. Growth need not preserve raising sameness

```python
from twentythird.state import plain_of, raise_term, same
from ninth.changes import Change, Kind, perform

zero = plain_of(2, (0, 0, 0, 0))
raised = raise_term(zero, 0)
assert same(zero, raised)
grow = Change(Kind.ADD_TERM)
assert not same(perform(zero, grow), perform(raised, grow))
print("same before growth; distinct results after growth")
```

This illustrates why result keys alone do not justify expanding one arbitrary representative. The state-first exploration has a substantive purpose.

## 5. A filled triple sees an off-diagonal residual

```python
from twentythird.state import plain_of
from twentyfifth.state import FState, balances
from twentyfifth.told import told

base = plain_of(3, (0, 1, 0, 0, 0, 0, 0, 0, 0))
unfilled = FState(base, ())
filled = FState(base, ((0, 1, 2),))
assert not told(unfilled)
assert not balances(filled, (0, 1, 2))
assert told(filled)
print("not told without the probe; told by the unbalanced filled triple")
```

The observation depends on the filled probe, not only on the base state. “Not told” before filling is not the claim that every possible filling is blind.

The [review record](review_scope_and_findings) states the interpreter and actual outcomes. Follow [costs](costs_and_potentials), [raising](cancellation_and_raising), and [twin fills](filled_terms_and_triples) for the full source context.
