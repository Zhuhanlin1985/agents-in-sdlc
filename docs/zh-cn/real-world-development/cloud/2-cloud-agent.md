---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎没有组织完全没有技术债务。这可能是未解决的安全问题、需要更新的遗留代码，也可能是因为时间不足而一直停留在待办事项中的功能请求。GitHub Copilot 云智能体可以自主更新代码、添加功能等。智能体完成工作后，会生成供人类开发者审查的草稿 PR。这样可以卸载重复性任务，加快开发过程，并让开发者专注于更宏观的事项。

你将通过 Copilot 云智能体了解：

- 自定义生成代码的环境。
- 确保操作安全。
- 明确限定 Issue 范围的重要性。
- 将 Issue 分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初创建网站的承包商留下的文档并不理想，甚至几乎没有文档。第一步是为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现体验：在每款游戏的详情页面上显示相关游戏，即同一类别中的其他游戏标题，方便用户继续浏览。它们暂时不需要完整的最终实现，只需要可用于用户体验验收测试的功能。该需求目前是一个阻碍因素，但也有优先级更高的其他 Issue。

这些任务容易被长期搁置，也非常适合交给 Copilot 云智能体。智能体可以异步处理任务，让开发者专注于其他工作，然后再回来审查 Copilot 的成果并确认一切符合预期。

## GitHub Copilot 云智能体简介

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以在后台执行任务，方式与人类开发者类似。与与人类开发者协作一样，也可以通过[将 GitHub Issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)来请求工作。分配后，Copilot 会创建草稿拉取请求跟踪进度，设置环境，并开始处理任务。任务进行中或完成后，你都可以查看 Copilot 的会话。准备审查方案时，Copilot 会在拉取请求中提及你。

## 明确定义任务范围的重要性

GitHub Copilot 并不能省略思考过程。即使看似简单的操作，在深入分析后也可能很复杂，因此[为 Copilot 云智能体限定任务范围时要谨慎][cloud-agent-best-practices]。可将其视为 AI 配对编程伙伴：分阶段工作、学习、试验，并在过程中调整。生成式 AI 的加入不会改变软件开发的基本原则。

## 此仓库中的自定义指令

之前的练习已介绍自定义指令及其作用。如果已完成自定义指令练习，就已经看到 `.github/copilot-instructions.md`的实际效果；否则，现在可以快速查看。将工作分配给 Copilot 云智能体前，请只读查看仓库现有指令文件，以便稍后观察它们的影响。

在 GitHub 网页界面的仓库中，或在已运行的 codespace 中打开以下文件：

- `.github/copilot-instructions.md`：审查 **Code standards**章节，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将这些指令限定到 `**/*.test.ts`文件。

下一节将 `Code lacks documentation` Issue 分配给云智能体时，请在结果拉取请求中关注 TSDoc 文档注释、TypeScript 约定和注释标头；这些内容来自上述指令文件。

## 为 Copilot 云智能体设置开发环境

无论由谁编写代码，通常都需要特定环境并运行若干设置脚本，以确保状态正常。将任务分配给以软件工程方式工作的 Copilot 时同样如此。

云智能体使用 [GitHub Actions][github-actions]作为工作环境。可以创建[专用设置工作流][setup-workflow]来自定义环境；该工作流在 `.github/workflows/copilot-setup-steps.yml`中配置，会在 Copilot 开始工作前运行。这样可以让智能体获得所需开发工具和依赖项。本实验已预先配置此工作流，以确保 Copilot 能使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及为这个单体 Astro 应用迁移并填充好的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许在仓库的 Actions 标签页中测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 仅授予步骤所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果设置步骤需要克隆仓库，则需要 contents: read 权限。如果不克隆，步骤完成后 Copilot 会自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端和应用设置（整个应用现在由 Astro + Drizzle/libSQL 构成）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试拥有数据。
      - name: Set up the database
        run: npm run db:setup
```

这个文件与其他 GitHub 工作流相似，但有几个关键点：

- 它包含名为 `copilot-setup-steps`的单个作业；Copilot 开始处理拉取请求前，GitHub Actions 会执行该作业。
- `workflow_dispatch`触发器允许在仓库的 **Actions**标签页中手动运行工作流。可借此在 Copilot 工作前验证工作流是否能成功运行。

## 添加文档

每个人都理解文档的重要性，但大多数项目要么文档过时，要么完全缺失。这类技术债务通常得不到处理，会降低生产力，也会增加维护代码库或接纳新开发者的难度。Copilot 擅长生成文档，因此这是交给 Copilot 云智能体处理的理想 Issue。智能体会在后台生成必要文档。

1. 在新的浏览器标签页中打开 github.com 上的仓库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**打开新 Issue 对话框。
4. 选择 **Blank issue**创建 Issue。
5. 将 **Title**设置为 `Code lacks documentation`。
6. 将 **Description**设置为：

    ```plaintext
    本组织要求在有帮助时为函数和方法添加 TSDoc文档注释。但近期更新未遵循此标准。请更新现有代码，在注释能澄清行为的地方补充文档注释。
    ```

7. 选择 **Create**创建 Issue。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![将 Copilot 分配给 Issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot Issue 分配详细信息](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests**标签页。
11. 打开标题类似 `[WIP]: Code lacks documentation`的新拉取请求。如果列表中没有新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，应能看到 Copilot 创建了待办事项列表。

> [!NOTE]
> Copilot 的待办事项可能需要几分钟才会显示在 PR 中。智能体正在创建环境、运行前述工作流、分析项目，并确定解决问题的最佳方案。

13. 查看列表及将要完成的任务。
14. 向下滚动拉取请求时间线，应能看到 Copilot 已开始处理 Issue 的更新。
15. 选择 **View session**按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 如果看不到更新后的状态，可能需要刷新窗口。

16. 可以滚动实时会话，查看 Copilot 如何解决问题，包括探索代码、理解现状、暂停思考、确定合适计划并创建代码。

该过程通常需要几分钟。Copilot 云智能体的主要目标之一是异步执行任务，让你能专注于其他工作。现在正好利用这一特性：将另一个任务分配给云智能体，然后在应用中编写代码添加功能。

## 在游戏详情页面添加相关游戏分区

GitHub Copilot 云智能体的一大优势是可分担工作：你专注于一组任务时，它可以处理另一组。为设计团队添加相关游戏分区可能不需要很长时间，但节省下来的时间可以用于其他任务。现在将其分配给 Copilot 云智能体！

1. 在 github.com 中返回仓库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**打开新 Issue 对话框。
4. 选择 **Blank issue**使用空白模板。
5. 将 **Title**设置为 `Show related games on the game details page`。
6. 将 **Description**设置为：

    ```markdown
    希望在每款游戏的详情页显示相关游戏，帮助用户发现更多内容。设计团队希望探索用户体验并进行验收测试。需求如下：

   - 在 `src/lib/`中添加数据访问助手，返回与指定游戏同类别的其他游戏，并排除指定游戏
   - 在游戏详情页中显示使用该助手的“Related games”分区
   - 处理某款游戏没有相关游戏的情况
   - 为新助手创建单元测试
   - 创建 PR之前确保所有测试通过
    ```

7. 选择 **Create**创建 Issue。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![将 Copilot 分配给 Issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

片刻之后，Issue 的第一条评论会出现一组 👀，表示 Copilot 正在工作！

![Copilot 使用眼睛表情表示正在处理 Issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正在认真处理第二个请求！Copilot 云智能体的工作方式与软件工程智能体类似，因此不必持续监控，可以等它完成后再审查。现在把注意力转到创建并使用自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。使用云智能体，可以将 Issue 分配给 Copilot 异步处理。可用于解决技术债务、创建新功能，或协助将代码从一个框架迁移到另一个框架。

你了解了以下概念：

- 自定义生成代码的环境。
- 确保操作安全。
- 明确限定 Issue 范围的重要性。
- 将 Issue 分配给 Copilot。

云智能体正在后台努力工作，现在可以转向创建和使用自定义智能体。[Copilot 云智能体也可使用 MCP 服务器][cloud-agent-mcp]，并可使用之前模块中介绍的自定义指令。

## 资源

- [Copilot 云智能体简介][copilot-agents]
- [将 GitHub Issue 分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
