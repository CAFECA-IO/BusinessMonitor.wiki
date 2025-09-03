# Business Monitor API – 規格 v0.1（updated）

## 1) 基本資訊

| 項目           | 說明                                                          |
| ------------ | ----------------------------------------------------------- |
| Base URL     | `https://api.cafeca.com/business-monitor`                   |
| 版控策略         | 路徑加版本：`/v1/...`；破壞性變更升至 `/v2`                               |
| 格式           | JSON（UTF-8），**日期字串**為 `YYYY-MM-DD`；時間統一 `ISO-8601 (UTC+0)`  |
| Content-Type | `application/json; charset=utf-8`                           |
| 認證           | JWT：`Authorization: Bearer <token>`；**公開查詢免登入**；寫入/按讚/分享需登入 |
| Rate-Limit   | 匿名 `60 req/min`；已授權 `600 req/min`（超量回 `429`）                |
| 分頁           | 預設 `page=1&pageSize=20`，最大 `pageSize=100`（參數錯誤回 `400`）      |
| 公開授權路徑       | **`/^\/api\/v1\/companies\/\d+\/operations/` 全部為 public**   |

> 備註：Validation 錯誤（包含分頁/年份/篩選值）統一回 `400` 與 `code: "VALIDATION_ERROR"`。

---

## 2) 統一回應包裝

```ts
export type ApiCode =
  | 'OK'
  | 'VALIDATION_ERROR'
  | 'UNAUTHENTICATED'
  | 'FORBIDDEN'
  | 'NOT_FOUND'
  | 'CONFLICT'
  | 'RATE_LIMITED'
  | 'SERVER_ERROR';

export type ApiResponse<T> = {
  powerby: 'BusinessMonitor api 1.0.0';
  success: boolean;
  code: ApiCode;     // 成功固定 'OK'
  message: string;   // 人類可讀訊息
  payload: T | null; // 失敗時為 null
};
```

---

## 3) 共用型別（前後端共享）

```ts
export type SortOrder = 'asc' | 'desc';
export type SortSpec = ReadonlyArray<{ sortBy: string; sortOrder: SortOrder }>;

export type Pagination = {
  page: number;      // 1-based
  pageSize: number;
  total: number;
  pages: number;
  hasNext: boolean;
  hasPrev: boolean;
  sort?: SortSpec;
  note?: string;
};

export type Paginated<TItem> = Pagination & {
  items: ReadonlyArray<TItem>;
};

// 數字以字串回傳以避免 JS 浮點誤差
export type DecimalString = string; // e.g. "1209.50"
export type BigIntString = string;  // e.g. "9876543210"
```

---

## 4) 資源型別

```ts
export type TrendPoint = { date: string; close: DecimalString }; // 由舊到新
export type Flags = { green: number; red: number };

// Cards
export type CompanyCard = {
  id: number;
  name: string;
  registrationNo: string;
  logoUrl?: string | null;
  status?: string | null;
  foreignCompanyName?: string | null;
  address?: string | null;
  flags: Flags;
  market: {
    last: DecimalString | null;
    change: DecimalString | null;
    changePct: DecimalString | null;
    sparkline: ReadonlyArray<TrendPoint>;
  };
};

export type AutocompleteItem = {
  id: number;
  name: string;
  registrationNo: string;
  logoUrl?: string | null;
};

// Basic 頁面
export type CompanyBasicCard = {
  id: number;
  name: string;
  registrationNo: string;
  logoUrl: string | null;
  representative: string | null;
  registrationCountry: string | null;
  establishedDate: string | null;        // YYYY-MM-DD
  capitalAmount: DecimalString | null;
  paidInCapital: DecimalString | null;
  capitalRanking: number | null;
  address: string | null;
  websiteUrl: string | null;
  status: string | null;
  lastUpdateTime: string;                // ISO-8601
  flags: Flags;
};

export type InvestorItem = {
  name: string;
  position: string | null;
  sharesHeld: DecimalString | null;
  representativeOfJuridicalPerson: string | null;
};
export type BusinessScopeItem = { code: string; description: string | null };
export type HistoryItem = { date: string; type: string; detail: unknown };
export type RelatedCompanyItem = {
  id: number;
  businessId: string | null;
  name: string;
  relationType: string | null;
  date: string; // YYYY-MM-DD
};

export type MarketPayload = {
  last: DecimalString | null;
  change: DecimalString | null;
  changePct: DecimalString | null;
  sparkline: ReadonlyArray<TrendPoint>;
};

// News
export type NewsSource = { name: string; domain: string; logoUrl?: string | null };
export type NewsItem = {
  id: string;
  title: string;
  summary: string;
  url: string;
  imageUrl?: string | null;
  source: NewsSource;
  publishedAt: string;   // ISO-8601
  category?: string | null;
  language?: string;
};

// Operations
export type TradeRow = {
  year: number;
  month: string;                 // e.g. "2025-03"；若 DB 為空月，回 "YYYY-00"
  totalImportUSD: DecimalString;
  totalExportUSD: DecimalString;
};
export type TenderRow = {
  projectTitle: string;
  agencyName: string | null;
  awardDate: string;             // YYYY-MM-DD（允許以 created_at 回退）
  awardAmount: DecimalString | null;
  awarded: boolean;
};
export type TrademarkRow = {
  name: string;
  applicationNo?: string | null;
  status?: string | null;
  imageUrl: string | null;       // AC：可為 null
};
export type PatentRow = {
  title: string;
  applicationNo?: string | null;
  kind?: string | null;
  date: string;                  // YYYY-MM-DD
  status?: string | null;
  description?: string | null;
};
export type PoliticalRow = {
  event: string;
  amount: DecimalString;
  date: string;                  // YYYY-MM-DD
  recipient?: string | null;
  type?: 'donation' | 'contribution'; // 資料來源區分（見資料模型說明）
};

// Flags
export type FlagItem = {
  date: string;                  // YYYY-MM-DD
  title: string;
  level: number;                 // 1–5（由 flag_value 絕對值映射）
  sourceUrl?: string;
};

// Discussion
export type AnnouncementItem = {
  date: string;                  // YYYY-MM-DD
  title: string;
  url?: string | null;
};
export type CommentItem = {
  id: number;
  userName: string | null;
  userAvatar?: string | null;
  content: string;
  createdAt: string;             // ISO-8601
  likes: number;
  comments: number;
  shares: number;
  likedByMe?: boolean;
};
export type CreateCommentBody = { content: string };
export type CreateReplyBody = { content: string; parentId: number };
```

---

## 5) 端點（payload 皆包在 `ApiResponse<T>`）

### 5.1 Autocomplete

```
GET /v1/autocomplete?q=&limit=
```

* Query：`q`（必填）、`limit`（預設 10，最大 20）
* 200：`ReadonlyArray<AutocompleteItem>`
* 快取：`s-maxage=60`

---

### 5.2 公司搜尋（清單卡片）

```
GET /v1/companies/search?q=&page=&pageSize=
```

* 200：`Paginated<CompanyCard>`
* 快取：`s-maxage=60, stale-while-revalidate=300`

---

### 5.3 首頁區塊

```
GET  /v1/companies/new?limit=10
GET  /v1/companies/most-viewed?limit=10
POST /v1/companies/:id/view        // 記一次瀏覽（去重：ip/session/日）
```

* 200：`ReadonlyArray<CompanyCard>` / `null`
* 快取：`/new`、`/most-viewed` → `s-maxage=60, stale-while-revalidate=300`

---

### 5.4 公司詳細 – Basic

```
GET /v1/companies/:id/basic
```

* 200：`{ card, investors, businessScopes, history, related }`
* 快取：`s-maxage=60`

---

### 5.5 公司詳細 – Market Info

```
GET /v1/companies/:id/market?range=7d|1m|3m|6m|1y&limit=
```

* 200：`MarketPayload`
* 快取：`s-maxage=30`

---

### 5.6 公司新聞（News）

```
GET /v1/companies/:id/news?q=&from=&to=&page=&pageSize=&sort=newest|relevance&lang=&source=
```

* **`source` 多值支援**：可用重覆 key 或逗號分隔
  例：`?source=Bloomberg&source=Reuters` 或 `?source=Bloomberg,Reuters`
* 200：`Paginated<NewsItem>`
* 快取：`s-maxage=60`

---

### 5.7 公司詳細 – Operations（**全部 public**）

```
GET /v1/companies/:id/operations/trade?year=YYYY&page=&pageSize=
GET /v1/companies/:id/operations/tenders?page=&pageSize=
GET /v1/companies/:id/operations/trademarks?page=&pageSize=
GET /v1/companies/:id/operations/patents?page=&pageSize=
GET /v1/companies/:id/operations/political-contributions?page=&pageSize=
GET /v1/companies/:id/operations/political-donations?page=&pageSize=
```

* 200：
  `TradeResponse = Paginated<TradeRow>`
  `TenderResponse = Paginated<TenderRow>`
  `TrademarkResponse = Paginated<TrademarkRow>`
  `PatentResponse = Paginated<PatentRow>`
  `PoliticalResponse = Paginated<PoliticalRow>`
* 快取：**`s-maxage=300`**
* 備註：`trade.month` 若 DB 無月，後端回 `"YYYY-00"`；`tenders.awardDate` 可用 `created_at` 回退保證為字串日期。

---

### 5.8 公司詳細 – Financial Report（iframe）

```
POST /v1/companies/:id/reports/iframe
```

* Body：`{ report: 'balance_sheet' | ...; period?: 'YYYY'|'YYYY-Qn'|'YYYY-MM-DD' }`
* 200：`{ url, expiresAt }`
* 權限：需登入
* 快取：`no-store`

---

### 5.9 公司詳細 – Flags

```
GET /v1/companies/:id/flags?type=red|green&page=&pageSize=
```

* Query：`type` 僅允許 `'red' | 'green'`（其他值驗證失敗回 400）
* 200：`Paginated<FlagItem>`
* 快取：`s-maxage=300`
* 備註：等價邏輯 `flag_value >= 0 → green；< 0 → red`，`level = |flag_value|`。

---

### 5.10 公司詳細 – Discussion

#### 5.10.1 Important Announcements（左側清單）

```
GET /v1/companies/:id/announcements?limit=20
```

* Query：`limit`（預設 20；建議 1..100）
* 200：`ReadonlyArray<AnnouncementItem>`（可回空陣列）
* 快取：`s-maxage=300`

#### 5.10.2 留言列表（右側留言牆）

```
GET /v1/companies/:id/comments?q=&sort=newest|oldest|most_liked&page=&pageSize=
```

* `sort` 為 **enum**（Zod `nativeEnum`），預設 `newest`
* 200：`Paginated<CommentItem>`
* 快取：**`no-store`**
* 備註：僅回頂層留言（`parentId = null`）；全文搜尋 `q` 於 `content`/`userName`。

> （先不做，待登入）**新增留言/回覆、按讚、分享** 見原規格：
> `POST /v1/companies/:id/comments`、`POST /v1/comments/:id/like`、`POST /v1/comments/:id/share`

---

## 6) HTTP 狀態碼對照

| HTTP | 說明            |
| ---- | ------------- |
| 200  | 成功            |
| 201  | 建立成功          |
| 204  | 成功但無內容        |
| 400  | 驗證/參數錯誤       |
| 401  | 未登入或 Token 無效 |
| 403  | 已登入但權限不足      |
| 404  | 資源不存在         |
| 409  | 資源衝突          |
| 429  | 超出 Rate-Limit |
| 500  | 伺服器錯誤         |

---

## 7) 串接備註（前端要點）

* **金額/比率**以**字串**回傳（`DecimalString`）；前端再格式化。
* **日期/時間**：僅日的欄位使用 `YYYY-MM-DD`；其他時間為 `ISO-8601 UTC+0`。
* **多值 Query**（如 `source`）：支援重覆 key 與逗號分隔兩種。
* **快取建議**：

  * Operations：`s-maxage=300`
  * Market：`s-maxage=30`
  * New/Most Viewed：`s-maxage=60, stale-while-revalidate=300`
  * Comments：`no-store`
* **權限**：查詢免登入；留言/按讚/分享/iframe 需登入。

---

## 8) Route（檔案結構）

```
src/app/api/v1/autocomplete/route.ts
✅ src/app/api/v1/companies/search/route.ts
✅ src/app/api/v1/companies/new/route.ts
✅ src/app/api/v1/companies/most-viewed/route.ts
❌ (deprecated) src/app/api/v1/companies/[id]/view/route.ts           // POST
✅ src/app/api/v1/companies/[id]/basic/route.ts
✅ src/app/api/v1/companies/[id]/market/route.ts
✅ src/app/api/v1/companies/[id]/news/route.ts
✅ src/app/api/v1/companies/[id]/operations/trade/route.ts
✅ src/app/api/v1/companies/[id]/operations/tenders/route.ts
✅ src/app/api/v1/companies/[id]/operations/trademarks/route.ts
✅ src/app/api/v1/companies/[id]/operations/patents/route.ts
✅ src/app/api/v1/companies/[id]/operations/political-contributions/route.ts
✅ src/app/api/v1/companies/[id]/operations/political-donations/route.ts
❌ (deprecated) src/app/api/v1/companies/[id]/reports/iframe/route.ts              // POST
✅ src/app/api/v1/companies/[id]/announcements/route.ts
✅ src/app/api/v1/companies/[id]/comments/route.ts                     // GET
```

---

## 9) 資料模型說明（供後端/資料團隊）

* **Political Donations / Contributions**

  * 已採 **正規化** 表 `political_contribution`（欄位：`company_id`, `event`, `type` (`donation`|`contribution`), `amount` (Decimal), `date`, `recipient?`, `source?`, timestamps）。
  * API **兩條路徑**皆讀同表，不同路徑代表不同預設/篩選或僅作語義分流；`PoliticalRow` 可含 `type` 以利前端標示。
* **Import/Export（Trade）**

  * `import_export_data.month` 可能為 `NULL` 或只有數字月份，後端一律輸出 `"YYYY-xx"`，若 `NULL` → `"YYYY-00"`；排序以 `year DESC, month DESC NULLS LAST` 的安全規則處理。
* **Tenders**

  * `award_date` 允許 `NULL`，輸出層保證字串日期，必要時回退 `created_at::date::text`。
* **Flags**

  * `flag_value >= 0 → green；< 0 → red`；輸出 `level = abs(flag_value)`。

> 若未來需要 `News` 與公司關聯的中介表，建議新增 `news_company(company_id, news_id)` 以改善準確度與查詢性能。
