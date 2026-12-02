---
name: trustworthy-testing
description: Use when testing an app, in the browser or with automated tests, before saying a feature works, or when asked to "test it", "QA this", "try it like a user", "click through it", or "make sure nothing broke", even if the user doesn't mention bugs. Makes the test trustworthy (expected values worked out first, real user flows, stored data checked) and fixes every bug found along the way in any layer - UI/UX, frontend state, API, backend, or database.
license: MIT
metadata:
  author: amanyadav721
  version: "1.0"
---

# Trustworthy testing

An agent's "I tested it, it works" is worth something only if the test could have failed. Agent testing usually goes wrong in a few predictable ways:

- It reads the number the app shows, writes that down as the expected value, and calls it a pass.
- It walks past a broken label because that wasn't the feature under test.
- It blames a click that did nothing on the tool, or on the app, without checking which.

This skill makes the test honest, and turns everything odd it sees into a bug that gets fixed in the same pass.

## When to use

- Before telling the user that a feature, fix, or change works
- "test it", "QA this", "try it like a user", "click through it", "make sure nothing broke"
- Driving a running app with browser automation (Playwright, Claude in Chrome, an in-app browser) or end-to-end tests

## When not to use

- Writing a unit test for a single function: steps 1 and 3 still apply, the rest doesn't.
- Read-only audits, or when the user said not to change code: report the findings and skip step 5.

## Steps

### 1. Write the expectations before running anything

For every check, work out the expected result by hand or from an outside source: the spec, a calculator, a tax table, the API docs. Write it down **before** you look at the app. Never copy the app's output into the expectation, or the test can't fail.

### 2. Test as a real user

Go through the screens a real user would, using realistic data (real-looking names, odd amounts, accents) rather than `test` and `1`. Cover every locale and every role the app supports. After each action, check three places:

1. **The screen**: what the user sees.
2. **The stored data**: query the database or API for the saved value, not the displayed one. Dates, time zones, rounding, and defaults often differ.
3. **Every other place that shows the same data**: lists, detail pages, totals, reports, exports, emails.

Keep the browser console, the network tab, and the server log open. Errors there count even when the screen looks fine.

### 3. Test the edges

Try each of these:

- blank, zero, negative, and the largest allowed value
- the smallest unit (half a cent, one second before midnight)
- the wrong format, very long text, and special characters
- edit after save, cancel halfway, reload mid-flow, and the back button
- double click or double submit, the same record open in two tabs
- another user role, and a slow network

### 4. Treat everything odd as a finding, even outside the feature under test

- **UI/UX**: wrong or missing text, untranslated strings, broken layout, a click that does nothing, a field that loses what was typed, a misleading default, no feedback after an action, an error that doesn't say what to do.
- **Frontend state (implicit state machines)**: a form, record, or screen that can reach a state nobody designed. For example:
  - two fields that must agree but can drift apart
  - a prefilled value the server will reject
  - a draft that can be saved but never sent
  - a result that depends on the order of clicks
  - a figure computed from data that changed since the page loaded
- **Backend/API**: 500 errors, a 200 response with an error in the body, validation that only runs in the browser, silent fallbacks to defaults.
- **Database**: the stored value differs from the shown one, duplicate rows after a double submit, orphaned rows after a cancel or delete, time zone shifts, rounding.
- **Anything else**: console errors, failed requests, warnings in server logs, pages that are unusually slow.

### 5. Fix each finding now

For each finding:

1. **Reproduce it twice**, and confirm the cause is the app, not the test tool (see Gotchas).
2. **Tell the user** what you found, where, the steps to reproduce it, and expected versus actual.
3. **Fix the root cause once, in the shared code**: the component, service, or query that every caller uses, not the one screen where the symptom showed up. For an implicit state machine, name the states and the moves between them, then make them explicit: one source of truth, guarded moves, disabled actions, and a clear message.
4. **Add a regression test** if the project has a test runner for that layer. Show it failing before the fix and passing after.
5. **Re-test** the fix, the original feature, and every place that shows the same data.

**Stop and ask instead of fixing** when the fix needs a schema change or migration, touches money or legal rules, deletes data, or depends on a product decision. Report it, then keep testing the rest.

### 6. Report

```
Tested: <feature>, as <role>, in <locales>, with <data>

| # | Check | Expected | Actual | Result |
|---|-------|----------|--------|--------|

Fixed:
1. <what> at <where>. Cause: <root cause>. Fix: <file>. Re-tested: <how>.

Needs your decision:
- <what>, and why it can't be fixed without you

Not tested: <what, and why>
```

Always include the "Not tested" line. Without it, the report reads as if everything was covered.

## Gotchas

- **A tool failure is neither a pass nor an app bug.** Browser automation misses clicks, types into the wrong field, or acts before the page is ready. If a click did nothing, reproduce it another way (keyboard, a fresh page load, a click on the exact element) before deciding which it was, and say which.
- **The screen can be right while the database is wrong.** A real example: the app saved "Nov 26" as midnight UTC, while the database ran on Pacific time, where that moment is still Nov 25. Payments entered today didn't count until tomorrow. The screen showed the right date the whole time; only the stored value and the balance gave it away.
- **Passing tests don't prove a feature works.** They prove the code matches the tests. Use a running app and hand-worked expected values to check what the tests don't cover.
- **Never weaken a test, loosen an assertion, or change an expected value to get a pass.** If the test is wrong, say why and fix the test on its own.
- **A fix made mid-test changes what you already tested.** After each fix, re-run the earlier checks too, not just the one that failed.
- **Tidy seed data hides bugs.** Round numbers, short ASCII names, and a single record never hit rounding, long names, accents, or "not the latest record" bugs.
