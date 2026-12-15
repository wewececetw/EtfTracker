# EtfTracker Code Map

> 跟 `docs/handoff.md` 一起看。只記「現在有什麼、從哪讀起」。

## 分層

```
src/EtfTracker.Api/            Web 層：Controller、DI、Swagger、組裝
src/EtfTracker.Core/           領域層：實體＋商業邏輯（不參考 DB，純計算好測）
src/EtfTracker.Infrastructure/ 基礎層：EF Core、外部 API、Hangfire 排程
tests/EtfTracker.Tests/        xUnit；WebApplicationFactory 整合測試也放這
```

參考方向：Api → Core＋Infrastructure；Infrastructure → Core；Tests → Core＋Api。

## 現有檔案（Phase 1）

| 檔 | 幹嘛 |
|---|---|
| `src/EtfTracker.Api/Program.cs` | 組裝：Controllers＋Swagger＋`/health`；結尾 `public partial class Program` 給 `WebApplicationFactory` 用 |
| `src/EtfTracker.Api/appsettings.Development.json` | 連線字串模板（**沒有密碼**）；真密碼在 `dotnet user-secrets` |
| `docker-compose.yml` | MSSQL 2022；`${MSSQL_SA_PASSWORD:?}` 沒設就拒絕啟動；sqlcmd healthcheck |
| `.env.example` | 空鍵名；真 `.env` 已 gitignore |
| `global.json` | pin SDK 8.0.x |
| `tests/EtfTracker.Tests/HealthCheckTests.cs` | 整合測試：整個 app 開起來打 `/health` 斷言 200 |

## 讀碼順序建議

`Program.cs` → `docker-compose.yml` → `HealthCheckTests.cs` → 各 `.csproj` 看參考方向。
