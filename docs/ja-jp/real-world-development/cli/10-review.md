---
title: "レッスン10 - まとめと次のステップ"
description: "Copilot CLIのワークフロー、2つのpull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

このワークショップでは、Copilot CLIを使ってTailspin Toysで一連の作業を進めました。

- Codespaceを準備し、Copilot CLIを使ってプロジェクトを調査しました。
- 星評価を追加し、ブラウザーで確認して最初のpull requestをマージしました。
- Planモードでフィルター機能を計画し、Autopilotモードで構築し、Interactiveモードでレビューしました。
- カスタム指示と`quality-checks`スキルを使って、テスト、lint、型チェックを実行しました。
- Playwright MCPサーバーでブラウザー確認を行いました。
- QAカスタムエージェントで要件、カバレッジ、スキル結果を統合しました。
- 変更をレビューし、フィルター機能のPRでAgent Mergeを承認しました。
- コンテキスト、モデル、セッション共有、cloud delegationのスラッシュコマンドを確認しました。

## 作成した成果

ワークショップでは、更新済みの`main`からそれぞれ別のブランチで2つのPRを作成しました。

1. **星評価:** ゲームカードに既存の評価と明示的な未評価状態を表示します。
2. **フィルターと品質ワークフロー:** フィルター、指示、スキル、QAプロファイル、テストを更新します。

## 様々な検証方法

自動テスト、ブラウザー確認、Copilotによるブラウザー探索を組み合わせて変更を検証しました。`quality-checks`スキルはテスト、lint、型チェックを実行し、QAエージェントは要件と証拠を統合しました。

## ベストプラクティス

Copilotに渡すコンテキストとツールは出力を左右します。指示は基準、スキルは反復可能なタスク、カスタムエージェントは専門的な役割、MCPサーバーは外部ツール接続を定義します。エージェントの要約だけでなく、実際の変更とツール結果を確認してください。

タスクに合ったモードとモデルを選びます。計画にはPlan、焦点を絞った変更にはInteractive、スコープが明確な作業にはAutopilotを使用します。

## 他の環境

VS Code、Copilot app、Copilot cloud agentでも同じ原則を応用できます。[VS Codeワークショップ][vscode]、[GitHub Copilot appワークショップ][app]、[Copilot cloud agentワークショップ][cloud]を参照してください。

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
