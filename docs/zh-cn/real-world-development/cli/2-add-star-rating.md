---
title: "练习 2 - 添加星级评分：快速获得成果"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发的浏览器中审查，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

既然已经安装 Copilot CLI 并尝试过一次对话，现在可以开始第一次修改项目。修改范围保持较小：游戏数据中已有星级评分，但首页的游戏卡片尚未显示它。你将让智能体显示评分、审查更改，并将其作为第一个拉取请求合并。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话。
- 请智能体对项目进行小幅修改。
- 使用 `/diff`审查更改。
- 运行应用，并在转发的浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 的每款游戏都可以拥有星级评分，而且该评分已显示在游戏详情页面上。相比之下，首页的游戏卡片只显示标题、类别、发行商和说明。作为热身练习，你将让智能体在每张卡片上显示现有评分；这是一个小而独立的修改，非常适合第一次会话。

## 对话的结构

**对话**是你与 Copilot CLI 协作完成任务的环境。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的仓库和 Git 分支，不会创建专用工作树。保存的对话可以让你稍后继续同一讨论；文件和分支仍是磁盘上的普通 Git 状态。

在对话中，你会看到三类内容：提示词和智能体回复、智能体探索与编辑文件时的工具活动，以及可使用 `/diff`检查的更改。

## 开始对话并请求更改

现在开始新的对话并实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，在 Mac 上按 <kbd>Control</kbd>+<kbd>\`</kbd>，在 Windows/Linux 上按 <kbd>Ctrl</kbd>+<kbd>\`</kbd>。
3. 如果尚未启动 Copilot，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用 `/new`斜杠命令并按 <kbd>Enter</kbd>，确保已开始新会话。
5. 使用以下提示词请求更改：

   ```plaintext
   在列表页的每张游戏卡片中，以 5分制显示每款游戏的 starRating。如果评分为 null，则显示“No rating yet”。保持卡片布局不变，添加测试并运行相关检查。
   ```

Copilot 会探索项目，定位用于显示游戏详情的文件，并创建必要代码。至此，你已通过 Copilot CLI 添加了一项新功能！

## 审查差异

所有 AI 生成的更改在合并前都应审查，即使是小修改也是如此。现在就在 Copilot CLI 中查看更改。

1. 输入 `/diff`并检查每个更改的文件。
2. 确认存在评分时卡片会显示数字评分，且 `starRating`为 `null`时会显示 `No rating yet`。
3. 确认测试涵盖两种状态。
4. 审查 Copilot 运行的检查结果，并请它修复任何失败项。
5. 完成审查后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性而非确定性，因此具体代码可能有所不同。应审查行为，而不要期待完全相同的实现。

## 检查更改

当然，不能只读代码而假定它能正常工作。让 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   启动应用，以便我在浏览器中检查星级评分更改。告诉我 URL，并让服务器继续运行。
   ```

2. 当 Codespaces 报告端口 `4321`可用时，选择 **Open in Browser**。
3. 确认游戏卡片会将评分显示为五分制。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   停止你启动的开发服务器。
   ```

## 创建并合并第一个拉取请求

现在已经完成功能！接下来创建拉取请求（PR），将新代码合并到项目中。

1. 请默认智能体提交更改：

   ```plaintext
   使用合适的提交消息提交已审查的星级评分更改。
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI 显示的 URL 来打开 PR。
4. 审查更改的文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI 交付了第一次更改。具体来说，你已经：

- 在功能分支上开始了聚焦的 Copilot 对话。
- 指示智能体对游戏卡片进行小幅修改。
- 使用 `/diff`审查更改。
- 运行应用，并在转发的浏览器中确认星级评分。
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选 Issue 开始并使用 Plan 与 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 员令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
