# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
[search_materials]
  第1〜3回の本講義資料を検索し、関連ページの本文・タイトル・ページ番号を返す。
  queryに調べたい内容を指定する。
  引数: {"query": {"type": "string"}}

[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}

- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]：
  引数: {"url": {"description": "URL to fetch", "format": "uri", "minLength": 1, "title": "Url", "type": "string"}, "max_length": {"default": 5000, "description": "Maximum number of characters to return.", "maximum": 999999, "minimum": 1, "title": "Max Length", "type": "integer"}, "start_index": {"default": 0, "description": "On return output starting at this character index, useful if a previous fetch was truncated and more context is required.", "minimum": 0, "title": "Start Index", "type": "integer"}, "raw": {"default": false, "description": "Get the actual HTML content of the requested page, without simplification.", "title": "Raw", "type": "boolean"}, "timeout_ms": {"default": 30000, "description": "How long to wait, in milliseconds, to connect to the server and for each read of its response before giving up. Raise it for a slow server or a large download; lower it to fail fast.", "maximum": 600000, "minimum": 100, "title": "Timeout Ms", "type": "integer"}}

Shichiken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace "https://modelcontextprotocol.io/ の冒頭を日本語で3行に要約して"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/ "HTTP/1.1 307 Temporary Redirect"
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro.md "HTTP/1.1 200 OK"
ご提示いただいた Model Context Protocol (MCP) の公式サイトの冒頭部分を日本語で3行に要約しました。

- MCP（Model Context Protocol）は、AIアプリケーションと外部システム（データソースやツール）を接続するためのオープンソース標準規格です。
- 例えるなら「AIのためのUSB-Cポート」であり、標準化された方法でAIを様々な外部データやワークフローに連携させることができます。
- これにより、開発者は連携の手間を削減でき、AIエージェントやユーザーはより高度でパーソナライズされた機能を利用できるようになります。

--- trace ---
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
[tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
> ## Documentation Index
> Fetch the complete documentation index at: http…
[usage] 入力 2,230 tokens / 出力 145 tokens / モデル応答 2 回

- STEP 4 の [tool call]：
[aws_aws___retrieve_skill]
  Retrieve an AWS skill (workflows, references). Returns SKILL.md, or `file` if given.
  
  Call `search_documentation` FIRST and copy `skill_name` verbatim -- it is an opaque registry ID. Never guess or fabricate `skill_name` or `file`.
  引数: {"file": {"type": "string", "description": "Optional file path within the skill, copied as cited (e.g. `references/architecture.md`). Don't add or strip a `references/` prefix. Omit for SKILL.md."}, "skill_name": {"type": "string", "description": "Required. Exact `skill_name` from a search_documentation result, copied verbatim. Do not invent or modify."}}

@Shichiken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ @Shichiken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace "AWSのドキュメントを検索して、Amazon S3 のバージョニングを2行で説明して"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
Amazon S3のバージョニングとは、同一バケット内で同じオブジェクトの複数のバリエーションを保持し、誤った上書きや削除からデータを保護して復元できるようにする仕組みです。
[usage] 入力 16,137 tokens / 出力 153 tokens / モデル応答 4 回ング」は見つかりませんでした。…tle': 'Working with Amazon S3 Object Versions and the AWS SDK for .NET | AW…
bash: syntax error near unexpected token `('
bash: [server]: command not found
bash: [server]: command not found
bash: [server]: command not found
bash: [model]: command not found
bash: [tools]: command not found
bash: Amazon: command not found
bash: （※講座の用語集には「バージョニング」の登録はありませんでした）: command not found
bash: 関連する回：第1回: command not found
bash: ---: command not found
bash: syntax error near unexpected token `('
bash: AW…: command not found
bash: [tool: command not found
bash: syntax error near unexpected token `('
bash: [tool: command not found
bash: [usage]: command not found
@Shichiken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ 
@Shichiken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace "AWSのドキュメントを検索して、Amazon S3 のバージョニングを2行で説明して"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
Amazon S3のバージョニングは、同じバケット内でオブジェクトのすべてのバージョンの保存、取得、復元を行えるようにする機能です。
誤った上書きや削除からデータを保護するため、削除時には「削除マーカー」が追加され、過去のバージョンをいつでも復元できます。

--- trace ---
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
[tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning Amazon Simple Storage Service'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'Securing Access to AWS Using MFA – Part 3 | AWS Security Blog', 'con…
[usage] 入力 11,349 tokens / 出力 125 tokens / モデル応答 3 回


- 気づき・疑問：

今回の演習で理解しておくべき重要ポイントは以下のとおり。
- LLMはユーザーの質問に応じて、複数のMCPツールから適切なツールを自律的に選択している。
- LLMは検索キーワードを生成し、検索結果を受けて検索条件を変更できる。
- 実際のAWSドキュメント検索はLLMではなくMCPサーバーが実行している。
- ハーネスがツールの実行結果をLLMに渡し、LLMが次のアクションを判断する。
- ツール呼び出しの繰り返しによって、回答精度の向上が期待できる一方、トークン消費量やAPI費用が増加する。
- 検索結果の関連性、回答の正確性、処理コスト、再現性を総合的に評価する必要がある。



## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
(1)mcpserver.pyに以下の１行のコードを追加する
server.tool()(tools.get_lecture_summary)

(2)tool listの中に、glossary_get_lecture_summaryが追加されていることを確認する。
[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}

(3)”第２回で何を学びますか？”と質問する

- 結果：以下の回答を返却した

[tools] MCP サーバー（app/mcp_servers.json）
第2回では**「ファインチューニングとLoRA」**について学びます。

主な内容は以下の通りです：

1. **事前学習とファインチューニング**
   - 事前学習とファインチューニングの違い、およびそれぞれのメリット・デメリットや向いている場面・向かない場面を理解します。
2. **SFT（教師ありファインチューニング）**
   - 入力と望ましい出力のペアを用いて学習させる方法とそのデータの重要性を学びます。
3. **PEFTとLoRA**
   - 全パラメータを更新するのではなく、小さな低ランク行列を追加して効率的に学習・調整を行う「LoRA」の仕組みを学びます。
4. **QLoRAとの関係やハイパーパラメータ**
   - 重みを4bit量子化して学習するQLoRAや、ランク $r$・学習率・エポック数といったハイパーパラメータ、過学習への注意点について学びます。

**演習:** 
Google Colab上で小さなモデル（例: Qwen3.5-0.8B）を架空のFAQデータでLoRA学習させ、学習の前後で出力の形式（JSON形式の遵守率など）がどう変わるかを実際に体験します。

関連回：第2回

@Shichiken ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace \
"第2回では何を学びますか？ "
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では**「ファインチューニングとLoRA」**について学びます。

主な内容は以下の通りです：

1. **事前学習とファインチューニング**
   - 事前学習とファインチューニングの違い、およびそれぞれのメリット・デメリットや向いている場面・向かない場面を理解します。
2. **SFT（教師ありファインチューニング）**
   - 入力と望ましい出力のペアを用いて学習させる方法とそのデータの重要性を学びます。
3. **PEFTとLoRA**
   - 全パラメータを更新するのではなく、小さな低ランク行列を追加して効率的に学習・調整を行う「LoRA」の仕組みを学びます。
4. **QLoRAとの関係やハイパーパラメータ**
   - 重みを4bit量子化して学習するQLoRAや、ランク $r$・学習率・エポック数といったハイパーパラメータ、過学習への注意点について学びます。

**演習:** 
Google Colab上で小さなモデル（例: Qwen3.5-0.8B）を架空のFAQデータでLoRA学習させ、学習の前後で出力の形式（JSON形式の遵守率など）がどう変わるかを実際に体験します。

関連回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,944 tokens / 出力 293 tokens / モデル応答 2 回

- 気づき・疑問：
3種類のMCPサーバー（glossary、fetch、aws）を接続したAIエージェントに、第2回の講義内容について質問し、LLMのツール選択と回答生成の動作を確認した。
トレースから、LLMがglossary_get_lecture_summaryを自律的に選択し、質問文から講義番号を抽出して引数lecture=2を生成していることが確認できた。
MCPサーバーが取得した講義概要をLLMに返却し、LLMはその情報を整理して回答を生成した。
ツール呼び出し1回、モデル応答2回で処理が完了した。
MCPを利用することで、モデルの再学習を行わずに外部知識を活用できることや、用途に適した専用ツールの設計が処理効率の向上につながる可能性を理解した。

