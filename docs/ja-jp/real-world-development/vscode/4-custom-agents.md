---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや領域に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルでエージェントを定義し、指示、ベストプラクティス、コーディングパターン、専門知識を指定します。チームの知識を、[WCAG][wcag] に準拠するアクセシビリティエージェント、安全なコーディングを支援するセキュリティエージェント、一貫したテストパターンを守るテストエージェントなどとして再利用できます。

カスタムエージェントはプロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには少なくとも `name` と `description` を含む YAML frontmatter があり、続いてエージェントの動作、専門性、指示を記載します。

### カスタムエージェントと agent skill の違い

カスタムエージェントと [agent skill][agent-skills-concept] はどちらも主に Markdown ファイルで定義され、AI に作業方法を伝えます。分かりやすく言うと、**カスタムエージェントは作業者、skill はツール**です。カスタムエージェントには独自のコンテキストウィンドウがあり、作業中に skill や別のエージェントを調整できます。このラボのアクセシビリティエージェントはサイトをガイドラインに照らしてレビュー、更新し、必要に応じて PR ワークフローやテスト実行用の skill を使います。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。環境やシナリオに合わせてテストし、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを使えるようにしたいと考えています。現在のダークテーマはテキストと背景色のコントラストが不十分で読みにくいというフィードバックを受け、ユーザーが切り替えられるハイコントラストモードを求めています。カスタムエージェントを使って機能を実装します。

この演習では、次の内容を学びます。

- 既存のアクセシビリティ用カスタムエージェントを確認します。
- Copilot Chat でアクセシビリティエージェントを使い、ハイコントラストモードを実装します。

## アクセシビリティエージェントを確認する

アクセシビリティ用カスタムエージェントはすでに用意されています。

1. Codespace に戻り、アクセシビリティ作業用の `main` からブランチを作成します。Exercise 3 のフィルター PR とは分けて作業します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は、カスタムエージェントに必要です。

4. 続くセクションを確認します。アクセシブルなサイトのコード生成に関する責任、アクセシビリティのベストプラクティス、HTML/CSS/JavaScript の例、よくある問題が記載されています。

## Copilot Chat でカスタムエージェントを使う

VS Code の Copilot Chat では、`.github/agents` に定義したカスタムエージェントをエージェント選択欄から選べます。選択したエージェントの指示とツールに合わせてチャットが進みます。

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの指定は演習によって異なります。

1. Chat ビューのエージェント選択欄で **Agent** を選びます。
2. Chat ビュー下部のエージェント選択欄を開きます。既定では **default** が選択されています。
3. 一覧から **Accessibility agent** を選びます。
4. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調べ、変更を提案して適用します。変更はファイルパスと差分とともにチャットに表示されます。
6. **Files changed** の表示で、エージェントが変更したファイルを確認します。

> [!NOTE]
> Astro コンポーネント、CSS、関連テストなどのファイルを更新するため、数分かかる場合があります。作業中の内容はリポジトリに反映されます。

## まとめと次のステップ

カスタムエージェントを使うと、チームの専門知識や標準を再利用できる役割として定義し、特定の作業を導けます。次は、[エージェントの作業を監視して調整します][next-lesson]。進行中の同じセッションにライトモードを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
