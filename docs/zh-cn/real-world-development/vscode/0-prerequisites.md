---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要准备环境：创建 Tailspin Toys 仓库副本、启动用于工作的 [codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已可用。

## 设置实验仓库

使用[模板][template-repository]创建将要编写代码的仓库实例。新实例包含实验所需的全部文件，后续练习都会使用它。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template**，然后选择 **Create a new repository**，创建自己的仓库副本。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果这是由 GitHub 或 Microsoft 组织的活动研讨会，请遵循导师提供的说明。否则，可在自己有权使用 GitHub Copilot 的组织中创建新仓库。

    ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录所创建的仓库路径（**organization-or-user-name/repository-name**），实验后续会用到它。

> [!NOTE]
> **待办事项已准备好**
>
> 从模板创建仓库时会自动生成 GitHub Issue 待办事项。整个研讨会都使用这些 Issue，无需自行创建。

## 创建 codespace

接下来使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces]是一种云端开发环境，可在浏览器中直接编写、运行和调试代码。它提供完整的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的仓库。
2. 选择绿色的 **Code**按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**标签页，然后选择 **+**按钮创建新 Codespace。

    ![创建新 codespace](../../../_images/ex0-create-codespace.png)

创建 codespace 可能需要几分钟，但仍比手动安装所有服务快得多。等待时可探索 GitHub Copilot 的其他功能，下一步会继续介绍。

> [!CAUTION]
> 后续练习会再次使用该 codespace。现在请让它继续在浏览器标签页中打开。

> [!NOTE]
> 本研讨会可在 codespace 或本地 [dev container][dev-containers]中运行。两者都会安装顺利运行所需的全部前置依赖。如果希望在本地运行，请在 VS Code 中打开克隆的仓库，并在提示时选择 **Reopen in Container**；VS Code 会构建与 codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和代理模式

要使用 GitHub Copilot Chat 代理模式，IDE 中需要安装 GitHub Copilot Chat 扩展；如果使用 GitHub Codespace，通常已经安装。

> [!TIP]
> 如果尚未安装 GitHub Copilot Chat，可从 [Visual Studio Code Marketplace][copilot-chat-extension]安装。也可打开 VS Code 的扩展视图，搜索 **GitHub Copilot Chat**并选择 **Install**。

安装扩展后，可能需要通过 GitHub 帐户认证。

1. 返回 codespace。
2. 如果编辑器右侧没有显示 Copilot Chat，请选择 codespace 顶部的 **Copilot Chat**图标。
3. 在 Copilot Chat 窗口输入类似 `Hello world`的消息并按 Enter，即可激活 Copilot Chat。
4. 如果尚未认证，系统会提示登录 GitHub 帐户。按照说明完成认证。

    ![Copilot Chat 认证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 认证后应能看到 Copilot Chat 窗口。

## 总结

恭喜，你已创建实验仓库副本，并开始准备编写代码所需的 codespace。

## 下一步

让 Copilot 开始工作。继续完成 [练习 1：自定义指令][next-lesson]，向 Copilot 介绍项目约定。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建仓库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
