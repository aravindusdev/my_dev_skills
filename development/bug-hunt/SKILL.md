---
name: bug-hunt
description: Track down hard bugs, crashes, flaky behaviour and slowdowns by reproducing first and testing one theory at a time. Use when something is broken, failing, intermittent or slow.
---

# Hunt a bug

Rule of the skill: no fix until the bug can be produced on demand and its cause has been shown, not guessed.

## 1. Pin down the report

Write down: what was expected, what happened, exact message, version, device or environment, when it last worked. Ask only for what you cannot find in logs, history or code.

Mask passwords, tokens and personal data in everything you quote or save.

## 2. Make it happen on demand

Find the cheapest command that shows this exact symptom and exits differently when it is absent. Options, roughly from best to last resort:

- an automated test
- a script calling the function, endpoint or command line
- a saved input (request, event, file) played back
- a scripted browser or emulator session
- the same input run through a good and a bad version, comparing results
- numbered steps for a person, with what to report back

Then improve it: quicker, fewer moving parts, a check on the symptom itself instead of "something failed".

**Intermittent?** Repeat it many times and measure the failure rate. Raise the rate with load, delays, reduced memory, process death, rotation or poor network until a change in the rate means something.

**Slow?** The command is a measurement. Record several runs before touching anything.

**Cannot reproduce it?** Say so, list the attempts, and ask for the one thing that would help most: a log, a recording, access, or agreement to add logging. Label any theory as unproven.

## 3. Shrink it

Remove data, steps and configuration one at a time, keeping only what the failure needs. If there is a known good version, let `git bisect` run your command to find the change that introduced it.

## 4. Test theories

List at least three possible causes, including one outside the code you suspect first (configuration, data, timing, dependency, build cache). For each, write the observation that would rule it out. Start with whichever is cheapest to rule out, and share the list if the user is around, since they may be able to cross one off.

Change one thing per run. Prefer a debugger or profiler; if you add logging, give every line the same unique marker so it can be removed with one search. Keep a short log:

```
Theory | Check | Result | Verdict
```

After three theories fail, stop and question the reproduction and your assumptions before writing more.

You have the cause when you can turn the bug on and off by changing that one thing, and it explains every symptom in the report.

## 5. Fix and lock

1. Turn the reproduction into a test at a level where the real failure occurs, and see it fail. If no such level exists, report that as a design problem.
2. Fix the cause rather than the place where it surfaced. Look for the same mistake elsewhere, and report what you find before widening the change.
3. Run the new test, the original full scenario and the surrounding tests. For intermittent bugs, repeat enough times that the old failure rate would have shown.
4. Remove all temporary logging and scripts.

## 6. Report

Cause in one or two sentences, the evidence, the fix, how it was verified, what remains uncertain, and what would have caught it sooner.
