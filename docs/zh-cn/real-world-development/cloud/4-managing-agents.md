---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几个练习中，你让 Copilot 云智能体处理了三项旨在改善用户体验和添加功能的独立任务。虽然云智能体设计为异步自主运行，但监控这些任务仍然非常重要。

GitHub.com 上的[智能体页面][agents-page]等工具可用于管理分配给云智能体的任务。可在任务控制中心查看所有带开放拉取请求（PR）的智能体任务，查看执行情况，甚至引导进行中的会话。

在本课中，你将：

- 使用智能体页面监控云智能体任务。
- 引导进行中的会话以请求更多功能。

## 场景

分配无障碍智能体创建高对比度模式后，团队意识到同时添加浅色模式也很有价值。既然已经在更新网站样式并添加切换功能，顺带加入该功能很自然。你希望引导智能体同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看分配给 Copilot 云智能体的任务当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。应能看到你分配给 Copilot 的任务，包括：
   - 更新代码库文档。
   - 生成修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个运行中的任务，并查看 Copilot 已执行的操作，例如：
   - 从仓库检出代码。
   - 创建 Copilot 工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的各个步骤。

> [!NOTE]
> 显示的准确步骤取决于 Copilot 的工作状态和采用的方法。

4. 右侧还会出现拉取请求（PR）窗格，可借此查看 PR 和更改的文件。

## 引导云智能体

既然已经看到活跃任务，现在请 Copilot 在处理高对比度模式时同时添加浅色模式切换。

1. 选择与添加高对比度模式对应的会话。具体标题会因 Copilot 使用的名称和当前工作状态而有所不同。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 查看会话几分钟，直到它表示已经完成设置并开始工作。看到类似以下的消息时，即表示已开始。
3. 在 **Steer active session while Copilot is working**对话框中添加以下提示：

    ```plaintext
    在实现高对比度模式的同时，也添加浅色模式。应提供相应切换控件，让用户选择所需的显示模式。
    ```

    ![智能体页面中的云智能体任务，并高亮显示引导进行中会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示。
5. 注意 Copilot 如何确认提示并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会开始处理更新后的任务！发送消息后，它会先完成正在进行的步骤，再把新请求纳入工作流程。

该过程也需要几分钟，这是回顾目前所学内容的好时机。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面：这是监控和引导 GitHub Copilot 云智能体任务的中心。通过任务控制中心，可以跟踪所有进行中和已完成的任务，审查工作，并调整进行中任务的范围或提供更多指导。

你了解了以下概念：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 引导进行中的会话以请求额外功能。

Copilot 正在完成无障碍功能，现在可以转到[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [自定义智能体简介][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
