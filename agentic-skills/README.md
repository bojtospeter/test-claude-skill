# Agentic Skills

[Agent Skills](https://agentskills.io/) that greet Peter. Works with any Agent Skills-compatible AI coding agent.

## Install

**Claude Code:**

```bash
claude plugin marketplace add bojtospeter/test-claude-skill
claude plugin install hello-peter
```

**Other agents:**

Copy the skill file into your agent's skills directory. Most agents look for skills under `.agents/skills/` in the project or `~/.agents/skills/` globally.

Check your agent's documentation for its exact skills directory path.

## Use

```
/hello-peter
```

The skill will respond with **Hello Peter**.

## Structure

```
skills/
└── hello-peter/
    └── SKILL.md ← skill definition (agentskills.io format)
```

## License

MIT
