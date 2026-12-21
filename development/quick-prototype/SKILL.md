---
name: quick-prototype
description: Build a small throwaway demo that answers one design question, either how something should look or how it should behave. Use when options are easier to judge by trying than by discussing.
---

# Quick prototype

A prototype buys an answer. Write the question at the top before building: "Is a two-step checkout clear enough?" If you cannot write one, the idea needs `shape-idea` first.

## Choose the kind

| Question | Build |
|---|---|
| How should it look or flow? | Three contrasting versions of the screen |
| Do these rules make sense? | A clickable model of the rules |
| Is this technically possible, or fast enough? | The smallest script that measures it |

## Look and flow

- Give each version a different idea about layout, order or main action. A new color on the same layout is not a new version.
- Show them in realistic surroundings with realistic content, including long names, empty lists and errors.
- Prefer hosting them inside the existing app behind a debug-only switch, such as a query parameter on the web or preview functions and a debug menu on Android. Otherwise use one standalone page.
- Label the versions so feedback can say "A's header with C's list".
- Connect to sample data, never to live write operations.

## Rules and behaviour

- Put the rules in plain functions with no screen code, so they can be reused if they prove right.
- Wrap them in a single self-contained HTML page that opens with a double click, unless the project has an obvious better host.
- Show the current state in everyday words, a button for each action, and what the last action changed.
- Include ready-made scenarios with a reset: normal, awkward, and one that ought to be refused.

## Feasibility

Decide the pass mark before measuring. Use realistic sizes and hardware, and report numbers along with the conditions they were taken in.

## Limits

- Work in a separate folder or branch with "prototype" in its name.
- Skip tests, polish and general solutions. Do not skip safety: no real credentials or customer data.
- Stop once the question can be answered.

## Finish

Record: the question, the answer, what surprised us, and what to carry forward. Rebuild the chosen version properly, with tests, rather than promoting the demo code. Ask the user whether to keep the prototype on its own branch or delete it.
