---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト、モデル、セッション共有、cloud agent への任意の委任に使うコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI には多くのスラッシュコマンドがあります。これらのコマンドで高度な機能や追加設定を利用できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。ここでは、ほかの便利なコマンドを確認します。

このレッスンでは、次の内容を学びます。

- `/context` と `/compact` で会話コンテキストを確認、整理します。
- `/model` で利用可能なモデルを確認します。
- `/share` でセッションをエクスポート、共有する方法を確認します。
- 並列作業、worktree、cloud agent への委任に使う任意のコマンドを確認します。

## シナリオ

CLI の主要なワークフローが完了しました。コンテキストの管理、モデルの切り替え、セッションの共有、[Copilot cloud agent][about-cloud-agent] への任意の委任などの機能を確認します。

## Copilot CLI のコンテキストを確認する

大きなタスクや複雑なタスクでは、モデルのコンテキストウィンドウが上限に近づく場合があります。Copilot CLI は必要に応じて会話を自動的に圧縮します。スラッシュコマンドで状態を確認したり、手動で圧縮したりできます。

1. Codespace のリポジトリルートで Copilot CLI を起動します。
2. 次のコマンドを入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き容量の内訳を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を実行し、表示を比較します。会話が短い場合、大きな違いはないことがあります。

> [!NOTE]
> Copilot CLI はコンテキストウィンドウが埋まると自動的に圧縮します。タイミングを指定したい場合は `/compact` を使います。関係のないタスクに切り替えて新しい会話を始める場合は `/clear` または `/new` を使います。

## モデルを選ぶ

モデルごとに得意分野が異なります。Copilot CLI で利用可能なモデルを確認して選びます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを維持するか、別のモデルを選ぶか、<kbd>Esc</kbd> で閉じます。

## セッションを共有する

`/share` を使うと、セッションを Markdown または HTML ファイルにエクスポートしたり、共有可能なリンクを作成したり、GitHub gist として公開したりできます。

1. `/help` を入力し、インストール済みのバージョンで利用できる `/share` オプションを確認します。
2. 共有する場合は、たとえばローカル Markdown ファイルに出力する `/share file` など、目的に合う方法を選びます。
3. エクスポートした内容を誰かに送ったり公開したりする前にレビューします。プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の情報は公開しないでください。

## 任意: 並列化または委任する

中心となるワークショップはここで完了です。大きなタスクには、次のコマンドも利用できます。

- `/fleet` は独立したサブタスクをサブエージェントに割り当て、並行して実行します。
- `/worktree` は別のタスク用に分離された Git worktree を作成します。
- `/delegate` は Copilot cloud agent に作業を送り、非同期で実行します。PR を作成する場合もあります。

これらのコマンドは追加の worktree やリモート作業を作成することがあるため、任意の手順です。試すときは、新しく範囲を明確にしたタスクを始め、通常の手順で結果をレビューしてください。非同期作業を詳しく学ぶ場合は、[cloud agent ワークショップ][cloud-workshop]に進みます。

## まとめと次のステップ

スラッシュコマンドで Copilot CLI を設定し、セッションを共有し、内部状態を確認する方法を学びました。`/context` と `/compact` でコンテキストを確認、整理し、`/model` でモデルを確認し、`/share` でセッションをエクスポートまたは共有しました。また、並列作業、worktree、cloud agent への委任も確認しました。

次は、[学んだことを振り返ります][next-lesson]。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
