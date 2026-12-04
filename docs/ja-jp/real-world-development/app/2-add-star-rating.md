---
title: "レッスン 2 - 星評価を追加する: 手軽な改善"
description: "GitHub Copilot app で最初のエージェント セッションを開始し、ゲームカードを小さく変更して、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

ワークスペースを確認し、クイックチャットを試しました。次は**エージェント セッション**を開始し、プロジェクトに最初の変更を加えます。ゲームのデータには星評価がありますが、ホームページのゲームカードには表示されていません。エージェントに評価を表示させ、変更を確認し、最初のプルリクエストとしてマージします。

このレッスンでは、次の操作を行います。

- エージェント セッションを開始し、その構成を学びます。
- エージェントに小さく範囲を絞った変更を依頼します。
- ワークスペースの差分ビューで変更を確認します。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。しかし、ホームページのゲームカードにはタイトル、カテゴリ、発行元、説明しか表示されていません。ウォームアップとして、各カードに既存の評価を表示するようエージェントに依頼します。最初のセッションにぴったりの、小さく独立した変更です。

## セッションのしくみ

**セッション**は、専用の分離されたワークスペースで実行されるエージェントとの会話です。各セッションには専用の **git worktree とブランチ**が割り当てられます。そのため、機能追加とバグ修正など複数の作業を同時に進めても、変更が競合しません。セッションはサイドバーでリポジトリごとにまとめられます。選択するとセッションを切り替えられます。

セッション内では、エージェントとの**会話**、ファイルを調査・編集するエージェントの**ツール操作**、差分を含む**変更ファイル**の一覧を確認できます。

## セッションを開始して変更を依頼する

プロジェクトを GitHub リポジトリから追加したので、新しいセッションを作成して変更を依頼します。

1. GitHub Copilot app を開くか、アプリに戻ります。
2. サイドバーの上部にある **+** を選択してセッションを開始します。
3. リポジトリに `tailspin-toys` を選択します。
4. プロンプト欄の下で **new working tree** と **Interactive** モードを選び、次のプロンプトを入力します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

5. <kbd>Enter</kbd> を押してプロンプトを送信します。

Copilot app はまず新しい worktree (プロジェクトの分離されたコピー) を作成し、プロジェクトを調べて機能追加に必要なファイルを特定し、コードを作成します。Copilot app を使って新機能を追加できました。

## 差分を確認する

小さな変更でも、AI が生成した変更はマージ前に確認します。Copilot app で変更を確認しましょう。

1. アプリ右上の **Toggle review panel** を選択します。開いたパネルで **Changes** を選択し、変更ファイルと差分を表示します。

   ![Create PR の右にある Toggle review panel ボタンを矢印で示す GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲーム詳細の表示に使われる `GameCard.astro` に、評価がある場合は値を表示し、`starRating` が `null` の場合は `No rating yet` を表示するコードが追加されていることを確認します。例:

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot を含む生成 AI ツールは確率的に動作し、決定論的ではありません。実際のコードは上記の例と異なる場合がありますが、同様の動作になるはずです。

## 変更を確認する

ブラウザーを開く前に、エージェントが実行した自動チェックの結果を確認します。数値の `starRating` と `null` の代替表示の両方をテストで確認していることを確かめます。前提条件が不足していたり、チェックがスキップされたりした場合は成功とはみなさず、インストール要求を承認する前に内容を確認してください。

コードを読むだけで動作すると判断するのではなく、Copilot に Web サイトを起動させ、ブラウザーの Canvas で UI を確認します。

> [!TIP]
> Canvas は Copilot app 内で使用できるインタラクティブなウィジェットです。後のレッスンでカスタム Canvas を作成しますが、ここでは組み込みのブラウザー Canvas を使います。

1. 次のプロンプトを送信し、アプリを起動してブラウザー Canvas でページを開くよう依頼します。

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. しばらくするとアプリが起動し、Copilot app 内にブラウザー ウィンドウが表示されます。
3. 評価があるゲームカードに 5 段階評価が表示されることを確認します。
4. 確認が終わったら、次のプロンプトでこのセッションが起動した開発サーバーを停止します。

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

## 最初のプルリクエストを作成してマージする

機能ができました。新しいコードを既存のコードベースにマージするため、プルリクエスト (PR) を作成します。

1. 右上の **Create PR** を選択します。
2. 求められたら **Sign in with your browser** を選択し、認証します。
3. PR 作成に関連する Issue が必要だと Copilot が通知した場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビュー パネルで PR を開きます。ここで内容を確認できます。
6. 問題がなければ **Ready to merge** を選択します。
7. 表示されたダイアログで **Merge pull request** を選択してマージします。

## まとめと次のステップ

GitHub Copilot app を使って最初の変更をリリースしました。このレッスンでは、次の操作を行いました。

- エージェント セッションを開始し、その構成を学びました。
- ゲームカードを小さく範囲を絞って変更するよう依頼しました。
- ワークスペースの差分ビューで変更を確認しました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- 最初の PR を開き、チェック結果を確認して、自分でマージしました。

次は、[フィルタリング Issue から始めて Plan と Autopilot モードを使い][next-lesson]、より大きな機能を作成します。

## リソース

- [GitHub Copilot app でエージェント セッションを操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
