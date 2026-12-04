---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップ アプリケーションです。エージェント型開発のための専用ワークスペースとして、複数のエージェント セッション、切り替え可能なセッション モード、共有 Canvas、GitHub Issue とプルリクエストのネイティブな管理機能を提供します。**Agent Merge** は、rebase、レビュー フィードバック、継続的インテグレーション (CI) の修正、マージを通じてプルリクエストを進めます。

このワークショップでは、Tailspin Toys で一連のワークフローに取り組みます。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、ワークスペースとテンプレートに含まれるバックログを確認します。
2. 星評価の小さな変更を加え、ブラウザーで確認して、最初のプルリクエスト (PR) を手動でマージします。
3. フィルタリング Issue から開始し、**Plan** モードで方針を決め、**Autopilot** で構築して、**Interactive** モードで確認します。
4. リポジトリの命令を更新して、フィルタリング作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリングを確認します。
7. 品質保証 (QA) のカスタム エージェントを作成し、要件、カバレッジ、検証結果をレビューします。
8. フィルタリング機能全体を確認し、2 つ目の PR に Agent Merge を使います。
9. Canvas の利用可否を確認してから、Database Explorer を使い、リポジトリに基づくトリアージ Canvas を作成してテストします。必要な機能を利用できない場合は、ブロッカーを記録し、読み取り専用の代替手段を使うか、まとめに進みます。

ワークショップを簡潔にするため、2 つの PR を作成します。星評価の PR と、命令の更新、スキルの更新、QA プロファイル、テストを含むフィルタリングの PR です。それぞれ、更新済みの `main` から開始してください。フィルタリングと品質確認の作業は同じセッション、worktree、ブランチで進めます。最後の Canvas 演習も同じセッションで行い、PR の手順を繰り返さずに共有ワークスペースの作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトのコピーを作成する |
| [1. Copilot app をインストールする][ex1] | セットアップ | アプリをインストールし、プロジェクトを接続してワークスペースを確認する |
| [2. 星評価を追加する: 手軽な改善][ex2] | 最初の変更 | 既存の評価と未評価時の表示を追加し、最初の PR をマージする |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で構築して Interactive で確認する |
| [4. カスタム命令で Copilot を導く][ex4] | コンテキスト | 命令を確認・更新し、フィルタリング機能に適用する |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返し可能なチェック | 既存のスキルを確認し、レポート形式を変えて実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーによる確認 | Customize から MCP を構成し、フィルタリング機能を確認する |
| [7. QA エージェントを作成して使う][ex7] | 要件とカバレッジ | 専門プロファイルを作成・選択し、最終検証の根拠を集める |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | フィルタリング、命令、スキル、QA プロファイル、テストを確認し、2 つ目の PR に Agent Merge を使う |
| [9. Canvas を確認して作成する][ex9] | 共同作業 | Database Explorer を使い、リポジトリに基づくトリアージ Canvas を作成してテストする |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加リソースを振り返る |

## 前提条件

このワークショップに参加する前に、次のものを準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] **macOS、Linux、Windows** を実行するコンピューター
- [ ] コンピューターに[インストール済みの Git][install-git]

> [!TIP]
> 有料プランをお持ちでない場合、認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コード レビュー、Copilot CLI の機能が含まれているため、どのハーネスも完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで動作します。そのため、[前提条件の演習][ex0]で Node.js をインストールし、アプリをインストールする前にプロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使う場合、管理者が **GitHub Copilot app** ポリシーを有効にする必要があります。これは Copilot CLI のポリシーとは別です。

## はじめる

**[前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
