---
title: "练习 7 - 创建并使用 QA 智能体"
description: "创建一个 QA 自定义智能体，将 Issue 需求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks`技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在把这些能力整合到具有明确 QA 流程的自定义智能体中。

在本课中，你将：

- 查看自定义智能体如何结合指令、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，并根据筛选 Issue 审查它的发现。

## 场景

在打开拉取请求（PR）之前，Tailspin Toys 希望一致地审查需求、代码质量、自动检查、测试覆盖范围和浏览器行为。自定义智能体可以协调这一 QA 流程，并提供可复用的报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown 配置中定义的专用 Copilot。配置描述智能体的用途、指令和可用工具。本研讨会将使用 `.github/agents/qa.agent.md`定义 QA 角色，并在 Copilot CLI 中选择它。

你使用过的自定义功能各有不同用途：仓库指令描述团队标准；`quality-checks`技能封装可重复检查；Playwright MCP 提供浏览器工具；QA 配置告诉 Copilot 如何使用这些能力评估需求并报告发现。它不会取代这些功能，也不需要另起对话。

## 创建 QA 配置

在打开功能 PR 前，请 Copilot 创建可复用的 QA 配置。该配置应定义 QA 执行的检查以及必须遵守的边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   在 .github/agents/qa.agent.md中创建名为 QA的自定义智能体。它应根据 Issue和已约定的需求检查功能，遵循仓库指令，运行 quality-checks技能，并使用 Playwright MCP验证行为；覆盖范围不足时应添加测试。

   每项需求都应附带证据报告为通过、失败或受阻。修改实现代码前必须先询问，并且不得提交更改或打开拉取请求。

   当前只创建配置，以便我审查。
   ```

## 检查配置

使用新智能体前，请审查其配置，确认 Copilot 已捕获预期的 QA 工作流和边界。这样可以防止智能体在你只希望验证功能时修改功能或扩大范围。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description`是必需字段；`name`是可选字段，但设置后会让智能体具有清晰的显示名称。
3. 阅读配置指令，确认 QA 从需求开始，遵循仓库指令，运行 `quality-checks`技能，并使用 Playwright MCP。
4. 确认 QA 会报告支持性证据，在修改实现代码前询问，并且不会提交更改或打开拉取请求。
5. 如果生成的配置缺少其中任何职责或边界，请在继续前让默认智能体修改。

## 根据 Issue 运行 QA

Copilot CLI 会在对话开始时加载项目智能体。创建配置后恢复同一个筛选对话，然后选择 QA，使它能使用上下文中已有的 Issue 和规划决策。

1. 使用以下提示词启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 因为你刚创建了智能体，所以它可能暂时不会出现在可用智能体列表中。智能体确实已存在，上述命令可以激活它。

2. 使用以下提示词请 QA 智能体审查功能：

   ```plaintext
   根据 Issue和我们计划中的决策审查筛选功能。它是否已准备好创建 PR？
   ```

3. QA 智能体开始工作！
4. 完成后阅读它提供的报告。

## 总结和后续步骤

你已将可复用的专业角色加入工作流，并审查了其工作。在本课中，你：

- 查看了自定义智能体如何结合指令、技能和 MCP 工具。
- 创建并检查了可复用的质量保证配置。
- 选择了 QA 智能体，并根据筛选 Issue 审查了其发现。

现在，实现、技能更新、QA 配置、测试和验证报告均已准备好供审查。接下来，你将[把它们整合到功能 PR 中，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
