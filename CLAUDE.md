# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Structure

This is a Claude Code agent harness — a minimal scaffold for developing and testing Claude Code subagents.

- `.claude/agents/` — subagent definition files go here (markdown files that define specialized agents)
- `_workspace/` — working directory for agents to use during task execution

## Subagent Files

Agent definitions in `.claude/agents/` are markdown files with YAML frontmatter. Example structure:

```markdown
---
name: my-agent
description: What this agent does and when to invoke it
---

Agent instructions here.
```

No build step, test runner, or package manager is configured yet.
