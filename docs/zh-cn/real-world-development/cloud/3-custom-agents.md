---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 的[自定义智能体][custom-agents-concept]可以创建专用于开发工作流中特定任务或领域的 AI 助手。通过在仓库的 `.github/agents`文件夹中定义 Markdown 文件，可以向 Copilot 提供专注的指令、最佳实践、编码模式和领域知识，引导它更有效地完成特定类型的工作。团队可以把专业经验沉淀到可复用的智能体中，例如强制遵循 [WCAG][wcag]合规性的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目的 `.github/agents`文件夹中的 Markdown 文件定义，也可以在全局 `~/.copilot/agents`中定义。每个文件都包含至少带有 `name`和 `description`的 YAML frontmatter，后接定义智能体行为、专业知识和指令的 Markdown 提示词。

### 自定义智能体与智能体技能的区别

自定义智能体与[智能体技能][agent-skills-concept]存在一定重叠：两者主要由 Markdown 文件定义，并告诉 AI 如何执行操作。最简单的区分是：**自定义智能体是工作者，技能是工具**。

自定义智能体拥有自己的上下文窗口，能够在工作中编排技能甚至其他智能体。本实验中的无障碍自定义智能体会按照无障碍指南审查和更新网站；在此过程中，它可能调用拉取请求工作流技能或运行并管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确方式。与其他 AI 用法一样，应测试并迭代，以找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将通过自定义智能体了解：

- 自定义智能体如何定义。
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保所有用户无论视觉能力或偏好如何都能访问众筹平台。近期反馈显示，由于文本与背景色的对比度不足，部分用户难以阅读当前深色主题。为解决无障碍问题，设计团队要求实现可切换的高对比度模式。

由于无障碍性至关重要，希望尽快实现该功能。现在将使用自定义智能体生成功能。

## 查看无障碍自定义智能体

系统已为你创建一个无障碍自定义智能体。查看其内容，了解它如何指导 Copilot。

返回 codespace，然后查看无障碍自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体的 `name`和 `description`frontmatter 是必需的。

3. 查看后续章节，重点包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍开发最佳实践。
   - HTML、CSS 和 JavaScript 示例。
   - 常见陷阱和错误列表。

## 创建并分配 Issue

任务控制中心是管理环境中所有智能体的中心位置。可以将任务分配给 Copilot 云智能体、监控任务，并调整方向或提供更多指导。现在先将创建高对比度模式的任务分配给 Copilot。

1. 打开仓库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**打开新 Issue 对话框。
4. 选择 **Blank issue**创建 Issue。
5. 将 **Title**设置为 `Add high contrast mode to website`。
6. 将 **Description**设置为：

    ```plaintext
    网站需要高对比度模式。应提供用户可设置的高对比度切换控件，并使用浏览器本地存储保存设置。
    ```

7. 选择 **Create**创建 Issue。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。
9. 从自定义智能体列表中选择 **Accessibility agent**。

    ![云智能体分配界面，高亮显示自定义智能体和无障碍智能体](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台开始处理任务！

## 总结和后续步骤

本课介绍了 GitHub Copilot 的[自定义智能体][custom-agents]：面向特定任务和领域的专用 AI 助手。通过自定义智能体，可以把团队专业知识和标准沉淀为可复用智能体，引导 Copilot 更有效地完成特定类型的工作。

你了解了以下概念：

- 自定义智能体如何定义。
- 如何将任务分配给自定义智能体。

Copilot 正在实现高对比度模式，现在可以转到从任务控制中心[监控并引导智能体会话][next-lesson]。

## 资源

- [自定义智能体简介][custom-agents]
- [为组织准备使用自定义智能体][org-custom-agents]
- [为企业准备使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
