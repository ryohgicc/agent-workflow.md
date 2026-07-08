# Agent Workflow

A reusable workflow document for AI coding agents and humans working in software repositories.

The main file is [`agent-workflow.md`](agent-workflow.md). It covers:
- Work modes by task risk.
- A repeatable agent execution loop.
- A command matrix template.
- Schema and migration safety.
- Code style and UI guidance.
- Git safety.
- Automatic README maintenance.
- Documentation, deployment, and handoff rules.

## Use With Codex

To use this workflow as your default Codex instruction file:

```bash
mkdir -p ~/.codex
curl -L https://raw.githubusercontent.com/ryohgicc/agent-workflow.md/main/agent-workflow.md -o ~/.codex/AGENTS.md
```

Codex will use `~/.codex/AGENTS.md` as a global personal instruction file. A repository can still add its own `AGENTS.md` for project-specific rules.

## Use In A Project

Recommended layout:

```text
AGENTS.md
docs/agent-workflow.md
```

Use `docs/agent-workflow.md` for reusable rules, and keep `AGENTS.md` focused on the project adapter:
- Project architecture.
- Important paths.
- Source of truth and data model.
- Real install, test, lint, build, migration, and deploy commands.
- Deployment target.
- Project-specific risk areas and conventions.

## Update Your Global Copy

Run this whenever you want to refresh your local Codex default:

```bash
curl -L https://raw.githubusercontent.com/ryohgicc/agent-workflow.md/main/agent-workflow.md -o ~/.codex/AGENTS.md
```
