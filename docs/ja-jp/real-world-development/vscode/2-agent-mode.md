---
title: "演習 2 - Copilot agent mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、通常は複数のファイル変更やテスト実行が必要です。開発者は関連ファイルを探し、変更し、テストを実行して、デバッグし、更新し忘れたファイルを見つけて、さらに変更を加えます。作業は続きます。

ここで Copilot Agent mode が役立ちます。

Copilot Agent mode は IDE でより自律的に作業します。既存のプロジェクト構成を調べ、必要な変更を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けです。Agent mode は IDE 内で動作し、すばやいフィードバックと対話を可能にします。Cloud agent はチーム メンバーのように非同期で作業し、Issue やプルリクエストを通じてやり取りします。

この演習では、次の操作を行います。

- Copilot Agent mode でプロジェクトを調べ、関連ファイルを特定し、複数ファイルにまたがる変更を行います。
- UI とデータ レイヤーに新機能を実装します。
- コードベースにマージする前に、生成された変更とテストを確認します。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリと発行元で絞り込めるようにします。前の演習では発行元ヘルパーを追加しました。Copilot Agent mode を使い、残りのデータ レイヤー、UI、テストを完成させます。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys Web サイトの現在の機能を確認します。

この Web サイトは開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームで、ゲームの一覧と詳細を表示します。Astro アプリはビルド時にページを静的 HTML としてレンダリングします。ページは frontmatter 内で Drizzle ORM を介してローカルの SQLite データベースを直接参照するため、独立したバックエンド API やクライアント UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` にあり、Astro の `<script>` と標準の DOM API で必要なインタラクティブ機能を実装します。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。

1. Codespace に戻ります。前の演習の後、`main` に戻っているはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルから localhost URL を開くと、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Codespace の Web サーバーに接続するプライベート トンネルです。

### Web サイトを確認する

Web サイトを起動したら、次の機能を確認できます。

- **ホームページ**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の手順を開始する前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な手順は各所で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加したいと考えています。まずバックログを確認します。テンプレートからプロジェクトを作成したとき、Issue のバックログも自動的に作成されています。GitHub Copilot に内容を表示させます。

1. Chat ビューの agent 選択メニューから **Agent** を選びます。Agent は自律的に計画を立て、複数ファイルを変更し、ターミナル コマンドとツールを実行します。

   ![Chat ビューの agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選びます。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨する意図はありません。作成時に Claude Sonnet 4.5 を使用したため、手順に含めています。コード提案の一貫性を高めることが目的ですが、LLM は確率的に動作するため、結果が記載内容と異なる場合があります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを送信して、バックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot が利用者にとって有用だと考える順に、項目を並べ替えています。

## 命令ファイルを確認する

Copilot にコードを生成させる前に、作業のコンテキストを与える命令ファイルを確認します。ここでは、Web サイトへの機能追加の進め方を説明する [UI 命令ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネントの設計、テスト容易性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle などのファイル形式に対応する命令ファイルへのリンク。

> [!TIP]
> 命令ファイルから別の命令ファイルやプロジェクト ファイルを参照できます。パスは命令ファイルからの相対パスです。命令を再利用し、大きな命令セットを管理しやすい単位に分け、例やテンプレートを示せます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の 3 つの変更が必要です。

- データ レイヤー (`src/lib/`) にフィルタリング ロジックを追加または調整する。
- フィルタリングの動作を確認するテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

コードベースにマージする前に、テストを実行して成功を確認します。これらの作業を Copilot Agent mode に任せましょう。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 命令ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent 選択メニューで **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを Copilot に送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを特定する様子を確認します。データ レイヤーのヘルパー、UI、テストを見つけて変更し、テストを実行します。

   ![Copilot がプロジェクト ファイルを調べるスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの編集、テストの実行などを行います。タスクやコードベースによって数分かかる場合があります。作業中、エディターに **Keep** と **Undo** が表示されることがあります。作業が完了すると、すべての変更に **Keep** または **Undo** が表示されます。処理中に選択する必要はありません。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![テストの実行を確認するダイアログのスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりすることがあります。Copilot はコード生成とテストを繰り返し、エラーがないと判断するまで修正します。

   ![Copilot Agent mode の完了した Chat セッションのスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent mode を使い、Tailspin Toys Web サイトに機能を追加する方法を確認しました。この演習では、次のことを学びました。

- Copilot Agent mode で UI とデータ レイヤーに新機能を実装する方法。
- Copilot Agent mode でプロジェクトを調べ、関連ファイルを特定し、複数ファイルを連携して変更する方法。
- コードベースにマージする前に、Agent mode が生成した変更とテストを確認する方法。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### 追加の演習 — ページ分割を実装する

ゲーム一覧が増えると、ページ分割が必要になります。この演習で学んだことを使い、Copilot にページ分割の実装を依頼します。次の点を検討してください。

- 既存の命令ファイルを使うなど、ベスト プラクティスに従います。
- ページ サイズを利用者が選択できるようにするか、固定値にするかを決めます。
- 希望する実装に必要なガイダンスをプロンプトで伝えます。
- Copilot に変更やコンテキストを伝えて反復します。これは Copilot を使う通常のワークフローです。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの機能と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
