# 第6回 解答

## 演習

- STEP 1 のツールの名前：search_materials、glossary_search_glossary
- STEP 2 の [tool call]：
  [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})

  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：
  設定ファイルにMCPサーバーを追加することで、エージェント本体を変更せずに利用できるツールが1個から2個、7個へと増えることを確認した。自分の環境でサーバーを起動する方法と、外部のサーバーにURLで接続する方法の違いも確認できた。

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  app/mcp_server.pyに `server.tool()(tools.get_lecture_summary)` を追加し、第2回の講義内容について質問した。
- 結果：
  glossary_get_lecture_summary が引数 lecture=2 で呼び出され、第2回の講義概要を取得できた。pytestでは21件すべてのテストが成功した。
- 気づき・疑問：
  MCPサーバー側でツールを公開するだけで、エージェント側のコードや設定を変更せずに新しいツールを利用できることが確認できた。
  ツールとエージェントを分離することで、機能の追加や保守、再利用がしやすくなると感じた。