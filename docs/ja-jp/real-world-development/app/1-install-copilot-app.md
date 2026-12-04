---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント型開発のためのデスクトップ アプリです。GitHub Copilot CLI を基盤として GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。個別の分離されたワークスペースで複数のエージェントに並行して作業を指示し、繰り返し作業を自動化するワークフロー向けに設計されています。Node.js のインストールとプロジェクトの準備ができたので、アプリをインストールしてリポジトリを接続します。

このレッスンでは、次の操作を行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートによって用意されたバックログなど、ワークスペースの使い方を確認します。
- クイックチャットを試し、アプリについて質問します。

## シナリオ

チームは、増え続けるバックログに対応するため AI エージェントを導入しています。Copilot app では、Issue の選択、エージェントの実行、変更のレビュー、プルリクエストのマージを一か所から指示できます。このレッスンでは、アプリをインストールして接続し、プロジェクトについての会話を始められるようにします。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) を利用してください。Copilot Business または Copilot Enterprise の場合、管理者が **GitHub Copilot app** ポリシーを有効にする必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app は Windows、macOS、Linux で利用できます。アプリをインストールして認証し、Tailspin Toys リポジトリを追加します。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用中のプラットフォーム向けのアプリをダウンロードし、ページの手順に従ってインストールします。
3. インストール後、アプリを開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインします。データ所在地に対応する GitHub Enterprise Cloud を使う場合は **GitHub Enterprise Cloud** を選び、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使う場合は、最初にクラウド アカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に従ってブラウザーでアプリを承認します。

5. オンボーディングでリポジトリを選択する場合は、テンプレートから作成した Tailspin Toys リポジトリを選びます。リポジトリの選択をスキップし、後から追加してもかまいません。
6. テーマを選択するよう求められたら選び、オンボーディングを完了します。
7. サイドバーの **Sessions** でリポジトリを探します。すでに表示されていれば、再度追加する必要はありません。
8. まだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選びます。前提条件のレッスンで記録した Owner とリポジトリ名を指定します。
9. サイドバーにリポジトリが表示されたことを確認します。このレイアウトでは、`tailspin-toys` などのリポジトリ フォルダーが **Sessions** の下にまとめられ、その下に個々のセッションが表示されます。

## ワークスペースを確認する

プロジェクトを接続したら、サイドバーにある各領域を確認します。

- **New** - 新しい Copilot チャット セッションを開始します。
- **Pull requests** - GitHub ネイティブ統合を通じてプルリクエストを表示します。アプリを離れずに PR の参照や絞り込み、CI 状態の確認、レビューを行えます。
- **Issues** - Issue を表示し、参照や絞り込み、Issue からのセッション開始を行えます。
- **Automations** - スケジュールまたはオンデマンドで実行する保存済みエージェント タスクです。やることリストや定期的な保守などを任せられます。振り返りでは次のステップとして紹介しますが、追加のワークショップ演習ではありません。
- **Customize** - MCP サーバー、プラグイン、スキルなどを追加します。後で Playwright MCP の構成に使います。
- **Chats** - 独自のブランチやワークスペースを必要としない、質問やブレインストーミング向けの簡易的な会話です。最初のチャットを始めると表示されます。表示されていない場合は、**Sessions** の横にある **+** を選択して最初のチャットを始めます。
- **Sessions** - リポジトリ フォルダーとエージェント セッションをまとめます。リポジトリ名 (例: `tailspin-toys`) を選択するとリポジトリ ビューが開き、その下のセッションを選択すると会話に戻れます。各セッションは分離されたワークスペースで実行されるため、複数を並行しても変更が競合しません。星評価を追加するレッスンで最初のセッションを始めます。

ワークショップを進めながら、ワークスペースの各機能を使います。

> [!TIP]
> 操作方法がわからない場合や、何かが可能か知りたい場合は、Copilot に質問してください。手順を案内してくれます。

### 用意されたバックログを確認する

Tailspin Toys のバックログを確認します。このバックログはテンプレートからリポジトリを作成したときに追加されています。

1. サイドバーの **Sessions** で Tailspin Toys のリポジトリ フォルダーを選択します。フォルダーの下にある個別のセッションではありません。リポジトリの上部ナビゲーションで **Issues** を選択します。
2. Issue 番号を決めつけず、次のタイトルを探します。
   - Allow users to filter games by category and publisher
   - Update our repository coding standards
3. Issue を選択して詳細を読みます。Issue からエージェント セッションを開始できます。小さな最初の変更が終わったら、フィルタリング Issue から作業を開始します。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。別のリポジトリの項目を確認するには、そのリポジトリをアプリに追加してください。

## クイックチャットを試す

アプリ自体について質問すると、アプリに慣れることができます。**quick chat** ではブランチや worktree を作成せずに質問やブレインストーミングができます。その場限りの簡単な質問に適しており、セッションは必要ありません。

1. サイドバーで **Chats** の横にある **+** を選択し、新しいチャットを開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横にある **+** を選択して最初のチャットを始めます。チャットを開始すると **Chats** が表示されます。
2. セッションのしくみをアプリに尋ねます。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各セッションは独立した git worktree で実行されるため、変更が競合せずに複数のエージェントを並行実行できます。会話は続けることも、新しいチャットを始めることもできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続してワークスペースを確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- ワークスペースを確認し、**Issues** で用意されたバックログを探す。
- クイックチャットで簡単な質問をする。

次は[最初のエージェント セッションを開始し][next-lesson]、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使用を開始する][getting-started]
- [GitHub Copilot app でエージェント セッションを操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
