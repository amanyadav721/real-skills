---
name: your-skill-name
description: Use when <the symptom, exact error message, or what the user is trying to do>, even if they don't mention <the underlying cause>. Fixes <the concrete problem> in <stack or tool>.
license: MIT
metadata:
  author: your-github-handle
  version: "1.0"
---

# Skill Title

One or two sentences: what goes wrong and why. Skip background the agent already knows.

## When to use

- The exact error message or log line (paste it so it matches)
- The symptom a user would describe ("tests pass locally but fail in CI")

## When not to use

- Look-alike problems that need a different fix, and what to do instead

## Steps

1. **Confirm the problem.** Run the check that proves this is the cause. Show what the output looks like when it is, and when it isn't.
2. **Fix it.** Make the smallest change that fixes the root cause, and show the code. If several fixes work, pick one default and mention the alternative in one line.
3. **Verify.** Run the command that proves the fix worked. If it fails, go back to step 1.

## Gotchas

- Fixes that look right but aren't, and why they fail
- Facts that defy reasonable assumptions, which the agent will get wrong without being told
