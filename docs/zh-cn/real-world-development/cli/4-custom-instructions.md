---
title: "练习 4 - 使用自定义指令指导 Copilot"
description: "查看仓库指令，添加文档规范，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，就应让 Copilot 能访问这些指导。[指令文件][instruction-files]不仅说明需要什么代码，还说明代码应如何组织。既然筛选功能已经构建完成，现在可以查看 Copilot 使用过的指令、添加文档规范，并将规范应用到代码中。

在本课中，你将：

- 查看仓库指令和路径范围的指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码规范。
- 查看指令文件对代码的影响。

## 场景

与其他优秀开发团队一样，Tailspin Toys 为开发实践制定了一套指南和要求，其中包括：

- 注释应解释意图和不直观的决策，而不是重述代码。
- `db/`和 `src/lib/`中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；存在可注入的 `db`参数时也应在文档中说明。
- 可复用的 Astro 组件应说明 `Props`契约；相关代码变化时也应更新注释。
- 应保留现有的格式化和 lint 指南。

通过指令文件，可以确保 Copilot 获得符合上述实践所需的正确信息。

## 指令文件

自定义指令用于向 Copilot 提供上下文和偏好，使它更好地理解你的编码风格和要求。这是一项强大功能，可以帮助你引导 Copilot 提供更相关的建议和代码片段。你可以指定偏好的编码约定、库，甚至希望包含的注释类型。可以为整个仓库创建指令，也可以为特定文件类型创建任务级指令。

指令文件分为两种：

- `.github/copilot-instructions.md`：仓库的单个指令文件，会随仓库中的**每个**请求发送给 Copilot。该文件应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供的指南。

> [!NOTE]
> 其他指令格式及支持程度因环境而异。在依赖特定格式前，请参考[自定义指令支持说明][custom-instructions-support]。

## 查看本项目的自定义指令文件

为了帮助你开始，本项目已经包含一组指令文件。在进行更改前，先查看现有文件并观察指令的影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中（不是终端）打开 `.github/copilot-instructions.md`。
3. 查看文件，注意项目简介和编码指南。此指令适用于你在该仓库中与 Copilot 的每次交互。
4. 打开 `.github/instructions`文件夹并查看其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段；它使用 glob 决定指令适用于哪些文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，并查看它链接到的其他指令文件和现有项目文件。借助这种方式，可以把大型指令集拆分为小型可复用文件，并让 Copilot 参考示例。

## 根据团队指南更新指令文件

现有文件是一个良好起点，但仍有不足。修改核心的 `copilot-instructions.md`文件，确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md`中找到标题为 **Code formatting guidance**的章节，该章节大约位于第 35 行。
2. 将以下内容添加为最后一个项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指南

Copilot CLI 会在对话开始时加载仓库指令。保存更新后的指令后，退出并恢复筛选对话，这样 Copilot 会应用新指南，同时保留功能上下文。

1. 如果筛选对话仍处于打开状态，输入 `/exit`关闭它。Copilot CLI 会自动保存对话。
2. 在位于 `game-filters-cli`分支的仓库根目录中恢复保存的对话：

   ```bash
   copilot --resume
   ```

   如果收到提示，请选择筛选对话，并确认已检出 `game-filters-cli`分支。
3. 请 Copilot 应用更新后的指南：

   ```plaintext
   我们刚刚更新了指令和代码指南。请更新你生成的代码，使其符合这些指南。
   ```

4. 输入 `/diff`并逐一查看更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确解释了代码。

## 总结和后续步骤

你已了解 Copilot CLI 如何从指令文件获取上下文，并为功能应用了新规范。具体来说，你：

- 查看了仓库指令和路径范围的指令文件如何传递给智能体。
- 更新了指令文件，确保遵循编码规范。
- 查看了指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，以一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
