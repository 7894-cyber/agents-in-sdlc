---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: カスタム命令][previous-lesson]

技術的負債に悩んでいない組織は、ほとんどありません。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行できます。完了すると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかる作業を任せることで、開発プロセスを加速し、より重要な作業に集中できます。

この演習では、Copilot cloud agent を使って次のことを行います。

- コードを生成する環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確にした Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初の Web サイトを作成した委託先は、ドキュメントを残していません。最初の作業として、アプリケーションのエクスポート関数すべてに TSDoc のドキュメント コメントを追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリのほかのタイトルを「関連ゲーム」として表示し、利用者が閲覧を続けられるようにします。洗練された実装はまだ必要なく、UX の受け入れテストに使えるものを求めています。この作業はブロッカーですが、現時点では優先度の高い Issue がほかにあります。

どちらも後回しになりやすいタスクです。Copilot cloud agent に割り当てると、エージェントが非同期で作業している間に別の作業を進め、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent][copilot-agents] は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][assign-issue]など、いくつかの方法で作業を開始できます。割り当てると、Copilot は進行状況を追跡するドラフト PR を作成し、環境をセットアップしてタスクに取り組みます。処理中でも完了後でもセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした命令の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作にも、掘り下げると複雑さがあります。[Copilot cloud agent のタスク範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に作業し、学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

これまでの演習では、カスタム命令と、Copilot に与えるコンテキストを確認しました。カスタム命令の演習をすでに行った場合は `.github/copilot-instructions.md` が動作する様子を見ています。まだの場合は、ここで簡単に確認します。Copilot cloud agent に作業を割り当てる前に、リポジトリに用意された命令ファイルを読み取り専用で確認し、後でその影響を探せるようにします。

リポジトリの GitHub Web UI または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクションを確認します。特に TypeScript の規約と TSDoc のドキュメント コメントに関する指針を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が命令を `**/*.test.ts` ファイルに適用する設定を確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てると、作成された PR に TSDoc コメント、TypeScript の規約、コメント ヘッダーが反映されているか確認できます。後の演習で PR をレビューするときに、改めて説明します。

## Copilot cloud agent の開発環境を設定する

誰が作業する場合でも、コードを作成するには環境の準備やセットアップ スクリプトが必要です。SWE と同様にタスクを実行する Copilot に作業を割り当てる場合も同じです。

Cloud agent は GitHub Actions を使って作業環境を準備します。`.github/workflows/copilot-setup-steps.yml` に設定した[セットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係をインストールできます。ラボの流れを簡単にし、学習に集中できるよう、このファイルは事前に設定されています。単一の Astro アプリで使う Node.js、プロジェクト依存関係、E2E テスト用のブラウザー、移行とシードが済んだ SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot の操作には専用のトークンが使われます。
    permissions:
      # 依存関係のインストールなどでセットアップ手順内にリポジトリを複製する場合は、`contents: read` 権限が必要です。複製しない場合は、手順の完了後に Copilot が自動的に複製します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用のデータを用意するため、ローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub Actions ワークフローと同じですが、次の点を確認してください。

- `copilot-setup-steps` という 1 つのジョブがあり、Copilot が PR 作業を開始する前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot が実行するのを待たずに、正常に動作するかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古かったり、まったくなかったりするプロジェクトは少なくありません。こうした技術的負債が放置されると、生産性が低下し、コードベースの保守や新しい開発者の受け入れが難しくなります。Copilot はドキュメントの作成に適しているため、この作業は Copilot cloud agent に割り当てるのにぴったりです。バックグラウンドでドキュメントを生成させ、後の演習で結果を確認します。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して Issue の作成画面を開きます。
4. **Blank issue** を選びます。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当て画面を開きます。

   ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しいプルリクエスト (PR) を開きます。一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が作成した todo リストを確認します。

> [!NOTE]
> Copilot が PR に todo リストを表示するまで、数分かかることがあります。Copilot は先ほど紹介したワークフローを実行して環境を構築し、プロジェクトを分析して、最適な進め方を検討しています。

13. todo リストと実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを確認します。
15. **View session** ボタンを選択します。

   ![Copilot のセッションを表示する画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 状態の更新を表示するために、ブラウザーの更新が必要な場合があります。

16. ライブ セッションをスクロールし、Copilot がどのように問題を解決しているか確認します。コードを調査して状態を把握し、計画を考えて、コードを作成する様子を見られます。

この処理には数分かかります。Copilot cloud agent の主な目的は、作業を非同期で実行し、開発者が別のタスクに集中できるようにすることです。別のタスクも Copilot cloud agent に割り当て、アプリの機能作成に取り組むことで、この利点を活用します。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の 1 つは、開発者とエージェントで作業を分けられることです。デザイン チーム向けの関連ゲーム機能は時間のかからない作業かもしれませんが、その時間をほかのタスクに使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択します。

   ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、Issue の最初のコメントに 👀 が表示され、Copilot が作業中であることを示します。

![目の絵文字で Issue の作業中を示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent は SWE と同じように作業するため、常に監視する必要はありません。作業が完了してから結果を確認できます。それでは、カスタム エージェントの作成と使用に移ります。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使い、GitHub Issue を Copilot に割り当てて非同期で処理できることを確認しました。技術的負債の解消、新機能の作成、フレームワーク間のコード移行などを任せられます。

この演習では、次の操作を行いました。

- コード生成環境をカスタマイズしました。
- 操作を安全に行う方法を確認しました。
- 範囲を明確にした Issue の重要性を学びました。
- Issue を Copilot に割り当てました。

Copilot cloud agent がバックグラウンドで作業している間に、次はカスタム エージェントの作成と使用を確認します。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム命令も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
