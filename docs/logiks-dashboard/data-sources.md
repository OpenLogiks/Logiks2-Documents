---
id: data-sources
title: Data Sources
---

# Data Sources

Logiks Dashboard supports **3 mutually exclusive data-fetching modes** via the `source` object on any data card or filter field:

1. **`sql`** — Executes a registered `queryid` or an inline SQL query via `endPoints.registerQuery` and `endPoints.runQuery`.
2. **`api`** — Calls a REST endpoint relative to `endPoints.baseURL` using `GET` or `POST`.
3. **`method`** — Invokes a named JavaScript function from the host's `methods` prop.

---

## 1. SQL Source (`type: "sql"`)

### Option A: Pre-registered `queryid`

```json
"source": {
  "type": "sql",
  "queryid": "dashboards%40eoffice.main%40cards.card2"
}
```

### Option B: Inline Query (`table` + `cols`)

```json
"source": {
  "type": "sql",
  "table": "tickets_tbl",
  "cols": "status, COUNT(*) as count",
  "where": {
    "is_active": "1"
  },
  "groupby": "status",
  "orderby": "count DESC"
}
```

| Property | Type | Description |
| :--- | :--- | :--- |
| `type` | `"sql"` | Required. |
| `queryid` | `string` | Pre-registered query ID. When provided, `table`/`cols` are not needed. |
| `table` | `string` | Database table name (used when `queryid` is omitted). |
| `cols` / `columns` | `string` | Comma-separated columns or SQL expressions. |
| `where` | `Record<string, string>` | Optional key-value filter conditions. |
| `groupby` | `string` | Optional `GROUP BY` clause. |
| `orderby` | `string` | Optional `ORDER BY` clause. |

---

## 2. API Source (`type: "api"`)

```json
"source": {
  "type": "api",
  "method": "POST",
  "endpoint": "/api/services/a101/data/dashboards/18.draft.cards.card1.source"
}
```

| Property | Type | Description |
| :--- | :--- | :--- |
| `type` | `"api"` | Required. |
| `endpoint` | `string` | Endpoint path (resolved against `endPoints.baseURL`). |
| `method` | `"GET" \| "POST"` | HTTP method (defaults to `"GET"`). `GET` sends `filters` as query params; `POST` sends `{ filters }` in the JSON body. |

---

## 3. Method Source (`type: "method"`)

```json
"source": {
  "type": "method",
  "method": "getTotalRevenue"
}
```

| Property | Type | Description |
| :--- | :--- | :--- |
| `type` | `"method"` | Required. |
| `method` | `string` | Key of the function in the host `methods` object. Supports both sync and async (`Promise`) functions. |
