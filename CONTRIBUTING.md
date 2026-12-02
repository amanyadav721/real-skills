# Contributing

Thanks for adding a skill. The bar is simple: **the skill must come from a real problem you hit and fixed.**

## What belongs here

Good skills:

- Fix a specific, recurring problem: a confusing error, a subtle bug class, a migration with traps, a tool that misbehaves in a known way.
- Teach something the agent gets wrong or doesn't know without help.
- Have a way to prove the problem exists and a way to prove the fix worked.

Not a fit:

- General tutorials or best-practice lists ("write clean code", "use TypeScript").
- Style preferences or personal workflows.
- Wrappers around a single command the agent already knows.

## What makes a great skill

Based on the official [Agent Skills best practices](https://agentskills.io/skill-creation/best-practices):

- **Extract it from the real fix.** Write down the steps that worked, the corrections you had to give the agent, and the facts it didn't know. Those are the skill. Asking an AI to write a skill from general knowledge gets you generic advice.
- **Only write what the agent would get wrong.** For every line, ask: "Would the agent get this wrong without it?" If not, cut it. Don't explain what a migration or a race condition is.
- **Gotchas are the most valuable part.** Concrete facts that defy reasonable assumptions, like "`/health` returns 200 even when the database is down; check `/ready` instead." Whenever you have to correct the agent while testing, add the correction here.
- **Give a default, not a menu.** "Use X. If Y, use Z instead." beats "You can use X, Y, or Z."
- **Teach the method, not one answer.** The steps should work on the next codebase that has this problem, not only on yours.
- **Close the loop.** Confirm the cause before fixing and verify after. If verification fails, the agent goes back to confirming.
- **Be strict only where it's fragile.** Give exact commands for risky or order-sensitive steps. Elsewhere, explain why and let the agent use judgment.
- **Keep it short.** Keep `SKILL.md` under 500 lines (about 5,000 tokens). Move rare-case detail to `references/` and say when to read it: "If the project uses Yarn PnP, read `references/pnp.md`", not "see references/".

### Writing the description

The agent sees only the `name` and `description` until it decides to load your skill, so the description decides whether the skill ever gets used.

- **Start with "Use when…".** Tell the agent when to act.
- **Describe the user's situation, not the skill's internals.** Include the error text, the symptom, and what the user is trying to do.
- **Cover the indirect cases.** Users often paste an error without naming the cause, so add "…even if they don't mention X".
- **Keep it to a few sentences.** The hard limit is 1024 characters.

```yaml
# Weak: says what it is, not when to use it
description: Helps with timezone issues in tests.

# Strong
description: Use when tests pass locally but fail in CI with date or time assertion errors, or snapshots differ only in timestamps, even if the user doesn't mention timezones. Fixes tests that depend on the machine's timezone or the current time.
```

## Add a skill

1. **Copy the template.**

   ```bash
   cp -r template skills/your-skill-name
   ```

2. **Fill in the frontmatter** in `skills/your-skill-name/SKILL.md`:
   - `name`: must match the folder name. Lowercase letters, numbers, and single hyphens only, up to 64 characters.
   - `description`: see [Writing the description](#writing-the-description).
   - `metadata.author`: your GitHub handle.

3. **Write the body.** Follow the template: when to use, confirm, fix, verify, gotchas. Put runnable helpers in `scripts/` and link everything with relative paths.

4. **Validate** against the spec:

   ```bash
   uvx --from skills-ref agentskills validate skills/your-skill-name
   ```

   (or `pip install skills-ref`, then run `agentskills validate skills/your-skill-name`). CI runs this on every PR.

5. **Test it for real.** Load the repo as a local plugin in Claude Code:

   ```bash
   claude --plugin-dir .
   ```

   - **Does it trigger?** Try 3–5 prompts that should load the skill (paste the raw error; describe the symptom without naming the cause) and 2–3 near-misses that shouldn't. If it misfires, fix the description.
   - **Does it help?** Give the agent the original problem with the skill, then again in a plain `claude` session without it. If the agent does just as well without the skill, the skill isn't adding anything yet.

6. **Add a row** to the Skills table in [README.md](README.md), then open a PR. Optionally, add a before/after image at `docs/images/<your-skill-name>.svg` (copy an existing one as a starting point) and show it under "What each skill fixes". Keep images out of the skill folder so they don't get installed with the skill.

## Scripts

Agents run these on users' machines, so:

- No downloading or running remote code. No `curl | sh`.
- No secrets, tokens, or personal paths.
- Nothing destructive (deleting files, force-pushing, dropping data) without the skill telling the agent to ask the user first.
- List dependencies at the top of the script, and fail with a clear error message.

Reviewers read every script before merging.

## PR checklist

- [ ] Written from a real problem I hit and fixed
- [ ] `name` matches the folder name
- [ ] `description` starts with "Use when…" and includes the real error text or symptom
- [ ] Has confirm, fix, and verify steps, and a Gotchas section
- [ ] `agentskills validate` passes
- [ ] Tested: the skill triggered without being named, and the agent did better with it than without it
- [ ] Added a row to the README table

## License

By contributing, you agree your contribution is licensed under the [MIT License](LICENSE).
