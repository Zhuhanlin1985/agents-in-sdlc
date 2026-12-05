---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或 Copilot 应了解相关背景，就应确保它能够访问这些上下文。[指令文件][instruction-files]正是提供此类指导的方式，使 Copilot 不仅了解要做什么，还了解应如何完成。

在本练习中，你将：

- 查看项目上下文、编码指南和文档规范如何通过仓库自定义指令及路径范围的指令文件传递给 Copilot。
- 在 `.github/copilot-instructions.md`中添加新的仓库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 环境不同，本练习不会运行前后对比提示。Copilot 云智能体会在 GitHub Issue 上异步工作，因此难以实时并排展示影响。后续审查云智能体创建的拉取请求时，你会看到指令文件产生的影响。

## 指令文件

### 场景

与优秀开发团队一样，Tailspin Toys 制定了一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应使用 TSDoc 文档注释为代码添加文档。
- 应在每个文件顶部添加注释块，说明文件用途。

通过指令文件，可以确保 Copilot 获取与这些实践相符的正确信息。

### 自定义指令

自定义指令用于向 Copilot 提供上下文和偏好，使它更好地理解你的编码风格和要求。这是一项强大功能，可以帮助你引导 Copilot 提供更相关的建议和代码片段。你可以指定编码约定、库，甚至希望包含的注释类型。可以为整个仓库创建指令，也可以为特定文件类型创建任务级上下文指令。

指令文件分为两种：

- `.github/copilot-instructions.md`：仓库的单个指令文件，会随仓库的**每个**请求发送给 Copilot。该文件应包含项目级信息，例如技术栈、项目概述、最佳实践和全局指南。
- `.github/instructions/*.instructions.md`：可用于特定任务或文件类型。可以为特定语言（如 TypeScript 或 Astro）或创建 UI 组件、编写单元测试等任务提供指南。

> [!NOTE]
> 在 IDE 中，指令文件只用于 Copilot Chat 的代码生成，不用于代码补全或下一编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用仓库级指令和带有 `applyTo` frontmatter 的 `*.instructions.md`文件。
>
> 此外，Copilot 还[支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出了本研讨会的范围。不过，示例项目中的例子展示了一种代表性方法。总体而言：

- 将项目级指导集中放在 `copilot-instructions.md`中，例如项目说明、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro 组件、数据层）或特定任务提供指令。
- 使用自然语言，保持指导清晰，并提供代码应如何、不应如何编写的示例。

没有唯一正确的指令文件创建方式，也没有唯一正确的 AI 使用方式。通过实验，可以找到最适合项目的方法。

> [!TIP]
> 使用 GitHub Copilot 的每个项目都应有完善的指令文件集合。查看本项目时，会发现包含[UI 更新][ui-instructions]、[Astro][astro-instructions]等多种任务的指令。
>
> Copilot 还可以帮助生成指令文件。各环境暴露方式不同，例如 VS Code 中为 **Configure Chat → Generate Agent Instructions**，Copilot CLI 中为 `/init`；相关课件会在适合的位置说明。
>
> 在寻找模板或起点？可查看包含指令文件、自定义智能体和其他资源的 [awesome-copilot][awesome-copilot]仓库。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看本项目的自定义指令文件

花一点时间阅读此仓库提供的指令文件：一个核心 `copilot-instructions.md`，以及面向多种任务的 `*.instructions.md`文件集合。可在编辑器或 GitHub Web UI 中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看文件，注意项目简介，以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等章节。在 **Code standards**下，注意嵌套的 **GitHub Actions Workflows**指南。它适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions`文件夹并查看其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段；它使用相对于仓库根目录的 glob 确定指令适用于哪些文件。例如，匹配 `**/*.test.ts`的任何 TypeScript 测试文件都会应用该指令。
5. 查看为本项目编写单元测试而设的特定指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到末尾。注意其中链接到的其他指令文件（如 `unit-tests.instructions.md`）和项目中的现有文件。借助这种方式，可以把大型指令集拆分为小型可复用文件，并让 Copilot 参考示例生成代码。这里的路径相对于指令文件，而不是仓库根目录。

> [!NOTE]
> `copilot-instructions.md`的 **Code formatting requirements**章节记录了项目的编码标准，但尚未要求代码文档。后续步骤中，你会添加 TSDoc 文档注释和文件级注释标头规则。

## 添加新的仓库标准

下一步是本练习唯一需要编辑的内容：添加一个项目级规则，要求文档以 TSDoc 文档注释和文件级注释标头的形式保存在代码中。稍后为云智能体分配 Issue 时，它会读取并应用该规则。

编辑前，先准备工作分支（云智能体会读取 Issue 所指定分支中的指令，不过仍建议整洁地提交更改）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md`用于向 Copilot 提供项目级信息。现在记录仓库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到大约位于第 27 行的 **Code formatting requirements**章节。注意其中记录了项目编码标准，但没有代码文档规则。
3. 在现有标准下方添加以下 Markdown，要求 Copilot 添加文件注释标头和 TSDoc 文档注释：

   ```markdown
   - 每个导出的函数都应包含 TSDoc注释，说明用途、参数和返回值。
   - 在导入语句或任何代码之前，添加说明文件用途的注释块。
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 前面的课中已经说明，指令文件可在仓库级（`.github/copilot-instructions.md`）创建全局指导，也可用 `*.instructions.md`针对特定语言、文件类型或任务。文档注释规则这类项目级标准应放在仓库级文件中。

## 提交、推送并合并指令更新

云智能体读取 Issue 所指定分支中的指令文件。下一练习将 Issue 分配给 Copilot 时，Copilot 会从 `main`创建分支，因此必须先把指令更改合并到 `main`。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud`到 `main`的拉取请求并合并。下一练习分配 Issue 时，云智能体会读取这些指令。

> [!TIP]
> 如果希望直接在 `main`上完成本研讨会，也可以跳过分支，直接提交到 `main`。这里保留分支步骤，是为了让研讨会模拟真实项目中的处理方式。

## 总结和后续步骤

你已了解本项目中 Copilot 如何从指令文件获取上下文，并在 `.github/copilot-instructions.md`中添加了仓库级标准。后续云智能体生成的拉取请求会应用该标准。

接下来，你将[把第一个 Issue 分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更佳 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
