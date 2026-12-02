# real-skills

Open-source Agent Skills for real coding problems. Each skill lives in `skills/<name>/SKILL.md` and follows the spec at https://agentskills.io/specification.

When adding or editing a skill, follow [CONTRIBUTING.md](CONTRIBUTING.md). The rules people most often miss:

- Start from `template/SKILL.md`. Frontmatter `name` must equal the folder name.
- The `description` decides whether the skill ever triggers. Start it with "Use when…" and include the real error text or symptom.
- Only write what an agent wouldn't already know. Every skill needs confirm, fix, and verify steps, plus a Gotchas section.
- Validate with `uvx --from skills-ref agentskills validate skills/<name>`, and add a row to the README table.
