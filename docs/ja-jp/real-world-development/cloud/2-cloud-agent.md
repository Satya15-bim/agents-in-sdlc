---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織では、未解決のセキュリティ問題、更新が必要なレガシーコード、後回しになった機能要望など、技術的負債に直面しています。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に行います。作業が終わると、人がレビューできるドラフトのプルリクエスト (PR) を作成します。時間のかかる作業を任せることで、開発者はより大きな課題に集中できます。

このレッスンでは、次の内容を学びます。

- コード生成環境をカスタマイズします。
- 操作を安全に行う方法を確認します。
- Issue の範囲を明確に定める重要性を学びます。
- Issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には対応したい技術的負債があります。まず、アプリケーションのすべてのエクスポート関数に TSDoc の doc comment を追加します。また、ゲーム詳細ページに同じカテゴリーの関連ゲームを表示して、ゲームを見つけやすくします。デザインチームは UX の受け入れテストに使える簡易実装を求めていますが、優先度の高い Issue がほかにあります。どちらも、Copilot cloud agent に非同期で任せられる作業です。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人の開発者のようにバックグラウンドで作業できます。たとえば [GitHub Issue を Copilot に割り当てる][assign-issue]と、Copilot は進捗を追跡するドラフト PR を作成し、環境を準備してタスクに取り組みます。作業中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、PR で通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に任せても、考える作業が不要になるわけではありません。単純に見える操作にも複雑さがあります。[cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を明確にし、AI ペアプログラマーのように段階的に進めてください。生成 AI を使っても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

以前の演習ではカスタム指示とその働きを確認しました。まだ確認していない場合は、Copilot cloud agent に作業を割り当てる前に、次のファイルを読み取り専用で確認してください。

- `.github/copilot-instructions.md` — **Code standards** と TypeScript の規約、TSDoc の要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` が `**/*.test.ts` に指示を適用することを確認します。

次のセクションで `Code lacks documentation` Issue を割り当てると、これらの指示に基づく TSDoc、TypeScript の規約、コメントヘッダーを PR で確認できます。

## Copilot cloud agent の開発環境を設定する

cloud agent は GitHub Actions を使って作業環境を準備します。`.github/workflows/copilot-setup-steps.yml` のセットアップワークフローで、必要な開発ツールや依存関係をインストールできます。このラボでは、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、単一 Astro アプリ用に移行およびシードされた SQLite データベースを使えるよう、あらかじめ設定しています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # この手順に必要な最小限の権限を設定します。Copilot の操作には専用トークンが使われます。
    permissions:
      # セットアップ手順でリポジトリをクローンする場合（依存関係のインストールなど）は `contents: read` が必要です。クローンしない場合は、手順の完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ — Node.js（アプリ全体は Astro と Drizzle/libSQL）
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

      # ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

このファイルには、Copilot が PR 作業を始める前に実行する `copilot-setup-steps` ジョブが 1 つあります。`workflow_dispatch` を使うと、リポジトリの **Actions** タブから手動で実行して動作を確認できます。

## ドキュメントを追加する

ドキュメントの不足は、保守や新しい開発者の参加を難しくする技術的負債です。Copilot cloud agent にドキュメント作成を依頼できます。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブ、**New issue**、**Blank issue** の順に選択します。
3. **Title** に `Code lacks documentation` と入力します。
4. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. **Create** を選択し、右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

   ![Copilot を Issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

6. **Assign** を選択します。

   ![Copilot の割り当て内容を表示する画面](../../../_images/ex4-assign-copilot-details.png)

7. **Pull Requests** タブを選び、`[WIP]: Code lacks documentation` のようなタイトルの PR を開きます。表示されない場合は少し待ってからページを更新します。
8. 数分後に Copilot が作成したタスクリストを確認します。環境の作成、プロジェクトの分析、計画の決定に時間がかかる場合があります。
9. PR のタイムラインで Copilot が作業を開始したことを確認し、**View session** を選択します。

   ![Copilot のセッションを表示する画面](../../../_images/ex4-view-session.png)

10. ライブセッションをスクロールし、Copilot がコードを調査して状態を把握し、計画を考え、コードを作成する様子を確認します。表示を更新しないと最新の状態が見えない場合があります。

非同期で作業を任せられることを利用し、次の作業を割り当てている間に別のことへ取り組めます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

関連ゲーム機能も cloud agent に割り当てます。

1. github.com でリポジトリを開き、**Issues**、**New issue**、**Blank issue** の順に選択します。
2. **Title** に `Show related games on the game details page` と入力します。
3. **Description** に次を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. **Create** を選択し、右側の **Assign to Copilot** から **Assign** を選択します。

   ![Copilot を Issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

   ![Issue への Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

Issue の最初のコメントに 👀 が表示されたら、Copilot が作業を開始しています。cloud agent は人のソフトウェアエンジニアのように作業するため、完了後にレビューできます。次はカスタムエージェントを作成して使います。

## まとめと次のステップ

cloud agent に Issue を割り当て、非同期で技術的負債に対応したり機能を実装したりする方法を確認しました。cloud agent は [MCP サーバー][cloud-agent-mcp]も使用できます。次は、[カスタムエージェントを作成して使います][next-lesson]。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
