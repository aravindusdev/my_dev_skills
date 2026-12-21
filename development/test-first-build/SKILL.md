---
name: test-first-build
description: Build a feature or fix in small steps, each proven by a test written first. Use when implementing a task or spec, or when the user asks for TDD or tests alongside code.
---

# Build test-first

Outcome: working code where each promised behaviour is held in place by a test that has been seen to fail.

## Before the first test

1. Read the task or spec and restate the result in one sentence. If two readings are possible, ask.
2. Find the project's own commands for building, testing and linting, and run the relevant tests once. Report failures that already exist so they are not mistaken for yours.
3. Choose where to test: the outermost place that is still quick and reliable. List the behaviours you will cover, name anything you will leave uncovered, and share that list with the user.

## The cycle

For one behaviour at a time:

1. **Write one test** named after the behaviour ("declines a booking in the past").
2. **Run it and read the failure.** It must fail because the behaviour is missing. A compile error or a wrong fixture does not count.
3. **Write the least code** that makes it pass.
4. **Run the nearby tests.**
5. **Tidy** names and duplication while everything passes, without changing behaviour. Leave larger restructuring for a separate change.

Pick the next behaviour using what the last one taught you, so do not write the whole test file in advance.

## What makes a test worth keeping

- It calls the code the way real callers do and checks what they would notice.
- Expected values are written out by hand from the spec or a worked example, never calculated with the same formula as the code.
- Renaming a private function does not break it.
- It controls its own clock, randomness and data, and gives the same answer in any order.

Replace only what you do not control: network services, payment, sensors, the clock. Prefer a small hand-written fake over a list of expected calls, and base its replies on documented or recorded behaviour, including errors. Use real versions of your own classes.

On Android, that usually means plain JVM tests for logic and view models with a test dispatcher, an in-memory database for storage, and a small number of UI tests for critical journeys.

## When a test cannot come first

Pure layout, build configuration and one-off scripts may not suit this. Say so, and give another form of proof such as a screenshot, a command's output or a manual check. Never weaken, skip or delete a failing test to get a pass; if the test itself is wrong, explain why before changing it.

## Finish

Run the full test suite, type checks and lint once. Report what was built, which behaviours are covered, what is not covered, and any failures as they are. Commit only if the user asked for commits or the project's rules call for them. Suggest `change-review` for anything non-trivial.
