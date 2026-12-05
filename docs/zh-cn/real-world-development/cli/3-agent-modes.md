---
title: "练习 3 - 智能体模式：Plan 与 Autopilot"
description: "使用 Plan 确定方案，使用 Autopilot 根据 Issue 实现筛选功能，并在 Interactive 模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们首先在项目中添加了一个小功能，但更大的更改需要更完善的流程。幸运的是，GitHub Copilot CLI 可融入组织现有的工作流，确保以正确方式构建正确的内容。这是数个练习中的第一个；你将遵循典型的智能体驱动开发流程：先使用 Issue 生成新功能，确保代码有效、功能符合预期，最后成功合并到项目中。

> [!NOTE]
> 在继续处理筛选功能时，你将使用同一个对话和分支。通常，不同类型的文件会使用不同分支或 PR，但我们会适当简化流程，以便集中关注核心概念。

在本课中，你将：

- 从 GitHub Issue 开始新的 Copilot 对话。
- 在 Plan 模式中确定需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

后续练习中，你将更新仓库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并创建功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，访问者需要按类别和发行商筛选游戏。待办事项 Issue 描述了该功能，但在编码前还需要就类别组合等细节达成一致。你将使用 Plan 模式解决这些决策，然后用 Autopilot 授权实施有明确边界的实现。

## 背景

将 AI 编程智能体引入开发流程不会改变基本原则，反而会让这些原则更加重要。大多数开发者遵循类似流程：

1. 从描述待办工作的 Issue 开始。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 在代码审查完成且持续集成流程通过后合并代码。

> [!NOTE]
> 具体步骤会因团队和组织而异，但大多只是上述流程的变体。

坚持使用这一标准流程，可以确保 AI 生成的代码符合需求，并与手写代码经历相同的审查过程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **Interactive**：你与智能体一起工作。智能体提出更改，并在继续前等待你的输入。
- **Plan**：智能体先制定计划，不能编辑项目文件。
- **Autopilot**：智能体自主工作，编写代码、运行测试并持续迭代，直到任务完成。

先进入 Plan 模式并审查计划，再使用 Autopilot 实施。

## 从 Issue 开始

开始筛选工作前，返回 Codespace，并确保仓库和终端已准备好。

1. 返回 Codespace。如果它已停止，请先重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端未打开，在 Mac 上按 <kbd>Control</kbd>+<kbd>\`</kbd>，在 Windows/Linux 上按 <kbd>Ctrl</kbd>+<kbd>\`</kbd>。
4. 更新 `main`并为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues** 标签页。
7. 按 <kbd>A</kbd>显示所有 Issue。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的 Issue。
9. 按 <kbd>C</kbd>将 Issue 添加到提示词，并返回 **Session** 标签页。

注意提示词现在以 `#7`或类似编号开头。使用 `#`可以将 GitHub Issue 或拉取请求（PR）纳入上下文。

## 规划筛选功能

规划让你有机会在交给 Copilot 前确定功能实现或任务执行的方法。对于复杂工作，花一点时间规划始终是好主意。切换到 Plan 模式，请 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。确认提示词下方的模式指示器显示 **Plan**。
2. 在上一步添加的 Issue 引用后输入以下提示词：

   ```plaintext
   制定实现此功能的计划。
   ```

Copilot 会探索项目并确定最佳方案来制定计划。

3. Copilot 可能会询问筛选功能应如何工作。根据你的偏好回答；这里没有唯一的正确答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动并审查计划。
6. 如果计划的某部分与你的决策不符，请让 Copilot 修改。

## 批准 Autopilot

计划已经编写并审查完毕，现在可以实施了！使用 Autopilot，让 Copilot 开始工作。

Autopilot 会让 Copilot 持续迭代，直到它认为任务已经完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或当前已安装版本中具有相同含义的选项。
2. 确认提示词下方的模式指示器显示 **Autopilot**。
3. 查看 Copilot 按既定计划迭代、生成代码并运行测试的过程。

> [!NOTE]
> 批准可能会立即开始实施，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为完成。

## 审查并验证实现

代码生成后，需要像审查其他代码一样审查后再合并。现在先审查代码，再运行网站以确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与 Issue 以及规划期间作出的决策进行比较。
4. 完成代码审查后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot 修复任何失败项。

## 探索新功能

代码看起来没问题，但能否运行？像之前一样启动应用，并通过 Codespaces 转发的端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   启动应用，以便我在浏览器中尝试筛选功能。告诉我 URL，并让服务器继续运行。
   ```

2. 当 Codespaces 报告端口 `4321`可用时，选择 **Open in Browser**。
3. 测试计划中约定的类别筛选、发行商筛选及其组合。
4. 确认重置行为和空结果行为符合 Issue 和你的决策。
5. 返回 Codespace，并请 Copilot 停止已启动的开发服务器。

## 总结和后续步骤

你已使用不同的对话模式构建并审查一个功能。在本课中，你：

- 从 GitHub Issue 开始了新的 Copilot 对话。
- 在 Plan 模式中确定了需求。
- 使用 Autopilot 模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，通过[使用自定义指令][next-lesson]，深入了解如何确保生成的代码遵循文档化的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 员令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
