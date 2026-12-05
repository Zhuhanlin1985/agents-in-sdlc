---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用中最简单的更新通常也涉及多个文件，并且需要运行测试。作为开发者，通常要找到所有相关文件、进行修改、运行测试、调试、确定遗漏的文件、再次更新；流程会不断重复。

这正是 Copilot 代理模式发挥作用的地方。

Copilot 代理模式可在 IDE中更自主地工作。它的行为与开发者类似：先探索现有项目结构，再执行必要更新、运行测试等任务，并自动修复发现的问题。现在来看看如何使用代理模式为网站引入新功能。

> [!NOTE]
> 虽然名称相似，代理模式和云智能体面向两种不同体验。代理模式在 IDE中执行任务，反馈周期短且交互直接；云智能体更像异步工作的配对成员，通过 Issue和拉取请求与你协作。

在本练习中，你将了解：

- Copilot代理模式如何探索项目、识别相关文件并协调更改。
- GitHub Copilot代理模式如何在 UI和数据层实现新功能。
- 如何在合并前审查 Copilot代理模式生成的更改和测试。

## 场景

随着游戏列表不断扩大，希望让用户按类别和发行商筛选。上一练习已经添加了发布者助手，现在将使用 Copilot代理模式完成剩余的数据层、UI和测试工作。

## 运行 Tailspin Toys网站

开始修改前，先探索 Tailspin Toys网站并了解当前功能。

该网站是一个以开发者为主题的棋盘游戏众筹平台，允许用户查看游戏并展示详细信息。它是一个单体 Astro应用；构建时会将页面渲染为静态 HTML。页面通过 Drizzle ORM直接在 frontmatter中查询本地 SQLite数据库，没有独立后端 API或客户端 UI框架。可复用的数据访问助手位于 `src/lib/`，交互功能通过使用标准 DOM API的少量、范围明确的 Astro `<script>`实现。

### 启动网站

项目提供了 `npm run dev`任务，可启动单体 Astro开发服务器。在 GitHub Codespace中执行以下步骤：

1. 返回 codespace；上一练习结束后应已回到 `main`。
2. 在 Mac上按 <kbd>Control</kbd>+<kbd>\`</kbd>，在 Windows/Linux上按 <kbd>Ctrl</kbd>+<kbd>\`</kbd>打开 Codespace中的新终端。
3. 创建并切换到筛选功能的新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro开发服务器准备就绪后，会显示类似以下的地址：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现对话框提示打开 `http://localhost:4321`浏览器窗口，请选择 **x**关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择终端中的 Astro服务器地址 `http://localhost:4321`。

> [!NOTE]
> 在 Codespace中选择 localhost链接后，会自动跳转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是一条连接到正在运行的网站服务器的私有隧道。

### 浏览网站

网站运行后，可以探索主要功能：

- **首页**：显示带标题、图片和说明的棋盘游戏列表。
- **游戏详情页**：选择某款游戏后，会进入包含标题、说明、发行商和类别等详细信息的页面。

## 使用 Copilot查看待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat面板，并选择 **New Chat**开始新对话。模式和模型选择因练习而异；相关步骤会在适当位置说明。

网站初始实现已可运行，但希望添加新能力。先查看待办事项：模板会自动创建 GitHub Issue；请 GitHub Copilot列出这些事项。

1. 在 Chat视图的智能体下拉菜单中选择 **Agent**。该智能体可自主规划和实现跨文件更改、运行终端命令并调用工具。

   ![Chat视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会的作者并不表示偏爱某个模型。本研讨会构建时使用 Claude Sonnet 4.5，因此在说明中采用该模型。由于大型语言模型具有不确定性，得到的代码建议可能与说明不完全一致，这是正常现象。

> [!NOTE]
> Copilot可能使用不同的 MCP命令，但应仍能完成任务。

3. 发送以下提示词让 Copilot查看 Issue：

   ```plaintext
   显示我 GitHub仓库中的待办事项，并根据对用户最有用的程度帮助我确定优先级。
   ```

4. 选择 **Continue**运行列出所有 Issue的命令。
5. 审查生成的 Issue列表。

注意 Copilot会根据对用户最有价值的程度为事项排定优先级。

## 查看指令文件

启动智能体生成代码前，应查看用于向 Copilot提供工作上下文的指令文件。这里将使用[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)指令文件，其中说明了添加网站功能的方法。

1. 在 codespace中打开 `.github/instructions/ui.instructions.md`。
2. 查看关于功能实现的总体指导，包括：
   - 架构概览。
   - 组件设计、可测试性和无障碍原则。
   - Astro、Tailwind CSS、Drizzle等文件类型的具体指令链接。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件位置。这样可以复用指令，把复杂指导拆分为较小且易管理的部分，并提供示例和模板。

## 实现筛选功能

要完成筛选，至少需要修改应用中的三处：

- 在数据层（`src/lib/`）添加或完善筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页面并引入筛选 UI。

合并前还需要运行测试并确保通过。Copilot代理模式可以执行这些任务！

1. 可继续当前 Copilot对话，也可选择 **New Chat**开始新对话。
2. 选择 **Add Context**、**Instructions**和 **ui**，添加 UI指令文件。

   ![选择 UI指令文件的示例](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat视图的智能体下拉菜单仍选择 **Agent**。

   ![Chat视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确认仍选择 **Claude Sonnet 4.5**。
5. 根据待办事项中的相关 Issue提示 Copilot实现功能：

   ```plaintext
   根据待办事项中相关 GitHub Issue的要求，更新网站以支持按发行商和类别筛选。发布者助手已在上一练习中创建，请保留并在需要时完善该工作，同时完成剩余的数据层、UI和测试。完成前确保所有测试通过。服务器已经运行，无需重新启动。
   ```

6. 观察 Copilot探索项目、定位所需功能文件，并找到数据层助手、UI和测试。随后它会修改文件并运行测试。

   ![Copilot探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot可能会探索项目、修改文件和运行测试，复杂度和代码库规模可能导致过程持续几分钟。工作时，代码编辑器中可能出现 **Keep**和 **Undo**按钮。Copilot完成后，可为全部更改选择 **Keep**或 **Undo**，无需在工作过程中逐一选择。

7. 当 Copilot提示时，选择 **Continue**运行测试。

   ![Copilot Chat中确认运行测试的对话框](../../../_images/ex3-agent-mode-run-tests.png)

8. 工作过程中可能会暂停或看到测试失败。这没有关系！Copilot会在代码生成与测试之间反复迭代，直到任务完成且没有发现错误。

   ![包含 Copilot代理模式完整 Chat会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 查看生成的代码是否存在潜在问题。

> [!CAUTION]
> 无论是 Copilot还是其他 AI工具生成的代码，都应始终审查。

10. 返回正在运行的网站浏览器并探索新功能。
11. 确认功能正常且已审查代码后，在 Copilot Chat窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot代理模式为 Tailspin Toys网站添加新功能。你了解了：

- GitHub Copilot代理模式如何在 UI和数据层实现新功能。
- Copilot代理模式如何探索项目、识别相关文件并协调更改。
- 在合并前如何审查代理模式生成的更改和测试。

现在可以[使用 Playwright MCP服务器测试功能][next-lesson]并创建拉取请求。

### 奖励探索练习——实现分页

随着游戏数量增加，可能需要分页。使用本练习学到的技能，让 Copilot更新网站以实现分页，并考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 决定是否让用户选择页面大小，还是将其固定。
- 在提示词中提供所需指导，以获得期望实现。
- 可以与 GitHub Copilot迭代修改并提供上下文；这就是与 Copilot协作的常规流程。

## 资源

- [Copilot的 ask、edit 和 agent模式：作用及使用时机][choose-mode]
- [VS Code中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
