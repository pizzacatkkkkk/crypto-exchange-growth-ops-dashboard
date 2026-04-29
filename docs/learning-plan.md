# Crypto Exchange Growth & Trading Operations Dashboard — Java 全端學習計畫

> **Independent Learning Project Disclaimer**
> This project is an independent learning project. It is not affiliated with Binance, OKX, Bybit, Coinbase, or Bitget.
> All exchange references are based on publicly available information (websites, blogs, public announcements, public job descriptions). No internal data, proprietary designs, trademarks, or confidential business logic is reproduced.

---

## 0. 文件使用方式

這份文件是「巨匠 Java 課程 → CEX 交易所求職」的轉化作戰書。

- 主軸不是學完 Java，而是用 16 週時間產出**一個可面試、可 Demo、可放履歷的交易所營運後台作品**。
- 巨匠課程是「免費的工程基礎墊腳石 + 結訓證書 + 補助時數」，不是學習主線。
- 每天上課時段拆成兩條動線：跟課（拿時數）+ 主線（建專案）。
- 求職目標鎖定 **CEX Growth / Product Ops / Trading Ops**，不是純後端工程師、不是 NFT、不是合約工程師。

---

## 1. 專案定位

### 1.1 這個專案不是什麼
- 不是一般 Java 學員交差用的「會員系統 + 購物車」。
- 不是 NFT marketplace（NFT 只能放進「過去經歷」，不是這個作品的主軸）。
- 不是真實交易撮合引擎、真實出入金、真實錢包。
- 不是抄襲任何交易所的內部系統。

### 1.2 這個專案是什麼
這是一個**模擬 CEX 交易所內部營運後台**的 Java 全端專案，技術棧為 Spring Boot + PostgreSQL + React/TypeScript。它呈現一個 Growth / Product Ops 工程師會直接接觸到的後台系統長什麼樣子，包括：

- 用戶分層、KYC 狀態管理
- 入金紀錄、交易紀錄
- 現貨 / 合約活動管理
- 推薦邀請與返佣追蹤
- 手續費收入估算
- Growth Funnel、Retention Cohort
- Trading Volume Dashboard、Campaign ROI
- 五大交易所案例研究的視覺化 Benchmark

### 1.3 這個作品如何轉化我的過去經歷

| 過去經歷 | 過去語言（Web3 圈） | 轉化後語言（CEX 圈） |
|---|---|---|
| Lootex/Biru.gg：3K → 100K Twitter | NFT marketplace 社群增長 | 用戶獲取漏斗、註冊轉化、新手活動 |
| 170 萬鏈上交易、18 萬獨立錢包 | NFT trading volume | Trading volume / unique active traders |
| 設計師背景 | 視覺與 UX | Product Ops 對 Dashboard / 用戶旅程的敏感度 |
| AI 自動化（OpenClaw、n8n、Claude Code） | 多智能體系統 | Internal Tools 自動化、CRM 觸發、Campaign 排程 |
| momo.com 品牌經理（品牌增長 12x） | 電商品牌 | 用戶分層、Lifecycle、Retention |

**面試一句話定位：「我有 Web3 增長與電商品牌雙重背景，這個作品證明我能把營運邏輯翻譯成可執行的後台系統，能跟交易所內部工程團隊直接對話。」**

### 1.4 聲明
This project is an independent learning project. It is not affiliated with Binance, OKX, Bybit, Coinbase, or Bitget. All exchange references rely on publicly available information only.

---

## 2. 求職定位分析（按適配度排序）

### 第一梯隊（最該主攻）

#### 2.1 Crypto Exchange Growth Operations
- **工作重點**：用戶獲取、註冊→KYC→首次入金→首次交易的轉化、新手活動、Referral、Affiliate、再活躍。
- **需要能力**：增長漏斗思維、活動策劃、數據解讀、SQL、A/B test、與產品/技術跨部門協作。
- **我的對應**：Lootex 三個月 3K→100K 是直接證據；momo 品牌增長 12x 是電商側可遷移經驗。
- **需要補強**：CEX 業務名詞（Maker/Taker、Funding Rate、AUM 等）、SQL 查詢用戶與交易資料的能力、活動成本與 ROI 框架。
- **此專案如何證明**：完整 Growth Funnel Dashboard + Campaign ROI + Referral Tracking + 五大交易所活動拆解。

#### 2.2 Trading Campaign Operations
- **工作重點**：規劃並執行交易量競賽、現貨/合約活動、Earn 活動、發放獎勵、追蹤成本與 ROI。
- **需要能力**：理解交易產品、活動規則設計、排行榜邏輯、防作弊基本意識。
- **我的對應**：辦過 Web3 活動營運，理解上鏈獎勵發放邏輯。
- **需要補強**：合約交易的差價、手續費、強平機制；Campaign cost vs trading fee revenue 的 ROI 估算。
- **此專案如何證明**：Campaign Management + Campaign Participation + Reward System + Campaign ROI Dashboard。

#### 2.3 Listing / Post-listing Operations
- **工作重點**：新幣上線前的市場準備、上線當天的活動、上線後的流動性與交易量養成。
- **需要能力**：項目方溝通、活動排程、跨團隊協作、用戶教育素材產出。
- **我的對應**：Lootex 接觸過 Web3 項目方、有設計+內容能力（AI 自動化內容系統）。
- **需要補強**：Token economics 基礎、Market making 概念、Launchpool/Launchpad 機制。
- **此專案如何證明**：可在專案中加 Listing 模組（新增交易對 → 配套活動 → 觀察前 7 天交易量曲線）。

### 第二梯隊（可主攻、可備選）

#### 2.4 User Lifecycle / CRM Operations
- **工作重點**：用戶分層、Lifecycle 觸發、流失預警、再活化。
- **需要能力**：CRM 工具、分群邏輯、自動化觸發、文案與通路。
- **我的對應**：AI 自動化背景強（n8n、OpenClaw、Claude API、Apify），CRM 自動化天生親和。
- **需要補強**：交易所特有的 Lifecycle 階段（KYC drop-off、deposit drop-off、首交活化）。
- **此專案如何證明**：User Lifecycle Dashboard + User Segmentation + Activation Funnel。

#### 2.5 Technical Product Operations
- **工作重點**：作為產品與工程之間的橋樑，看後台、讀 log、提需求、驗收功能。
- **需要能力**：能看懂 API 文件、會基本 SQL、能用後台工具、能寫清楚 Bug Ticket。
- **我的對應**：設計師背景 + AI 工程實作經驗 + 這個作品本身就是技術產出證據。
- **需要補強**：實際的 SQL 查詢能力、看 OpenAPI/Swagger 文件、寫 PRD。
- **此專案如何證明**：完整 REST API + Swagger + Audit Log + Admin 後台。

#### 2.6 Trading Data / Growth Data Operations
- **工作重點**：用 SQL/BI 工具產出每日營運報表、活動效果分析、用戶行為分析。
- **需要能力**：強 SQL、Excel/Python、Dashboard 工具（Metabase、Looker、Superset）。
- **我的對應**：CoinKarma 已在追蹤 ROI/MDD/Sharpe-ish，數據意識有。
- **需要補強**：純 SQL 熟練度、Cohort analysis、留存分析。
- **此專案如何證明**：所有 Dashboard API + 範例 SQL 查詢 + Cohort 分析示範。

### 第三梯隊（過渡或備案）

#### 2.7 CEX Product Operations（範圍較廣，看公司）
- 跟 Growth Ops 重疊，差別在更偏「產品功能驗收 + 跨團隊」。同一份作品可同時投。

#### 2.8 Blockchain / Exchange Technical Support
- **工作重點**：解決用戶充提幣失敗、訂單異常、KYC 異常等問題。
- **此專案如何證明**：Audit Log + Deposit Tracking + 異常狀態處理邏輯。
- **備案性質**：薪資與晉升空間相對受限，但對純轉職者是入場門票。

#### 2.9 Junior Backend / Internal Tools Developer
- **不建議主攻**。年齡、職涯結構、競爭都不利。
- 這個作品的價值在「我能跟工程師對話」，不是「我來搶工程師的職缺」。
- 例外：如果遇到願意收「懂 Ops 的初階工程師」的小型交易所或 Web3 新創，這個作品已經達到 Junior 應徵門檻。

---

## 3. 五大交易所案例研究框架

### 3.1 統一研究模板（Exchange Case Study Template）

每家交易所都用這個模板分析，產出 `case_studies/{exchange}.md`：

```
1. 交易所定位（市場份額、用戶區域、特色）
2. 核心產品（Spot / Futures / Options / Earn / Launchpad / Card / Web3）
3. 新手路徑：註冊 → KYC → 入金 → 首次交易 → 重複交易（觀察其 onboarding UX 與引導機制）
4. Growth 活動類型（新手禮、空投、任務中心、抽獎、邀請）
5. Trading 活動類型（交易量競賽、合約大賽、做市商計畫、手續費返還）
6. Referral / Affiliate 機制（佣金分潤層級、IB 計畫、KOL 計畫）
7. 特色產品（Earn / Staking / Launchpool / Copy Trading / Dual Investment）
8. 用戶分層方式（VIP 等級制度、手續費階梯、權益）
9. 可能使用的營運指標（推測，不可宣稱掌握內部數據）
10. 可轉化成我專案的功能（具體列出 1–3 個模組）
11. 對應職缺能力（從其官網招募頁拆解 JD 重點）
```

### 3.2 五大交易所研究排程

| 週次 | 交易所 | 研究重點 | 轉化成我專案的功能 |
|---|---|---|---|
| 1–3 週 | **Binance** | New User Funnel：註冊 → KYC → 首入 → 首交 | Growth Funnel Dashboard + User Segmentation |
| 4–6 週 | **Coinbase** | User Lifecycle：合規嚴格的 onboarding、KYC drop-off | Activation Funnel + Lifecycle Dashboard |
| 7–9 週 | **Bybit** | Earn / Trading Campaign / AUM growth | Earn Campaign Module + Trading Campaign Dashboard |
| 10–12 週 | **OKX** | Growth Experiment / Product Ops 指標 | Campaign Experiment Tracking + A/B 結果分析 |
| 13–15 週 | **Bitget** | Affiliate / Copy Trading / Trader 排行 | Referral & Affiliate Dashboard + Copy Trading Mock |
| 16 週 | 五合一 | 交叉比較與面試說明稿整合 | Exchange Benchmark Dashboard |

### 3.3 研究紀律

- **只看公開資料**：官網、Help Center、官方 Blog、官方 Twitter、官方 YouTube、公開招募頁、公開 API 文件。
- **不爬未授權頁面、不假裝有內部資料、不還原任何商標或設計稿**。
- **每個研究筆記都要附「資料來源連結」**，面試時可說明「這是我從公開資料拆解的觀察，不是宣稱掌握內部數據」。

---

## 4. 五大交易所對應專案功能

### 4.1 Binance-style New User Funnel

**研究觀察重點**：Binance 在新手引導上做了什麼（任務中心、新手禮、首入禮、APP 引導）

**功能清單**：
- registration（註冊）
- KYC 完成
- first deposit（首次入金）
- first trade（首次交易）
- repeat trade（重複交易，定義 7 天內 ≥ 2 筆）
- VIP / high volume user 標籤

**對應模組**：
- Growth Funnel Dashboard
- User Segmentation
- Campaign ROI（首入禮活動的成本與帶來的交易手續費）

### 4.2 OKX-style Growth Experiment

**研究觀察重點**：OKX 在 Web3 錢包、DeFi 模式上的產品實驗思路

**功能清單**：
- growth campaign hypothesis（假設）
- experiment group / control group
- conversion comparison（轉化率比較）
- measurable outcome（可測指標）

**對應模組**：
- Campaign Experiment Tracking
- Product Ops Dashboard（實驗組 vs 對照組轉化率）

### 4.3 Bybit-style Earn / Trading Campaign

**研究觀察重點**：Bybit 的合約交易大賽、Earn 活動、AUM 增長

**功能清單**：
- asset conversion（將閒置資產轉到 Earn）
- AUM growth（管理資產增長）
- trading campaign（現貨/合約量競賽）
- futures campaign（合約專屬大賽）
- campaign reward cost（活動獎勵成本）

**對應模組**：
- Earn Campaign Module
- Trading Campaign Dashboard

### 4.4 Coinbase-style User Lifecycle

**研究觀察重點**：Coinbase 對北美合規場景的 KYC 流程、用戶 lifecycle

**功能清單**：
- onboarding 步驟拆解
- KYC drop-off（卡在 KYC 沒過的用戶）
- deposit drop-off（KYC 過了但沒入金）
- first trade activation（首次交易激活）
- lifecycle status 標籤

**對應模組**：
- User Lifecycle Dashboard
- Activation Funnel

### 4.5 Bitget-style Affiliate / Copy Trading Growth

**研究觀察重點**：Bitget 在 Copy Trading、Affiliate 計畫的玩法

**功能清單**：
- referral source（推薦來源）
- affiliate conversion（推廣連結轉化）
- copy trading 參與
- trader ranking（被跟單的交易員排行）
- commission tracking（佣金追蹤）

**對應模組**：
- Referral & Affiliate Dashboard
- Copy Trading Growth Mock Module

---

## 5. 巨匠課程再利用策略

### A. 必須認真學（這些是 CEX 後台直接會用的）

| 巨匠課程內容 | 我的轉化用途 |
|---|---|
| Java 基礎語法 / OOP | 寫 Spring Boot Service、Entity 類別 |
| Collection / 泛型 / 例外處理 | 處理批次用戶資料、活動參與者清單 |
| SQL（查詢、JOIN、聚合） | **這是 Growth Ops 的核心武器**，要練到能盲打 |
| JDBC / DAO Pattern | Spring Data JPA 的底層概念，理解 Repository |
| Spring Boot | **整個後台主軸**，要熟透 |
| JPA | Entity 關聯、Lazy/Eager loading、Query 方法 |
| RESTful API | API 設計與 Swagger 文件化 |
| HTML / CSS / JavaScript | 前端 Dashboard 基礎，雖然主前端用 React |
| 程式設計專題實作 | **直接拿主專案當結訓專題**，一魚兩吃 |

### B. 只需理解概念（不要被舊技術拖慢）

| 巨匠課程內容 | 處理方式 |
|---|---|
| Servlet / JSP / JSTL | 知道是 Spring MVC 的前身就好，不寫 |
| Session / Cookie | 概念要懂，但實作改用 JWT |
| jQuery | 知道存在、能讀懂老 code 即可，不主動寫 |
| Bootstrap | 略懂 utility 概念，前端主用 Tailwind/shadcn |
| Angular 6+ | **這個版本已停止主流支援**，作業交差，主前端改用 React/TypeScript |

**處理原則**：上課時跟著老師走（為了出席與作業），但**自己的專案絕對不用這些技術**。下課回家立刻轉換到 React。

### C. 最低限度處理（純為作業與時數）

| 巨匠課程內容 | 處理方式 |
|---|---|
| Applet | 寫最小範例交差，2026 年瀏覽器已不支援 |
| AWT / Swing | 完成老師指定作業即可 |
| Java 視窗程式 / 繪圖 | 同上 |
| NetBeans IDE | 上課用，自己專案用 IntelliJ IDEA Community |

**警告**：這部分加總約 49 + 部分 = 50+ 小時的課程，**不要被它佔走主線時間**。在課堂上完成最低交付即可。

---

## 6. 每日上課時間安排（週一至週五 09:30–17:00）

| 時段 | 動作 | 細節 |
|---|---|---|
| 09:30–10:00 | **快速判斷今日課程屬性** | 開課前看一下課表，判斷今天是 A/B/C 哪一類 |
| 10:00–11:30 | **跟課時段（彈性）** | A 類認真聽；B/C 類只抓作業要求 |
| 11:30–12:00 | **轉化筆記** | 把今天課堂內容寫成 1 個對應 CEX 場景的範例 |
| 12:00–13:00 | 午休 | |
| 13:00–15:00 | **主線實作（黃金時段）** | 寫 CEX Dashboard 程式，這是最重要的兩小時 |
| 15:00–15:30 | **處理老師作業** | 把作業壓縮在 30 分鐘內完成，不要拖延 |
| 15:30–16:30 | **查資料 / 修 bug / 問 AI** | Claude Code、Cursor 主力時段 |
| 16:30–17:00 | **Git commit + README + 學習紀錄** | 每天結束都要有 commit |

**關鍵紀律**：
- 不要把 13:00–15:00 拿去聊天或滑手機。這是專案推進的核心時段。
- 不要把作業拖到回家做。15:00–15:30 結案。
- 每天一定要 commit，**沒有 commit 等於今天沒推進**。

---

## 7. 每日互動教學流程（與 AI 配合的固定格式）

每天 13:00 開始主線時，按以下 9 步驟跑：

1. **今日學習目標**：1 句話寫清楚今天要做什麼（例：實作 User Segmentation API）
2. **白話解釋觀念**：用人話解釋今天用到的技術觀念
3. **CEX 場景範例**：把觀念套到交易所場景（例：用 Stream API 篩出「KYC 完成但未入金」的用戶）
4. **最小可執行程式**：先寫一個最小版本能跑
5. **互動練習題**：自己出 1 題練習（例：把篩選條件改成「入金 < 100 USDT」）
6. **答案檢查與修正**：跑測試、看結果、改 bug
7. **套用到主專案**：把最小範例整合進 `CryptoExchangeOpsDashboard` 專案
8. **今日 Git commit**：寫清楚 commit message
9. **明日銜接任務**：寫一句明天要接著做的事

---

## 8. 主專案功能模組

### 8.1 User Management
- **用途**：管理交易所用戶基本資料
- **CEX 場景**：所有 Growth Ops 工作的起點，沒有用戶資料就沒有分析
- **欄位**：UID、email、country、KYC status、registration date、last login、user level、referrer UID
- **技術重點**：Spring Data JPA Entity、CRUD、唯一索引、軟刪除

### 8.2 User Segmentation
- **用途**：根據行為自動分群
- **CEX 場景**：Growth Ops 每天看的儀表板
- **分群**：
  - 新註冊（< 7 天）
  - 已 KYC 未入金
  - 已入金未交易
  - 已交易低頻（30 天 < 5 筆）
  - 高交易量（30 天交易額 > 50,000 USDT）
  - 沉默用戶（30 天無登入）
  - VIP / 高價值（總交易量 > 1M USDT）
- **技術重點**：定時任務 `@Scheduled`、批次運算、SQL window function

### 8.3 Deposit Tracking
- **欄位**：asset、amount、amount_in_usdt、deposit_time、deposit_status、is_first_deposit
- **CEX 場景**：首次入金是漏斗最關鍵的一步
- **技術重點**：交易狀態機（pending → confirming → success / failed）、唯一性檢測首入

### 8.4 Trading Records
- **欄位**：symbol、market_type (spot/futures)、side、order_type、quantity、price、volume_in_usdt、fee_in_usdt、trade_time
- **技術重點**：高頻寫入索引、按時間分區查詢

### 8.5 Campaign Management
- **活動類型**：新手入金、現貨交易、合約交易、推薦邀請、交易量排名、返佣
- **欄位**：campaign_id、type、start_time、end_time、rules_json、reward_pool、status
- **技術重點**：規則引擎（JSON schema）、活動狀態機

### 8.6 Campaign Participation
- **欄位**：campaign_id、user_id、joined_at、completed_at、reward_status、conversion_metric
- **技術重點**：與 Campaign 多對多關聯、防重複參加

### 8.7 Reward System
- **獎勵類型**：bonus（USDT/USDC）、points、fee rebate、coupon
- **欄位**：reward_type、amount、status、cost_in_usdt
- **CEX 場景**：Reward cost 是 Campaign ROI 的分母
- **技術重點**：發放狀態機、防重發

### 8.8 Referral / Affiliate Tracking
- **欄位**：referrer_uid、referred_uid、registration_at、first_deposit_at、first_trade_at、commission_amount
- **CEX 場景**：Referral 是 CEX 最重要的低成本獲客通路
- **技術重點**：多層級分潤計算、防自我推薦

### 8.9 Fee Revenue Dashboard
- **欄位**：date、maker_fee、taker_fee、total_fee_revenue、campaign_cost、estimated_roi
- **CEX 場景**：Growth 活動的核心 KPI 是「活動成本 vs 帶來的手續費收入」
- **技術重點**：每日聚合任務、ROI 計算公式

### 8.10 Growth Funnel Dashboard
- **指標**：registration → KYC → first_deposit → first_trade → repeat_trade → 30d_retention
- **技術重點**：漏斗 SQL（CTE + window function）、Cohort 分析

### 8.11 Exchange Case Study Dashboard
- **內容**：呈現五大交易所案例研究結果，可切換比較
- **技術重點**：靜態資料 + 視覺化（Recharts）

### 8.12 Admin Role Permission
- **角色**：ADMIN、GROWTH_MANAGER、PRODUCT_OPS、CUSTOMER_SUPPORT、VIEWER
- **技術重點**：Spring Security + JWT + RBAC

### 8.13 Audit Log
- **欄位**：admin_user、action、target、result、timestamp、ip
- **CEX 場景**：合規與內部風控基本要求
- **技術重點**：AOP 切面自動記錄、不可竄改

### 8.14 Campaign Experiment（A/B Test）
- **欄位**：experiment_id、hypothesis、variant_a、variant_b、metric、result
- **CEX 場景**：Product Ops 必備
- **技術重點**：分組規則、結果計算（含基本顯著性提示）

---

## 9. 資料表設計

### 9.1 設計原則
- 主鍵統一用 `BIGINT` 自增 + `uid VARCHAR(32)` 作對外識別
- 時間欄位統一用 `TIMESTAMP WITH TIME ZONE`
- 金額用 `NUMERIC(28, 8)` 避免 float 誤差
- 所有表都帶 `created_at`、`updated_at`、`deleted_at`（軟刪除）

### 9.2 表結構

#### `exchange_users`
- **用途**：交易所用戶主表
- **欄位**：id (BIGINT PK), uid (VARCHAR), email, country, kyc_status (ENUM: NONE/PENDING/APPROVED/REJECTED), user_level (INT 0-10), referrer_uid, registered_at, last_login_at
- **關聯**：→ kyc_records（1:N）, → deposit_records（1:N）, → trade_orders（1:N）

#### `kyc_records`
- **用途**：KYC 申請與審核紀錄
- **欄位**：id, user_id (FK), level (1/2/3), submitted_at, reviewed_at, status, rejection_reason
- **業務邏輯**：KYC drop-off 分析的資料源

#### `deposit_records`
- **用途**：入金紀錄
- **欄位**：id, user_id (FK), asset, amount, amount_in_usdt, network, status, is_first_deposit (BOOLEAN), deposit_time
- **業務邏輯**：`is_first_deposit` 由 trigger 或 service 計算

#### `trade_orders`
- **用途**：交易紀錄
- **欄位**：id, user_id (FK), symbol, market_type (spot/futures), side (buy/sell), order_type (market/limit), quantity, price, volume_in_usdt, fee_in_usdt, fee_role (maker/taker), trade_time
- **索引**：(user_id, trade_time), (symbol, trade_time)

#### `campaigns`
- **用途**：活動主表
- **欄位**：id, name, type (NEW_USER/SPOT/FUTURES/REFERRAL/VOLUME_RANK/REBATE), start_at, end_at, rules_json (JSONB), reward_pool_usdt, status

#### `campaign_participants`
- **用途**：活動參與者
- **欄位**：id, campaign_id (FK), user_id (FK), joined_at, completed_at, reward_status (PENDING/SENT/FAILED), metric_value

#### `reward_records`
- **用途**：獎勵發放紀錄
- **欄位**：id, user_id (FK), campaign_id (FK), reward_type (BONUS/POINTS/FEE_REBATE/COUPON), amount, cost_in_usdt, status, sent_at

#### `referral_records`
- **用途**：推薦關係與轉化
- **欄位**：id, referrer_uid, referred_uid, registered_at, first_deposit_at, first_trade_at, commission_total_usdt
- **關聯**：referrer_uid 與 referred_uid 都對應 exchange_users.uid

#### `fee_records`
- **用途**：每日手續費聚合（給 Dashboard 用）
- **欄位**：id, date, maker_fee_usdt, taker_fee_usdt, total_fee_usdt
- **填表方式**：每天定時 job 從 trade_orders 聚合

#### `user_segments`
- **用途**：用戶分群快照（每日跑）
- **欄位**：id, user_id (FK), segment_code, snapshot_date

#### `campaign_experiments`
- **用途**：A/B 實驗紀錄
- **欄位**：id, campaign_id (FK), hypothesis, variant_a_rule, variant_b_rule, metric_name, started_at, ended_at

#### `experiment_results`
- **用途**：實驗結果
- **欄位**：id, experiment_id (FK), variant, sample_size, conversion_rate, avg_metric

#### `exchange_case_studies`
- **用途**：五大交易所研究筆記
- **欄位**：id, exchange_name, category, observation, source_url, project_module_link

#### `admin_users`
- **用途**：後台管理員
- **欄位**：id, username, password_hash, role, enabled, created_at

#### `audit_logs`
- **用途**：操作紀錄
- **欄位**：id, admin_user_id (FK), action, target_type, target_id, result, ip, user_agent, timestamp

---

## 10. REST API 規劃

### 10.1 設計原則
- 統一前綴 `/api/v1/`
- 統一回應結構：`{ code, message, data }`
- 錯誤統一用 `@ControllerAdvice`
- 所有 list endpoint 支援分頁：`?page=0&size=20&sort=...`
- 全部 endpoint 用 Swagger（springdoc-openapi）自動生成文件

### 10.2 主要 API 清單

#### User APIs
| Method | Path | 用途 | Request | Response |
|---|---|---|---|---|
| GET | /api/v1/users | 用戶列表（分頁、篩選） | `?segment=NEW_KYC&country=TW` | `{users[], total}` |
| GET | /api/v1/users/{id} | 單一用戶 | - | `User` |
| POST | /api/v1/users | 建立用戶（測試/種子） | `{email, country}` | `User` |
| PUT | /api/v1/users/{id} | 更新用戶 | `{country, user_level}` | `User` |
| GET | /api/v1/users/segments | 各分群人數 | - | `[{segment, count}]` |

#### KYC APIs
| Method | Path | 用途 |
|---|---|---|
| POST | /api/v1/kyc | 提交 KYC（mock） |
| GET | /api/v1/kyc/{userId} | 查 KYC 狀態 |
| POST | /api/v1/kyc/{id}/approve | 後台審核通過 |

#### Deposit APIs
| Method | Path | 用途 |
|---|---|---|
| POST | /api/v1/deposits | 模擬入金 |
| GET | /api/v1/deposits | 入金列表 |
| GET | /api/v1/deposits/summary | 每日匯總 |

#### Trading APIs
| Method | Path | 用途 |
|---|---|---|
| POST | /api/v1/trades | 模擬下單 |
| GET | /api/v1/trades | 交易列表 |
| GET | /api/v1/trades/volume | 交易量聚合（按日/週/月、按 symbol） |

#### Campaign APIs
| Method | Path | 用途 |
|---|---|---|
| POST | /api/v1/campaigns | 建立活動 |
| GET | /api/v1/campaigns | 活動列表 |
| GET | /api/v1/campaigns/{id} | 活動詳情 |
| POST | /api/v1/campaigns/{id}/join | 用戶加入 |
| POST | /api/v1/campaigns/{id}/complete | 標記完成（觸發發獎） |

#### Campaign Experiment APIs
| Method | Path | 用途 |
|---|---|---|
| POST | /api/v1/campaign-experiments | 建立實驗 |
| GET | /api/v1/campaign-experiments | 實驗列表 |
| GET | /api/v1/campaign-experiments/{id}/results | 實驗結果 |

#### Reward APIs
| Method | Path | 用途 |
|---|---|---|
| POST | /api/v1/rewards | 發放獎勵 |
| GET | /api/v1/rewards | 獎勵紀錄 |
| PUT | /api/v1/rewards/{id}/status | 更新狀態 |

#### Referral APIs
| Method | Path | 用途 |
|---|---|---|
| POST | /api/v1/referrals | 建立推薦關係 |
| GET | /api/v1/referrals | 推薦列表 |
| GET | /api/v1/referrals/summary | 推薦匯總（按推薦人） |

#### Exchange Case Study APIs
| Method | Path | 用途 |
|---|---|---|
| GET | /api/v1/case-studies | 五大交易所案例列表 |
| GET | /api/v1/case-studies/{exchangeName} | 單一交易所完整研究 |
| GET | /api/v1/case-studies/{exchangeName}/dashboard | 對應 Dashboard 資料 |

#### Dashboard APIs
| Method | Path | 用途 |
|---|---|---|
| GET | /api/v1/dashboard/growth | Growth Funnel 數據 |
| GET | /api/v1/dashboard/trading | Trading Volume 趨勢 |
| GET | /api/v1/dashboard/revenue | 手續費收入 vs 活動成本 |
| GET | /api/v1/dashboard/campaigns/{id} | 單一活動 ROI |
| GET | /api/v1/dashboard/exchange-benchmark | 五大交易所 Benchmark |

#### Auth / Admin APIs
| Method | Path | 用途 |
|---|---|---|
| POST | /api/v1/auth/login | 後台登入（JWT） |
| POST | /api/v1/auth/register | 註冊（測試用） |
| GET | /api/v1/admin/users | 後台用戶列表 |
| GET | /api/v1/audit-logs | 操作紀錄查詢 |

---

## 11. 16 週學習進度表

### 第 1 週：Java 環境 + 交易所名詞入門
- **本週主題**：Java 環境、HelloWorld、變數、IDE
- **巨匠對應**：Java 基礎程式 1–13 小時
- **技術重點**：JDK 21、IntelliJ IDEA、Git、Java 基本輸出
- **CEX 知識**：Spot vs Futures、Maker/Taker、Order Book 基本概念
- **案例研究**：開啟 Binance.com 觀察新手註冊流程，截圖記錄漏斗步驟
- **專案功能**：建立 Git repo、寫 README v0.1
- **交付**：能跑起 Spring Boot HelloWorld
- **Git commit**：`chore: init project + readme`

### 第 2 週：變數、條件、迴圈、方法
- **本週主題**：基本控制流
- **巨匠對應**：Java 基礎程式 14–13 + Java 程式語言設計開頭
- **技術重點**：if/else、for/while、method、static
- **CEX 場景練習**：寫一個方法計算「給定交易量、手續費率，回傳手續費」
- **案例研究**：Binance 新手禮活動規則拆解
- **專案功能**：`FeeCalculator` 類別
- **交付**：能算手續費、能跑單元測試
- **Git commit**：`feat: add fee calculator with maker/taker rate`

### 第 3 週：OOP 基礎
- **本週主題**：Class、Object、繼承、介面
- **巨匠對應**：Java 物件導向程式設計開頭
- **技術重點**：encapsulation、inheritance、polymorphism、interface
- **CEX 知識**：用戶等級制度、VIP 階梯
- **案例研究**：Binance VIP 等級頁拆解（從官網公開資訊）
- **專案功能**：`ExchangeUser`、`Campaign`、`TradeOrder` 類別
- **交付**：三個 Domain Class + UML 圖
- **Git commit**：`feat: add core domain classes (User, Campaign, TradeOrder)`

### 第 4 週：Collection、Exception、User Segmentation
- **本週主題**：List、Map、Set、Stream API、Exception
- **巨匠對應**：Java 程式語言設計（Collection 部分）
- **技術重點**：Stream filter/map/reduce、try-catch、自訂 Exception
- **CEX 場景**：用 Stream 分群用戶（KYC 完成但未入金）
- **案例研究**：**Coinbase** onboarding 流程觀察開始
- **專案功能**：`UserSegmentationService`（記憶體版）
- **交付**：可跑的 segmentation 函式 + 範例資料
- **Git commit**：`feat: implement in-memory user segmentation service`

### 第 5 週：File I/O、SQL 基礎
- **本週主題**：讀寫檔案、SQL SELECT/JOIN/GROUP BY
- **巨匠對應**：Java 程式語言設計（檔案處理）
- **技術重點**：BufferedReader、try-with-resources、SQL 基本語法
- **CEX 知識**：交易所資料表設計直觀理解
- **案例研究**：Coinbase 公開的 Lifecycle 階段（marketing 部落格）
- **專案功能**：用 SQL 設計初版 schema (DDL 寫成 .sql 檔)
- **交付**：`schema_v1.sql` 含 5 張表
- **Git commit**：`feat: add initial database schema (users, deposits, trades)`

### 第 6 週：JDBC、DAO、CRUD
- **本週主題**：JDBC 連線、PreparedStatement、DAO Pattern
- **巨匠對應**：JDBC 程式設計
- **技術重點**：DataSource、Connection Pool（HikariCP）、DAO interface
- **CEX 場景**：寫 `UserDao`、`DepositDao`
- **案例研究**：Coinbase KYC drop-off 分析框架
- **專案功能**：純 JDBC 版的 CRUD（之後會被 JPA 取代，但這層基礎要懂）
- **交付**：CRUD 跑得通、能看到 PostgreSQL 中的資料
- **Git commit**：`feat: add JDBC-based User and Deposit DAOs`

### 第 7 週：Spring Boot 入門
- **本週主題**：Spring Boot starter、Controller、Service、Repository
- **巨匠對應**：Java Web 整合開發（Spring Boot 部分）
- **技術重點**：`@RestController`、`@Service`、`@Autowired`、application.yml
- **CEX 場景**：用 Spring Boot 重寫 User / Campaign API
- **案例研究**：**Bybit** 公開活動頁觀察
- **專案功能**：第一支可呼叫的 REST API：`GET /api/v1/users`
- **交付**：Postman 能打通用戶與活動 API
- **Git commit**：`feat: migrate to Spring Boot, add User and Campaign REST APIs`

### 第 8 週：JPA、資料表關聯
- **本週主題**：Spring Data JPA、Entity、Repository、Relations
- **巨匠對應**：Java Web 整合開發（JPA 部分）
- **技術重點**：`@Entity`、`@OneToMany`、`@ManyToOne`、JpaRepository、JPQL
- **CEX 場景**：Deposit / Trade 與 User 的關聯
- **案例研究**：Bybit Earn / AUM 增長公開活動拆解
- **專案功能**：Deposit、Trade API + 用 JPA 重構 DAO
- **交付**：四張表完整 CRUD + 關聯查詢
- **Git commit**：`feat: implement JPA entities with relations + Deposit/Trade APIs`

### 第 9 週：API 完整化、Validation、Error Handling
- **本週主題**：Bean Validation、ControllerAdvice、Pagination、DTO
- **巨匠對應**：Java Web 整合開發（RESTful 部分）
- **技術重點**：`@Valid`、`@NotNull`、global exception handler、`Page<T>`
- **CEX 場景**：所有 API 加上輸入驗證
- **案例研究**：Bybit Trading Campaign 規則細節
- **專案功能**：全 API 統一錯誤格式、分頁
- **交付**：API 不會因為奇怪輸入崩潰
- **Git commit**：`feat: add validation, pagination, unified error handling`

### 第 10 週：登入、JWT、Admin User
- **本週主題**：Spring Security 基礎、JWT
- **巨匠對應**：Java Web 程式設計（Session/Cookie 概念）
- **技術重點**：`SecurityFilterChain`、`JwtFilter`、`@PreAuthorize`
- **CEX 場景**：後台 Admin 登入
- **案例研究**：**OKX** 公開的產品實驗（如 Web3 錢包推廣）
- **專案功能**：`/api/v1/auth/login`、`AdminUser` 表
- **交付**：能登入、能拿 JWT 打受保護 API
- **Git commit**：`feat: add JWT-based admin authentication`

### 第 11 週：Role Permission、Audit Log
- **本週主題**：RBAC、AOP
- **巨匠對應**：Java 物件導向（設計模式部分）
- **技術重點**：`@PreAuthorize("hasRole('GROWTH_MANAGER')")`、Spring AOP `@Around`
- **CEX 場景**：不同角色看到不同後台
- **案例研究**：OKX 增長實驗的指標選擇
- **專案功能**：完整 RBAC + Audit Log 切面
- **交付**：5 種角色權限可分流
- **Git commit**：`feat: add RBAC roles and AOP-based audit log`

### 第 12 週：HTML、CSS、JavaScript、Dashboard 基礎
- **本週主題**：前端基礎與 Tailwind
- **巨匠對應**：互動式 UI 網頁程式設計（HTML/CSS/JS 部分）
- **技術重點**：HTML5、Flexbox/Grid、fetch API、Tailwind
- **CEX 場景**：Dashboard 雛形
- **案例研究**：OKX Product Ops 用的指標公開分享
- **專案功能**：純 HTML 版 Growth Funnel Dashboard
- **交付**：能在瀏覽器看到漏斗數字
- **Git commit**：`feat: add static HTML dashboard prototype`

### 第 13 週：React / TypeScript 前端串接
- **本週主題**：React、Vite、TypeScript、Recharts
- **巨匠對應**：互動式 UI 網頁程式設計（前端整合）
- **技術重點**：useState/useEffect、axios、Recharts
- **CEX 場景**：Growth、Trading、Revenue 三個 Dashboard
- **案例研究**：**Bitget** Affiliate 計畫公開頁
- **專案功能**：完整前端 Dashboard
- **交付**：可以在 localhost 看到圖表
- **Git commit**：`feat: add React + TypeScript dashboard with Recharts`

### 第 14 週：交易所知識補強週
- **本週主題**：把所有 CEX 業務名詞補完
- **技術重點**：（本週技術較少，重在補商業知識）
- **CEX 知識（必看）**：Spot/Futures/Perpetual/Funding Rate/Open Interest/Liquidation/AUM/Maker-Taker/Order Book/Slippage
- **案例研究**：Bitget Copy Trading 規則細節
- **專案功能**：在 README 加 Glossary 區、補 Copy Trading Mock 模組
- **交付**：能用 5 分鐘對外講清楚 Spot 與 Futures 差別
- **Git commit**：`docs: add CEX glossary + feat: add copy trading mock module`

### 第 15 週：Docker、部署、Swagger、README
- **本週主題**：能讓人線上看到作品
- **巨匠對應**：程式設計專題實作（部署部分）
- **技術重點**：Dockerfile、docker-compose、Render/Railway/Fly.io 部署、Swagger UI
- **CEX 場景**：把作品變成可分享的 URL
- **案例研究**：五大交易所 Benchmark 整合 Dashboard
- **專案功能**：線上可訪問版本 + Swagger 文件
- **交付**：一個公開 URL、一份完整 README、API 文件可看
- **Git commit**：`chore: add Docker setup, deploy to Render, complete API docs`

### 第 16 週：作品集整理、履歷包裝、面試說明稿
- **本週主題**：把 15 週成果包裝成求職彈藥
- **技術重點**：README 頁、Demo 影片、簡報
- **CEX 知識**：再背過一輪面試常考名詞
- **案例研究**：五大交易所整合面試說明稿
- **專案功能**：在 GitHub 建一份精美 README + 錄一支 3 分鐘 Demo 影片
- **交付**：履歷上線、LinkedIn 更新、面試說明稿背熟
- **Git commit**：`docs: final readme polish + add demo video link`

---

## 12. 每日學習紀錄模板

把這個模板存成 `daily_log/{YYYY-MM-DD}.md`：

```markdown
# {YYYY-MM-DD} 學習紀錄

## 巨匠今天教了
（一句話摘要）

## 今天是否為核心內容（A/B/C 分類）
A / B / C，原因：

## 我實際吸收
（自己消化過的版本）

## 對應交易所場景
（這個觀念用在 CEX 後台的哪裡）

## 案例研究觀察
（今天看了哪家交易所的什麼公開頁面，觀察到什麼）

## 我轉成專案的功能
（具體哪一個 module / API / 表）

## 今天完成的程式
- 檔案 1：
- 檔案 2：

## 今天 Git commit
```
feat: ...
```

## 今天卡住的問題
（什麼地方卡了、怎麼解的、還沒解的）

## 明天要做
（一句話，明天 13:00 直接接著做）
```

---

## 13. Git Commit 規範

採用 Conventional Commits（簡化版）：

```
feat: 新功能
fix: 修 bug
docs: 文件
refactor: 重構
test: 測試
chore: 雜項（依賴、設定）
style: 格式
perf: 效能
```

### 範例 commit history

```
feat: add exchange user model
feat: add deposit tracking service
feat: add trading volume API
feat: add campaign participation logic
feat: add referral conversion dashboard
feat: add exchange case study dashboard
feat: add binance-style new user funnel
feat: add okx-style campaign experiment
feat: add bybit-style earn campaign metrics
feat: add coinbase-style lifecycle funnel
feat: add bitget-style affiliate tracking
fix: prevent duplicate campaign participation
docs: update CEX learning progress
docs: add exchange case study framework
refactor: split campaign service
test: add user segmentation test
```

**紀律**：
- 每天至少 1 commit。
- 一個 commit 一件事，不要把三件事塞進一個 commit。
- commit message 用英文（求職、給工程師看的習慣）。

---

## 14. 交易所知識學習清單（白話版）

### 14.1 交易產品
- **Spot Trading（現貨）**：A 換 B，立刻成交。手續費是平台主收入之一。
- **Futures Trading（合約）**：未來某時間以某價格交易，本質上多空雙向、可加槓桿。
- **Perpetual Contract（永續合約）**：沒有到期日的合約，靠 Funding Rate 拉回現貨價格。
- **Maker / Taker**：Maker 是「掛單沒立即成交」的人，提供流動性，手續費通常較低；Taker 是「打掉別人掛單」的人，吃流動性，手續費較高。
- **Order Book（訂單簿）**：所有掛單的清單，分買單與賣單。
- **Market Order（市價單）**：立刻以市場最佳價成交。
- **Limit Order（限價單）**：指定價格才成交。
- **Trading Volume（交易量）**：一段時間內的成交額，是交易所最重要的指標之一。
- **Liquidity（流動性）**：能不能不衝擊價格地大量成交。
- **Spread（價差）**：買一價與賣一價的差距，越小代表流動性越好。
- **Slippage（滑點）**：實際成交價與預期價的差，量越大滑點越大。
- **Funding Rate（資金費率）**：永續合約特有，多空之間每 8 小時互相付費的機制。
- **Open Interest（未平倉量）**：合約市場中尚未平倉的總量。
- **Liquidation（強平）**：合約虧損達門檻被自動平倉。

### 14.2 用戶 / 合規
- **KYC（Know Your Customer）**：身份驗證，等級越高可用功能越多。
- **AML（反洗錢）**：合規監測可疑交易。
- **Deposit（入金）**：把資產轉進交易所。
- **Withdrawal（出金）**：把資產轉出交易所。

### 14.3 增長與營運
- **Referral（推薦）**：使用者推薦新用戶，通常給雙方獎勵。
- **Affiliate / IB（機構推廣商）**：類似聯盟行銷的進階版，分潤層級可深。
- **Launchpool / Earn / Staking**：把資產放進去賺利息或新幣，是 AUM 增長的核心工具。
- **Copy Trading（跟單）**：跟著高手的交易自動下單。
- **Campaign ROI**：(活動帶來的手續費收入 - 活動成本) / 活動成本。
- **Retention（留存）**：用戶第 N 天還回來的比例。
- **Cohort（同期群）**：把同一週/月註冊的用戶當一組分析。
- **User Lifecycle**：新註冊 → 啟動 → 活躍 → 沉默 → 流失。
- **AUM（Asset Under Management）**：用戶放在交易所的總資產。
- **Activation Funnel**：註冊到首次有意義行為（首交）的轉化漏斗。
- **Trading Campaign**：交易量競賽，常用來拉短期成交量。
- **Fee Rebate**：手續費返還，常用於 VIP 或推廣活動。

---

## 15. 最終作品集包裝

### 15.1 中文履歷描述（直接放上去）

> **Crypto Exchange Growth & Trading Operations Dashboard**（個人專案，2026）
>
> 自主開發的 CEX 交易所內部營運後台模擬系統。技術棧：Java Spring Boot、PostgreSQL、React/TypeScript。實作用戶分層、KYC 狀態管理、入金紀錄、現貨/合約交易紀錄、活動管理、推薦邀請追蹤、獎勵發放、手續費收入估算、Growth Funnel、Retention Cohort、Campaign ROI 等模組。內建以 Binance、OKX、Bybit、Coinbase、Bitget 公開資訊為對象的案例研究框架，將大型交易所的營運場景拆解為可實作的功能模組。
>
> 此作品為個人學習專案，與上述任一交易所均無從屬關係。
>
> GitHub: [連結]　Demo: [連結]　Tech Stack: Java 21 / Spring Boot 3 / PostgreSQL / React / TypeScript / Docker

### 15.2 英文履歷描述

> **Crypto Exchange Growth & Trading Operations Dashboard** (Personal Project, 2026)
>
> Self-built CEX-style operations dashboard simulating internal growth and trading-ops workflows. Stack: Java Spring Boot, PostgreSQL, React/TypeScript. Modules include user segmentation, KYC state management, deposit and trade records, campaign management, referral & affiliate tracking, reward distribution, fee revenue estimation, growth funnel analytics, cohort retention, and campaign ROI dashboards. Includes a public-information-based case study framework benchmarking Binance, OKX, Bybit, Coinbase, and Bitget growth & trading operations patterns.
>
> This is an independent learning project. It is not affiliated with Binance, OKX, Bybit, Coinbase, or Bitget.
>
> GitHub: [link]　Demo: [link]　Stack: Java 21 / Spring Boot 3 / PostgreSQL / React / TypeScript / Docker

### 15.3 面試說明稿（2 分鐘版本）

```
[15 秒 — 開場與動機]
我有 Web3 增長經驗（Lootex 三個月把 Twitter 從 3K 做到 100K、170 萬鏈上交易、18 萬獨立錢包）
與電商品牌增長經驗（momo 品牌增長 12 倍）。
這個作品的目的，是把這些經驗翻譯成 CEX 內部團隊看得懂的後台系統能力。

[15 秒 — 為什麼這五家]
我選 Binance、OKX、Bybit、Coinbase、Bitget 作為研究樣本，
是因為它們各自代表不同的營運切面：
Binance 是新手漏斗的標竿、Coinbase 是合規型 lifecycle、
Bybit 是 Earn 與交易活動的組合拳、OKX 偏實驗導向的 Product Ops、
Bitget 是 Affiliate 與 Copy Trading 增長。
研究只用公開資料，不宣稱掌握任何內部數據。

[30 秒 — 技術架構]
後端用 Java Spring Boot + PostgreSQL，前端用 React + TypeScript，
部署用 Docker + Render，API 文件用 Swagger 自動生成。
資料庫設計了 15 張表，覆蓋用戶、KYC、入金、交易、活動、獎勵、推薦、手續費、實驗、稽核日誌。

[30 秒 — 核心功能與指標]
最關鍵的三個模組：
第一是 Growth Funnel Dashboard，從註冊到 KYC 到首入到首交的轉化率，加上 cohort 分析。
第二是 Campaign ROI Dashboard，把活動成本除進手續費收入，回答「這活動值不值得做」。
第三是 Referral & Affiliate Tracking，這是 CEX 最重要的低成本獲客通路。

[15 秒 — 學到什麼 / 對應職位]
這個專案讓我有能力跟交易所工程團隊直接對話、看 API、提需求、驗收後台、寫 SQL 撈數據。
我要找的職位是 Growth Operations 或 Trading Campaign Operations，
這份作品就是我把過往經驗、技術理解、CEX 業務知識三者接上的證據。

[15 秒 — 收尾]
這是個人學習專案，與這五家交易所無任何從屬關係。所有研究來自公開資訊。
GitHub 與 Demo 連結都在我的履歷上。
```

**英文版背一遍，面試碰到外商可直接切換。**

---

## 16. 第一階段不要做的方向（明確排除）

| 排除項目 | 原因 |
|---|---|
| NFT marketplace 專案 | 不是 CEX 求職核心，且 NFT 賽道在 2026 已不是熱點 |
| 智能合約審計 | 是純技術職，需 1–2 年 Solidity 全職投入，跟你 Growth Ops 路線無關 |
| 真實交易撮合引擎 | 16 週做不出來，做出來也沒意義（你不是要當交易系統工程師） |
| 真實錢包託管 / 私鑰管理 | 高風險，且需要安全工程背景 |
| 真實出入金 / 真實 KYC 第三方串接 | 需要法人身份才申請得到 API，個人開發不可行 |
| 高頻交易系統 | 跟 Ops 求職無關，是 quant 賽道 |
| 量化交易策略 | 是 quant trader 路線，跟 Growth Ops 無關 |
| 深度 Solidity / Rust / ZK / MEV | 路徑遠、回報慢，跟你目標職位無關 |
| 複製任何交易所真實內部資料、商標、設計 | 法律與道德風險，且面試會被當場識破 |

**統一原則**：任何不能在 16 週內產出可面試成果、且偏離 CEX Growth/Product Ops 路線的方向，都先不做。資源有限，要打就打你勝率最高的那場仗。

---

## 17. 第一週 Day 1 互動教學任務

### 17.1 今日目標
- 把開發環境裝起來
- 跑通第一支 Java HelloWorld
- 把專案 Git repo 開好，README 寫第一版
- 認識 5 個交易所基本名詞

### 17.2 今日交易所名詞（5 個）

| 名詞 | 白話解釋 |
|---|---|
| Spot Trading | 現貨。買 BTC 就拿到 BTC，立刻成交。 |
| Futures Trading | 合約。賭未來價格，可加槓桿放大收益（與虧損）。 |
| Maker | 掛單但沒立刻成交的人，提供流動性。 |
| Taker | 主動打掉別人掛單的人，吃流動性。 |
| KYC | 身份驗證。沒過 KYC 通常無法入金或限額很低。 |

### 17.3 環境安裝清單

```bash
# 1. JDK 21（建議用 SDKMAN 安裝）
curl -s "https://get.sdkman.io" | bash
sdk install java 21.0.5-tem

# 2. IntelliJ IDEA Community Edition
# https://www.jetbrains.com/idea/download/

# 3. PostgreSQL（用 Docker 跑最快）
docker run --name cex-postgres \
  -e POSTGRES_PASSWORD=cex_dev \
  -e POSTGRES_DB=cex_ops \
  -p 5432:5432 \
  -d postgres:16

# 4. Git 已裝（macOS 內建）

# 5. Node.js 20（前端用）
sdk install nodejs 20.18.0
```

### 17.4 Java 最小範例：列印交易所基本資訊

建立 `src/main/java/com/pizza/cexops/Day1.java`：

```java
package com.pizza.cexops;

public class Day1 {
    public static void main(String[] args) {
        // 第一個變數：交易所名字
        String exchangeName = "Independent Learning CEX";

        // 第二個變數：用戶數量
        int totalUsers = 100_000;

        // 第三個變數：是否啟動新手活動
        boolean newUserCampaignActive = true;

        // 印出基本資訊
        System.out.println("========================================");
        System.out.println("Exchange: " + exchangeName);
        System.out.println("Total Users: " + totalUsers);
        System.out.println("New User Campaign Active: " + newUserCampaignActive);
        System.out.println("========================================");

        // 計算第一個業務數字：假設 KYC 通過率 60%
        int kycApproved = (int) (totalUsers * 0.6);
        System.out.println("KYC Approved Users: " + kycApproved);
    }
}
```

跑一次：

```bash
cd src/main/java
javac com/pizza/cexops/Day1.java
java com.pizza.cexops.Day1
```

預期輸出：
```
========================================
Exchange: Independent Learning CEX
Total Users: 100000
New User Campaign Active: true
========================================
KYC Approved Users: 60000
```

### 17.5 互動練習

請改寫 `Day1.java`，達成以下三件事：

1. 多印一行：總入金（USDT），假設每位 KYC 通過用戶平均入金 200 USDT
2. 多印一行：估算的活動成本（假設活動發 5 USDT 給每位首入用戶，且首入率 70%）
3. 多印一行：估算的活動 ROI（假設手續費收入 = 活動帶來首入用戶數 × 平均入金 × 0.001）

完成後 commit：

```bash
git add .
git commit -m "feat: day1 — exchange basics with kyc, deposit, campaign roi calc"
```

### 17.6 專案任務（Day 1 結束前要完成）

- [ ] GitHub repo 建好，名稱：`crypto-exchange-growth-ops-dashboard`
- [ ] README.md 第一版寫好（包含：專案定位 1 段 + 獨立聲明 1 段 + 預計技術棧 + 預計 16 週進度）
- [ ] 建立資料夾結構：
  ```
  /
  ├── README.md
  ├── CEX_LEARNING_PLAN.md（這份文件）
  ├── backend/        （Spring Boot 之後放這）
  ├── frontend/       （React 之後放這）
  ├── case_studies/   （五大交易所研究筆記）
  │   ├── binance.md
  │   ├── okx.md
  │   ├── bybit.md
  │   ├── coinbase.md
  │   └── bitget.md
  ├── daily_log/      （每日紀錄）
  └── docs/           （API、ERD 等文件）
  ```
- [ ] 第一份 daily log 寫完：`daily_log/{今天日期}.md`

### 17.7 Git Commit 建議

Day 1 預期會有 3 個 commit：

```
chore: init project and create directory structure
docs: add README v0.1 and CEX_LEARNING_PLAN.md
feat: day1 — exchange basics with kyc, deposit, campaign roi calc
```

### 17.8 明日銜接任務（Day 2）

明天主題：**變數型別、運算式、條件判斷**

- 用 `double` / `BigDecimal` 處理金額（為什麼不用 float）
- 寫一個 `if/else` 判斷使用者屬於哪個 VIP 等級（依 30 天交易量）
- 把 Day 1 的計算邏輯抽成方法（method）

明天 13:00 的第一句話應該是：「打開 IntelliJ，把 Day1.java 拆成 ExchangeStats 類別，並把計算抽成方法。」

---

## 附錄 A：常用工具與資源

- **IDE**：IntelliJ IDEA Community
- **DB 客戶端**：DBeaver Community
- **API 測試**：Bruno（Postman 開源替代）
- **AI 助手**：Claude Code、Cursor（你已熟）
- **Java 學習資源**：Baeldung、Spring 官方文件
- **Spring Boot 教材**：Spring Initializr、Spring Boot Reference Guide
- **PostgreSQL**：官方文件 + DBeaver 內建 SQL Editor
- **React**：React 官方教程、Vite docs
- **Recharts**：recharts.org（做 Dashboard 很順）

## 附錄 B：建議的每週 Review

每週日晚上 30 分鐘 self-review：
1. 本週完成幾個 commit？符合預期嗎？
2. 案例研究筆記有沒有補上？
3. 巨匠課程作業有沒有積壓？
4. 明顯卡住的觀念是什麼？下週要怎麼解？
5. 履歷上現在能寫的一句話是什麼？是否有進步？

---

**最後一句話**：

這份計畫的成功不是「Java 學得多深」，是「16 週後你能不能拿這個作品對交易所招聘主管講一個讓他想叫你來面試的 2 分鐘故事」。每天的選擇都用這個標準篩選。
