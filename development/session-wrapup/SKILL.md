---
name: session-wrapup
description: Close a working session with a handover note for the next person or agent, a review of what slowed the work down, or both. Use when pausing, switching tools, handing over or looking back.
---

# Wrap up a session

Two parts. Do the one the user asked for; if they only said "wrap up", do both, handover first.

## Part 1: Handover note

Write for someone capable who has seen none of this conversation. Check the real state (branch, uncommitted files, test results, open pull requests) rather than relying on memory.

```
# Handover: <goal>          <date, time, zone>
Goal and why it matters:
State: done / half done / not started
Where: repository, branch, last commit, uncommitted files
Decided: choice, reason (including options already ruled out)
Tried and failed:
Next step: the very first action, with its command
Waiting on: who and for what
Checks: how to confirm it works; last result
```

- Link to specs, issues and commits; do not paste them.
- Separate what was checked from what is believed.
- Leave out secrets and personal data, and say where the needed credentials are managed.
- Keep it under a page. Save it where the user prefers, or in a temporary folder outside the repository, and give the path.

## Part 2: Look back

Find what in the working setup caused wasted effort. Use actual moments from the session: a repeated error, a long search, a correction from the user, a check that was missing.

For each moment, choose the strongest remedy that is reasonable:

1. **Make it impossible**: a type, a script default, a removed trap
2. **Catch it automatically**: a test, lint rule or CI step. First check whether one exists but is not being run
3. **Make it findable**: a clearer name, or a pointer to the right document
4. **Write it down**: an instruction for agents or reviewers. Use this last, because written rules get missed and cost attention every time

Also look for the opposite: instructions that are outdated, ignored or no longer needed.

Report at most five, most valuable first:

```
What happened -> what it cost -> proposed change -> effort
```

Say so if the session went smoothly; do not invent lessons. Make the changes only after the user picks them.
