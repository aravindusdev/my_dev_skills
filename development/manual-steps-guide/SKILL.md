---
name: manual-steps-guide
description: Write a click-by-click guide for setup steps only a person can do, such as creating accounts, keys, signing certificates or store listings. Use when work is blocked on a human action.
---

# Guide a person through manual steps

Use this when a step needs the user's identity, payment, judgement or a dashboard you cannot reach. Do everything you can do yourself first, so that the guide is short.

## 1. Work out what is needed

Look through configuration, environment examples, CI files and docs. For each missing item write down: what it is, where it comes from, where it must end up, whether it is secret, and what depends on it. Verify the names against the code that reads them.

## 2. Check the instructions

Dashboards change. Confirm the current path in the provider's official documentation and link it. If you cannot confirm a step, mark it "may look different" and describe what to look for. Do not invent button names.

## 3. Write the guide

Start with: the purpose, rough time, any cost, and what to have ready. Then for every step:

```
### Step 2 of 5: Create the upload key
Open: <official link>
Do: 1. ...  2. ...
You should see: ...
Put it in: <exact file or settings page, exact name>
If it goes wrong: ...
```

- One task per step, in an order that never sends the user back.
- Put a clear warning before anything that costs money, deletes something or cannot be undone, and say how to check first.
- Ask for the narrowest permission that works, and test accounts before live ones.
- Mark the safe stopping points.

## Secrets

The user enters secrets directly into the place that stores them: a password manager, the CI secret settings, or a local file that git ignores. Never ask for a secret in chat, print one, or put one in the guide. Confirm that the ignore rule exists before a secret file is created. For signing keys, include a backup step, because losing one can block future releases.

## 4. Confirm

End with a check that proves the setup works without revealing any value, such as a test build or a harmless read-only call. When the user says they are done, run that check yourself if you can, then continue with the blocked work.

Offer a script only if the steps will be repeated by several people, and let the user read it before running it.
