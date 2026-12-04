---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行したい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照可能にします。[命令ファイル][instruction-files]を使うと、実行する内容だけでなく、その方法も Copilot に伝えられます。

この演習では、次の操作を行います。

- リポジトリのカスタム命令とパス指定の命令ファイルを使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトの変更前後を比較しません。Copilot cloud agent は GitHub Issue を非同期に処理するため、リアルタイムで並べて効果を示すのが難しいためです。このハーネスの後半で、生成されるプルリクエストを確認し、命令ファイルの影響を確認します。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発プロセスに関するガイドラインと要件があります。具体的には、次のとおりです。

- データ レイヤーには必ず単体テストを用意します。
- UI はダーク モードで、現代的な見た目にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

命令ファイルを使い、Copilot がこれらの開発慣行に沿ってタスクを実行できるようにします。

### カスタム命令

カスタム命令は、コーディング スタイルや要件を Copilot に伝え、より適切な提案やコード スニペットを得るためのコンテキストを提供します。規約、ライブラリ、好みのコメント形式などを指定できます。リポジトリ全体に適用する命令と、特定のファイル形式やタスクに適用する命令を作成できます。

命令ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストで Copilot に送信される単一のファイルです。技術スタック、プロジェクトの概要、ベスト プラクティスなど、ほとんどのリクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル形式に関する命令です。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストの追加などに利用できます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの命令と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使ってコードを生成します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準の命令ファイルにも対応しています。

### 命令ファイルを管理するためのベスト プラクティス

サンプル プロジェクトの命令ファイルは、一般的な管理方法を示しています。基本方針は次のとおりです。

- `copilot-instructions.md` には、作成中のもの、プロジェクト構成、全体的なコーディング標準など、プロジェクト レベルの指針を記載します。
- `*.instructions.md` は、単体テスト、Astro コンポーネント、データ レイヤーなどのファイル形式や特定のタスクに使います。
- 自然な言葉で、明確なガイダンスとコードの良い例・悪い例を示します。

命令ファイルの作成方法は 1 つではありません。実際に試し、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な命令ファイルを用意することをお勧めします。このプロジェクトでは、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、複数のタスクに対応するファイルを確認できます。
>
> Copilot に命令ファイルを作成させることもできます。環境によって操作は異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。必要な場合は、該当するハーネスで手順を説明します。
>
> テンプレートや出発点を探す場合は、命令ファイル、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトの命令ファイルを確認する

リポジトリには、基本の `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルが用意されています。GitHub の Web UI または Codespace で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。ここに記載された内容は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを調べ、Astro、Drizzle データ レイヤー、テストなどの命令を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。`applyTo` は、リポジトリのルートからの glob で適用対象を定義します。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルに適用されます。
5. このプロジェクトの単体テストに関する命令を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を開きます。`unit-tests.instructions.md` などの命令ファイルやプロジェクト ファイルへのリンクがあります。大きな命令セットを再利用できる小さなファイルに分け、コード生成の例を示せます。ここにあるパスはリポジトリのルートではなく、命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトの標準が記載されていますが、コード内のドキュメント化はまだ求められていません。次の手順で TSDoc コメントとファイル コメントの規則を追加します。

## リポジトリ標準を追加する

この演習で行う編集は、コード内に TSDoc コメントとファイル レベルのコメントを記載するプロジェクト全体の規則を追加することです。後続の演習で Issue を割り当てると、cloud agent がこの規則を読み取ります。

1. Codespace のターミナルから新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開きます。
3. 27 行目付近の **Code formatting requirements** セクションを見つけます。既存の標準を確認します。コード内のドキュメント化を求める規則がないため、これまで生成されたヘルパーにドキュメント コメントがありませんでした。
4. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ レベル (`.github/copilot-instructions.md`) の命令は全体的なガイダンスに使い、`*.instructions.md` は言語、ファイル形式、タスク別のガイダンスに使います。今回追加したドキュメント コメント規則のようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 命令の変更をコミット、プッシュ、マージする

Cloud agent は、Issue の対象ブランチにある命令ファイルを読み取ります。次の演習で Issue を割り当てるとき、cloud agent は `main` からブランチを作成するため、命令の変更は `main` にマージしておく必要があります。

1. ファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成してマージします。これで次の演習で Issue を割り当てたとき、cloud agent がこの命令を読み取れます。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチ作成を省略して `main` にコミットします。ブランチの手順は、実際のプロジェクトと同じ流れで進めるために用意しています。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加しました。残りのハーネスで cloud agent が作成するプルリクエストを確認すると、この標準の影響を見られます。

次は、[Copilot cloud agent に最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタム命令ファイル][instruction-files]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルやその他のリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
