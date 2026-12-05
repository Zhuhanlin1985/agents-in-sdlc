---
title: "第 1 课 - 从终端构建测验"
description: "用一个详细请求让 Copilot CLI 构建完整的 Space Quiz，再做一项范围明确的优化。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

用一个详细请求描述整个项目，在批准之前审查智能体的提议，然后做一项范围明确的小更改。

本课将：

- 在 `index.html` 中构建无依赖项的测验。
- 从会话中在浏览器里打开测验。
- 做一项范围明确的更改并验证。

## 构建测验

在 Copilot CLI 会话中发送以下提示词：

```plaintext
创建一个太空探索测验，包含 10道题、进度条、分数计数器，以及彩色动画反馈（正确为绿色，错误为红色抖动）。结束时显示带 emoji反应的结果界面。使用单个 index.html，不使用服务器或依赖项。保持无障碍、可用键盘导航，并遵循 prefers-color-scheme。
```

1. 阅读提出的计划，并批准文件更改。
2. 在浏览器中打开 `index.html`，尝试回答几道题。要从会话启动浏览器，在 macOS 上运行 `!open index.html`，在 Windows 上运行 `!start index.html`，在 Linux 上运行 `!xdg-open index.html`。

## 做一项小更改，然后检查

提出一项范围明确的优化，观察限定范围的请求会带来怎样的结果：

```plaintext
结果界面缺少层次感。让结束时的效果更有仪式感：为分数添加递增动画，并放大 emoji反应。不要更改其他内容。
```

1. 在浏览器中重新加载页面，并答题直到结束。
2. 留意此时还没有任何内容进入 Git，因此没有可用于差异比较的基准。发布项目后，情况就不同了。

## 总结与后续步骤

已经构建测验，并通过限定范围的请求进行了优化。继续学习[第 2 课：记录项目指令][next-lesson]。

[next-lesson]: ../2-project-instructions/
