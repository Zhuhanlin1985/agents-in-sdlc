---
title: "练习 12 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot app 配置 Pages 工作流，审查其拉取请求，并验证已发布的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 部署，让 Space Quiz 公开可访问。Copilot 可以准备工作流并指导部署，但审查更改以及确认网站已上线仍由你负责。

在本课中，你将：

- 让 Copilot 配置 GitHub Pages 部署。
- 在合并前审查工作流和拉取请求。
- 跟进部署并验证已发布的网站。

## 场景

Space Quiz 已经位于 GitHub 仓库中，但访问者仍需要一个简单的方式来使用它。通过 GitHub Pages 发布这个单文件网站，不需要服务器或运行时依赖项，就能通过公开 URL 进行访问。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送此提示前，请审查你的批准设置和目标仓库。如果启用了 **Approve all**，不要指望系统会再次显示确认提示。

在 `space-quiz` 的 Copilot app 会话中发送以下提示：

```plaintext
为此仓库准备 GitHub Pages部署。创建一个 GitHub Actions工作流：需要时构建网站，并在更改进入默认分支后部署到 GitHub Pages。如果仓库尚无 README，请添加说明应用及本地运行方式的 README。为这些更改创建拉取请求，并报告链接以及所需的 Pages设置或权限。不要合并、启用自动合并、更改 Pages设置或部署；停止并等待我的审查。
```

## 审查工作流和拉取请求

1. 确认只有在仓库尚未包含 README 时才添加 README。
2. 审查拉取请求中的更改，包括工作流的构建和部署步骤、触发条件以及权限。
3. 确认工作流是从默认分支部署，而不是从未合并的拉取请求部署。
4. 请求任何必要的更正并审查更新后的差异。在授权合并前，等待必需的拉取请求检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示授权智能体合并已审查的拉取请求、更改仓库的 Pages 设置并发布网站。只有完成审查并确认仓库和拉取请求后才发送此提示。审批设置可能允许这些操作，而不会再次显示确认提示。

将 `<PR_NUMBER>` 替换为你审查过的拉取请求编号，然后发送以下单独提示：

```plaintext
我已审查此仓库中的拉取请求 <PR_NUMBER>，并授权合并及部署。使用 GitHub Actions启用 GitHub Pages；仅在必需检查通过后合并该拉取请求，并持续监控部署直至成功。报告已上线网站的最终 URL。如果你没有启用 Pages或合并的权限，请准确告诉我需要批准或执行的操作；在网站上线前不要报告成功。
```

![三阶段图：合并后的 space-quiz 拉取请求；成功运行的 GitHub Actions Deploy website，其中包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的已上线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 持续跟进 GitHub Actions 部署运行，直到它成功。
2. 打开报告的 URL，并确认 Space Quiz 已加载。

如果智能体无法启用 Pages 或合并拉取请求，请按照它提供的具体说明操作。在部署成功且已上线的网站能够加载之前，不要将任务视为完成。

## 总结和后续步骤

你的 Space Quiz 现在已作为实时网站上线，你也已验证部署，而不是只依赖智能体的报告。继续完成 [练习 13：审查和后续步骤][next-lesson]。

[next-lesson]: ../13-review/
