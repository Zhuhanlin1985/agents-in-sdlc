---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，需要先准备环境。你将创建 Tailspin Toys 仓库的副本，并启动一个可用于编辑指令文件和审查云智能体工作成果的 [codespace][codespaces]。

## 设置实验仓库

为创建将要编写代码的仓库副本，请使用[模板][template-repository]创建实例。新实例包含实验所需的全部文件，后续练习都会使用它。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template**，然后选择 **Create a new repository**，创建仓库副本。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果这是由 GitHub 或 Microsoft 组织的活动研讨会，请遵循导师提供的说明。否则，可以在自己有权使用 GitHub Copilot 的组织中创建新仓库。

    ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录所创建的仓库路径（**organization-or-user-name/repository-name**），实验后续会用到它。

## 创建 codespace

接下来使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces]是一种云端开发环境，可在浏览器中直接编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的仓库。
2. 选择绿色的 **Code**按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**标签页，然后选择 **+**按钮创建新的 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

创建 codespace 可能需要几分钟；不过仍然比手动安装全部服务快得多。等待期间，可以探索 GitHub Copilot 的其他功能，下一步就会介绍其中一些内容。

> [!CAUTION]
> 后续练习会再次使用该 codespace。目前，请让它继续在浏览器标签页中打开。

> [!NOTE]
> 本研讨会设计为在 codespace 或本地 [dev container][dev-containers]中运行。两者都能确保环境预装顺利进行所需的全部依赖项。如果希望在本地运行，请在 VS Code 中打开克隆的仓库，并在提示时选择 **Reopen in Container**；VS Code 会构建与 codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验仓库副本，并开始创建 codespace。后续会在该环境中与 Copilot 云智能体协作。

## 下一步

现在添加云智能体遵循的自定义指令。继续完成 [练习 1：自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建仓库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
