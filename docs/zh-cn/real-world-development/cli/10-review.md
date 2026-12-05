---
title: "练习 10 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义设置和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在一个连续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace，安装了 Copilot CLI，探索了项目，并找到预置的筛选 Issue。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选 Issue 开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义指令指导智能体，自定义现有的 `quality-checks`技能，并用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol（MCP）服务器，并用它在真实浏览器中探索筛选功能。
- 创建并选择了质量保证（QA）自定义智能体，用它评估需求、覆盖范围、技能结果和浏览器证据。
- 审查了完整的筛选更改，并为筛选 PR 授权 Agent Merge。
- 查看了上下文、模型、共享以及可选云委派等斜杠命令。

## 交付的内容

研讨会有两个 PR里程碑，每个里程碑都位于从更新后的 `main`创建的独立分支上：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`以及明确的未评分状态。
2. **筛选和质量工作流**：实现筛选功能，更新并应用指令，自定义 `quality-checks`报告，创建 QA 配置，并包含相关测试。

从筛选规划到创建 PR，你始终使用相同的对话和分支。为简化研讨会，这些工作合并到了一个 PR 中。

## 不同类型的验证

你从多个角度检查代码：自动测试、亲自检查浏览器，以及 Copilot通过 MCP探索浏览器。`quality-checks`技能运行了单元测试、lint 和类型检查，并按照新格式报告结果。在创建 PR 前，QA 将这些结果与需求和测试覆盖范围审查结合起来。

添加的测试应弥补真实缺口；如果 QA运行无需新测试也可能是正确的。授权合并前要审查代码和证据，更改后还应刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会塑造其工作。在本研讨会中，你更新了指令、自定义了技能、创建了 QA 配置，并配置了 MCP 服务器。可在多个对话中复用这些自定义设置，并随团队需求变化调整。指令用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专业角色，MCP 服务器用于连接外部工具。请审查实际更改和工具结果，而不只依赖智能体摘要。

根据任务匹配**模式和模型**。使用 **Plan**在构建前思考方案，使用 **Interactive**在聚焦更改中保持参与，使用 **Autopilot**处理边界明确的任务。日常编辑选择较快模型，复杂工作选择能力更强的模型。

上下文的重要性不亚于基础设施。清楚说明要构建**什么**、**为什么**以及**如何**构建，会显著改变产出。

## 继续探索

你已覆盖核心工作流，还有几个值得了解的 CLI 功能：

- 使用 `/review`请代码审查智能体分析更改。
- 使用 `/rubber-duck`讨论问题并获得另一种视角。
- 使用 `/fleet`并行协调独立子任务。
- 使用 `/worktree`隔离独立任务。
- 使用 `/delegate`将任务发送给 Copilot 云智能体。

## 后续步骤

提高任何工具的使用能力，最好的方法就是持续使用。可用于生产代码、业余项目，或那些你思考多年却一直没有动手构建的小应用。与团队分享学习成果，也向他们学习。与往常一样，多浏览文档。

如果想从终端扩展 Tailspin Toys，请继续完成可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
