# Business Monitor API – 規格 v0.1

## 1) 基本資訊

| 項目           | 說明                                                          |
| ------------ | ----------------------------------------------------------- |
| Base URL     | `https://api.cafeca.com/business-monitor`                   |
| 版控策略         | 路徑加版本：`/v1/...`；破壞性變更升至 `/v2`                               |
| 格式           | JSON（UTF-8），時間 `ISO-8601`（UTC+0）                            |
| Content-Type | `application/json; charset=utf-8`                           |
| 認證           | JWT：`Authorization: Bearer <token>`；**公開查詢免登入**；寫入/按讚/分享需登入 |
| Rate-Limit   | 匿名 `60 req/min`；已授權 `600 req/min`（超量回 `429`）                |
| 分頁           | 預設 `page=1&pageSize=20`，最大 `pageSize=100`                   |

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

/** Basic 頁面聚合 */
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
  sharesHeld: DecimalString | null;      // 比例字串，例如 "0.5"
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

export type NewsSource = {
  name: string;                    // 媒體名稱（如：Bloomberg）
  domain: string;                  // 來源網域（如：bloomberg.com）
  logoUrl?: string | null;         // 選填：媒體 Logo
};

export type NewsItem = {
  id: string;                      // 穩定識別（建議用 source+url 的 hash）
  title: string;
  summary: string;                 // 1~3 段內文摘要（純文字）
  url: string;                     // 外部新聞連結
  imageUrl?: string | null;        // 首圖
  source: NewsSource;
  publishedAt: string;             // ISO-8601
  category?: string | null;        // 選填：產業/主題分類
  language?: string;               // 例如 'zh' | 'en'
};

/** Operations 區塊 */
export type TradeRow = {
  year: number;
  month: string;                 // e.g. "2025-03"
  totalImportUSD: DecimalString;
  totalExportUSD: DecimalString;
};

export type TenderRow = {
  projectTitle: string;
  agencyName: string;
  awardDate: string;             // YYYY-MM-DD
  awardAmount: DecimalString | null;
  awarded: boolean;
};

export type TrademarkRow = {
  name: string;
  applicationNo: string;
  status: string;
  imageUrl: string | null;
};

export type PatentRow = {
  title: string;
  applicationNo: string;
  kind?: string;
  date: string;                  // YYYY-MM-DD
  status?: string;
};

export type PoliticalRow = {
  event: string;
  amount: DecimalString;
  date: string;                  // YYYY-MM-DD
  recipient?: string;
};

/** Flags 頁籤 */
export type FlagItem = {
  date: string;                  // YYYY-MM-DD
  title: string;
  level: number;                 // 1–5
  sourceUrl?: string;
};

/** Discussion（留言） */
export type AnnouncementItem = {
  date: string;                  // YYYY-MM-DD
  title: string;
  url?: string;
};

export type CommentItem = {
  id: number;
  userName: string;
  userAvatar?: string | null;
  content: string;
  createdAt: string;             // ISO-8601
  likes: number;
  comments: number;              // 回覆數
  shares: number;
  // （可選）是否由本人按讚（若已登入）
  likedByMe?: boolean;
};

export type CreateCommentBody = {
  content: string;               // 1..2000 字
};

export type CreateReplyBody = {
  content: string;               // 1..2000 字
  parentId: number;              // 要回覆的留言 id
};
```

---

## 5) 端點

> 下面所有 `payload` 皆包在 `ApiResponse<T>` 中回傳。

### 5.1 Autocomplete

```
GET /v1/autocomplete
```

**Query**

| 參數    | 型別     | 必要 | 說明            |
| ----- | ------ | -- | ------------- |
| q     | string | ✅  | 關鍵字（建議 ≥ 2 字） |
| limit | number |    | 預設 10，最大 20   |

**200**

```ts
type AutocompleteResponse = ApiResponse<ReadonlyArray<AutocompleteItem>>;
```

---

### 5.2 公司搜尋（清單卡片）

```
GET /v1/companies/search
```

**Query**

| 參數       | 型別     | 必要 | 說明                        |
| -------- | ------ | -- | ------------------------- |
| q        | string | ✅  | 名稱或統編（支援 ILIKE / trigram） |
| page     | number |    | 預設 1                      |
| pageSize | number |    | 預設 20，最大 100              |

**200**

```ts
type CompaniesSearchPayload = Paginated<CompanyCard>;
type CompaniesSearchResponse = ApiResponse<CompaniesSearchPayload>;
```

---

### 5.3 首頁區塊

```
GET /v1/companies/new?limit=10
GET /v1/companies/most-viewed?limit=10
POST /v1/companies/:id/view        // 記一次瀏覽（去重：ip/session/日）
```

**200**

```ts
type CompanyListResponse = ApiResponse<ReadonlyArray<CompanyCard>>;
type VoidResponse = ApiResponse<null>;
```

---

### 5.4 公司詳細 – Basic

```
GET /v1/companies/:id/basic
```

**200**

```ts
type CompanyBasicPayload = {
  card: CompanyBasicCard;
  investors: ReadonlyArray<InvestorItem>;
  businessScopes: ReadonlyArray<BusinessScopeItem>;
  history: ReadonlyArray<HistoryItem>;
  related: ReadonlyArray<RelatedCompanyItem>;
};
type CompanyBasicResponse = ApiResponse<CompanyBasicPayload>;
```

---

### 5.5 公司詳細 – Market Info

```
GET /v1/companies/:id/market?range=7d|1m|3m|6m|1y&limit=override
```

> `limit` 可覆蓋預設（內部會 clamp 10..365）

**200**

```ts
type CompanyMarketResponse = ApiResponse<MarketPayload>;
```

---

### 5.6 公司新聞（News）

> 對應 UI：Market Info 頁籤下方的「News」卡列表與「See More」。

```
GET /v1/companies/:id/news?q=&from=&to=&page=&pageSize=&sort=&lang=&source=
```

**Query**

| 參數         | 型別     | 必要 | 說明                                                  |
| ---------- | ------ | -- | --------------------------------------------------- |
| `q`        | string |    | 關鍵字（標題/摘要全文 LIKE 或由後端搜尋服務處理）                        |
| `from`     | string |    | 起始時間（ISO-8601；不含則不限）                                |
| `to`       | string |    | 結束時間（ISO-8601；不含則不限）                                |
| `page`     | number |    | 預設 1                                                |
| `pageSize` | number |    | 預設 10，最大 50（列表頁建議 20，首頁區塊使用 limit=3 可改用 `See also`） |
| `sort`     | enum   |    | `newest`（預設） \| `relevance`                         |
| `lang`     | string |    | 語言過濾（如 `zh`、`en`）                                   |
| `source`   | string |    | 來源網域過濾（如 `bloomberg.com`），可重覆帶多個（多值 query）          |

**200**

```ts
type CompanyNewsResponse = ApiResponse<Paginated<NewsItem>>;
```

**成功範例**

```json
{
  "powerby": "BusinessMonitor api 1.0.0",
  "success": true,
  "code": "OK",
  "message": "OK",
  "payload": {
    "items": [
      {
        "id": "bloomberg.com|/news/abc123",
        "title": "Local Community Rallies to Support New Park Initiative",
        "summary": "Following months of spirited public debate...",
        "url": "https://news.example.com/article/abc123",
        "imageUrl": "https://img.example.com/abc123.jpg",
        "source": { "name": "Example News", "domain": "news.example.com", "logoUrl": null },
        "publishedAt": "2025-07-22T09:00:00Z",
        "category": "Community",
        "language": "en"
      }
    ],
    "page": 1,
    "pageSize": 3,
    "total": 128,
    "pages": 43,
    "hasNext": true,
    "hasPrev": false
  }
}
```

> 備註
>
> * **關聯邏輯**：後端以公司名稱/別名/統編與新聞索引（標題/內文/標籤）做關聯；亦可使用事先整理的 `news_company` 關聯表。
> * **See More**：點擊後導向公司新聞列表頁，呼叫同一支 API 但 `pageSize=20`。
> * **外部連結**：前端以 `url` 於新分頁開啟；若之後需要出站追蹤，可另增 `GET /v1/news/:id/resolve` 做 302 轉址並記錄點擊。

---

### 5.7 公司詳細 – Operations

```
GET /v1/companies/:id/operations/trade?year=YYYY&page&pageSize
GET /v1/companies/:id/operations/tenders?page&pageSize
GET /v1/companies/:id/operations/trademarks?page&pageSize
GET /v1/companies/:id/operations/patents?page&pageSize
GET /v1/companies/:id/operations/political-contributions?page&pageSize
GET /v1/companies/:id/operations/political-donations?page&pageSize
```

**200**

```ts
type TradeResponse      = ApiResponse<Paginated<TradeRow>>;
type TenderResponse     = ApiResponse<Paginated<TenderRow>>;
type TrademarkResponse  = ApiResponse<Paginated<TrademarkRow>>;
type PatentResponse     = ApiResponse<Paginated<PatentRow>>;
type PoliticalResponse  = ApiResponse<Paginated<PoliticalRow>>;
```

---

### 5.8 公司詳細 – Financial Report（iframe）

```
POST /v1/companies/:id/reports/iframe
```

**Body**

```ts
type ReportKind =
  | 'balance_sheet'
  | 'cash_flow'
  | 'income_statement'
  | 'profitability'
  | 'investment_advisory'
  | 'solvency';

type IframeRequestBody = {
  report: ReportKind;
  period?: string; // YYYY | YYYY-Qn | YYYY-MM-DD
};
```

**200**

```ts
type IframeSignedUrl = { url: string; expiresAt: string /* ISO-8601 */ };
type IframeResponse = ApiResponse<IframeSignedUrl>;
```

> 需登入（401）。建議增加 CSP：`frame-src <report-origin>`。

---

### 5.9 公司詳細 – Flags

```
GET /v1/companies/:id/flags?type=red|green&page&pageSize
```

**200**

```ts
type CompanyFlagsResponse = ApiResponse<Paginated<FlagItem>>;
```

---

### 5.10 公司詳細 – Discussion（留言）

#### 5.10.1 Important Announcements（左側清單）

```
GET /v1/companies/:id/announcements?limit=20
```

**200**

```ts
type AnnouncementsResponse = ApiResponse<ReadonlyArray<AnnouncementItem>>;
```

---

#### 5.10.2 列表（右側留言牆）

```
GET /v1/companies/:id/comments?q=&sort=newest|oldest|most_liked&page&pageSize
```

**Query**

| 參數       | 型別     | 必要 | 說明             |
| -------- | ------ | -- | -------------- |
| q        | string |    | 內容關鍵字（全文 LIKE） |
| sort     | enum   |    | 預設 `newest`    |
| page     | number |    | 預設 1           |
| pageSize | number |    | 預設 20，最大 100   |

**200**

```ts
type CompanyCommentsResponse = ApiResponse<Paginated<CommentItem>>;
```

---

#### 5.10.3 新增留言 / 回覆

```
POST /v1/companies/:id/comments
```

**Body**

```ts
type CreateCommentRequest = CreateCommentBody | CreateReplyBody;
```

**201**

```ts
type CreateCommentResponse = ApiResponse<CommentItem>;
```

> 需登入（401）。限制速率建議：`10 req/min`。內容 1–2000 字，支援換行，不支援 HTML。

---

#### 5.10.4 按讚 / 取消讚（idempotent toggle）

```
POST /v1/comments/:commentId/like
```

**200**

```ts
type LikePayload = { liked: boolean; likes: number };
type LikeResponse = ApiResponse<LikePayload>;
```

> 需登入（401）。重複呼叫會在「讚 / 取消」間切換。

---

#### 5.10.5 分享計數（單純加一）

```
POST /v1/comments/:commentId/share
```

**200**

```ts
type SharePayload = { shares: number };
type ShareResponse = ApiResponse<SharePayload>;
```

> 需登入（401）。如需嚴謹可加 `Idempotency-Key`，此版先不實作。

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

* **所有金額/比率**以**字串**回傳（`DecimalString`），前端展示時再格式化。
* **時間**統一 ISO-8601（UTC+0）；僅展示日的欄位使用 `YYYY-MM-DD`。
* **列表統計**（like / comments / shares）為整數；`likedByMe` 僅在已登入情況提供。
* **快取建議**：

  * `GET /companies/new`、`/most-viewed`：`s-maxage=60, stale-while-revalidate=300`
  * `GET /companies/:id/market`：`s-maxage=30`
  * 其他 GET 預設 `no-store`，由前端自行快取。
* **權限**：查詢免登入；留言/按讚/分享/iframe 需登入。

---

## 8) Route 

```
src/app/api/v1/autocomplete/route.ts
src/app/api/v1/companies/search/route.ts
src/app/api/v1/companies/new/route.ts
src/app/api/v1/companies/most-viewed/route.ts
src/app/api/v1/companies/[id]/view/route.ts           // POST
src/app/api/v1/companies/[id]/basic/route.ts
src/app/api/v1/companies/[id]/market/route.ts
src/app/api/v1/companies/[id]/news/route.ts
src/app/api/v1/companies/[id]/operations/trade/route.ts
src/app/api/v1/companies/[id]/operations/tenders/route.ts
src/app/api/v1/companies/[id]/operations/trademarks/route.ts
src/app/api/v1/companies/[id]/operations/patents/route.ts
src/app/api/v1/companies/[id]/operations/political-contributions/route.ts
src/app/api/v1/companies/[id]/operations/political-donations/route.ts
src/app/api/v1/companies/[id]/reports/iframe/route.ts // POST
src/app/api/v1/companies/[id]/announcements/route.ts
src/app/api/v1/companies/[id]/comments/route.ts       // GET~, POST~
~src/app/api/v1/comments/[commentId]/like/route.ts     // POST~
~src/app/api/v1/comments/[commentId]/share/route.ts    // POST~
```

