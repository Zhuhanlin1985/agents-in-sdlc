---
title: "レッスン 12 - GitHub Pagesでサイトをデプロイする"
description: "GitHub Copilot appを使ってPagesワークフローを設定し、pull requestをレビューして公開されたSpace Quizを確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pagesを使ってSpace Quizを公開し、誰でも利用できるようにします。Copilotはワークフローの準備とデプロイの案内を支援できますが、変更をレビューし、サイトが公開されていることを確認する責任はユーザーにあります。

このレッスンでは、次の作業を行います。

- CopilotにGitHub Pagesのデプロイ設定を依頼します。
- マージ前にワークフローとpull requestを確認します。
- デプロイを追跡し、公開されたサイトを確認します。

## シナリオ

Space QuizはすでにGitHubリポジトリにありますが、試せる簡単な方法が必要です。サーバーやランタイムの依存関係を追加せず、単一ファイルのサイトをGitHub Pagesで公開して、一般公開のURLから利用できるようにします。

## Copilotにデプロイの準備を依頼する

> [!WARNING]
> pull requestを作成すると、コードがコミットされてプッシュされる場合があります。プロンプトを送信する前に、承認設定と宛先リポジトリを確認してください。**すべてを承認**に設定している場合は、別途確認プロンプトが表示されない場合があります。

Copilot appの`space-quiz`セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとpull requestをレビューする

1. リポジトリにREADMEがない場合にのみ、READMEが追加されることを確認します。
2. pull requestの変更内容、ワークフローのビルド手順、デプロイ手順、トリガー、権限を確認します。
3. ワークフローが、マージされていないpull requestではなくデフォルトブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新された差分を確認します。マージを承認する前に、必須のpull requestチェックがすべて成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、エージェントにレビュー済みのpull requestのマージ、リポジトリのPages設定変更、サイトの公開を承認するものです。レビューを完了し、リポジトリとpull requestを確認した後にのみ送信してください。承認設定によっては、追加の確認プロンプトなしでこれらの操作が許可される場合があります。

レビューしたpull requestの番号を`<PR_NUMBER>`に置き換え、別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされたspace-quizのpull request、Build website、Upload artifact、Deploy to Pagesの手順を含む成功したGitHub Actions Deploy websiteの実行、公開されたyourname.github.io/space-quiz/のSpace Quizを示す3段階の図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actionsのデプロイ実行が成功するまで追跡します。
2. 報告されたURLを開き、Space Quizが読み込まれることを確認します。

エージェントがPagesを有効化できない場合やpull requestをマージできない場合は、提示された手順に従ってください。デプロイが完了し、公開されたサイトが読み込まれるまで、タスクは完了したとみなさないでください。

## まとめと次のステップ

Space Quizが公開サイトとして利用できるようになり、エージェントの報告だけでなくデプロイ自体も確認できました。[レッスン13「レビューと次のステップ」][next-lesson]を続けてください。

[next-lesson]: ../13-review/
