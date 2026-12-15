# EtfTracker 學習交接

> 跨對話共用狀態。**新對話開場必讀本檔**，並讀 [`docs/code-map.md`](code-map.md)。

## 更新時間

2026-12-15（Phase 1 骨架驗證完，staged 待 commit）

## 學生／節奏

- 背景：Laravel／PHP；C# 課＋**mini-admin-lab 完成**（Controller、EF、Repository、JWT、`WebApplicationFactory`、Angular＋TDD）；**人資系統（tw-hr-system）**做過分層、DI extension、Minimal API、EF Repository。對照 base：`~/Projects/mini-admin-lab`、`~/人資系統`。
- 本作相對前作：方案用傳統 `.sln`＋三層 src/tests；掛 **Hangfire**（新東西，job 存 MSSQL、內建重試、Dashboard）；批次冪等、SaveChanges 稽核攔截是第一次做。
- 節奏：一次一小步；每階段先列計畫＋測試契約 → 人說 OK 再寫；Core 商業邏輯 TDD。
- **熟的也要檢核**：標「熟／對 lab／人資」仍用 1～2 短問確認。
- 分支規則：功能在 `feature/*`（短名）；每階段一 PR；commit／push／merge 由人做或點名才做。
- 目前分支：`feature/skeleton`（Phase 1 已 stage 未 commit）。
- remote：尚未建 GitHub repo（public／private 未定）。

## 進度

- [x] Phase 1 專案骨架（本機驗證過：build 0 warn、test 1/1、MSSQL healthy、/health＋Swagger 200；待 commit）
- [ ] Phase 2 資料模型（Etf／Transaction／Holding、migration、索引外鍵）
- [ ] Phase 3–14 見 README 課綱

## 下次建議順序

1. 人 commit Phase 1（訊息已給）→ 決定 GitHub remote public/private → push → 開 PR。
2. 人審 PR 過後：列 Phase 2 計畫（實體欄位、關聯、索引、第一個 migration）給人確認。
3. Phase 2 注意：金額欄位一律 `decimal(18,2)` 規格先跟人對齊；`dotnet-ef` 本機是 10.0.5，跟 EF Core 8 的相容性到時驗證。

## 驗證指令

```bash
dotnet build            # 需 .NET 8 SDK（global.json pin 8.0.x）
dotnet test             # 全綠才算過
docker compose up -d    # 需先建 .env（MSSQL_SA_PASSWORD）
```

## 學生卡過、需鞏固

- （待記）`WebApplicationFactory` 為何要 `public partial class Program`
- （待記）docker-compose `$$` 跳脫、`global.json` rollForward

## 開場句（給下一個 agent）

你是資深後端導師。先讀本檔與 `docs/code-map.md`；講解優先對照 mini-admin-lab 與人資系統。Phase 1 骨架已驗證、staged 未 commit；先確認人有沒有 commit＋開 remote，再列 Phase 2 計畫等 OK。用繁中、精簡。
