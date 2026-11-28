# SampleApp — .NET Aspire 参考アプリ

.NET 10 / Aspire 17 を使い、MySQL・Valkey・ElasticMQ を Windows の WSL Containers（`wslc`）で起動して
読み書きする最小構成のサンプルです。

## 構成

| プロジェクト | 種類 | 役割 |
|---|---|---|
| `src/SampleApp.AppHost` | Aspire AppHost | 全コンテナ・アプリのオーケストレーション |
| `src/SampleApp.ServiceDefaults` | 共有ライブラリ | テレメトリ/ヘルスチェック/SQS クライアント設定 |
| `src/Web` | ASP.NET Core Minimal API | MySQL・Valkey・ElasticMQ すべてに読み書き |
| `src/Worker` | Worker Service | ElasticMQ のキューを定期ポーリングして取得・削除 |
| `tests/Web.Tests` | xUnit v3 | MySQL / Valkey / キュー送信の読み書きテスト |
| `tests/Worker.Tests` | xUnit v3 | キュー受信・削除のテスト |

## ミドルウェア（すべてコンテナ）

- **MySQL** — Todo の永続化（Pomelo EF Core）
- **Valkey** — Todo 一覧のキャッシュ（Redis 互換 / StackExchange.Redis）
- **ElasticMQ** — SQS 互換キュー（AWSSDK.SQS）。`9324`=API / `9325`=管理 UI

## データの流れ

```
POST /api/todos ──▶ MySQL 保存 ──▶ Valkey キャッシュ無効化 ──▶ ElasticMQ へイベント送信
GET  /api/todos ──▶ Valkey ヒット時はキャッシュ / ミス時は MySQL から読んでキャッシュ
Worker          ──▶ ElasticMQ を5秒間隔でポーリングし、受信したメッセージを削除
```

## 実行

Windows の PowerShell で実行します。.NET 10 SDK と WSL 3.0.3 以降が必要です。Docker Desktop は不要です。

```powershell
# 初回準備（WSL が古い場合）
wsl --update

# WSL Containers の起動確認
$env:Path = "$env:ProgramFiles\WSL;$env:Path"
wslc info

# Aspire ダッシュボード付きで全体を起動
dotnet run --project src/SampleApp.AppHost

# Ctrl+C でアプリを停止してから統合テストを実行
dotnet test SampleApp.slnx
```

起動中に別の PowerShell で `& "$env:ProgramFiles\WSL\wslc.exe" ps` を実行すると、3 つのコンテナを確認できます。
通常起動では MySQL のデータを WSL Containers の名前付きボリュームに保存します。統合テストでは一時ストレージを使います。

GitHub Actions の手動ワークフロー `Tests` は、Ubuntu ランナーの Docker Engine で同じ統合テストを実行します。

## 動作確認（起動後）

ダッシュボードに表示される `web` の URL に対して:

```bash
curl -X POST http://localhost:<port>/api/todos \
  -H 'Content-Type: application/json' -d '{"title":"buy milk"}'

curl http://localhost:<port>/api/todos   # source: mysql → 2回目は valkey
```

`worker` のログにキューから取得・削除したメッセージが出力されます。
