# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：MCP サーバー（app/mcp_servers.json）
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- STEP 4 の [tool call] aws_aws___search_documentation({'search_phrase': '"Using versioning" Amazon S3 S3 バージョニング', 'topics': ['general']})

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
　　　　１）app/mcp_server.pyｗにコードを書き加えて、変化を確認。
　　　　２）質問"第2回では何を学びますか？ "を行ってみる。
　　　　３）テストが全部通るか確認。

- 結果：１）モデルに見えているツールが 8 個になった。
　　　　２）以下を確認
　　　　　　[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
　　　　　　[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
　　　　　　[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
　　　　　　[model] gemini-3.5-flash-lite
　　　　　　[tools] MCP サーバー（app/mcp_servers.json）
　　　　３）テストがすべて通ることを確認

- 気づき・疑問：ツールがサーバー名付きで公開され、説明文や引数がモデルに渡ることが分かった
