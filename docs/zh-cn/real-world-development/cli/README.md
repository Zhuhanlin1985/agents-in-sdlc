---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "在学习 Copilot CLI 模式、自定义功能、MCP 工具和拉取请求自动化的同时，构建、验证并交付两项 Tailspin Toys 更改。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** 将 GitHub Copilot 作为智能体编程助手放入终端。它可以探索代码库、生成代码、运行命令并连接外部工具；所有操作都可在命令行中完成，无需切换到图形编辑器。

本研讨会遵循一个连续的 Tailspin Toys 工作流：

1. 在 GitHub Codespaces 中准备项目、安装 Copilot CLI，并熟悉基本用法。
2. 添加星级评分更改，在浏览器中审查，然后手动合并第一个拉取请求（PR）。
3. 从筛选 Issue 开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建，然后在 Interactive 模式中审查。
4. 更新仓库指令并将其应用于筛选工作。
5. 自定义现有的 `quality-checks` 技能并使用它运行项目检查。
6. 添加 Playwright Model Context Protocol（MCP）服务器，并使用它在浏览器中检查筛选行为。
7. 创建质量保证（QA）自定义智能体，用它审查需求、覆盖范围和验证证据。
8. 审查完整的筛选更改，并使用 Agent Merge 管理筛选 PR。
9. 探索上下文、模型、共享以及可选委派给云智能体等实用斜杠命令。

为了让研讨会更聚焦，你将创建两个 PR：星级评分更改，以及包含指令更新、技能更新、QA 配置和测试的筛选更改。筛选和质量工作共享一个会话和分支，因此你可以在已有工作基础上继续推进。

## 练习

| 练习 | 主题 | 说明 |
| ------ | ----- | ----------- |
| [0. 先决条件][ex0] | 设置 | 创建仓库和 Codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证 Copilot CLI，然后熟悉环境 |
| [2. 添加星级评分：快速获得成果][ex2] | 首次更改 | 显示现有评分及空值回退，然后合并第一个 PR |
| [3. 智能体模式：Plan 与 Autopilot][ex3] | 智能体模式 | 根据 Issue 规划功能，使用 Autopilot 构建，然后在 Interactive 模式中审查 |
| [4. 使用自定义指令指导 Copilot][ex4] | 上下文 | 查看并更新指令，然后将其应用于筛选工作 |
| [5. 自定义并使用 quality-checks 技能][ex5] | 可重复检查 | 查看现有技能、更改报告格式并运行它 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器观察 | 在 CLI 中配置 MCP，并检查筛选行为 |
| [7. 创建并使用 QA 智能体][ex7] | 需求与覆盖范围 | 创建并选择专业配置，然后收集最终验证证据 |
| [8. 创建并合并功能 PR][ex8] | 审查与合并 | 审查完整更改、创建 PR，并使用 Agent Merge |
| [9. GitHub Copilot CLI 中的斜杠命令][ex9] | CLI 功能 | 查看上下文、模型、共享以及委派给云智能体的选项 |
| [10. 总结与后续步骤][ex10] | 概述 | 回顾工作流、可复用的自定义设置和更多资源 |
| [可选：集成 Foundry][foundry] | 托管智能体 | 准备模型，部署基于目录的智能体，并将其连接到网站 |

## 先决条件

参加本研讨会前，请确保具备以下条件：

- [ ] 拥有有效 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 创建仓库和 Codespace 的权限
- [ ] 熟悉终端或命令行的基本操作

> [!TIP]
> 没有付费计划？经验证的学生可通过 [GitHub Education][student-plan] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能。

> [!NOTE]
> 如果使用的是 Copilot Business 或 Copilot Enterprise，请确保管理员已启用 Copilot CLI。

## 开始

**[从先决条件开始 →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
