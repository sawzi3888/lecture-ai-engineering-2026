# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

- 取り組んだレベル：基礎

- やったこと：
  `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、既存の `get_lecture_summary` 関数をMCPツールとして公開した。`app/mcp_agent.py` と `app/mcp_servers.json` は変更していない。解答の記入前に `git status` を実行し、変更されたファイルが `app/mcp_server.py` だけであることを確認した。

- 結果：
  `uv run python -m app.mcp_agent --list-tools` を実行すると、`glossary_search_glossary` と `glossary_get_lecture_summary` の2個が表示された。追加したツールの引数 `lecture` は整数型として表示された。

  続いて、次のコマンドを実行した。

  ```bash
  uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
  ```

  使用モデルは `gemini-3.5-flash-lite` だった。traceには、次のツール呼び出しが表示された。

  ```text
  [tool call]   glossary_get_lecture_summary({'lecture': 2})
  ```

  ツールの返却内容には「第2回 ファインチューニングとLoRA」の要点が含まれていた。エージェントの回答では、事前学習とファインチューニング、SFT、PEFTとLoRA、過学習への注意、Colabでの演習が説明された。入力は1,274トークン、出力は230トークン、モデル応答は2回だった。

  最後に `uv run pytest -q` を実行し、`21 passed in 4.20s` と表示された。

- 気づき・疑問：
  サーバー側でツールを公開する1行を追加するだけで、エージェント側のコードや設定ファイルを変更せずに、追加したツールの発見と呼び出しを確認できた。ツール一覧には関数の説明文と引数の型も表示され、モデルが利用するツールの説明にdocstringと型ヒントが反映されることを確認した。MCPでは、サーバー側のツール公開とエージェント側のツール利用を分離できる点が重要だと感じた。
