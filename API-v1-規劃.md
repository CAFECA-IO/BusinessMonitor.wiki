# Business Monitor API – 規格 v0.1

## 1) 基本資訊

| 項目           | 說明                                                   |
| ------------ | ---------------------------------------------------- |
| Base URL     | `https://api.cafeca.com/business-monitor`            |
| 版控策略         | `/v1/...`；破壞性變更升至 `/v2`                              |
| 格式           | JSON（UTF-8），時間 `ISO-8601`（UTC+0）                     |
| Content-Type | `application/json; charset=utf-8`                    |
| 認證           | JWT：`Authorization: Bearer <token>`；公開查詢免登入，寫入/刪除需登入 |
| Rate-Limit   | 匿名 60 req/min；已授權 600 req/min（超量 429）                |
| 分頁           | 預設 `page=1&pageSize=20`，最大 `pageSize=100`            |

---

## 2) 統一回應包裝

```ts
export type ApiCode =
  | 'OK'
  | 'VALIDATION_ERROR'
  | 'UNAUTHENTICATED'
  | 'FORBIDDEN'
  | 'NOT_FOUND'
  | 'SERVER_ERROR';

export type ApiResponse<T> = {
  powerby: 'BusinessMonitor api 1.0.0';
  success: boolean;
  code: ApiCode;          // 成功固定 'OK'
  message: string;        // 人類可讀訊息
  payload: T | null;      // 失敗時為 null
};
```

**成功例**

```json
{
  "powerby": "BusinessMonitor api 1.0.0",
  "success": true,
  "code": "OK",
  "message": "List fetched successfully",
  "payload": { /* data */ }
}
```

**失敗例**

```json
{
  "powerby": "BusinessMonitor api 1.0.0",
  "success": false,
  "code": "VALIDATION_ERROR",
  "message": "q is required",
  "payload": null
}
```

---

## 3) 通用型別（前後端共享）

```ts
// 排序（如無排序可省略）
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

// 泛型分頁容器（payload 內部實際資料形狀）
export type Paginated<TItem> = {
  items: ReadonlyArray<TItem>;
} & Pagination;
```

---

## 4) 資源型別

```ts
export type TrendPoint = { date: string; close: string }; // 近 30 筆，由舊到新

export type CompanyCard = {
  id: number;
  name: string;
  registrationNo: string;
  logoUrl: string | null;
  status: string | null;
  foreignCompanyName: string | null;
  address: string | null;
  flags: { green: number; red: number };  // flag_value >0 視為綠旗；<0 視為紅旗
  market: {
    last: string | null;      // 最新收盤價（字串，避免浮點誤差）
    change: string | null;    // 與前一筆差額（字串，兩位小數）
    changePct: string | null; // 漲跌幅百分比（字串，兩位小數；不含 % 符號）
    sparkline: TrendPoint[];
  };
};

export type AutocompleteItem = {
  id: number;
  name: string;
  registrationNo: string;
  logoUrl: string | null;
};
```

---

## 5) 端點

### 5.1 Autocomplete

`GET /v1/autocomplete`

**Query**

| 參數      | 型別     | 必要 | 說明            |
| ------- | ------ | -- | ------------- |
| `q`     | string | ✅  | 關鍵字（建議長度 ≥ 2） |
| `limit` | number |    | 預設 10，最大 20   |

**200**

```ts
type AutocompletePayload = AutocompleteItem[];
type AutocompleteResponse = ApiResponse<AutocompletePayload>;
```

**成功範例**

```json
{
  "powerby":"BusinessMonitor api 1.0.0",
  "success":true,
  "code":"OK",
  "message":"OK",
  "payload":[
    {"id":12,"name":"Future Tech Group","registrationNo":"23456789","logoUrl":"..."}
  ]
}
```

---

### 5.2 公司搜尋（清單卡片）

`GET /v1/companies/search`

**Query**

| 參數         | 型別     | 必要 | 說明                                       |
| ---------- | ------ | -- | ---------------------------------------- |
| `q`        | string | ✅  | 名稱/統編。短字與中文走 ILIKE；一般走 trigram + 統編前綴/全等 |
| `page`     | number |    | 預設 1                                     |
| `pageSize` | number |    | 預設 20，最大 100                             |

**200**

```ts
export type CompaniesSearchPayload = Paginated<CompanyCard>;
export type CompaniesSearchResponse = ApiResponse<CompaniesSearchPayload>;
```

**成功範例**

```json
{
  "powerby":"BusinessMonitor api 1.0.0",
  "success":true,
  "code":"OK",
  "message":"List fetched successfully",
  "payload":{
    "items":[
      {
        "id":12,
        "name":"Forward Thinking Systems",
        "registrationNo":"49374028",
        "logoUrl":"https://…/logo.png",
        "status":"active",
        "foreignCompanyName":null,
        "address":"Taipei …",
        "flags":{"green":2,"red":2},
        "market":{
          "last":"17.50",
          "change":"0.05",
          "changePct":"0.26",
          "sparkline":[
            {"date":"2025-07-01","close":"17.00"},
            {"date":"2025-07-02","close":"17.10"}
          ]
        }
      }
    ],
    "page":1,
    "pageSize":10,
    "total":325,
    "pages":33,
    "hasNext":true,
    "hasPrev":false
  }
}
```

**404**

```json
{"powerby":"BusinessMonitor api 1.0.0","success":false,"code":"NOT_FOUND","message":"No companies found","payload":null}
```

> 備註
>
> * 清單每家公司回傳近 30 筆 `sparkline`；`last/change/changePct` 由後端計算好。
> * `flags` 來自 `risk_flag`：`flag_value > 0 → green`；`flag_value < 0 → red`。
> * 金額/比率以 **字串** 回傳，避免 JS 浮點誤差。

---

### 5.3 公司詳細 – Basic

`GET /v1/companies/{id}/basic`

> 型別與欄位依 UI 最終確定後補；此端點聚合 `company` 基本資料、投資人、營業項目、沿革、關聯公司等。

（其餘 `/market`、`/operations`、`/financial`、`/flags` 分頁依此模式延伸。）

---

## 6) 狀態碼對照

| HTTP | 說明            |
| ---- | ------------- |
| 200  | 成功            |
| 201  | 建立成功          |
| 204  | 成功但無內容        |
| 400  | 參數錯誤/驗證失敗     |
| 401  | 未登入或 Token 失效 |
| 403  | 已登入但權限不足      |
| 404  | 資源不存在         |
| 409  | 資源衝突          |
| 429  | 超出 Rate-Limit |
| 500  | 伺服器錯誤         |

---

