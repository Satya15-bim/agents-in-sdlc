---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI に Playwright MCP サーバーを設定し、ブラウザーからフィルター機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスを扱い、Copilot が利用できる自動化を追加する必要があります。MCP サーバーを使うと、Copilot CLI に組み込まれていないツールやサービスを利用できます。

このレッスンでは、次の内容を学びます。

- Model Context Protocol (MCP) と Copilot CLI での利用方法を確認します。
- Playwright MCP サーバーが未設定の場合は追加します。
- エージェントにブラウザーを操作させ、フィルター機能を確認します。

## シナリオ

ユニットテストやエンドツーエンドテストは重要ですが、UI の変更を検証するには、実際に UI を操作する必要があります。Copilot に利用者と同じように Web サイトを使わせ、変更が期待どおりに動作するか確認します。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部のツールやサービスと通信するための仕組みです。MCP を使うと、エージェントは最新の情報にアクセスし、操作を実行できます。

エージェントは MCP サーバーを通じてツールやリソースを利用します。MCP サーバーは AI エージェントと外部サービスをつなぎます。よく使われるサーバーには次のものがあります。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、Issue、プルリクエストを管理する API にアクセスします。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright によるブラウザー自動化を提供します。

ほかにも多くの MCP サーバーがあります。GitHub はエコシステムの発見や貢献に役立つ [MCP registry][mcp-registry] を公開しています。

> [!CAUTION]
> MCP サーバーは、ほかの依存関係と同様に扱います。使用前にソースコードを確認し、公開元を検証して、セキュリティへの影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用できない場合は、Copilot が利用者のように Web サイトを操作できるよう追加します。

> [!NOTE]
> Copilot CLI に Playwright MCP がすでに設定されている場合は、設定手順を省略して次のセクションに進みます。

1. Codespace に戻ります。
2. Copilot CLI で `/mcp add` を実行します。
3. 名前に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. サーバーの種類が **STDIO** であることを確認し、<kbd>Enter</kbd>、続いて <kbd>Tab</kbd> を押します。
5. **Command** に次を入力します。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) で MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを閉じます。

## Playwright で機能を確認する

Copilot は、Playwright MCP サーバーを使って機能を確認できます。次のプロンプトを送信します。

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

Copilot は通常、自分で MCP サーバーを見つけて使いますが、利用するサーバーを明示すると結果が安定し、必要なトークンも少なくなる場合があります。

1. Copilot がブラウザーで機能を確認する手順を表示する様子を見ます。
2. 結果を読み、期待どおりに動作するか確認します。

Copilot はアプリを起動し、Playwright で操作して、サーバーを停止した後に結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP サーバーを使い、実際のブラウザーで機能を確認しました。MCP の仕組みを学び、必要に応じてサーバーを設定し、エージェントにフィルター機能を確認させました。

次は、スキルとブラウザーツールをまとめる [QA カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
