---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

簡単なアプリ変更でも、複数のファイル更新やテスト実行が必要になることがあります。必要なファイルを探し、変更し、テストし、失敗を調査して不足したファイルを修正する作業を繰り返します。

Copilot エージェントモードは、IDE 内でより自律的に作業します。プロジェクトを調べ、必要なファイルを更新し、テストなどのタスクを実行し、見つかった問題を修正します。エージェントモードを使って、サイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる用途です。エージェントモードは IDE 内で動作するため、すばやくフィードバックを得て対話できます。cloud agent は Issue とプルリクエストを通じて非同期に作業する、チームのペアプログラマーとして設計されています。

この演習では、次の内容を学びます。

- Copilot エージェントモードでプロジェクトを調べ、関連ファイルを特定して一貫した変更を加えます。
- UI とデータ層にまたがる機能を実装します。
- 変更とテストをレビューしてからコードベースにマージします。

## シナリオ

ゲーム一覧が増えてきたため、カテゴリーと出版社で絞り込めるようにします。前の演習では publishers ヘルパーを追加しました。残りのデータ層、UI、テストの作業を Copilot エージェントモードで完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。ボードゲームのクラウドファンディングサイトで、ゲームの一覧と詳細を表示します。サイトは Astro アプリ 1 つで構成され、ビルド時に静的 HTML を生成します。ページは frontmatter から Drizzle ORM を通じてローカル SQLite データベースを直接検索します。別のバックエンド API やクライアント UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

1. Codespace に戻ります。前の演習後は `main` にいるはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押してターミナルを開きます。
3. `main` を更新してフィルター作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. サーバーのアドレス `http://localhost:4321` を、Mac では <kbd>Command</kbd>、Windows/Linux では <kbd>Ctrl</kbd> を押しながら選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost のリンクを選ぶと、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Web サーバーをホストする Codespace へのプライベートトンネルです。

### Web サイトを確認する

Web サイトが起動したら、現在の機能を確認します。主なページは次のとおりです。

- **ホームページ:** ボードゲームの一覧と、タイトル、画像、説明を表示します。
- **ゲーム詳細ページ:** ゲームを選択すると、タイトル、説明、出版社、カテゴリーなどの詳細を表示します。

## Copilot でバックログを調べる

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの指定は演習によって異なります。各手順で必要な場合に説明します。

Web サイトの初期実装は動作しますが、さらに機能を追加して改善します。テンプレートからプロジェクトを作成すると Issue のバックログも用意されます。まず Copilot に Issue 一覧の確認を依頼しましょう。

1. Chat ビューのエージェント選択欄から **Agent** を選びます。

   ![Chat ビューのエージェント選択欄](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルから **Claude Sonnet 4.5** を選びます。

> [!CAUTION]
> ワークショップの作成時に Claude Sonnet 4.5 を使用したため、この手順に含めています。特定のモデルを推奨するものではありません。LLM は確率的に動作するため、提案は記載例と異なる場合があります。

> [!NOTE]
> Copilot は別の MCP コマンドを使う場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトを送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、Issue 一覧を取得するコマンドを実行します。
5. 生成された Issue 一覧と優先順位を確認します。

## 指示ファイルを確認する

コード生成を開始する前に、Copilot にコンテキストを与える UI 指示ファイルを確認します。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャの概要、コンポーネント設計、テスト容易性、アクセシビリティの原則、Astro・Tailwind CSS・Drizzle の指示へのリンクを確認します。

> [!TIP]
> 指示ファイルから別の指示ファイルやプロジェクト内ファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用しやすい単位に分け、例やテンプレートを示せます。

## フィルター機能を実装する

フィルター機能を完成させるには、アプリケーションに次の変更が必要です。

- データ層 (`src/lib/`) の残りのフィルターロジックを追加または調整します。
- フィルターの動作を確認するテストを追加または更新します。
- ゲーム一覧ページにフィルター UI を追加します。

コードベースにマージする前にテストを実行し、すべて成功する必要があります。Copilot エージェントモードに作業を依頼しましょう。

1. 現在の会話を続けるか、**New Chat** で新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 指示ファイルを選択する例](../../../_images/ex3-select-instructions-file.png)

3. エージェント選択欄で **Agent** が選ばれていることを確認します。

   ![Chat ビューのエージェント選択欄](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** であることを確認します。
5. 次のプロンプトで Issue に基づく実装を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot が関連するデータ層、UI、テストを探し、ファイルを更新してテストを実行する様子を確認します。

   ![Copilot がプロジェクトのファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はファイルの調査や変更、テスト実行を行います。数分かかることがあります。作業中はエディターに **Keep** と **Undo** が表示される場合があります。完了後に各変更を確認できます。

7. Copilot に求められたら **Continue** を選択し、テストを実行します。

   ![テストの実行確認を求める Copilot Chat の画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、テストが失敗したりする場合があります。問題ありません。Copilot はコード生成とテストを繰り返し、エラーがないと判断するまで修正します。

   ![提案された変更が表示された Copilot エージェントモードのチャットセッション](../../../_images/ex3-agent-mode-proposed-changes.png)
9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトのブラウザー表示に戻り、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

Copilot エージェントモードを使い、Tailspin Toys に機能を追加する方法を確認しました。次は、[Playwright MCP サーバーで機能をテストします][next-lesson]。

### 追加演習 — ページネーションを実装する

ゲーム一覧が増えた場合のページネーションも、同じスキルで実装できます。指示ファイルを使い、ページサイズを利用者が選ぶか固定するかを決め、必要な情報を Copilot に渡してください。結果を確認して、必要に応じて修正を依頼します。

## リソース

- [Copilot の Ask、Edit、Agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
