---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善と機能追加を依頼しました。cloud agent は非同期かつ自律的に動作しますが、作業を監視することも重要です。

GitHub.com の[エージェントページ][agents-page]などを使うと、開いているプルリクエスト (PR) を持つすべてのエージェントタスクを確認できます。作業内容を調べたり、実行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次の内容を学びます。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションに機能追加を依頼します。

## シナリオ

ハイコントラストモードを作成するよう依頼した後、チームはライトモードも必要だと気づきました。同じスタイル変更と切り替え機能を作業中なので、エージェントにライトモードも追加するよう依頼します。

## Copilot cloud agent のタスクを確認する

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左ペインのタスク一覧を確認します。コードのドキュメント化、ゲーム変更用 API の作成、サイトのハイコントラストモードなどのタスクが表示されます。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。リポジトリのチェックアウト、環境の作成、MCP サーバーの設定、タスクの実行などが表示されます。

> [!NOTE]
> 表示される操作は、作業の状態や Copilot が選んだ方法によって異なります。

4. 右側の PR ペインで、PR と変更ファイルも確認します。

## cloud agent の作業に指示を追加する

1. ハイコントラストモードを作成しているセッションを選択します。セッション名は、Copilot が付けた名前や作業状態によって異なります。

   ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェントページで、作業中の cloud agent に指示を送るダイアログを表示した画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して送信します。
5. Copilot が指示を受け取り、作業に組み込むことを確認します。

## Copilot の作業を待つ

Copilot は現在のステップを終えた後、更新されたタスクに取り組みます。完了まで数分かかる場合があります。その間に、ここまでに学んだことを振り返ってください。

## まとめと次のステップ

Copilot agents ページを使って、cloud agent の作業を監視、誘導する方法を確認しました。進行中および完了したタスクを追跡し、作業内容をレビューして、実行中のタスクに新しい指示を追加できます。次は、[Copilot が作成したプルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
