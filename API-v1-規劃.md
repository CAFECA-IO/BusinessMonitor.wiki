# Business Monitor API – 初版規格（v0.1）

> 本文件為後端初步 API 規格，供 **PM / 前端 / QA** 共同討論。待細節確認後，再轉成正式 OpenAPI 檔並補齊 Swagger / ReDoc。

---

## 1. 基本資訊

| 項目           | 說明                                                               |
| ------------ | ---------------------------------------------------------------- |
| Base URL     | `https://api.cafeca.com/business-monitor`                        |
| 版本策略         | 置於路徑，例如 `/v1/…`；重大破壞性修改升版至 `/v2`                                 |
| 資料格式         | `JSON`，字串皆為 `UTF‑8`、日期採 `ISO‑8601`（UTC+0）                        |
| Content‑Type | `application/json; charset=utf-8`                                |
| 認證方式         | JWT（HTTP `Authorization: Bearer <token>`）<br>公開查詢端點可免登入，寫入／刪除需登入 |
| Rate‑Limit   | 每 IP 60 req/min；授權使用者 600 req/min（429 超量）                        |
| Pagination   | 預設 `page=1&pageSize=20`，最大 `pageSize=100`                        |

---

## 1‑A. 認證與登入

> 對照設計稿：支援 **Google / Apple / Facebook OAuth** 以及 **DID QR 掃碼** 四種登入流程。成功登入後統一取得 **JWT access‑token / refresh‑token**。
>
> JWT Payload 標準欄位：`sub`(userId) `iat` `exp`，自定義：`email` `name` `avatar` `provider`。Access‑token 15 分鐘，Refresh‑token 30 天。

| 類別   | Path                              | Method | 描述                                            |       |            |
| ---- | --------------------------------- | ------ | --------------------------------------------- | ----- | ---------- |
| Auth | `/auth/providers`                 | `GET`  | 回傳可用第三方登入清單（前端顯示按鈕文字、Client‑ID）               |       |            |
| Auth | `/auth/oauth/{provider}/url`      | `GET`  | 取得跳轉 URL（state / PKCE）<br>\`provider = google | apple | facebook\` |
| Auth | `/auth/oauth/{provider}/callback` | `POST` | 第三方回傳 `code`，後端交換 token → 簽發本地 JWT            |       |            |
| Auth | `/auth/did/qrcode`                | `POST` | 產生 QR code (base64) 與 `sessionId`，前端展示        |       |            |
| Auth | `/auth/did/verify`                | `POST` | 行動端掃描後呼叫此端點 → 驗證成功簽發 JWT                      |       |            |
| Auth | `/auth/refresh`                   | `POST` | 以 refresh‑token 換新 access‑token               |       |            |
| Auth | `/auth/logout`                    | `POST` | 將 refresh‑token 加入 block‑list                 |       |            |

**DID 登入時序圖（摘要）**

```
User ──opens login page─────────────────────────────────────────▶ FE
FE ──POST /auth/did/qrcode─────────────────────────────────────▶ BE
BE ──returns { sessionId, qrBase64 }───────────────────────────▶ FE
User (mobile) ──scan QR────────────────────────────────────────▶ Mobile‑App
Mobile‑App ──send signed DID & sessionId → /auth/did/verify──▶ BE
BE ──verify & returns { accessToken, refreshToken }───────────▶ Mobile‑App
BE ──WebSocket push "login success" to FE────────────────────▶ FE
FE ──store tokens & redirect──────────────────────────────────▶ User
```

> **安全考量**
>
> 1. OAuth callback 端點只接受後端呼叫（state & PKCE 驗證）
> 2. DID 登入使用 Redis 暫存 `sessionId` (TTL 3 分鐘)。
> 3. Refresh‑token 持久化於 DB `user_token` 表；登出／強制失效時加入 block‑list。

---

## 2. 通用回應格式

> **統一回傳 Wrapper**
> 所有端點皆回傳以下五個欄位，方便前後端共用攔截器統一處理。

| 欄位        | 型別      | 說明                                                                      |
| --------- | ------- | ----------------------------------------------------------------------- |
| `powerby` | string  | 固定 `BusinessMonitor api 1.0.0`（版本字樣後續自動生成）                              |
| `success` | boolean | 成功 `true`，失敗 `false`                                                    |
| `code`    | string  | 業務代碼，成功固定 `OK`；常見失敗包含 `VALIDATION_ERROR`、`UNAUTHENTICATED`、`NOT_FOUND`… |
| `message` | string  | 對人類友善的描述文字                                                              |
| `payload` | any     | 實際資料物件（或陣列）；失敗時為 `null`                                                 |

```jsonc
{
  "powerby": "BusinessMonitor api 1.0.0",
  "success": true,
  "code": "OK",
  "message": "List fetched successfully",
  "payload": {
    /* response data */
  }
}
```

*當 `success` 為 `false` 時，`payload` 應為 `null`，`code` 與 `message` 提供錯誤明細（例：`code = "VALIDATION_ERROR"`, `message = "pageSize must be ≤ 100"`）。*

---

## 3. 端點一覽

> **「一畫面一 API」**：各分頁以聚合端點提供；耗流量之子功能（留言按讚…）獨立輕量端點。

| 類別         | Path (v1)                    | Method     | 描述            |
| ---------- | ---------------------------- | ---------- | ------------- |
| 共用         | `/autocomplete`              | `GET`      | 公司名稱 / 統編即時提示 |
| 共用         | `/tags`                      | `GET`      | 產業標籤清單        |
| 共用         | `/stats`                     | `GET`      | 首頁 KPI 指標     |
| 公司列表       | `/companies/search`          | `GET`      | 搜尋 & 篩選       |
| 公司列表       | `/companies/new`             | `GET`      | 最新成立公司（首頁）    |
| 公司列表       | `/companies/most-viewed`     | `GET`      | 最熱公司（首頁）      |
| 公司詳細       | `/companies/{id}/basic`      | `GET`      | 基本資料分頁        |
| 公司詳細       | `/companies/{id}/market`     | `GET`      | 市場資訊分頁        |
| 公司詳細       | `/companies/{id}/operations` | `GET`      | 營運資訊分頁        |
| 公司詳細       | `/companies/{id}/financial`  | `GET`      | 財報分頁          |
| 公司詳細       | `/companies/{id}/flags`      | `GET`      | 紅／綠旗分頁        |
| 公司留言       | `/companies/{id}/comments`   | `GET/POST` | 讀取／新增留言       |
| 公司留言       | `/comments/{id}/like`        | `POST`     | 按讚或撤銷         |
| 匯入         | `/import/jobs`               | `POST`     | 建立批次匯入工作      |
| 匯入         | `/import/jobs/{id}`          | `GET`      | 匯入進度          |
| 匯入 Webhook | `/import/jobs/{id}/callback` | `POST`     | Worker 回報     |

---

## 4. 端點詳細

### 4.1 Autocomplete – `GET /v1/autocomplete`

| 參數      | 類型     | 必要 | 描述          |
| ------- | ------ | -- | ----------- |
| `q`     | string | ✅  | 關鍵字（≥2 字）   |
| `limit` | int    |    | 預設 10，最大 20 |

**成功 200**

```jsonc
{
  "success": true,
  "data": [
    { "id": 12, "name": "Future Tech Group", "registrationNo": "23456789", "logoUrl": "…" },
    …
  ]
}
```

---

### 4.2 公司搜尋 – `GET /v1/companies/search`

| 參數                  | 類型        | 描述                                |
| ------------------- | --------- | --------------------------------- |
| `q`                 | string    | 關鍵字（名稱 / 統編）                      |
| `tag`               | string\[] | 產業標籤，`tag=Tech&tag=Finance`       |
| `page` / `pageSize` | int       | 分頁                                |
| `sort`              | enum      | `newest`｜`mostViewed` (預設 newest) |

**Response 200**

```jsonc
{
  "success": true,
  "data": {
    "total": 325,
    "page": 1,
    "pageSize": 10,
    "items": [
      {
        "id": 12,
        "name": "Future Tech Group",
        "registrationNo": "23456789",
        "logoUrl": "…",
        "trend": [
          { "date": "2025-07-07", "close": "405.10" },
          … (30 筆倒序)
        ],
        "peRatio": "15.3",
        "marketCap": "3.02T"
      }
    ]
  }
}
```

---

### 4.3 公司詳細 – Basic 分頁

`GET /v1/companies/{id}/basic`

```jsonc
{
  "company": {
    "id": 12,
    "name": "Future Tech Group",
    "registrationNo": "23456789",
    "representative": "王小明",
    "establishedDate": "2025-06-11",
    …
  },
  "investors": [
    { "name": "Joyce Wu", "position": "Chairman", "shareRatio": "0.03%" }, …
  ],
  "businessScopes": [ { "code": "I301010", "description": "Information Software Services" }, … ],
  "histories": [ { "date": "2025-06-12", "type": "增資", "detail": "…" } ],
  "relatedCompanies": [ { "registrationNo": "20348475", "name": "NextGen Innovations", "relation": "子公司" } ]
}
```

> 其餘分頁（market / operations / financial / flags）格式詳列於 **附錄 A**。

---

## 5. 留言系統

### 5.1 取得留言串

`GET /v1/companies/{id}/comments?page=1&pageSize=20&parentId=`

* `parentId` 空值 → 取 root；帶值 → 取某留言子串。

### 5.2 新增留言

`POST /v1/companies/{id}/comments`

```jsonc
{ "content": "看漲💪", "parentId": null }
```

### 5.3 按讚／撤銷

`POST /v1/comments/{id}/like`

```jsonc
{ "toggle": true } // true=按讚, false=取消
```

---

## 6. 匯入批次

### 6.1 建立工作

`POST /v1/import/jobs`

```jsonc
{ "folderPath": "s3://cafeca-import/20250805/", "fileName": "company_20250805.zip" }
```

* 回傳 `jobId`，Worker 透過 SQS 觸發。

### 6.2 查詢進度

`GET /v1/import/jobs/{id}` → `status = pending | in_progress | completed | failed`

---

## 7. 狀態碼對照

| HTTP Code | 說明            |
| --------- | ------------- |
| 200       | 成功            |
| 201       | 建立成功          |
| 204       | 成功但無內容        |
| 400       | 參數錯誤（含驗證失敗）   |
| 401       | 未登入或 Token 失效 |
| 403       | 已登入但權限不足      |
| 404       | 資源不存在         |
| 409       | 資源衝突（例：重複建立）  |
| 429       | 超出 Rate‑Limit |
| 500       | 伺服器錯誤         |

---

## 8. 待確認事項

1. JWT 由哪個 SSO 服務簽發？（NextAuth or 內部 Cognito？）
2. 是否需要 WebSocket 推播（如留言即時更新、股價即時走勢）？
3. 財報資料可能非常大，是否考慮以 **S3 Presigned URL** 回傳檔案下載而非直接回傳 JSON？
4. 匯入流程的重試與告警機制。（目前僅 ImportLog）

---

## 附錄 A – 其他分頁回應示例

<sub>略，待確定欄位後補上。</sub>