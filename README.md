English | [中文](README.zh.md)

# Skill Authoring

`skill-authoring` helps you turn a recurring task into an Agent Skill, review an existing `SKILL.md`, and test whether another agent can use it in a fresh session.

Start with a correction you keep making. If an agent regularly flags unrelated edits without showing any evidence, you can turn that feedback into a rule for future reviews.

## Installation

For everyday use, copy [SKILL.md](SKILL.md) to the directory for your agent below. To evaluate `skill-authoring` itself, also copy [evals/evals.json](evals/evals.json), keeping the `evals/` subdirectory.

| Agent | All projects | One project, relative to its root |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills/skill-authoring/` | `.agents/skills/skill-authoring/` |
| [OpenCode](https://opencode.ai/docs/skills/) | `~/.agents/skills/skill-authoring/` | `.opencode/skills/skill-authoring/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/skill-authoring/` | `.claude/skills/skill-authoring/` |
| [Cursor](https://cursor.com/docs/skills) | `~/.cursor/skills/skill-authoring/` | `.cursor/skills/skill-authoring/` |

For a fresh installation with Codex or OpenCode, you can clone the full repository, including the evaluations.

```bash
git clone https://github.com/Ronifue/skill-authoring.git ~/.agents/skills/skill-authoring
```

## Try it

Ask your agent to draft a skill you can use in another session.

> Use `skill-authoring` to write a read-only skill that checks whether a diff goes beyond my request. For each finding, quote my request and the relevant diff lines. If everything is in scope, say so. Return the complete `SKILL.md` here.

Give a fresh session the generated skill, a request to fix a typo in a button label, and a diff that also changes a timeout. The reviewer should flag the timeout change and cite both sources. Try again with only the typo fix. The reviewer should report no scope issues.

## Work with an existing skill

| Goal | Example request |
|---|---|
| [Review the instructions](SKILL.md#review) | “Find conflicting rules in this skill. Show an input that would lead to two different actions.” |
| [Simplify the skill](SKILL.md#design-questions) | “Consolidate the repeated approval rules. Preserve the internal preview exception and check that other releases still require approval.” |
| [Diagnose activation](SKILL.md#diagnose-activation) | “My invoice skill works when I select it manually. Why does it get skipped when I ask to reconcile invoices?” |
| [Check safety before installation](SKILL.md#assess-safety) | “Inspect this offline summarizer. What data could its setup script send elsewhere?” |

Reviews, plans, and diagnoses are read-only. Ask explicitly to apply changes when you want the agent to edit files and verify the result.

## Evaluate `skill-authoring`

For a quick self-review, ask `skill-authoring` to review [its own instructions](SKILL.md#review) and explain where the review ends. It should report its findings and stop. For a [behavioral evaluation](SKILL.md#verify), use [evals/evals.json](evals/evals.json).

- **10 task cases** — Give a fresh session the `prompt` and any `files` listed for the case. Afterward, compare the result with `expected_output` and any `assertions`. For creation tasks, test the generated skill on a new input as in the example above.
- **8 selection queries** — Show the selector only the `query` and the metadata your client exposes. Compare its choice with `should_trigger`. To confirm that the client actually loaded the skill, check its loading trace.

When comparing revisions, keep the requests, model, settings, and tools the same. Record which failures the revision fixes and which previously working cases regress.

## Credits

This guide draws on the following sources.

- [Anthropic Agent Skills documentation](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills)
- [OpenAI Codex Skills guide](https://developers.openai.com/codex/skills)
- [Agent Skills specification](https://agentskills.io/specification) and [authoring best practices](https://agentskills.io/skill-creation/best-practices)
- [COMPASS Skill Writing Tutorial](https://dongshuyan.com/compass-skills/skill-writing-tutorial.html) by dongshuyan
- [Linux DO — How to Write a Good Skill](https://linux.do/t/topic/1923706) by woji_666
- Community patterns from agentpatterns.ai, Perplexity research, and mgechev's best practices

## License

[MIT](LICENSE)
