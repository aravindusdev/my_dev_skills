---
name: module-design
description: Design or improve how code is split up, so parts are simple to use, change and test. Use for interface design, refactoring plans, tangled or hard-to-test code, or an architecture check-up.
---

# Design modules

Aim: parts that do a lot for their callers while asking them to know very little. "Module" here means any part with a caller: a function, class, package or service.

## The questions that matter

Ask these of any module, existing or proposed:

1. **What must a caller know?** Count everything: parameters, call order, setup, error cases, threading, performance surprises. This is the real interface, not only the signatures.
2. **What does it save the caller from?** If the answer is "not much", the module is costing more than it gives.
3. **What if it were removed?** If its work would simply disappear, remove it. If the same work would reappear in several callers, it earns its place.
4. **What would one likely change touch?** One place is healthy. Five files for one idea means the idea has no home.
5. **Can it be tested through the front door?** Needing to reach inside, or to fake half the system, points to a wrong split.

## Mode A: design something new

1. Write three real calls from the caller's side before any implementation.
2. Sketch at least two clearly different designs. For example, one with the fewest entry points and one that makes the commonest case a one-liner.
3. Compare them on the five questions, using a table. Recommend one and say what it gives up.
4. State the contract: inputs, results, errors, ordering, threading, who owns the lifecycle.

Habits that help:

- Pass collaborators in; do not construct them deep inside.
- Return a result instead of quietly changing shared state.
- Make wrong use impossible through types where that is cheap.
- Add an abstraction over something only when there are two real versions of it. A production version and a useful test fake can count.

## Mode B: check up existing code

1. Focus where work is happening: `git log --since="3 months ago" --name-only --pretty=format:` shows the busy files. If the user named an area, use that instead.
2. Read the project's decision notes so you do not reopen settled questions without new evidence.
3. Trace two or three real features from start to finish and note where you had to jump around, repeat knowledge or guess.
4. Report up to five candidates, best first:

```
### <Plain title>
Files:
Hurts because:   (with an example from recent history)
Change:          (before -> after sketch)
Gain:            (what gets simpler to change or test)
Cost and risk:
Confidence: high / medium / low
```

5. Let the user choose before changing anything.

## Restructuring safely

Put tests around current behaviour at the outer edge first. Move in steps that each leave everything passing, and keep behaviour changes out of those steps. Once the new edge is tested, delete tests that only checked the removed inner pieces.
