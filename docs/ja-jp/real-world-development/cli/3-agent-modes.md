---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "Plan で実装方針を決め、Autopilot で Issue に基づくフィルター機能を実装し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

最初に小さな機能を追加しました。より大きな変更には、さらにしっかりしたプロセスが必要です。GitHub Copilot CLI は既存の開発フローに沿って作業できます。このレッスンから、Issue を起点に機能を作成し、コードの妥当性と機能の動作を確認し、最後にプロジェクトにマージする、一般的なエージェント主導の開発プロセスを始めます。

> [!NOTE]
> 機能開発を続ける間は、同じ会話とブランチを使います。通常はファイル種別ごとにブランチや PR を分けますが、このワークショップでは中核となる概念に集中するため手順を簡略化します。

このレッスンでは、次の内容を学びます。

- GitHub Issue から Copilot の会話を始めます。
- Plan モードで要件を決めます。
- Autopilot モードで機能を実装します。
- コードをレビューします。
- Codespaces で転送されたブラウザーから機能を手動で検証します。

この後、リポジトリの指示を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP による検証を追加して QA エージェントを作成し、機能 PR を開きます。

## シナリオ

Tailspin Toys のカタログが増え、訪問者がカテゴリーと出版社でゲームを絞り込めるようにしたいと考えています。バックログの Issue には機能が説明されていますが、カテゴリーの組み合わせなど、実装前に決めておくべき点があります。Plan モードで決定し、Autopilot に範囲を明確にした実装を依頼します。

## 背景

AI コーディングエージェントを開発フローに導入しても、基本は変わりません。一般的な流れは次のとおりです。

1. 必要な作業を説明する Issue を選びます。
2. 実装計画を作成します。
3. コードを作成してレビューします。
4. テストを実行して妥当性を確認します。
5. 新しい機能を手動で検証します。
6. プルリクエスト (PR) を作成します。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージします。

> [!NOTE]
> 詳細な手順はチームや組織によって異なりますが、上記の流れを基にしたものが一般的です。

標準的な手順を守ることで、AI が生成したコードが要件を満たし、手作業で書いたコードと同じレビューを受けるようにできます。

## 会話モード

**会話モード**は、エージェントにどの程度の自律性を与えるかを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> でモードを切り替えます。

- **Interactive**: エージェントが変更を提案し、次に進む前にユーザーの入力を待ちます。
- **Plan**: エージェントが計画を作成します。プロジェクトファイルの編集はできません。
- **Autopilot**: エージェントがコードを書き、テストを実行して、タスクが完了するまで自律的に修正します。

最初に Plan モードで計画を確認し、その後 Autopilot で実装します。

## Issue から始める

フィルター機能に取り組む前に、Codespace とリポジトリの準備を確認します。

1. Codespace に戻ります。停止中の場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新してフィルター作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** という Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7` などが表示されます。`#` を使うと GitHub の Issue や PR をコンテキストに追加できます。

## フィルター機能を計画する

計画を立てると、Copilot に作業を任せる前に実装方法や要件を決められます。複雑なタスクでは、計画に時間をかけるとよいでしょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> で Plan モードに切り替え、プロンプトの下に **Plan** と表示されていることを確認します。
2. Issue の参照の後に次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調べて、実装方法を決めます。

3. フィルターの動作について質問された場合は、希望する要件に基づいて回答します。
4. 計画ができたら <kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して展開します。
5. 計画を読み、内容が決定事項と異なる場合は修正を依頼します。

## Autopilot を承認する

計画をレビューしたら、Autopilot で実装します。

1. **Accept plan and build on autopilot (recommended)** または同様の選択肢を選びます。
2. プロンプトの下に **Autopilot** と表示されていることを確認します。
3. Copilot が計画に沿ってコードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認するとすぐに実装が始まる場合があります。必ず先に計画をレビューしてください。依存関係が見つからない場合やポートが競合する場合は、チェック完了と判断する前に問題を解決します。

## 実装をレビューして検証する

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> で Interactive モードに切り替えます。モード表示が **Plan** や **Autopilot** ではないことを確認します。
2. `/diff` を入力し、フィルター機能とテストを確認します。
3. 実装を Issue と計画の決定事項に照らし合わせます。
4. <kbd>Esc</kbd> で差分表示を閉じます。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に修正を依頼します。

## 新しい機能を試す

Codespaces の転送ポートでサイトを開きます。

1. Copilot に次のプロンプトを送り、アプリを起動します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces でポート `4321` が利用可能になったら **Open in Browser** を選びます。
3. 計画で決めたカテゴリー、出版社、組み合わせのフィルターを試します。
4. リセットと結果が空の場合の動作が、Issue と決定事項に沿っていることを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## まとめと次のステップ

会話モードを切り替えて機能を作成、レビューしました。このレッスンでは、Issue から会話を始め、Plan モードで要件を決め、Autopilot で実装し、コードをレビューしてブラウザーで検証しました。

次は、[カスタム指示を使って][next-lesson]コードが規約に従うようにします。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
