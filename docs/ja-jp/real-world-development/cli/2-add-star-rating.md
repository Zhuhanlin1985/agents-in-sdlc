---
title: "レッスン2 - 星評価を追加する"
description: "Copilot CLIでゲームカードに小さな変更を加え、転送されたブラウザーで確認し、最初のpull requestとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

このレッスンでは、Tailspin Toysのゲームカードに星評価を追加し、最初の変更を安全にレビューしてpull requestとしてマージします。

## シナリオ

フィルター機能のIssueを確認し、現在のカード表示とデータモデルを調べます。星評価の要件は次のとおりです。

- 星評価があるカードには評価を表示します。
- 評価がないカードには明示的な「未評価」状態を表示します。
- レイアウトを崩さずに、既存のカードと状態に対応します。

## Copilot CLIで会話を始める

リポジトリのルートでCopilot CLIを開きます。まず、関連するファイルと評価データの使われ方を確認するための会話を始めます。

```bash
copilot
```

```text
このIssueに星評価を追加してください。まず関連するコンポーネントとデータを特定し、変更前にアプローチを説明してください。
```

Copilotの提案をレビューし、変更対象のファイル、想定される影響、テスト方法を確認します。

## 差分を確認する

変更が提案されたら、差分を読んで次を確認します。

- ファイル名と変更範囲
- 既存の星評価データを使っているか
- 未評価を表す状態が明示されているか
- コンポーネント、スタイル、テストへの意図しない変更がないか

## 変更を確認する

アプリケーションを起動し、変更をブラウザーで確認します。評価があるカードと評価がないカードがどちらも正しく表示されることを確認します。

## 最初のpull requestを作成してマージする

変更をコミットしてブランチをpushし、GitHubでpull requestを作成します。要件、差分、ブラウザーでの確認結果を説明し、レビューを依頼します。必要なチェックが成功したら、pull requestをマージします。

## まとめと次のステップ

Copilot CLIを使って小さな機能を実装し、差分と動作を確認し、最初のpull requestをマージしました。次のレッスンでは、エージェントモードを使ってフィルター機能の計画と実装を進めます。

## リソース

- [GitHub Copilot CLIについて](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)
- [Copilot CLIコマンドリファレンス](https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference)
- [GitHub CLIでpull requestを管理する](https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests)

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
