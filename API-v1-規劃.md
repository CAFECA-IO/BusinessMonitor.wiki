# Business Monitor API – 初版規格（v0.2）

> 本文件供 **PM / 前端 / QA** 對齊，落版後再轉 OpenAPI（Swagger/ReDoc）。

## 1. 基本資訊

| 項目           | 說明                                                    |
| ------------ | ----------------------------------------------------- |
| Base URL     | `https://api.cafeca.com/business-monitor`             |
| 版本策略         | `/v1/...`；破壞性調整升到 `/v2`                               |
| 資料格式         | JSON（UTF-8），時間 `ISO-8601`（UTC+0）                      |
| Content-Type | `application/json; charset=utf-8`                     |
| 認證           | JWT（`Authorization: Bearer <token>`）。公開查詢免登入，寫入/刪除須登入 |
| Rate-Limit   | 匿名：60 req/min；登入：600 req/min（超量 429）                  |
| Pagination   | 預設 `page=1&pageSize=20`，最大 `pageSize=100`             |

---

## 2. 統一回應包裝

所有端點回傳以下五個欄位，方便 FE/APP 共用攔截器。

```ts
export type ApiCode =
  | 'OK'
  | 'VALIDATION_ERROR'
  | 'UNAUTHENTICATED'
  | 'FORBIDDEN'
  | 'NOT_FOUND'
  | 'SERVER_ERROR';

export type ApiResponse<T> = {
  powerby: string;      // 固定 'BusinessMonitor api 1.0.0'
  success: boolean;     // true|false
  code: ApiCode;        // 成功固定 'OK'
  message: string;      // 人類可讀訊息
  payload: T | null;    // 失敗時為 null
};
```

**成功示例**

```json
{
  "powerby": "BusinessMonitor api 1.0.0",
  "success": true,
  "code": "OK",
  "message": "List fetched successfully",
  "payload": { /* data */ }
}
```

**失敗示例（參數錯誤）**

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

## 3. 端點一覽（v1）

| 類別   | Path                       | Method     | 描述          |
| ---- | -------------------------- | ---------- | ----------- |
| 共用   | `/autocomplete`            | `GET`      | 名稱/統編即時提示   |
| 公司列表 | `/companies/search`        | `GET`      | 搜尋與分頁（清單卡片） |
| 公司詳細 | `/companies/{id}/basic`    | `GET`      | 基本資料分頁      |
| 公司詳細 | `/companies/{id}/market`   | `GET`      | 市場資訊分頁      |
| 公司留言 | `/companies/{id}/comments` | `GET/POST` | 讀取/新增留言     |
| 留言互動 | `/comments/{id}/like`      | `POST`     | 按讚/撤銷       |

> OAuth/DID 登入流程同前版 (v0.1-A)，此處略。

---

## 4. 型別定義（前後端共享）

> 放在 `src/types/api.ts` 供 FE/BE 共用（無 `any`）。

```ts
// 通用
export type Pagination = {
  page: number;
  pageSize: number;
  total: number;
  pages: number;
};

// 公司清單卡片（供 /companies/search）
export type TrendPoint = { date: string; close: string };

export type CompanyCard = {
  id: number;
  name: string;
  registrationNo: string;
  logoUrl: string | null;
  status: string | null;
  foreignCompanyName: string | null;
  address: string | null;
  flags: { green: number; red: number };
  market: {
    last: string | null;       // 最新收盤價
    change: string | null;     // 與前一筆差額（小數兩位字串）
    changePct: string | null;  // 漲跌幅（%），不含符號
    sparkline: TrendPoint[];   // 近 30 筆由舊至新
  };
};

// /companies/search 成功回傳
export type CompaniesSearchPayload = {
  total: number;
  page: number;
  pageSize: number;
  items: CompanyCard[];
};

// /autocomplete
export type AutocompleteItem = {
  id: number;
  name: string;
  registrationNo: string;
  logoUrl: string | null;
};
export type AutocompletePayload = AutocompleteItem[];
```

---

## 5. 端點詳細

### 5.1 Autocomplete – `GET /v1/autocomplete`

**Query**

| 參數      | 型別     | 必要 | 說明                  |
| ------- | ------ | -- | ------------------- |
| `q`     | string | ✅  | 關鍵字（建議 FE 送出長度 ≥ 2） |
| `limit` | number |    | 預設 10，最大 20         |

**200 成功**

```json
{
  "powerby": "BusinessMonitor api 1.0.0",
  "success": true,
  "code": "OK",
  "message": "OK",
  "payload": [
    { "id": 12, "name": "Forward Thinking Systems", "registrationNo": "49374028", "logoUrl": "..." }
  ]
}
```

---

### 5.2 公司搜尋 – `GET /v1/companies/search`

**Query**

| 參數         | 型別     | 必要 | 說明                                    |
| ---------- | ------ | -- | ------------------------------------- |
| `q`        | string | ✅  | 名稱/統編（支援 ILIKE、Trigram 模糊比對；統編 8 碼優先） |
| `page`     | number |    | 預設 1                                  |
| `pageSize` | number |    | 預設 20，最大 100                          |

**200 成功（回傳符合 UI 的卡片欄位）**

```jsonc
{
  "powerby": "BusinessMonitor api 1.0.0",
  "success": true,
  "code": "OK",
  "message": "List fetched successfully",
  "payload": {
    "total": 325,
    "page": 1,
    "pageSize": 10,
    "items": [
      {
        "id": 12,
        "name": "Forward Thinking Systems",
        "registrationNo": "49374028",
        "logoUrl": "https://…/logo.png",
        "status": "active",
        "foreignCompanyName": null,
        "address": "3F-6, No. 2, Lane 150, Section 5, Xinyi Road, Xinyi District, Taipei City, Taiwan",
        "flags": { "green": 2, "red": 2 },
        "market": {
          "last": "17.50",
          "change": "0.05",
          "changePct": "0.26",
          "sparkline": [
            { "date": "2025-07-01", "close": "17.00" },
            { "date": "2025-07-02", "close": "17.10" }
            // ... 共 30 筆，由舊到新
          ]
        }
      }
    ]
  }
}
```

**404 無資料**

```json
{ "powerby":"BusinessMonitor api 1.0.0","success":false,"code":"NOT_FOUND","message":"No companies found","payload":null }
```

> 實作重點（後端已完成）
>
> 1. `company.name` 採 trigram + ILIKE；`registration_no` 支援前綴/全等；短關鍵字只走 ILIKE。
> 2. 清單每家公司附上：近 30 筆走勢（由舊到新），並推導 `last / change / changePct`。
> 3. 紅/綠旗數量來自 `risk_flag`：`flag_value > 0 => green`、`flag_value < 0 => red`。
> 4. 查詢已建立必要索引（`name trigram`、`parent_reg_no`、`representative trigram`、`business_items GIN`…），以 600 萬筆為目標容量最佳化。

---

### 5.3 公司詳細 – Basic – `GET /v1/companies/{id}/basic`

**200 成功（摘要）**

```jsonc
{
  "powerby": "BusinessMonitor api 1.0.0",
  "success": true,
  "code": "OK",
  "message": "OK",
  "payload": {
    "company": {
      "id": 12,
      "name": "Forward Thinking Systems",
      "registrationNo": "49374028",
      "representative": "王小明",
      "establishedDate": "2025-06-11",
      "address": "…",
      "websiteUrl": "…",
      "status": "active",
      "organizationType": "Company Limited by Shares",
      "businessItems": [/* … */]
    },
    "investors": [
      { "name": "Joyce Wu", "position": "Chairman", "shareRatio": "0.03" }
    ],
    "businessScopes": [
      { "code": "I301010", "description": "Information Software Services" }
    ],
    "histories": [
      { "date": "2025-06-12", "type": "增資", "detail": "…" }
    ],
    "relatedCompanies": [
      { "registrationNo": "20348475", "name": "NextGen Innovations", "relation": "子公司" }
    ]
  }
}
```

> 其他分頁（market / operations / financial / flags）可比照此格式分段傳遞，必要時再補型別。

---

## 6. 狀態碼對照

| HTTP | 說明            |
| ---- | ------------- |
| 200  | 成功            |
| 201  | 建立成功          |
| 204  | 成功但無內容        |
| 400  | 參數錯誤（驗證失敗）    |
| 401  | 未登入或 Token 失效 |
| 403  | 已登入但權限不足      |
| 404  | 資源不存在         |
| 409  | 資源衝突（重複建立）    |
| 429  | 超出 Rate-Limit |
| 500  | 伺服器錯誤         |

---

## 7. 與前端整合備註

* 清單頁只需要本規格 `CompanyCard`；其他頁面再 hit 對應分頁端點。
* `market.sparkline` 已限制 30 筆，前端可直接畫折線；`last/change/changePct` 可直接渲染右下角數字。
* `flags.green / flags.red` 對應 UI 兩個旗子數。
* 所有金額/數值/比率以**字串**回傳避免 JS 浮點誤差；前端只做顯示與樣式處理。

---

如果你要我把這份規格同步成 `OpenAPI 3.1 (YAML)` 或者幫你產生 `zod` schema（前後端共享 runtime 驗證），我可以直接產出一版給你。