# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：
- MCP サーバーに公開したツールと、その説明文：
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：

## 宿題

## 宿題

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  サーバー側の `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行追記して保存し、エージェント側（`app/mcp_agent.py`、`app/mcp_servers.json`）を変更せずにツール一覧（`--list-tools`）、`--trace` 付き質問実行、および `uv run pytest -q` を再実行して確認した[cite: 818, 840]。
- 結果：
  - 再実行でも `uv run python -m app.mcp_agent --list-tools` および `--trace "第2回では何を学びますか?"` は `No module named app.mcp_agent` となり実行できなかった[cite: 818, 840]。
  - 一方で、`uv run pytest -q` は `15 passed in 4.28s` となり、既存のテストスイートはすべて通過した。
- 気づき・疑問：
  `lec06` ブランチで `git merge main` を行っても `app.mcp_agent` が見つからない状態が継続しており、ブランチ元の `main` 側にも第6回の更新が反映されていない可能性がある[cite: 840]。MCPサーバー側でツールを公開し、エージェント側のコードを変更せずに拡張する設計自体は明確であるため、講座リポジトリの更新を取り込んだうえで `--list-tools` や `--trace` の挙動もあわせて確認したい[cite: 818]。