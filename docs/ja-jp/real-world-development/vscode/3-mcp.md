---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を作成しました。プルリクエストを開く前に、ブラウザーで動作を確認します。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot にブラウザーで機能をテストしてもらい、ブランチを公開して PR を作成します。

この演習では、次の内容を学びます。

- Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する方法を確認します。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能をテストさせます。
- ブランチを公開してフィルター機能のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外部にあるツールへ接続すると、さらに多くの作業を行えます。Model Context Protocol (MCP) は、エージェントが外部のツールやサービスと通信するための標準です。

![エージェントモードとコンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとの関係を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部のツールやサービスとリアルタイムに通信できます。最新情報（resources）にアクセスしたり、ユーザーに代わって操作（tools）を実行したりできます。

MCP サーバーは、AI エージェントと外部サービスとの間をつなぎます。各サーバーは、エージェントが利用できるツールとリソースを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)** は、GitHub リポジトリ、Issue、プルリクエストを管理する API を提供します。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)** は、Playwright によるブラウザー自動化を提供します。

GitHub は MCP エコシステムの発見や貢献に役立つ [MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> MCP サーバーは、ほかの依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できるサーバーだけを使い、機密リソースや操作へのアクセスを許可する際は慎重に判断してください。

## MCP の構成を確認する

`.vscode/mcp.json` は、VS Code ワークスペースで使う MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに次の `github` サーバーが設定されていることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この設定はプロジェクトテンプレートに含まれています。リモート GitHub MCP サーバーを使うため、ローカルにインストールする必要はありません。VS Code が HTTP 経由で接続し、最初のツール利用時に GitHub 認証を求めます。

## Playwright MCP サーバーを追加する

[Playwright MCP サーバー][playwright-mcp-server]を追加すると、Copilot が操作できるブラウザーを使って機能をテストできます。

1. `.vscode/mcp.json` で `github` と並べて `playwright` を追加し、次のようにします。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

`github` はリモートサーバーですが、`playwright` はローカルサーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は、画面を表示せずにブラウザーを動かします。デスクトップ環境がない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys はエンドツーエンドテストで Playwright をすでに使っているため、必要なブラウザーはインストール済みの場合がほとんどです。ブラウザーが見つからない場合は `npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP サーバーを起動します。最初にツールを使うとき、サーバーを起動して設定を信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` の上に表示される **Start** を選択し、サーバーを起動します。
2. サーバーを信頼するか確認されたら、設定を確認して信頼します。

手動で起動する手順は省略できます。その場合、次の手順で Copilot がツールを使うときに VS Code が起動を促します。

## フィルター機能をテストする

Playwright MCP サーバーを使うと、Copilot は実際のブラウザーでページを開き、移動して、フィルターを適用し、結果を確認できます。Playwright MCP はスクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使います。ボタン、リンク、リスト項目などの構造化されたラベル付き要素を扱うため、機能テストはアクセシビリティの簡易チェックにもなります。

サーバーを接続してアプリを起動したら、次のプロンプトを Copilot に送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot はブラウザーで各手順を実行し、結果を報告します。Issue の受け入れ条件と照らし合わせ、問題があれば質問したり、PR を開く前にコードの修正を依頼したりします。

> [!NOTE]
> このテストには `http://localhost:4321` で動作するアプリが必要です。開発サーバーを停止した場合は、プロンプトを送る前に再起動します。Playwright MCP サーバーの初回使用時にブラウザーのダウンロードが必要になる場合があります。ブラウザーが見つからない場合は `npx playwright install chromium` を実行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したら、チームがレビューできるよう `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルで Copilot の変更を確認します。
2. **+** アイコンを選んで変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![変更されたファイルを表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選んでブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub CLI から PR を作成できますが、ここでは GitHub ツールを使える Copilot に依頼します。

1. Copilot Chat を開き、**New Chat** を選択します。
2. エージェント選択欄で **Agent** が選ばれていることを確認します。
3. 次のプロンプトを送信します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択して操作を許可します。GitHub ツールを初めて使うときは、GitHub 認証が求められることがあります。
5. Copilot が Issue を検索し、PR を作成したことを確認します。
6. Copilot が表示したリンクから PR を開いてレビューします。まだマージしないでください。

## まとめと次のステップ

MCP の概要と、Playwright MCP サーバーでブラウザーから機能をテストする方法を確認しました。ブランチを公開してフィルター機能の PR も作成しました。次は、[カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
