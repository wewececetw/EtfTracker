# EtfTracker

ETF 投資組合與定期定額追蹤系統 — 作品集專案。
只用公開股價計算個人帳務，不處理真實金流、不串接金流商。

## 免責聲明

本專案為**學習／面試用 side project**，非正式商用系統，也**非投資建議**。

- 股價取自公開資料；手續費、證交稅等計算僅供示範，實務以券商與主管機關公告為準。
- 請勿放入真實帳戶資料、個資或正式環境連線資訊。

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

## 課綱（14 階段，一階段一 PR）

- [x] Phase 1 專案骨架（分層、docker-compose MSSQL、/health）
- [ ] Phase 2 資料模型（Etf／Transaction／Holding、migration、索引外鍵）
- [ ] Phase 3 交易紀錄 API（CRUD、篩選分頁、驗證、統一錯誤格式）
- [ ] Phase 4 手續費與證交稅（decimal、最低 20、賣出 0.1%）
- [ ] Phase 5 持股成本與損益（平均成本、已實現／未實現）
- [ ] Phase 6 每日收盤價批次（Hangfire、非交易日跳過、冪等）
- [ ] Phase 7 失敗重試與執行紀錄（BatchRun、Admin API）
- [ ] Phase 8 登入與角色（JWT、User／Admin、資料範圍隔離）
- [ ] Phase 9 稽核紀錄（SaveChanges 攔截、只增不改不刪）
- [ ] Phase 10 定期定額（扣款日、零股、非交易日順延）
- [ ] Phase 11 配息（除息、再投入、損益納入）
- [ ] Phase 12 Excel 報表（ClosedXML）
- [ ] Phase 13 Docker 與 CI（compose 一鍵、GitHub Actions）
- [ ] Phase 14 文件（架構圖、設計決策）

學習進度交接：`docs/handoff.md`；檔案導覽：`docs/code-map.md`。
