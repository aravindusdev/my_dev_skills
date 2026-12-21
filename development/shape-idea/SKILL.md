---
name: shape-idea
description: Turn a rough software idea into agreed decisions through a structured interview. Use before building a feature, or when asked to challenge, question or pressure-test a plan.
---

# Shape an idea

Outcome: a one-page brief the user has confirmed, with no hidden assumptions. No production code is written while this skill is running.

## 1. Look before asking

Read the project first: README, agent instructions, related code, existing glossary and decision notes. Anything the code, docs or a quick web lookup can answer is yours to find out. Spend the user's time only on choices, priorities and knowledge that lives in their head.

## 2. List what is undecided

Keep a running list with three columns: **decided**, **open now**, **waiting on another answer**. Cover at least:

- Who uses it, and what changes for them
- What is deliberately left out
- Data: what is stored, who owns it, what happens to existing records
- Failure: offline, slow, denied permission, duplicate action, interrupted halfway
- Platform limits: supported OS versions, devices, screen sizes, regulations
- How everyone will know it works

## 3. Ask in small batches

Send up to five questions at a time, taken only from "open now". For each one give:

1. the question in a sentence,
2. two or three realistic options with their cost,
3. the option you would pick and why.

Let the user reply in shorthand ("1 yes, 2 b"). After each reply, update the list, say what the answers unlocked, and send the next batch. When an answer clashes with the code or with an earlier answer, show both sides and ask which one wins.

Use invented but concrete situations to test vague answers: "Two people edit the same booking at 9:00. Who sees what?"

If the user says "you decide", take your recommendation, mark it as an assumption, and move on. If only a third person can answer, write a short message the user can forward: context in two sentences, then the numbered questions.

## 4. Agree on words

When one word is used for two things, or two words for one thing, settle it at once. Record the result in the project's glossary if it has one, otherwise in the brief: term, one-sentence meaning, words to stop using.

## 5. Write the brief

```
# <Idea>
Problem:
Who it is for:
What we will do:
What we will not do:
Decisions (with the reason for each):
Assumptions still to confirm:
How we will check it works:
```

Write a separate decision note (`docs/decisions/` unless the project has its own place) only for a choice that would be expensive to undo and would puzzle a newcomer.

Finished when "open now" and "waiting" are both empty and the user has said the brief is right. Then suggest `plan-work` for large jobs or `test-first-build` for small ones.
