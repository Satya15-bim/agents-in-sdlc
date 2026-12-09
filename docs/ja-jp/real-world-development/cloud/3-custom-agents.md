---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや領域に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` に Markdown ファイルを置き、指示、ベストプラクティス、コーディングパターン、専門知識を定義します。チームの知識を、[WCAG][wcag] に準拠するアクセシビリティエージェント、安全なコーディングを支援するセキュリティエージェント、一貫したテストパターンを守るテストエージェントなどとして再利用できます。

カスタムエージェントはプロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門性、指示を記載する Markdown プロンプトが必要です。

### カスタムエージェントと agent skill の違い

カスタムエージェントと [agent skill][agent-skills-concept] はどちらも Markdown ファイルを使い、AI に作業方法を伝えます。分かりやすく言うと、**カスタムエージェントは作業者、skill はツール**です。カスタムエージェントには独自のコンテキストウィンドウがあり、作業中に skill や別のエージェントを調整できます。このラボのアクセシビリティエージェントはガイドラインに沿ってサイトをレビュー、更新し、必要に応じて PR ワークフローやテスト実行用の skill を使います。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。環境やシナリオに合わせてテストし、改善してください。

この演習では、カスタムエージェントの定義方法と、タスクの割り当て方を確認します。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを使えるようにしたいと考えています。現在のダークテーマはテキストと背景色のコントラストが不十分で読みにくいというフィードバックを受け、ユーザーが切り替えられるハイコントラストモードを求めています。アクセシビリティエージェントを使って機能を作成します。

## アクセシビリティエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに用意されています。

1. Codespace で `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は、カスタムエージェントに必要です。

3. 続くセクションを確認します。アクセシブルなサイトのコード生成に関する責任、アクセシビリティのベストプラクティス、HTML/CSS/JavaScript の例、よくある問題が記載されています。

## Issue を作成して割り当てる

1. github.com で自分のリポジトリを開きます。
2. **Issues**、**New issue**、**Blank issue** の順に選択します。
3. **Title** に `Add high contrast mode to website` と入力します。
4. **Description** に次を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. **Create** を選択し、右側の **Assign to Copilot** を選択します。
6. 一覧から **Accessibility agent** を選び、**Assign** を選択します。

   ![カスタムエージェントとして Accessibility を選ぶ画面](../../../_images/ex5-select-custom-agent.png)

Copilot はバックグラウンドで作業を始めます。

## まとめと次のステップ

特定のタスクや領域向けに、チームの専門知識と標準を再利用できるカスタムエージェントを確認しました。次は、[エージェントセッションを監視して調整します][next-lesson]。

## リソース

- [カスタムエージェントについて][custom-agents]
- [Organization でカスタムエージェントを使う準備][org-custom-agents]
- [Enterprise でカスタムエージェントを使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
