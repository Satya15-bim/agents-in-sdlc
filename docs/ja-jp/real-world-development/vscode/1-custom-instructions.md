---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定のやり方で進める必要があるタスクや、Copilot に知っておいてほしい背景情報がある場合は、その情報を参照できるようにします。[指示ファイル][instruction-files]を使うと、コード生成の指針を伝えられます。

この演習では、次の内容を学びます。

- リポジトリのカスタム指示とパス指定の指示ファイルから、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- 現在の指示で、フィルター機能の最初のデータ部分となる publishers ヘルパーを生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトを再実行し、生成コードに新しい標準が適用される様子を確認します。
- 指示とフィルター機能の基礎を `main` にコミットし、次の演習で使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は確率的に動作します。この演習の目的は、指示を更新した後の傾向の変化を確認することであり、出力を一字一句一致させることではありません。

## 指示ファイル

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインがあります。

- データ層には必ずユニットテストを作成します。
- UI はダークモードで、現代的な印象にします。
- コードのドキュメントには TSDoc の doc comment を使います。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使い、これらのプラクティスに沿って Copilot が作業できるようにします。

### カスタム指示

カスタム指示では、コーディングスタイルや要件などのコンテキストを Copilot に提供できます。好みの規約、ライブラリ、コメントの形式などを指定して、より適切な提案やコードを生成するよう導けます。リポジトリ全体、または特定のファイル種別に指示を設定できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一のファイルです。技術スタック、作成しているものの概要、ベストプラクティスなど、プロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、TypeScript や Astro などの言語、または UI コンポーネントやユニットテストなどのタスク向けの指針です。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの指示と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの形式の指示ファイル][custom-instructions-support]もサポートしています。

### 指示ファイルを管理するためのベストプラクティス

このワークショップでは、サンプルプロジェクトに含まれるファイルから代表的な方法を確認します。

- `copilot-instructions.md` には、プロジェクトの説明、構成、全体に適用するコーディング標準などを記載します。
- `*.instructions.md` には、特定のファイル種別（ユニットテスト、Astro コンポーネント、データ層）やタスク向けの指示を記載します。
- 自然な言葉で明確に書き、望ましいコードと避けるべきコードの例を示します。

指示ファイルや AI の使い方に唯一の正解はありません。プロジェクトに合う方法を試して見つけてください。

> [!TIP]
> このプロジェクトには [UI の更新][ui-instructions]や [Astro][astro-instructions] など、多くのタスク向けの指示ファイルがあります。
>
> Copilot に指示ファイルを生成させることもできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、操作は利用する環境によって異なります。
>
> テンプレートを探す場合は、指示ファイルやカスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示を確認する

1. `.github/copilot-instructions.md` を開き、プロジェクトの説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** の指針は、Copilot とのあらゆるやり取りに適用されます。
2. `.github/instructions` フォルダーを確認します。Astro、Drizzle データ層、テストなどに関する指示があります。
3. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が指示の適用先となる glob を指定していることを確認します。`**/*.test.ts` に一致する TypeScript テストファイルなどが対象です。
4. このプロジェクトのユニットテスト作成に関する指示を確認します。
5. `.github/instructions/drizzle.instructions.md` の末尾を確認します。ほかの指示ファイルや既存ファイルへのリンクがあります。大きな指示を再利用できる小さなファイルに分けられます。そこにあるパスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次に TSDoc とファイルコメントヘッダーのルールを追加します。

## 変更用ブランチを作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) でターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する*前に* Copilot Chat を使う

カスタム指示の効果を確認するため、まず現在の指示でプロンプトを送信し、ファイルを更新した後に同じプロンプトを再送します。

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの指定は演習によって異なるため、該当する手順で説明します。

1. 前の演習から残っているエディタータブを閉じます。
2. `src/lib/publishers.ts` を開き、Copilot にヘルパーの場所を知らせます。
3. Chat ビューのエージェント選択欄から **Agent** を選びます。

   ![Chat ビューのエージェント選択欄](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べ、ヘルパーとテストなどのファイルを更新します。
6. 提案されたヘルパーが型付き関数で、最初の引数に `db` クライアントを受け取り、型付き publishers 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約によるものです。
7. 生成コードに TSDoc の doc comment とファイルコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot が指示なしで doc comment を追加する場合もあります。その場合も問題ありません。重要なのは指示の更新後に一貫性が向上することです。

## リポジトリ標準を追加する

1. `.github/copilot-instructions.md` を開きます。
2. 27 行目付近にある **Code formatting requirements** を見つけます。生成されたヘルパーに doc comment がなかった理由は、コード内ドキュメントのルールがまだないためです。
3. 既存の標準のすぐ下に次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ全体に適用する `.github/copilot-instructions.md` と、特定の言語やタスクに適用する `*.instructions.md` を使い分けます。今回のようなプロジェクト全体の標準は、リポジトリレベルのファイルに追加します。

## 同じプロンプトを再送して変化を確認する

1. Copilot Chat で **New Chat** を選びます。
2. `src/lib/publishers.ts` を再度開きます。
3. 先ほどと同じプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 更新されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 生成された関数に次のような TSDoc があることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

6. 更新されたファイルは残しておきます。次の演習でこのデータ部分を使います。

## 指示と変更をコミットしてブランチをプッシュする

1. ターミナルを開き、変更されたファイルを確認します。

   ```bash
   git status
   ```

2. 指示の更新と Copilot が作成したヘルパーの変更をステージしてコミットします。`git status` に追加の関連ファイル（テストなど）が表示された場合は、それらも追加します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

Copilot Chat に GitHub Issue を見つけ、現在のブランチから PR を作成してマージするよう依頼します。

1. Copilot Chat を開き、エージェント選択欄で **Agent** を選びます。
2. Mac では <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>、Windows/Linux では <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> を押して Chat ビューを開きます。
3. 次のプロンプトを送信します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. GitHub 操作の許可を求められた場合は、内容を確認して適切に **Allow** を選択します。
5. PR が作成されたら、次のプロンプトでマージしてローカルの `main` を更新します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat で次の作業を行いました。

- 既存の指示でコード生成プロンプトを送り、提案を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再送し、新しい標準が適用されることを確認しました。
- 次の演習で使えるよう、指示とヘルパーの基礎を `main` にマージしました。

次は、[エージェントモード][next-lesson]で指示を適用し、コードベース全体に機能を追加します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けのカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
