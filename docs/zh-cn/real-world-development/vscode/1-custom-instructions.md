---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或 Copilot 应了解相关背景，就应确保上下文可被访问。向 Copilot 提供特定上下文的方法有多种，其中[指令文件][instruction-files]是提供代码生成指导的主要方式。

在本练习中，你将：

- 查看项目上下文、编码指南和文档规范如何通过仓库自定义指令及路径范围的指令文件传递给 Copilot。
- 使用现有指令生成筛选所需的第一个数据切片（发布者助手）。
- 在 `.github/copilot-instructions.md`中添加新的仓库级标准。
- 再次运行相同提示词，并观察生成的代码如何采用新标准。
- 将指令更新和筛选切片提交到 `main`，以便下一练习使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不完全符合你设置的标准。Copilot具有不确定性。本练习的重点是观察更新指令后行为变化的趋势，而不是逐字匹配结果。

## 指令文件

### 场景

与优秀开发团队一样，Tailspin Toys 制定了一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应使用 TSDoc 文档注释为代码添加文档。
- 应在每个文件顶部添加注释块，说明文件用途。

通过指令文件，可以确保 Copilot 获得与这些实践相符的正确信息。

### 自定义指令

自定义指令用于向 Copilot 提供上下文和偏好，使它更好地理解你的编码风格和要求。这是一项强大功能，可以帮助你引导 Copilot 提供更相关的建议和代码片段。你可以指定编码约定、库，甚至希望包含的注释类型。可以为整个仓库创建指令，也可以为特定文件类型创建任务级上下文。

指令文件分为两种：

- `.github/copilot-instructions.md`：随仓库的**每个**请求发送给 Copilot的单个指令文件。该文件应包含项目级信息，例如技术栈、项目概述、最佳实践和全局指南。
- `.github/instructions/*.instructions.md`：可用于特定任务或文件类型。可以为特定语言（如 TypeScript 或 Astro）或创建 UI组件、新单元测试等任务提供指南。

> [!NOTE]
> 在 IDE中，指令文件只用于 Copilot Chat的代码生成，不用于代码补全或下一编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用仓库级指令和带有 `applyTo`frontmatter的 `*.instructions.md`文件。
>
> 此外，Copilot还[支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出了本研讨会的范围。不过，示例项目中的例子展示了一种代表性方法。总体而言：

- 将项目级指导集中放在 `copilot-instructions.md`中，例如项目说明、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro组件、数据层）或特定任务提供指令。
- 使用自然语言，保持指导清晰，并提供代码应如何、不应如何编写的示例。

没有唯一正确的指令文件创建方式，也没有唯一正确的 AI使用方式。通过实验，可以找到最适合项目的方法。

> [!TIP]
> 使用 GitHub Copilot的每个项目都应有完善的指令文件集合。查看本项目时，可以发现[UI更新][ui-instructions]、[Astro][astro-instructions]等多种任务的指令文件。
>
> Copilot还可以帮助生成指令文件。各环境的入口不同，例如 VS Code中是 **Configure Chat → Generate Agent Instructions**，Copilot CLI中是 `/init`。使用中的环境会在相关位置说明。
>
> 在寻找模板或起点？可查看包含指令文件、自定义智能体和其他资源的 [awesome-copilot][awesome-copilot]仓库。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看本项目的自定义指令文件

花一点时间阅读此仓库提供的指令文件：一个核心 `copilot-instructions.md`，以及面向多种任务的 `*.instructions.md`文件集合。可在编辑器或 GitHub Web UI中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看文件，注意项目简介，以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等章节。在 **Code standards**下，注意嵌套的 **GitHub Actions Workflows**指南。它适用于你与 Copilot的所有交互。
3. 打开 `.github/instructions`文件夹并查看其中的文件。注意其中包含 Astro文件、Drizzle数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段；它使用相对于仓库根目录的 glob确定指令适用于哪些文件。例如，匹配 `**/*.test.ts`的任何 TypeScript测试文件都会应用该指令。
5. 查看为本项目编写单元测试而设的特定指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到末尾。注意其中链接到的其他指令文件（如 `unit-tests.instructions.md`）和项目中的现有文件。借助这种方式，可以把大型指令集拆分为小型可复用文件，并让 Copilot参考示例生成代码。这里的路径相对于指令文件，而不是仓库根目录。

> [!NOTE]
> `copilot-instructions.md`的 **Code formatting requirements**章节记录了项目编码标准，但尚未要求代码文档。后续步骤中，你会添加 TSDoc文档注释和文件级注释标头规则。

## 为更改创建分支

这里遵循一些最佳实践，为更改创建分支。

1. 返回上一练习使用的 codespace。
2. 在 Mac上按 <kbd>Control</kbd>+<kbd>\`</kbd>，在 Windows/Linux上按 <kbd>Ctrl</kbd>+<kbd>\`</kbd>打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令*前*使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat面板，并选择 **New Chat**开始新对话。模式和模型选择因练习而异；相关步骤会在适当位置说明。

要查看自定义指令的影响，请先在现有指令下发送提示词。稍后更新指令并重新发送相同提示词，以比较差异。

1. 关闭上一练习中打开的编辑器标签页，使 Copilot只使用所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot知道助手应放在哪里。
3. 在 Chat视图的智能体下拉菜单中选择 **Agent**，让 Copilot能够修改文件。

   ![Chat视图中智能体选择器的示例](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   创建或更新 src/lib/publishers.ts，添加一个数据访问助手，返回包含名称和 ID的全部发布者列表，并应用文件更改。
   ```

5. Copilot会探索项目并更新助手文件及其测试。
6. 注意提议的助手是一个带类型的函数：第一个参数是 `db`客户端，并返回带类型的发布者数组。这来自 `.github/instructions/drizzle.instructions.md`中的数据层约定；该指令适用于 `src/lib/*.ts`。
7. 注意提议的代码**缺少** TSDoc文档注释和文件级注释标头。

> [!CAUTION]
> Copilot具有不确定性，即使没有明确要求，它也可能添加文档注释。如果发生这种情况也没关系；重点仍是更新指令后输出的一致性是否改善。

## 添加新的仓库标准

如前所述，`.github/copilot-instructions.md`用于向 Copilot提供项目级信息。现在记录仓库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到大约位于第27行的 **Code formatting requirements**章节。注意其中记录了项目编码标准，但尚未要求代码内文档；这也是生成的助手缺少注释的原因。
3. 在现有标准下方添加以下 Markdown，要求 Copilot添加文件注释标头和 TSDoc文档注释：

   ```markdown
   - 每个导出的函数都应包含 TSDoc注释，说明用途、参数和返回值。
   - 在导入语句或任何代码之前，添加说明文件用途的注释块。
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 前面的课中已经说明，指令文件可在仓库级（`.github/copilot-instructions.md`）创建全局指导，也可用 `*.instructions.md`针对特定语言、文件类型或任务。文档注释规则这类项目级标准应放在仓库级文件中。

## 再次运行提示词并观察变化

1. 返回 Copilot Chat并选择 **New Chat**清空对话。
2. 点击 `src/lib/publishers.ts`，让 Copilot把注意力放在正确文件上。
3. 发送与前面**相同的提示词**：

   ```plaintext
   创建或更新 src/lib/publishers.ts，添加一个数据访问助手，返回包含名称和 ID的全部发布者列表，并应用文件更改。
   ```

4. 注意提议的文件现在会以类似以下的注释块开头：

   ```typescript
   /**
    * Tailspin Toys 众筹平台的发布者数据访问助手。
    * 提供从数据库检索发布者信息的函数。
    */
   ```

5. 注意提议的函数现在包含类似以下的 TSDoc注释：

   ```typescript
   /**
    * 返回包含 ID和名称的所有发布者列表。
    *
    * @param db - Drizzle数据库客户端。
    * @returns 返回解析为发布者对象数组的 Promise。
    */
   ```

你已经引导 Copilot遵循新的项目标准，并将标准应用到下一练习会继续使用的实际代码中。

## 提交指令并推送分支

指令文件与仓库中的其他资源一样，可通过相同的源代码管理方式管理。现在提交并推送分支。

1. 在 Mac上按 <kbd>Control</kbd>+<kbd>\`</kbd>，在 Windows/Linux上按 <kbd>Ctrl</kbd>+<kbd>\`</kbd>打开新终端窗口。
2. 在终端中运行以下命令确认指令更新和助手更改已存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新以及 Copilot为助手基础所修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示测试等其他支持更新，也将这些文件加入暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到仓库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送，现在创建拉取请求并关联待办事项中的文档标准 Issue。你也可以手动操作，但已经连接到项目的 GitHub工具可让 Copilot代为查找 Issue、创建 PR并关闭 Issue。

> [!NOTE]
> 本练习是 Copilot第一次代表你操作 GitHub。项目模板已经把 GitHub工具连接到工作区，无需额外设置。Copilot第一次使用工具时，VS Code可能提示你登录 GitHub；按照提示允许即可。后续练习会介绍这种连接如何通过 Model Context Protocol工作。

1. 在 codespace中打开 Copilot Chat。
2. 在 Mac上按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>，在 Windows/Linux上按 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>打开 Copilot Chat视图，并确认智能体选择器中已选择 **Agent**。
3. 请 Copilot查找与更新指令文件相关的 Issue，并从当前分支创建一个 PR，用于描述指令更新和新增发布者助手基础：

   ```plaintext
   查找与更新指令文件相关的 Issue。从当前分支创建新 PR，说明该 PR会关闭此 Issue，并注明我们还为后续筛选工作添加了发布者助手基础。
   ```

4. Copilot会开始查找 Issue并创建 PR。
5. 当系统提示**Allow**让 Copilot代表你执行 GitHub操作时，审查命令并在适当情况下选择 **Allow**。
6. PR创建后，请 Copilot合并 PR并将本地分支切回 `main`：

   ```plaintext
   将 PR合并到 main，然后在本地切回 main并拉取最新代码，使其保持最新状态。
   ```

7. 当系统提示**Allow**让 Copilot代表你执行 GitHub操作和 shell命令时，审查命令并在适当情况下选择 **Allow**。

你已借助 GitHub Copilot创建并合并了拉取请求！

## 总结和后续步骤

你已了解本项目中 Copilot如何从指令文件获取上下文，并在 VS Code中使用 Copilot Chat：

- 发送代码生成提示词并观察现有指令下的输出。
- 在 `.github/copilot-instructions.md`中添加新的仓库级标准。
- 再次运行相同提示词并观察建议的代码采用新标准。
- 将指令更新和发布者助手基础提交到 `main`，供下一练习使用。

接下来，在[代理模式][next-lesson]中让 Copilot使用这些指令，在代码库中添加新功能。

## 资源

- [GitHub Copilot自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更佳 Copilot自定义指令的 5个技巧][copilot-instructions-five-tips]
- [GitHub Copilot个人自定义指令][personal-instructions]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
