---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot的[自定义智能体][custom-agents-concept]可以创建专用于开发工作流中特定任务或领域的 AI助手。通过在仓库的 `.github/agents`文件夹中定义 Markdown文件，可以向 Copilot提供专注的指令、最佳实践、编码模式和领域知识，引导它更有效地完成特定类型的工作。团队可以把专业经验沉淀为可复用智能体，例如强制遵循 [WCAG][wcag]合规性的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目的 `.github/agents`文件夹中的 Markdown文件定义，也可以在全局 `~/.copilot/agents`中定义。每个文件都包含至少带有 `name`和 `description`的 YAML frontmatter，后接定义智能体行为、专业知识和指令的 Markdown提示词。

### 自定义智能体与智能体技能的区别

自定义智能体与[智能体技能][agent-skills-concept]存在一定重叠。最简单的区分是：**自定义智能体是工作者，技能是工具**。

自定义智能体拥有自己的上下文窗口，并可在工作中编排技能或其他智能体。本实验中的无障碍自定义智能体会按无障碍指南审查和更新网站；工作过程中，它可能调用拉取请求工作流技能或运行并管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确方式。与其他 AI用法一样，应测试并迭代，以找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys致力于确保所有用户无论视觉能力或偏好如何都能访问众筹平台。近期反馈表明，文本与背景色的对比度不足，使部分用户难以阅读当前深色主题。为解决无障碍问题，设计团队要求实现可切换的高对比度模式。

由于无障碍性至关重要，希望尽快实现该功能。现在使用自定义智能体生成功能。

在本练习中，你将：

- 查看现有无障碍自定义智能体。
- 在 Copilot Chat中使用无障碍智能体实现高对比度模式。

## 查看无障碍自定义智能体

系统已为你创建无障碍自定义智能体。查看其内容，了解它如何指导 Copilot。

返回 codespace，打开终端，并从 `main`创建无障碍工作的新分支（筛选 PR将在练习 3中单独管理）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体的 `name`和 `description`frontmatter是必需的。

3. 查看后续章节，重点包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍开发最佳实践。
   - HTML、CSS和 JavaScript代码示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat中使用自定义智能体

VS Code会在 Copilot Chat视图底部的智能体下拉菜单中显示 `.github/agents`中定义的所有自定义智能体。选择自定义智能体后，会让会话按照该智能体的指令和工具范围工作。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat面板，并选择 **New Chat**开始新对话。模式和模型选择因练习而异；相关步骤会在适当位置说明。

1. 如果尚未选择，在 Chat视图的智能体下拉菜单中选择 **Agent**。

   ![Chat视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 选择 Chat视图底部的智能体下拉菜单（默认显示活动智能体 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送以下提示词：

    ```plaintext
    为网站添加高对比度模式。提供用户可设置的高对比度切换控件，并使用浏览器本地存储，使设置在页面重新加载后仍保持。
    ```

5. Copilot Chat会开始工作：探索代码库、提出更改并将编辑应用到项目文件。每项编辑都会在聊天中以内联差异和文件路径显示。
6. 编辑应用时，**Files changed**指示器会更新，以便查看智能体修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot会实际修改仓库中的 Astro组件、CSS和相关测试。

下一练习会审查并引导进行中的工作。

## 总结和后续步骤

本课介绍了 GitHub Copilot的[自定义智能体][custom-agents]：面向特定任务和领域的专业 AI助手。通过自定义智能体，可以把团队专业知识和标准沉淀为可复用智能体，引导 Copilot更有效地完成特定类型的工作。

你了解了：

- 自定义智能体如何定义。
- 如何在 Copilot Chat代理模式中使用自定义智能体。

接下来，[监控并引导智能体工作][next-lesson]：在修改过程中审查，并在同一会话中添加浅色模式切换。

## 资源

- [自定义智能体简介][custom-agents]
- [在 IDE中创建自定义智能体][creating-custom-agents-ide]
- [VS Code中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot中的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
