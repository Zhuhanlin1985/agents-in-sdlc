---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成されたアプリケーション、共有されたバックログを使って、ソフトウェア開発ライフサイクル全体でGitHub Copilotを体験します。変更の計画、コード作成、動作テスト、pull requestのレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

Tailspin Toysの新しい開発者になって作業します。Tailspin Toysは、開発者向けのボードゲーム向けクラウドファンディングを提供する架空の企業です。チームのバックログはGitHub Issueとして登録済みで、フィルタリングやページネーションなどの機能追加と、アクセシビリティやコーディング規約の改善作業を選べます。

## 開発環境を選ぶ

GitHub Copilotは作業場所を選ばず利用できます。利用する環境に合ったワークショップを選択してください。各ワークショップは独自のセットアップから始まり、共有のTailspin Toysシナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント支援アシスタントを使用します。**Plan**モードと**Autopilot**モード、指示、スキル、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを使います。

### [GitHub Copilot app][app]

並列エージェントセッションを実行し、セッションモードを切り替えてキャンバスで共同作業を行い、GitHub Issueとpull requestをデスクトップアプリで管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issueを非同期エージェントに割り当て、作業の進行をガイドし、セッションを監視して、エージェントが作成したpull requestをレビューします。

### [Visual Studio Code][vscode]

Visual Studio CodeとGitHub CodespacesでGitHub Copilotを使用します。Copilot Chatのエージェントモード、MCPサーバー、カスタムエージェントを使い、コードエディターを離れずに作業します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
