---
title: "练习 8 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证（QA）配置和测试都保存在同一个分支上。现在可以一起审查并创建拉取请求。星级评分的拉取请求（PR）由你本人合并；这次让 **Agent Merge** 管理其余流程。

> [!NOTE]
> 通常，功能、指令更新、技能更新和 QA 智能体会拆分为多个 PR。为简化研讨会，本工作流将筛选和质量工作保存在同一个对话和分支中，并全部纳入此 PR。

在本课中，你将：

- 了解 Agent Merge，以及它如何自动化合并生命周期。
- 检查完整的功能更改和验证证据。
- 创建筛选 PR。
- 审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选工作流中，你已使用 Copilot 规划、实现并验证功能。Tailspin Toys 希望自动化剩余的 PR 工作，同时由开发者控制合并授权。

## 认识 Agent Merge

**Agent Merge**会自动化完成拉取请求所需的剩余工作。启用后，Copilot 会处理阻碍 PR 的问题，包括修复失败的持续集成（CI）检查、回复审查意见以及必要时变基，然后在仓库允许的情况下启用 GitHub 自动合并。

截至目前，你都是亲自选择 **Merge pull request**。Agent Merge 可以承担这一责任。启用它之前，请审查工作并确认它已准备就绪。

## 使用 Agent Merge 管理 PR

代码已经全部创建完成，现在一起审查、创建 PR，并让 Agent Merge 管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 Agent Merge。
6. Copilot 会监控 PR 上的持续集成流程。所有流程成功后，它会执行合并。
7. 确认看到类似 `"PR #14 was squash-merged successfully."`的 Copilot 消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、仓库设置或权限限制。如果流程受阻，请阅读报告的原因；如果仓库允许，则在审查后手动完成合并。

## 总结和后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试与验证代码，以及现在的拉取请求流程。在本课中，你：

- 了解了 Agent Merge，以及它如何自动化合并生命周期。
- 检查了完整的功能更改和验证证据。
- 创建了筛选 PR。
- 审查后启用了 Agent Merge，并确认 PR 已合并。

接下来，你将[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，包括上下文、模型、共享以及可选的云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
