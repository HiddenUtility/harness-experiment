# AIエージェント用 実装指示書: Golang PostgreSQLモック MCPサーバー

## 0. エージェントへの基本指示（厳守事項）
* **推測で実装しないこと:** 本指示書に記載されたディレクトリ構成、ファイル名、型定義、メソッド名を完全に遵守すること。
* **ステップバイステップ実行:** Step 1 から Step 6 まで順番に実行し、各ステップの「品質ガード（検証コマンド）」をパスしてから次のステップへ進むこと。
* **標準出力の保護:** MCPサーバーは `stdio` で通信するため、コード内に `fmt.Println` 等を絶対に含めないこと。ログ出力は必ず `os.Stderr` を使用すること。

---

## 1. プロジェクト概要・技術スタック
* **目的:** PostgreSQL操作を模倣し、固定のモックデータを返すMCP（Model Context Protocol）サーバーの実装。
* **言語:** Go (1.22以上)
* **必須ライブラリ:** `github.com/mark3labs/mcp-go`
* **将来移行用ライブラリ（本フェーズではインポート不要）:** `github.com/jackc/pgx/v5`

---

## 2. 実装ステップと品質ガード

### Step 1: プロジェクト初期化とディレクトリ作成
以下のコマンドを実行し、プロジェクトの骨格と依存パッケージを準備する。

```bash
mkdir -p cmd/server internal/domain internal/infrastructure/mock internal/handler
go mod init mcp-postgres-mock
go get github.com/mark3labs/mcp-go
```

* **品質ガード (Step 1):**
  * `go.mod` ファイルが生成され、`github.com/mark3labs/mcp-go` が記載されていること。
  * 4つのディレクトリ（`cmd/server`, `internal/domain`, `internal/infrastructure/mock`, `internal/handler`）が存在すること。

---

### Step 2: ドメイン層（インターフェース）の実装
将来的に実際のPostgreSQL（`pgx`）へ差し替えられるよう、データ構造とリポジトリインターフェースを定義する。

* **作成ファイル:** `internal/domain/repository.go`
* **実装内容:**
```go
package domain

import "context"

type TableInfo struct {
	TableName string `json:"table_name"`
	Comment   string `json:"comment"`
}

type ColumnInfo struct {
	ColumnName string `json:"column_name"`
	DataType   string `json:"data_type"`
	IsNullable bool   `json:"is_nullable"`
}

type QueryResult struct {
	Columns []string         `json:"columns"`
	Rows    []map[string]any `json:"rows"`
}

type PostgresRepository interface {
	ListTables(ctx context.Context, schema string) ([]TableInfo, error)
	DescribeTable(ctx context.Context, tableName string) ([]ColumnInfo, error)
	ExecuteQuery(ctx context.Context, query string) (*QueryResult, error)
}
```

* **品質ガード (Step 2):**
  * コマンド `go build ./internal/domain/...` がエラーなしで終了すること。

---

### Step 3: インフラ層（モック実装）の実装
`domain.PostgresRepository` を満たすモック構造体を実装する。

* **作成ファイル:** `internal/infrastructure/mock/postgres_mock.go`
* **実装要件:**
  1. `PostgresMock` 構造体とコンストラクタ `NewPostgresMock() domain.PostgresRepository` を定義する。
  2. `ListTables`: `schema` が空文字の場合は `"public"` とみなす。以下の3つの固定データを返す。
     * `users` (コメント: `ユーザーマスタ`)
     * `orders` (コメント: `注文履歴テーブル`)
     * `products` (コメント: `商品マスタ`)
  3. `DescribeTable`:
     * `tableName` が `"users"` の場合: `id` (integer, false), `name` (varchar(100), false), `email` (varchar(255), false) の3カラムを返す。
     * `tableName` が `"orders"` の場合: `id` (integer, false), `user_id` (integer, false), `total_amount` (integer, false) の3カラムを返す。
     * `tableName` が `"products"` の場合: `id` (integer, false), `title` (varchar(200), false), `price` (integer, false) の3カラムを返す。
     * 上記以外の `tableName` の場合: `fmt.Errorf("table not found: %s", tableName)` を返す。
  4. `ExecuteQuery`:
     * `strings.TrimSpace(query)` を大文字化し、`SELECT` で始まらない場合は `errors.New("only SELECT queries are allowed")` を返す。
     * `SELECT` で始まる場合は、クエリ内容に関わらず以下の固定 `QueryResult` を返す。
       * `Columns`: `[]string{"id", "name", "email"}`
       * `Rows`: `[{"id": 1, "name": "山田 太郎", "email": "taro@example.com"}, {"id": 2, "name": "佐藤 花子", "email": "hanako@example.com"}]`

* **品質ガード (Step 3):**
  * コマンド `go build ./internal/infrastructure/mock/...` がエラーなしで終了すること。

---

### Step 4: ハンドラー層（MCPツール定義・変換）の実装
MCPのリクエストを受け取り、リポジトリを呼び出して結果をJSON文字列として返すハンドラーを実装する。

* **作成ファイル:** `internal/handler/tool_handler.go`
* **実装要件:**
  1. `ToolHandler` 構造体（フィールドに `repo domain.PostgresRepository` を持つ）と `NewToolHandler(repo domain.PostgresRepository) *ToolHandler` を定義する。
  2. 以下の3つのMCPツールハンドラーメソッドを実装する（シグネチャは `func(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error)`）。
     * `HandleListTables`: 引数 `schema`（任意文字列）を取得し、`repo.ListTables` を呼ぶ。
     * `HandleDescribeTable`: 引数 `table_name`（必須文字列）を取得し、`repo.DescribeTable` を呼ぶ。
     * `HandleExecuteReadQuery`: 引数 `query`（必須文字列）を取得し、`repo.ExecuteQuery` を呼ぶ。
  3. **エラーハンドリング規約:**
     * 必須パラメータの欠如や `repo` からのエラー発生時は、Goの `error` を返すのではなく、`mcp.NewToolResultError(err.Error()), nil` を返すこと（MCPプロトコル上でツールエラーとして通知するため）。
     * 成功時は結果を `json.MarshalIndent(res, "", "  ")` でJSON文字列化し、`mcp.NewToolResultText(string(jsonBytes)), nil` を返すこと。

* **品質ガード (Step 4):**
  * コマンド `go build ./internal/handler/...` がエラーなしで終了すること。

---

### Step 5: エントリーポイント（サーバー起動）の実装
MCPサーバーを初期化し、3つのツールを登録して `stdio` で待ち受ける。

* **作成ファイル:** `cmd/server/main.go`
* **実装要件:**
  1. ログ出力先を標準エラー出力に設定する: `log.SetOutput(os.Stderr)`
  2. `server.NewMCPServer("postgres-mock-mcp", "1.0.0")` でサーバーインスタンスを作成する。
  3. `mock.NewPostgresMock()` と `handler.NewToolHandler(repo)` を初期化する。
  4. 以下の3つのツールを `s.AddTool(...)` で登録する。
     * ツール名: `list_tables` / パラメータ: `schema` (string, optional)
     * ツール名: `describe_table` / パラメータ: `table_name` (string, required)
     * ツール名: `execute_read_query` / パラメータ: `query` (string, required)
  5. `server.ServeStdio(s)` を実行し、エラーが発生した場合は `log.Fatalf("Server error: %v", err)` で終了する。

* **品質ガード (Step 5):**
  * コマンド `go build -o bin/mcp-server ./cmd/server` がエラーなしで終了し、バイナリが生成されること。

---

### Step 6: 動作確認テスト（JSON-RPC疎通テスト）
実際にバイナリへJSON-RPCリクエストを標準入力から送り、仕様通りのレスポンスが返るか検証する。

* **検証コマンド（ワンライナー実行）:**
  以下の初期化リクエストとツール一覧取得リクエストをパイプで流し込み、標準出力にJSONが返却されることを確認する。

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test-client","version":"1.0.0"}}}
{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | ./bin/mcp-server
```

* **品質ガード (Step 6):**
  * 標準出力に `list_tables`, `describe_table`, `execute_read_query` の3つのツール定義を含むJSON-RPCレスポンスが出力されること。
  * 標準出力にログやデバッグ文字列など、JSON以外のテキストが一切混入していないこと。

---

## 3. 最終完了条件 (Definition of Done)
エージェントは以下のすべての条件を満たした時点で作業完了を報告すること。

- [ ] 全ファイルが指定されたパスに作成されている。
- [ ] `go vet ./...` を実行し、警告・エラーが0件である。
- [ ] コード全体で `fmt.Print` 系関数が使用されていない（`grep -rn "fmt\.Print" .` の結果が空である）。
- [ ] `bin/mcp-server` がビルド可能であり、Step 6 のJSON-RPC疎通テストで正常なJSONレスポンスが返却される。
- [ ] `execute_read_query` に `"DELETE FROM users"` を渡した際、`isError: true` を含むツールエラーレスポンスが返却されることを確認済みである。