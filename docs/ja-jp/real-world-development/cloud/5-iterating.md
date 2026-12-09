---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot にドキュメントの追加、関連ゲーム機能の作成、ハイコントラストとライトモードによるアクセシビリティ改善を依頼しました。変更を確認し、必要に応じて Copilot にフィードバックを送ります。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って進めます。チームでのレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する Copilot の提案を確認しましょう。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期に、監視なしで作業するため、安全性を保つための制約があります。

- Copilot はリポジトリへの読み取りアクセスと、コードを作成するブランチへの書き込みアクセスだけを持ちます。
- cloud agent は GitHub Actions 内に一時的な専用環境を作成して実行されます。
- GitHub Actions ワークフローの実行には、人の承認が必要です。
- MCP サーバーを含む外部リソースへのアクセスは、既定で制限されています。

## 生成されたドキュメントをレビューする

最初に、コードにドキュメントを追加した Copilot のプルリクエスト (PR) を GitHub.com の標準的な PR 画面で確認します。

> [!NOTE]
> PR に、GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。外部リソースへのアクセスは既定で制限されているため、これは想定された動作です。必要であれば、[Copilot cloud agent のファイアウォール][agent-firewall]をカスタマイズまたは無効化できます。

1. github.com で自分のリポジトリを開きます。
2. **Pull Requests** を選択し、**Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が含まれます。完了するまで待ちます。数分かかることがあります。

3. **Files changed** タブを選択し、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

4. 追加された TSDoc の doc comment などを確認します。Exercise 2 で確認した指示ファイルによって、TypeScript の規約やコメントヘッダーも適用されているか見てください。
5. **Conversation** タブに戻り、ワークフローが承認待ちになっているか確認します。待機中の場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

6. PR のチェック欄でワークフローが実行され、単一 Astro アプリのプロジェクトチェックが成功することを確認します。

## GitHub Copilot に変更を依頼する

PR のコメントやコードへのインラインコメントで **@copilot** をメンションすると、Copilot に変更を依頼できます。たとえば、各コードファイルのヘッダー、TypeScript や Astro ファイルの TSDoc、アプリ構成を説明する README の追加を依頼できます。

1. PR にコメントを追加し、**@copilot** をメンションして、生成されたドキュメントへの変更を依頼します。
2. **View Session** を選択して Copilot の作業を確認します。Copilot は更新用の新しいセッションを開始します。
3. **Back to pull request** を選ぶと PR に戻れます。

   ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了したら、新しいコミットと変更されたファイルを確認します。
5. 満足できるまで反復します。完了したら PR をドラフトからレビュー可能な状態にし、main ブランチにマージします。

   ![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する PR をレビューします。

1. GitHub.com のリポジトリで **Pull Requests** を開きます。
2. **Show related games on the game details page** などのタイトルの PR を開き、**Files changed** タブを確認します。
3. 内容に問題がなければ **Conversation** タブに戻り、ワークフローが承認待ちになっているか確認します。待機中の場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

4. PR のチェック欄で、単一 Astro アプリのプロジェクトチェックが成功することを確認します。
5. **任意:** Copilot のブランチを Codespace にチェックアウトし、機能を手動でテストできます。`<branch-name>` を Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

関連ゲーム機能も、Copilot にコメントを送ることで反復して改善できます。たとえば、表示するゲーム数の調整、コメントヘッダーや TSDoc の追加を依頼できます。PR の **Conversation** タブにコメントを追加すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、カスタムアクセシビリティエージェントが実装した機能をレビューします。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 で追加依頼したライトモードの両方が含まれます。

1. リポジトリで **Pull Requests** を選び、**Add high contrast mode to website** などのタイトルの PR を開きます。
2. **Files changed** タブを選び、次の点を中心に実装をレビューします。
   - 表示モードを切り替える UI コンポーネント
   - ユーザー設定を保存する local storage
   - ハイコントラストモードとライトモードの CSS またはスタイル
   - ARIA ラベルやキーボード操作などのアクセシビリティ属性
   - モード切り替えを管理する JavaScript/TypeScript
3. **Conversation** タブに戻り、ワークフローが承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

4. PR のチェック欄でプロジェクトチェックが成功することを確認します。
5. **任意:** Copilot が作成したブランチを Codespace にチェックアウトして手動でテストします。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   アプリを起動し、ハイコントラストとライトモードを切り替えます。ページを再読み込みしても設定が保持されることを確認してください。

カスタムアクセシビリティエージェントが、アクセシビリティのベストプラクティスに沿って Copilot の実装を導きました。懸念や改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 作業を委任し続ける

cloud agent には、実際のバックログ項目を割り当て、その間に別の作業を進める方法が適しています。練習として Issue を作成し、Copilot に割り当ててみましょう。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。このレッスンでは、次の内容を学びました。

- リポジトリのカスタム指示を確認し、cloud agent の作業への影響を確認しました。
- Issue を Copilot cloud agent に割り当て、環境の設定、計画、非同期の実行を確認しました。
- アクセシビリティ用カスタムエージェントを作成して使い、ハイコントラストとライトモードを追加しました。
- Copilot agents ページからセッションを監視し、作業中に指示を追加しました。
- Copilot の PR をレビューして反復し、**@copilot** で変更を依頼して、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。別の環境でも学ぶ場合は、次のハーネスを確認してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat のエージェントモードと MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、agent skill、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルから変更をリリースします。

自分のリポジトリで、次の作業も試してみてください。

- リファクタリングやテストカバレッジの Issue を cloud agent に割り当てます。
- 別の分野のカスタムエージェントを作成します。
- 異なる技術スタック用に `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
