# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
AIE2026の講座における「3レベル」とは、宿題の構成・難易度の段階を指します。

具体的には以下の3つのレベルに分かれており、ご自身の学習状況や目標に合わせて**どれか1つ**に取り組めば、その回の宿題完了となります。

1. **基礎**：講義内容の確認（知識の定着を図る問題など）
2. **実装**：実際に自分でコードを書く（手を動かして理解を深める課題など）
3. **発展**：さらに踏み込んだ調査や新しい試みを行う課題

なお、宿題は原則として採点は行われませんので、ご自身のペースに合わせて無理のないレベルを選んで取り組んでみてください。

関連する回：第1回

--- trace ---
[tool call]   glossary_search_glossary({'query': '3レベル'})
[tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
[usage] 入力 715 tokens / 出力 187 tokens / モデル応答 2 回

- STEP 3 の [tool call]：
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/ "HTTP/1.1 307 Temporary Redirect"
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro.md "HTTP/1.1 200 OK"
Model Context Protocol（MCP）は、AIアプリケーションと外部システム（データソースやツールなど）を接続するためのオープンソースの標準規格です。
AIにとっての「USB-Cポート」のような役割を果たし、多様なデータや機能へ標準的な方法でアクセスできるようにします。
これにより、開発者は効率的な統合が可能になり、AIアシスタントの能力やユーザー体験が大幅に向上します。

（関連する回：第N回 ※講座の用語集や該当回でMCPが扱われる場合）

--- trace ---
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
[tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
> ## Documentation Index
> Fetch the complete documentation index at: http…
[usage] 入力 2,232 tokens / 出力 132 tokens / モデル応答 2 回

- STEP 4 の [tool call]：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
Amazon S3のバージョニングとは、同一バケット内で同じオブジェクトの複数のバリアント（世代）を保持し、すべてのバージョンの保存、取得、復元を行えるようにする機能です。
これにより、ユーザーの誤操作やアプリケーションの障害によるデータの意図しない上書きや削除から簡単にリカバリできるようになります。

--- trace ---
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
[tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'What is Amazon S3?', 'context': '### S3 Versioning\n\nYou can use S3…
[usage] 入力 11,153 tokens / 出力 141 tokens / モデル応答 3 回

- 気づき・疑問：質問の文の長さが大して違わないにもかかわらず、入力トークン数がステップにより大きく違っている。
STEP2＜STEP3＜STEP4 となっている。なぜだろうか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：get_lecture_summary ツールをapp/mcp_server.pyに追加する
- 結果：講座の内容についての質問に対して、glossary_get_lecture_summaryが使用された。
- 気づき・疑問：質問に対して最適な書き足したツール（get_lecture_summary）がきちんと使用された。どのように変更を見ているのだろう。
