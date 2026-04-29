# test-claude-skill

A test repository for distributing a Claude Code skill via the plugin marketplace.

## [AI Agent Skill](./agentic-skills/)

An [Agent Skill](https://agentskills.io/) that greets Peter. Works with any [Agent Skills](https://agentskills.io/)-compatible AI coding agent.

**Install with Claude Code:**

```bash
claude plugin marketplace add bojtospeter/test-claude-skill
claude plugin install hello-peter
```

**Other agents** — the skill follows the [Agent Skills](https://agentskills.io/) open format and works with any compatible agent. See [agentic-skills/README.md](./agentic-skills/README.md) for manual installation.

**Use:**

```
/hello-peter
```

The skill will respond with **Hello Peter**.
