---
title: "演習2 - GitHub Copilot cloud agent"
description: "GitHub Issueをcloud agentに割り当て、変更を監視し、pull requestをレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## シナリオ

cloud agentを使って、Tailspin ToysリポジトリのIssueを実装します。作業はGitHub上で割り当て、agentがリポジトリを調査して変更を加え、pull requestを作成します。

## cloud agentを使う

Issueを開き、Copilotを担当者として割り当てます。問題の要件、関連ファイル、完了条件がIssue本文に含まれていることを確認します。

```text
Issueの要件を実装し、関連するテストを追加し、変更を検証してください。指示に従い、pull requestを作成してください。
```

## スコープを明確にする

Issueごとに次を具体的にします。

- 解決するユーザー課題
- 変更対象の画面またはデータ
- 必須のテスト
- 更新が必要なドキュメント
- 完了条件

曖昧な依頼より、1つのレビュー可能な変更に絞ると安全です。

## dev環境をセットアップする

cloud agentにはリポジトリのセットアップ方法が必要な場合があります。リポジトリ内のセットアップ手順とワークフローを確認し、依存関係、テスト、ビルドコマンドが明確であることを確認します。

## ドキュメントを追加する

Issueにドキュメント更新が含まれる場合、agentに関連するREADME、利用手順、設定例を確認させます。変更後にドキュメントがコードと一致していることを確認します。

## 関連するゲームセクションを追加する

Issueに従って、ゲーム詳細ページに関連ゲームを追加する場合は、既存のデータ構造、UIパターン、テストを確認します。重複するコンポーネントや不要なデータ取得を避けます。

## まとめと次のステップ

cloud agentに作業を割り当て、進行状況とpull requestを確認できました。次の演習では、カスタムエージェントを使って専門的なレビュー役を追加します。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
