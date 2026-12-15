# EtfTracker

ETF 投資組合與定期定額追蹤系統 — 作品集專案。
只用公開股價計算個人帳務，不處理真實金流、不串接金流商。

## 技術棧

- .NET 8 / ASP.NET Core Web API
- EF Core + MSSQL（Docker 跑）
- xUnit 單元測試
- Hangfire（背景排程，工作紀錄持久化在 MSSQL、內建重試與監控面板）
- ClosedXML（Excel 匯出）
- Docker Compose、GitHub Actions

## 方案結構

```
src/EtfTracker.Api            Controller、DTO、驗證、Swagger
src/EtfTracker.Core           實體與商業邏輯（不依賴資料庫，方便測試）
src/EtfTracker.Infrastructure EF Core、外部 API 呼叫、排程
tests/EtfTracker.Tests        xUnit 測試
```

## 本機啟動

### 前置需求

- .NET SDK 8（`brew install --cask dotnet-sdk@8`）
- Docker Desktop

### 步驟

1. 啟動 MSSQL

   ```bash
   cp .env.example .env        # 填入一個本機用密碼
   docker compose up -d
   ```

2. 設定 API 連線字串（密碼不進 git，走 user-secrets）

   ```bash
   cd src/EtfTracker.Api
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" \
     "Server=localhost,1433;Database=EtfTracker;User Id=sa;Password=<你的密碼>;TrustServerCertificate=True"
   ```

3. 啟動 API

   ```bash
   dotnet run
   # Swagger: http://localhost:5262/swagger
   # 健康檢查: http://localhost:5262/health
   ```

4. 跑測試

   ```bash
   dotnet test
   ```

## 開發進度

分階段開發，每階段一個 PR。目前：第 1 階段（專案骨架）。
