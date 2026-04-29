# 14 天前置作戰計畫 — 5/13 開課前

> 起算日：2026-04-29（週三）
> 課程開始：2026-05-13（週三）
> 區間：14 天（含週末）
>
> **目的**：5/13 進巨匠課堂時，你已經吃掉前 3-4 週課綱，在課堂是複習狀態，下課全力推 CEX 主線。
>
> **架構修訂（2026-04-29）**：原版本依賴 OpenClaw 學蝦 Agent + Telegram + cron + Gemini API + HTML dashboard。Pizza 決定簡化成 **Notion + GitHub + Claude Code 三件套**，每天手動打開 Claude Code 與 Notion DB 對話。下文 study-shrimp / 學蝦 / Telegram / cron / dashboard 等引用，請以「Claude Code 互動 + Notion 紀錄」取代。

---

## 核心策略

### 為什麼可以「超前」
你不是 0 程式設計新手。你已經用 Claude Code 寫過：
- OpenClaw 多智能體系統
- CoinKarma 量化交易腳本
- content_marketing.py 每日抓取生成 pipeline
- 各種 n8n workflow 和 Apify scraper

對你而言，學 Java 的真正障礙是**語法 + 型別系統**，不是程式邏輯。這部分 14 天足夠。

### 為什麼不能「全速」
- 你還在運作 Pizza AI Video Studio（製片蝦/分鏡蝦/產圖蝦/影像蝦）
- CoinKarma 還在跑策略
- 求職投遞不能停
- 燒過頭 5/13 開課時會疲憊

### 折衷：每日時間預算
- **平日**：1-2 小時 Java + CEX 學習（早 7:00-8:30 或晚 21:00-22:30，二選一）
- **週末**：可選 3-5 小時（不強制，沒做的話 Day 7 / 14 會調整）
- **不取消的事**：Pizza AI Video Studio、CoinKarma、求職、生活作息

---

## Phase 1：裝彈匣（4/29 – 5/1，3 天）

### Day 0 — 4/29（週三，今天）
**目標**：基礎設施就位 — Notion DB（已建）、GitHub repo、CLAUDE.md、第一個 commit

| 任務 | 預估 | 交付 |
|---|---|---|
| Notion 4 個 DB 建好（已完成 4/29 上午） | — | DB IDs 在 CLAUDE.md |
| 砍掉 Git Commit Tracking DB（與 GitHub 重複） | — | 已移到垃圾桶 |
| 建本地 repo `~/dev/crypto-exchange-growth-ops-dashboard` + 目錄結構 | 5 分 | docs/ backend/ frontend/ |
| 寫 README.md（HR-facing）、CLAUDE.md（給 Claude Code 自動讀）、.gitignore | 30 分 | 3 個關鍵 .md |
| 複製 learning-plan.md / pre-course.md 到 docs/，建 5 個 case-study 殼 | 5 分 | 文件就位 |
| `gh auth login`、建 GitHub repo（public）、第一次 push | 10 分 | repo 上 GitHub |
| Pin Notion 母 page + GitHub repo 在書籤 | 2 分 | 一鍵可達 |

**今晚交付**：GitHub repo 公開上線，README + CLAUDE.md 是門面，Notion 三 DB ready。

### Day 1 — 4/30（週四）
**目標**：開發環境

| 任務 | 預估 | 交付 |
|---|---|---|
| 用 SDKMAN 裝 JDK 21 | 10 分 | `java -version` 顯示 21 |
| 裝 IntelliJ IDEA Community | 10 分 | IDE 開得起 |
| Docker 跑 PostgreSQL 16 | 5 分 | DBeaver 連得上 |
| 裝 DBeaver Community | 5 分 | 連到 cex_ops DB |
| 裝 Bruno（API 測試工具）| 5 分 | 安裝完成 |
| Node.js 20 via SDKMAN（前端要用） | 5 分 | `node -v` 顯示 20 |

### Day 2 — 5/1（週五，勞動節，Pizza 不在家）
**目標**：休息日，無排程任務。

GitHub repo + README 已於 Day 0 完成，原本排在這天的工作已前移。如有時間想動，建議先看 Binance 公開 Help Center / 任務中心截圖（之後 Day 6 寫案例研究會用到），不算正式任務。

**Phase 1 結束狀態**：基礎設施 100% 就位，可以開始學程式。

---

## Phase 2：超前吃 Java 基礎（5/2 – 5/6，5 天）

### Day 3 — 5/2（週六）
**目標**：Java 基礎語法（吃掉巨匠 Week 1-2）

學習資源：[Baeldung Java Tutorial](https://www.baeldung.com/java-tutorial)

| 概念 | 用 CEX 場景練習 |
|---|---|
| 變數型別（int / long / double / BigDecimal / String / boolean） | 為什麼金額用 BigDecimal 不用 double |
| 條件 if/else / switch | 判斷用戶 KYC 等級走哪條 onboarding |
| for / while 迴圈 | 處理批次入金紀錄 |
| 方法 method（含參數、回傳） | 寫 calculateFee(volume, role) |
| 陣列 vs ArrayList | 為什麼 ArrayList 比較好用 |

**交付**：寫一個 `Day3.java`，包含：
- 一個 `calculateFee(BigDecimal volume, String role)` 方法
- 一個 if-else 判斷 VIP 等級
- 一個 for 迴圈計算 7 天總交易量

Commit message：`feat: day3 — basic syntax with cex fee calculator`

### Day 4 — 5/3（週日）
**目標**：OOP + 三個核心 Domain Class（吃掉巨匠 Week 3）

| 概念 | 對應 CEX 類別 |
|---|---|
| Class / Object | `ExchangeUser` 類別 |
| Constructor | `new ExchangeUser(uid, email, country)` |
| Getter / Setter（用 IDE 自動產） | 標準寫法 |
| 繼承 | `VipUser extends ExchangeUser` |
| 介面 | `interface Tradable { void trade(); }` |
| `enum` | `KycStatus { NONE, PENDING, APPROVED, REJECTED }` |

**交付**：建立三個 .java 檔案：
- `ExchangeUser.java`
- `Campaign.java`
- `TradeOrder.java`

每個包含完整欄位、constructor、getter/setter。

Commit：`feat: day4 — core domain classes (User, Campaign, TradeOrder)`

### Day 5 — 5/4（週一）
**目標**：SQL + PostgreSQL schema（吃掉巨匠 Week 5）

| 概念 | 練習 |
|---|---|
| SELECT / WHERE / ORDER BY | 撈台灣用戶 |
| JOIN（INNER / LEFT） | 用戶 join 入金紀錄 |
| GROUP BY / 聚合函數 | 每日交易量 |
| Window function（ROW_NUMBER / RANK） | 用戶交易量排行 |
| CTE（WITH） | Growth Funnel 漏斗 SQL |
| 索引 INDEX | 為什麼 (user_id, trade_time) 要組合索引 |

**交付**：在 GitHub repo `backend/sql/schema_v1.sql` 寫好 5 張表（exchange_users / kyc_records / deposit_records / trade_orders / campaigns）的 DDL。

跑 `\i schema_v1.sql` 在 PostgreSQL 中建好。

Commit：`feat: day5 — initial postgres schema (5 tables)`

### Day 6 — 5/5（週二）
**目標**：緩衝 + 第一份案例研究

如果 Day 3-5 有東西沒做完，今天補。

如果 Day 3-5 順利完成，今天做：
- 開 Binance 官網、Help Center、招募頁
- 寫 `case_studies/binance.md`，按 CEX_LEARNING_PLAN.md 第 3.1 章的 11 點模板
- 重點觀察：新用戶任務中心、首入禮、新手禮、KYC 流程
- 至少 1500 字 + 5 個公開資料來源連結

Commit：`docs: case study #1 - binance new user funnel`

### Day 7 — 5/6（週三）
**目標**：Day 6 的延續或休息日

如果 Binance 案例研究還沒寫完，今天補。
如果寫完了，今天**強制休息**。耗盡能量比超前更糟糕。

可選：把 Day 0-6 的學習過程整理成一篇 LinkedIn / X 短文（求職彈藥）。

---

## Phase 3：求職彈藥 + Spring Boot 起步（5/7 – 5/12，6 天）

### Day 8 — 5/7（週四）
**目標**：Spring Boot 入門（搶跑巨匠 Week 7）

| 任務 | 預估 |
|---|---|
| 用 [Spring Initializr](https://start.spring.io/) 建 project（Maven、Java 21、Spring Web、Spring Data JPA、PostgreSQL Driver、Lombok）| 10 分 |
| 在 IntelliJ 開啟，跑 Application 啟動 | 10 分 |
| 寫第一支 `HelloController` 回 "Hello CEX" | 10 分 |
| 用 Bruno 打 GET /api/hello 確認 200 | 5 分 |
| Commit | 5 分 |

**交付**：Spring Boot app 跑得起來，有第一支 endpoint。

### Day 9 — 5/8（週五）
**目標**：第一支 User REST API + JPA 入門

| 任務 | 預估 |
|---|---|
| 寫 `User` Entity（@Entity、@Id、欄位）| 15 分 |
| 寫 `UserRepository extends JpaRepository<User, Long>` | 5 分 |
| 寫 `UserController` 提供 GET /api/v1/users（回固定 list） | 15 分 |
| application.yml 設定 PostgreSQL 連線 | 10 分 |
| 啟動驗證 Hibernate 自動建表 | 10 分 |

**交付**：Spring Boot 連到 PostgreSQL，能透過 API 存取 User 表。

### Day 10 — 5/9（週六）
**目標**：第二份案例研究（Coinbase）

寫 `case_studies/coinbase.md`，重點：
- 北美合規場景下的 KYC 流程
- onboarding 的 drop-off 點
- Lifecycle 階段定義

至少 1500 字 + 5 個公開資料來源。

Commit：`docs: case study #2 - coinbase user lifecycle`

### Day 11 — 5/10（週日）
**目標**：第三份案例研究（Bybit）+ 跑一次 Notion 進度檢查

| 任務 | 預估 |
|---|---|
| 寫 `docs/case-studies/bybit.md`（Earn / Trading Campaign）| 90 分 |
| 跟 Claude Code 跑 `幫我做這週回顧`：Daily Log 統計、commits 計數、卡關清單 | 15 分 |
| 微調 CLAUDE.md 教練語氣（如果太冷或太兇）| 15 分 |

### Day 12 — 5/11（週一）
**目標**：求職彈藥盤點

| 任務 | 預估 |
|---|---|
| 更新 LinkedIn：把現在做 Java 全端轉職的事寫上去 | 30 分 |
| 更新 GitHub profile README：固定釘選 crypto-exchange-growth-ops-dashboard | 15 分 |
| 寫一篇 X / Threads 短文：分享前置 14 天的學習路徑（Web3 圈會看到） | 30 分 |
| 履歷加上「Currently building: Crypto Exchange Growth Ops Dashboard (in progress)」 | 15 分 |

**交付**：求職管道通電。

### Day 13 — 5/12（週二，最後一天）
**目標**：戰備整理 + 心態調整

| 任務 | 預估 |
|---|---|
| 跟 Claude Code 跑「14 天 Pre-Course 回顧」：Daily Log 統計、案例研究進度、commits 累積 | 15 分 |
| 更新 README，標註目前在 Pre-Course Day 14 | 15 分 |
| 把所有完成度填回 Notion 16 週進度 DB（Week 1-4 應該大部分標 完成 / 進行中） | 10 分 |
| **早睡。明天開課**| — |

---

## 5/13 開課當天的狀態（這是目標）

當 Pizza 5/13 早上 09:30 走進巨匠教室時：

- **環境**：JDK 21、IntelliJ、PostgreSQL、Git、IDE 全都熟
- **語法**：Java 基礎變數迴圈 OOP 完全不卡
- **資料庫**：寫過 SQL，PostgreSQL 跑過
- **框架**：Spring Boot HelloWorld + 第一支 API 已跑通
- **作品**：GitHub repo 公開上線，README + CLAUDE.md 完整，多個 commits
- **案例研究**：3/5 完成（Binance / Coinbase / Bybit）
- **Notion 紀錄**：14 天 Daily Log 連續、16 週進度 DB Week 1-4 標完成
- **求職管道**：LinkedIn / GitHub / X 全部通電
- **心態**：休息過、不疲憊、知道自己領先課程 3 週

---

## 14 天的「不要做」清單

- ❌ **不要學 Spring Security / JWT / RBAC**（留給 Week 10-11，不要搶跑太多）
- ❌ **不要學 React**（留給 Week 12-13）
- ❌ **不要學 Docker**（留給 Week 15）
- ❌ **不要碰 Solidity / Rust / 區塊鏈技術**（不在你目標路線）
- ❌ **不要寫複雜的合約撮合邏輯**（不是 CEX Growth Ops 該做的事）
- ❌ **不要把 Pizza AI Video Studio 暫停**（那是另一條收入線，不能斷）

---

## 風險信號（出現要立刻調整）

| 信號 | 行動 |
|---|---|
| 連續 2 天 0 commit | Day 6 / Day 13 改成休息日 |
| 學 Java 學到火大 | 暫停 Java，改寫案例研究 |
| Pizza AI Video Studio 出問題 | 學蝦暫停 1 天，先處理影片 |
| 睡眠 < 6 小時 | 砍掉當日早段學習，改晚段 |
| 5/12 還沒完成 Day 13 任務 | 不重要，5/13 照常開課 |

---

## 我（Claude Code）的角色

每天早上 7:00–8:30，Pizza 在 `~/dev/crypto-exchange-growth-ops-dashboard/` 裡打開 Claude Code，問「今天該做什麼」，我會讀 Notion 16 週進度 DB + 昨天的 Daily Log，產出 3 個今日任務（每個帶 WHY、預期產出、Git commit message）。

晚上收工，Pizza 講「今天做了 X / 卡在 Y / 明天接 Z」，我寫進 Daily Log DB。

週日跑「幫我做這週回顧」：拉 Daily Log、統計 commits、更新 16 週進度 status、產出下週調整版計畫。

落後 2 天會主動建議刪減任務；連續 0 commit 會建議休息日。詳細運作協議寫在 repo 根目錄的 `CLAUDE.md`。

---

## 最後一句話

14 天 ≠ 16 週的縮版。14 天是**戰備期**。你在這段時間每多投資 1 小時，5/13 開始的 16 週就多 0.5 小時餘裕。

如果中間有事打斷，**Phase 1（Day 0-2）絕對不能跳**，那是基礎設施。
Phase 2 / 3 可以視情況砍 30%，5/13 仍能開課。
