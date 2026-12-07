# AI Engineer Skill

A portable, practical skill system for AI, ML, data science, and data analytics engineers. The skills are plain Markdown and can be used with Claude Code, Cursor, Windsurf, Cline, Copilot, Continue, Zed, or any AI coding tool that can read project instructions.

## Skills

| Skill | Use it for |
| --- | --- |
| [AI engineering](skills/ai-engineering/SKILL.md) | LLM applications, retrieval, agents, and model-backed features |
| [ML engineering](skills/ml-engineering/SKILL.md) | Training, evaluation, deployment, and monitoring of machine-learning systems |
| [Data science](skills/data-science/SKILL.md) | Statistical analysis, experimentation, and predictive modeling |
| [Data analytics](skills/data-analytics/SKILL.md) | SQL, metrics, dashboards, and decision-support analysis |

## Use with your AI coding tool

1. Add this repository to your workspace or copy the relevant skill file into your project.
2. Ask your AI coding tool to read the relevant `SKILL.md` before starting the task. Select more than one when work spans domains.
3. Give it the goal, context, constraints, and available data or code. Review its assumptions and results before relying on them.

These are tool-agnostic instructions, not plugins or automatic integrations. Each tool may have its own mechanism for loading project instructions; use that mechanism to reference the selected Markdown files.

## Shared working principles

- Start by clarifying the decision or user outcome, then inspect the existing project and its conventions before proposing changes.
- Make the smallest complete change. Prefer reproducible workflows, established project dependencies, and explicit assumptions.
- Protect sensitive data: do not expose credentials or personal data, and do not send private data to external services without authorization.
- Validate the result with appropriate tests, evaluation, or data-quality checks. State what was and was not verified.
- Treat model outputs and analytical findings as fallible; include uncertainty and limitations where they affect decisions.
