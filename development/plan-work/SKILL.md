---
name: plan-work
description: Turn an agreed idea into a written spec and small ordered tasks an agent or person can pick up. Use for features too big for one sitting, migrations, or breaking down a plan.
---

# Plan the work

Outcome: a spec plus a task list where every task can be finished, checked and merged by itself.

## 1. Choose the size of plan

| Situation | Do this |
|---|---|
| Fits in one sitting | Skip the spec. Write a five-line plan and start. |
| Clear goal, several sittings | Spec, then tasks (sections 2 and 3). |
| Goal known, route unclear | Decision list first (section 4), spec afterwards. |

If basic questions are still open, run `shape-idea` first rather than guessing in the spec.

## 2. Write the spec

Keep it to what a builder needs:

- **Problem and result**: before and after, as the user sees it
- **Behaviour**: numbered rules, each one checkable. Include the empty, error, offline and permission-denied cases
- **Shape**: which parts of the system change and what they promise each other
- **Checks**: where tests will sit, and what must be tried by hand
- **Not included**
- **Rollout**: data migration, feature flag, how to go back

Describe behaviour and contracts, not line-by-line edits; the code will move before the last task starts. Include a snippet only when it states a rule better than a sentence would, such as a state table.

## 3. Cut it into tasks

Cut by user-visible result, not by layer. "User can save a draft" touches storage, logic and screen and can be tried; "build the database layer" cannot. Good tasks:

- leave the main branch working,
- can be demonstrated or tested alone,
- fit comfortably in one agent session,
- name the tasks they wait for, and nothing else.

Put groundwork that makes later tasks simpler at the front. Put the riskiest unknown early too.

**Changes that touch everything** (renaming a shared type, replacing a library) do not slice this way. Run them in three moves: introduce the new form next to the old; move callers in batches, one task per batch; remove the old form when nothing uses it.

Task format:

```
## 03 Save a draft offline
Result: what works afterwards, seen from outside
Waits for: 01
Accept when:
- [ ] ...
- [ ] ...
Not in this task: ...
```

Show the list as titles plus dependencies and ask whether the cuts look right before storing it anywhere. Default location is `docs/plans/<feature>/`. Create issues in GitHub, Jira, Linear or another tracker only when the user asks for that, and confirm which project first.

## 4. When the route is unclear

Write a decision list instead of tasks. Each entry is a question whose answer changes the plan, along with how it will be answered: ask the user, read sources (`source-research`), or try it (`quick-prototype`). Keep a separate "too early to ask" list for worries that are not yet real questions.

Work through one entry at a time, record the answer and reason beside it, and move newly sharpened worries across. When both lists are empty, write the spec.
