---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定のやり方で進める必要があるタスクでは、その指針を Copilot が参照できるようにします。[指示ファイル][instruction-files]を使うと、どのようなコードを作るかだけでなく、コードの構成方法も伝えられます。フィルター機能を実装したので、Copilot が使った指示を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次の内容を学びます。

- リポジトリの指示とパス指定の指示ファイルから、エージェントに指針が伝わる方法を確認します。
- コーディング標準を守れるように指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインがあります。

- コメントには、コードを言い換えるのではなく、意図や自明でない判断を記載します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記載します。`db` 引数を注入する場合は、その内容も記載します。
- 再利用可能な Astro コンポーネントには `Props` の契約を記載し、関連コードが変わったらコメントも最新の状態にします。
- 既存のフォーマットと lint の指針を維持します。

指示ファイルを使い、これらのプラクティスに沿って Copilot が作業できるようにします。

## 指示ファイル

カスタム指示では、コーディングスタイルや要件などのコンテキストを Copilot に提供できます。好みの規約、ライブラリ、コメントの形式などを指定して、より適切な提案やコードを生成するよう導けます。リポジトリ全体、または特定のファイル種別に指示を設定できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一の指示ファイルです。多くのリクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けの指針を記載します。

> [!NOTE]
> ほかの形式の指示ファイルとそのサポート状況は、利用する環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポート状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示を確認する

スターター プロジェクトには、すぐに使える指示ファイルが含まれています。変更を加える前に、既存のファイルを確認して影響を把握しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング指針を確認します。この指示は、リポジトリ内で Copilot と行うすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro、Drizzle データ層、テストなどの指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が指示の適用先となる glob を指定していることを確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルや既存プロジェクトファイルへのリンクを確認します。こうしたリンクを使って、大きな指示を再利用できる小さなファイルに分け、Copilot に参照例を示せます。

## チームの指針に合わせて指示ファイルを更新する

既存のファイルは出発点として適切ですが、まだ改善できます。`copilot-instructions.md` に新しい TypeScript の TSDoc コメントを必須にするルールを追加します。

1. `.github/copilot-instructions.md` で **Code formatting guidance** セクションを探します。35 行目付近にあります。
2. 最後の項目として、次の Markdown を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新した指針を使う

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。更新した指示を適用し、機能のコンテキストを保つために、フィルター機能の会話を終了して再開します。

1. フィルター機能の会話が開いている場合は `/exit` で終了します。Copilot CLI は会話を自動で保存します。
2. リポジトリのルートで `game-filters-cli` ブランチから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルター機能の会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。

3. Copilot に更新した指針を適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントがコードを正確に説明していることを確かめます。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを取得する方法を確認し、フィルター機能に新しい標準を適用しました。このレッスンでは、次の内容を学びました。

- リポジトリの指示とパス指定の指示ファイルから、エージェントに指針が伝わる方法を確認しました。
- コーディング標準を守れるように指示ファイルを更新しました。
- 指示ファイルがコードに与える影響を確認しました。

次は、lint とテストを一貫して実行するため、再利用可能な [quality-checks スキルをカスタマイズして実行します][next-lesson]。

## リソース

- [Copilot CLI 用のカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート状況][custom-instructions-support]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
