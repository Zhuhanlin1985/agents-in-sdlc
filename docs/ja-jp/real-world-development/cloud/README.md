---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[**GitHub Copilot cloud agent**](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)は、GitHub Copilotがクラウドで非同期に作業できるようにします。GitHub上で作業を割り当てると、cloud agentがバックグラウンドでリポジトリを調査し、変更を加えてpull requestを作成します。一方、作業中のユーザーは通常どおり別の作業を続けられます。

演習では、cloud agentに従わせるカスタム指示を追加し、GitHub Issueを割り当てて実装を任せます。カスタムエージェントでアプローチを調整し、エージェントダッシュボードでセッションを監視して操作し、pull requestをレビューして結果を反復的に改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリとcodespaceを作成します |
| [1. カスタム指示][ex1] | コンテキスト | cloud agentが従うカスタム指示を追加します |
| [2. Cloud Agent][ex2] | 非同期エージェント | IssueをCopilot cloud agentに割り当てます |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用します |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視して操作します |
| [5. 反復改善][ex5] | レビュー | PRをレビューし、Copilotの作業を反復改善して次のステップを選びます |

## 前提条件

このワークショップに参加する前に、次の準備を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかのプランが設定されたGitHubアカウント
- [ ] アカウントまたは組織で有効化されたCopilot cloud agent

> [!TIP]
> 有料プランを利用していない場合、認証済みの学生は[GitHub Education][callout-student-plan-education]を通じてGitHub Copilotを無料で利用できます。**Copilot Student**プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLIの機能が含まれます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> cloud agentは**Copilot Student、Pro、Pro+、Business、Enterprise**で利用できます。Copilot Freeでは利用できません。Copilot BusinessまたはEnterpriseでは、管理者が組織でこの機能を有効化する必要があります。

> [!NOTE]
> このワークショップではMCPを扱いません。CopilotでMCPサーバーを使用する方法は、[CLIワークショップ](../cli/)または[VS Codeワークショップ](../vscode/)を参照してください。

## はじめに

[**演習0: 前提条件から始める →**][ex0]

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
