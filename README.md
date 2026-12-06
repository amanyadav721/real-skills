# real-skills

![real-skills: Agent Skills for real coding problems](docs/images/banner.svg)

Open-source [Agent Skills](https://agentskills.io) for real coding problems.

## What this is for

AI coding agents are good at general programming. They still get stuck on the problems that cost developers hours: a misleading error message, a version upgrade with a hidden trap, a bug that only shows up in CI, or a config that silently does the wrong thing. The fix is usually known; someone already lost a day finding it.

A **skill** packages that fix so an agent can use it. It's a folder with a `SKILL.md` file that tells the agent:

1. **When it applies**: the symptoms and error messages that point to this problem.
2. **How to confirm it**: the check that proves this is the real cause.
3. **How to fix it**: the smallest change that fixes the root cause.
4. **How to verify it**: the command that proves the fix worked.
5. **Gotchas**: the fixes that look right but aren't.

Every skill here comes from a problem someone actually hit and fixed. Generic advice the model already knows doesn't belong here.

Skills follow the open [Agent Skills spec](https://agentskills.io/specification), so they work in Claude Code, Claude.ai, the Claude API, and other agents that support the standard, such as Cursor, Codex, and Gemini CLI.

## Skills

| Skill | Problem it solves |
|-------|-------------------|
| [agent-domain-guardrails](skills/agent-domain-guardrails) | Your AI agent makes tool calls that pass the schema but break business rules, like refunding more than the order total. Adds deterministic domain checks (Pydantic, SPARQL, SHACL) before and after each tool call, with a Claude Code hook example. |
| [agent-ready-warehouse](skills/agent-ready-warehouse) | Your AI agent gives wrong answers to data questions, or you're about to wire it to Salesforce or Jira through MCP servers. Sets up the open Agents Schema standard so the agent queries your modeled warehouse with a map of what everything means. |
| [trustworthy-testing](skills/trustworthy-testing) | Your AI agent says "tested, it works" while bugs are still there. Makes its tests able to fail, and fixes every bug it finds along the way in the UI, the backend, or the database. |

### What each skill fixes

**agent-ready-warehouse**

![agent-ready-warehouse: without the skill the agent queries Salesforce, Jira and Slack MCP servers and gets a wrong number; with it the agent reads the AGENTS.ROOT map, queries the modeled warehouse and matches the dashboard](docs/images/agent-ready-warehouse.svg)

**trustworthy-testing**

![trustworthy-testing: without the skill the agent reports "everything works" and misses a copied expected value, a time zone bug in the database, a double submit and a broken label; with it each check has an expected value, three bugs are fixed and re-tested, and untested areas are named](docs/images/trustworthy-testing.svg)

## How to use

### 1. Install

**Claude Code.** Add this repo as a plugin marketplace, then install it:

```
/plugin marketplace add amanyadav721/real-skills
/plugin install real-skills@real-skills
```

To get new skills later, run `/plugin marketplace update real-skills`.

**Other agents (Cursor, Codex, Gemini CLI, and more).** Use the [skills](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add amanyadav721/real-skills
```

It installs into the current project by default; add `-g` to install for all your projects. To install one skill only, add `--skill <skill-name>`. To update, run `npx skills update`.

**Claude.ai.** Zip a skill's folder from [`skills/`](skills) and upload it as a custom skill. See [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude).

**Manually.** Copy a folder from [`skills/`](skills) into `~/.claude/skills/` (all your projects) or `.claude/skills/` (one project).

### 2. Use

You don't need to do anything special. Describe your problem the way you normally would, for example by pasting the error. The agent reads each installed skill's description and loads the matching skill on its own.

To call a skill directly, name it ("use the `<skill-name>` skill"). In Claude Code you can also type `/real-skills:<skill-name>`, or `/<skill-name>` if you copied the skill into a skills folder yourself.

## What's in the repo

```
skills/<skill-name>/
├── SKILL.md       # required: frontmatter (name, description) + instructions
├── scripts/       # optional: code the agent can run
├── references/    # optional: docs the agent reads only when needed
└── assets/        # optional: templates, sample files
template/SKILL.md  # copy this to start a new skill
```

## Contributing

Hit a problem that cost you hours, and fixed it? Turn it into a skill so nobody's agent has to rediscover it. See [CONTRIBUTING.md](CONTRIBUTING.md) for what makes a great skill and how to add one.

## License

[MIT](LICENSE)
