---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用できるカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連のワークフローに取り組みました。このワークショップでは次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトとフィルター Issue を確認しました。
- 星評価を追加し、転送されたブラウザーで確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルター Issue から始め、Plan モードで方法を決め、Autopilot で実装し、Interactive モードでレビューしました。
- カスタム指示でエージェントを導き、既存の `quality-checks` スキルを更新してユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルターを確認しました。
- 要件、テストカバレッジ、スキルの結果、ブラウザーの証拠を評価する品質保証 (QA) カスタムエージェントを作成して選択しました。
- フィルター機能の変更全体をレビューし、Agent Merge を許可しました。
- コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュコマンドを確認しました。

## リリースした内容

ワークショップでは、更新済みの `main` からそれぞれ別のブランチを作成し、2 つの PR を作ります。

1. **星評価:** ゲームカードに既存の `starRating` と未評価状態を表示します。
2. **フィルターと品質ワークフロー:** フィルターを実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを追加します。

フィルターの計画から PR 作成までは同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの変更は 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を通じた Copilot のブラウザー操作でコードを確認しました。`quality-checks` スキルでユニットテスト、lint、型チェックを実行して結果をレポートし、QA エージェントで要件とテストカバレッジも確認しました。テストを追加する場合は実際の不足を補うべきです。QA の結果、新しいテストが不要と判断されることもあります。マージを許可する前に、コードと証拠を確認し、変更後は関係する証拠を更新してください。

## ベストプラクティス

Copilot に渡すコンテキストとツールが、作業結果を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。指示は標準を定め、スキルは繰り返し作業をまとめ、カスタムエージェントは専門の役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。実装前に方法を検討する場合は **Plan**、小さな変更を対話しながら進める場合は **Interactive**、範囲の明確なタスクを任せる場合は **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業にはより高性能なモデルを選べます。

インフラと同じように、コンテキストも重要です。何を作るか、なぜ必要か、どのように進めるかを明確に伝えると、出力が変わります。

## さらに確認する

コアワークフローを終えました。ほかにも Copilot CLI には次の機能があります。

- `/review` で code review agent に変更を分析させます。
- `/rubber-duck` で問題を説明し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送信します。

## 次のステップ

ツールのスキルを高めるには、使い続けることが一番です。本番コード、趣味のコード、作りたいと思いながら手を付けていなかったアプリなどで活用してください。学んだことをチームと共有し、ドキュメントも確認しましょう。

ターミナルから Tailspin Toys を拡張する場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境も確認する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
