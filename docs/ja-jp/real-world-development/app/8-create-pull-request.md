---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、命令、スキルの更新、QA プロファイル、テストをまとめて確認し、Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルタリングの実装、命令の更新、スキルの更新、品質保証 (QA) プロファイル、テストはすべて 1 つのブランチに保存されています。まとめて確認し、プルリクエストを作成します。星評価のプルリクエスト (PR) は自分でマージしました。今回は **Agent Merge** にマージのプロセスを任せます。

> [!NOTE]
> 通常は機能、命令の更新、スキルの更新、QA エージェントを複数の PR に分けます。このワークショップでは手順を簡潔にするため、フィルタリング機能と品質確認の流れを同じセッションとブランチで進め、この PR にまとめました。

このレッスンでは、次の操作を行います。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びます。
- 機能 PR 全体と検証結果を確認します。
- レビュー後に Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルタリング機能の開発を通じて、Copilot を使った計画、実装、検証を行いました。Tailspin Toys では、マージの許可は開発者が管理しつつ、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、GitHub Copilot app でプルリクエストをマージ可能にするために必要な残りの作業を自動化します。有効にすると、app のセッションがプルリクエストを読み込み、CI チェックの失敗やレビュー コメントへの対応、必要な rebase など、マージを妨げている項目を処理します。GitHub が許可するとマージし、バックグラウンドで実行されます。app を再起動しても処理を継続し、PR がマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択してきました。Agent Merge にその処理を任せられますが、コード編集とマージには明示的な許可が必要です。マージ権限を許可する前に、許可される操作と作業内容を確認してください。

## Agent Merge に PR を管理させる

すべてのコードを作成してレビューしたら、Agent Merge に PR の処理を任せます。

1. agent picker から **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウンの選択だけでは始まりません。

Agent Merge は次の作業を行います。

- タイトルと説明を付けてプルリクエストを作成します。
- Issue からセッションを開始した場合は、PR 本文で関連 Issue を参照します。
- 対象ブランチへの rebase や、マージ競合の解決を行います。
- CI を監視して、すべてのチェックが成功することを確認します。
- ほかの開発者や Copilot コード レビューからのフィードバックを監視し、コメントを解決する変更を加えます。
- すべて成功したら、PR を自動的にマージすることもできます。

すべてのチェックに成功したあと、Agent Merge に PR のマージも任せます。

5. マージを許可する前に、PR の差分と検証結果を確認します。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** にチェックが入っていることを確認します。
8. 次のように明示して、エージェントにマージを依頼します。

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

9. 進捗を確認し、ブロッカーが報告されたら解決します。続行前に PR の状態が **Merged** であることを確認してください。マージ権限が有効になったことやエージェントが実行中であることは、マージ完了を意味しません。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護設定や権限不足を回避しません。作業を続ける前に、そのようなブロッカーを解決してください。

## まとめと次のステップ

コードの生成やテストと検証に加えて、プルリクエストのプロセスも自動化しました。このレッスンでは、次の操作を行いました。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びました。
- 機能 PR 全体と検証結果を確認しました。
- レビュー後に Agent Merge を許可し、PR がマージされたことを確認しました。

次は、既存の Canvas を使い、トリアージ用 Canvas を作成してエージェントとの作業をより効果的に確認、計画、可視化します。

## リソース

- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
