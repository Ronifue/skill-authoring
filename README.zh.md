[English](README.md) | 中文

# Skill Authoring

`skill-authoring` 帮你把反复执行的任务写成 Agent Skill，评审已有的 `SKILL.md`，并检查另一个 Agent 在新会话里能否按要求完成任务。

可以从一句反复说过的提醒开始。例如，Agent 经常指出某项改动超出了要求，却没有提供证据。你可以把引用证据的要求写进 Skill，供以后的评审使用。

## 安装

日常使用只需将 [SKILL.md](SKILL.md) 复制到下表中对应的目录。要评测 `skill-authoring` 本身，请同时复制 [evals/evals.json](evals/evals.json)，保留 `evals/` 子目录。

| Agent | 所有项目 | 单个项目，路径相对于项目根目录 |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills/skill-authoring/` | `.agents/skills/skill-authoring/` |
| [OpenCode](https://opencode.ai/docs/skills/) | `~/.agents/skills/skill-authoring/` | `.opencode/skills/skill-authoring/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/skill-authoring/` | `.claude/skills/skill-authoring/` |
| [Cursor](https://cursor.com/docs/skills) | `~/.cursor/skills/skill-authoring/` | `.cursor/skills/skill-authoring/` |

首次在 Codex 或 OpenCode 中安装时，也可以直接克隆整个仓库，评测案例会一起下载。

```bash
git clone https://github.com/Ronifue/skill-authoring.git ~/.agents/skills/skill-authoring
```

## 使用示例

试着让 Agent 写一份可以在新会话中使用的 Skill。

> 请用 `skill-authoring` 写一个只读 Skill，检查 diff 中的改动是否超出我的要求。每指出一项超出范围的改动，都要引用我的原始要求和对应的 diff 行。如果所有改动都在范围内，直接说明。请在回复中给出完整的 `SKILL.md`。

新建一个会话，提供生成的 Skill、原始要求“修正按钮文字的拼写”，以及一份同时修改了拼写和超时时间的 diff。评审结果应该指出超时时间的改动超出了要求，并引用两处证据。再用一份只修正拼写的 diff 测试，评审结果应该明确说明所有改动都在范围内。

## 处理已有的 Skill

| 目标 | 请求示例 |
|---|---|
| [评审指令](SKILL.md#review) | “请找出这个 Skill 中互相冲突的规则，举例说明同一个输入会导致哪两种操作。” |
| [精简内容](SKILL.md#design-questions) | “请合并重复的审批规则，保留内部预览的豁免条件，并检查其他发布是否仍然需要审批。” |
| [排查触发问题](SKILL.md#diagnose-activation) | “手动选择发票 Skill 时可以正常使用，为什么我要求核对发票时它没有自动触发？” |
| [安装前检查安全性](SKILL.md#assess-safety) | “请检查这个离线文档摘要 Skill，安装脚本可能会把哪些数据发送到外部服务？” |

评审、方案设计和问题诊断都以只读方式进行。需要修改文件并验证结果时，请明确要求 Agent 执行修改。

## 评测 `skill-authoring` 本身

你可以让 `skill-authoring` 评审[自己的指令](SKILL.md#review)，并说明评审在哪里结束。它应该在给出评审结论后停止。要进一步[验证实际效果](SKILL.md#verify)，可以使用 [evals/evals.json](evals/evals.json) 中的两组案例。

- **10 个任务案例**。在新会话中提供 `prompt` 和 `files` 列出的文件。完成后，对照 `expected_output` 和案例中列出的 `assertions` 检查结果。对于创建类任务，按照上面的示例，用新输入测试生成的 Skill。
- **8 个触发场景**。只向负责选择 Skill 的模型提供 `query` 和客户端实际展示的元数据。将模型的选择与 `should_trigger` 对照。要确认客户端是否实际加载了 Skill，还需要检查加载记录。

比较两个版本时，保持请求、模型、设置和工具一致。分别记录哪些问题得到解决，以及哪些原本通过的案例出现了新的问题。

## 参考来源

本指南参考了以下资料。

- [Anthropic Agent Skills 文档](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills)
- [OpenAI Codex Skills 指南](https://developers.openai.com/codex/skills)
- [Agent Skills 规范](https://agentskills.io/specification)与[编写最佳实践](https://agentskills.io/skill-creation/best-practices)
- [COMPASS Skill 编写教程](https://dongshuyan.com/compass-skills/skill-writing-tutorial.html) by dongshuyan
- [Linux DO - 【这里是沃基】如何写一个好的skill 让你的效率加倍](https://linux.do/t/topic/1923706) by woji_666
- agentpatterns.ai、Perplexity 研究、mgechev 最佳实践等社区模式

## 许可证

[MIT](LICENSE)
