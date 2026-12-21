---
name: pr-writeup
description: Write a pull request title and description that a reviewer can understand in about a minute. Use when opening a pull request or rewriting an unclear one.
---

# Write up a pull request

Read the full diff, the commits and the linked issue first. Describe what the change does now, not the story of how it was made. If the repository has a pull request template, fill in that template and use the guidance below for its contents.

## Title

What is different after merging, in under about 70 characters: "Keep drafts when the app is closed". Follow the project's prefix style if it has one.

## Description

```
## What and why
Two or three sentences: the problem, then the result.

## How it works
The one picture or snippet that makes it click.

## Proof
What was run or tried, and the result.

## Risk
What could go wrong, who would notice, how to undo it.
```

**How it works**: choose one form that fits, and drop the section for trivial changes.

- Order of events changed: a short numbered flow or sequence diagram
- Screen changed: before and after screenshots
- Rules changed: a small table of cases and results
- Files moved: a trimmed folder tree
- Public contract changed: old and new signature

**Proof**: be specific and truthful. "Added 4 tests for expired sessions; they fail on main and pass here" beats "tested". List what was not tested. Never claim a check you did not run.

**Risk**: say plainly if merging cannot simply be reverted, such as a data migration, a deleted field or a published API. For ordinary changes, one line is enough.

If there is a part you want examined, point to it: "Please look closely at the retry limit in `SyncWorker`."

## Before sending

- Leave out secrets, internal addresses and customer data, including in screenshots.
- Link the issue using the project's closing keyword.
- If the description needs several unrelated "What" paragraphs, suggest splitting the pull request.
- Open or edit the pull request only if the user asked for that; otherwise hand over the text.
