---
title: "练习 6 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中查看或配置 Playwright MCP，并使用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

正如前面所强调的，编写代码远不止编写代码本身。还需要处理数据、使用外部服务，并让 Copilot 能调用更多自动化工具。这正是 MCP 服务器发挥作用的地方。MCP 服务器让 Copilot 的能力超越 CLI 内置功能，为它提供更多工具和服务。

在本课中，你将：

- 了解 Model Context Protocol（MCP）以及 Copilot CLI 如何使用它。
- 如果尚未使用 Playwright MCP，添加 Playwright MCP 服务器。
- 请智能体操控浏览器并探索筛选功能。

## 场景

虽然单元测试和端到端测试很重要，但验证 UI 更新需要真正与 UI 交互。你希望让 Copilot 像用户一样使用正在开发的网站，以进一步自动化更改验证，并对更新是否符合预期更有信心。

## 什么是 Model Context Protocol（MCP）？

[Model Context Protocol（MCP)][mcp-blog-post]让 AI 智能体能够与外部工具和服务通信。通过 MCP，AI 智能体可以实时与外部工具和服务通信，从而访问最新信息并代表你执行操作。

这些工具和资源通过 MCP 服务器访问；MCP 服务器充当 AI 智能体与外部工具和服务之间的桥梁。每个 MCP 服务器代表 AI 智能体可访问的一组不同工具和资源。

两个常见的现有 MCP 服务器是：

- **[GitHub MCP Server][github-mcp]**：提供管理 GitHub 仓库、Issue 和拉取请求的 API。
- **[Playwright MCP Server][playwright-mcp-server]**：使用 Playwright 提供浏览器自动化功能。

还有许多其他 MCP 服务器。GitHub 提供 [MCP 注册表][mcp-registry]，方便发现和贡献生态系统资源。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样审慎使用 MCP 服务器。使用前，请查看源代码、确认发布者，并考虑安全影响。

## 添加 Playwright MCP 服务器

如果尚未可用，请添加 Playwright MCP 服务器，使 Copilot 能像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI 已经配置了 Playwright MCP，请跳过以下设置步骤并继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令，打开添加 MCP 服务器对话框：

   ```plaintext
   /mcp add
   ```

3. 将名称输入为 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，然后按 <kbd>Tab</kbd>。
5. 在 **Command** 对话框中粘贴以下内容：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新 MCP 服务器。
7. 按 <kbd>Esc</kbd>退出 MCP 对话框。

## 请 Copilot 通过 Playwright 探索功能

此前你已手动确认功能符合预期。现在使用 Copilot 中的 Playwright MCP 服务器进行相同验证！

1. 使用以下提示词，告诉 Copilot 使用 Playwright MCP 验证功能：

   ```plaintext
   启动应用，并使用 Playwright MCP根据 Issue和计划检查筛选功能。不要修改代码，告诉我哪些内容正常、哪些异常。完成后停止你启动的服务器。
   ```

> [!NOTE]
> 实际上你不一定需要明确要求 Copilot 使用 MCP，通常它会自行判断。但如果你知道应使用哪个工具，主动指明方向仍然很有帮助，可以获得更一致的结果，并节省一些令牌。

2. 查看 Copilot 在浏览器中列出的各个验证步骤。
3. 阅读报告并确认所有行为都符合预期。

Copilot 会启动服务器、使用 Playwright 与网站交互、停止服务器，并向你提供报告。

## 总结和后续步骤

恭喜！你已在 Copilot CLI 中使用 Playwright MCP 在真实浏览器中探索了功能！回顾一下，你：

- 了解了 Model Context Protocol（MCP）以及 Copilot CLI 如何使用它。
- 检查了是否已有 Playwright MCP，并在需要时添加了服务器。
- 请智能体操控浏览器并探索筛选功能。

接下来，你将[创建 QA 自定义智能体][next-lesson]，在专家角色中整合技能和浏览器工具。

## 资源

- [MCP 是什么，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
