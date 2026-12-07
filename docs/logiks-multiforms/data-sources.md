---
id: data-sources
title: Data Sources
---

# Data Sources

Logiks Multiforms supports **3 mutually exclusive data-fetching modes** via `source`:

1. **`sql`** — Queries and bulk-inserts database tables using `dbopsid`, `queryid`, or inline `table` / `columns` / `where`.
2. **`api`** — Fetches data from REST endpoints using `GET` or `POST`.
3. **`method`** — Invokes a named JavaScript function from the host's `methods` prop.

---

## 1. SQL Source (`type: "sql"`)

### Form-Level `source`

Use `dbopsid` for pre-registered DB operations, or `table` for dynamic resolution:

```json
"source": {
  "type": "sql",
  "dbopsid": "forms%40quality.quality_training%40"
}
```

Or with an inline table and `where` filter:

```json
"source": {
  "type": "sql",
  "table": "data_project_function_tbl",
  "cols": "*",
  "where": {
    "refid": "#refid#"
  }
}
```

### Field-Level SQL Options

Select, `autocomplete`, and `dataSelector` fields can fetch options directly via SQL:

- **Inline table query**:
  ```json
  "sector_id": {
    "label": "Sector",
    "type": "select",
    "table": "data_sector_tbl",
    "columns": "id as value, title",
    "where": {
      "blocked": "false"
    }
  }
  ```
- **Pre-registered `queryid`**:
  ```json
  "training_conducted_by": {
    "label": "Conducted By",
    "type": "autocomplete",
    "queryid": "forms%40quality.quality_training%40users"
  }
  ```
- **Lookup list (`dataSelector`)**:
  ```json
  "status": {
    "label": "Status",
    "type": "dataSelector",
    "groupid": "ticket_status"
  }
  ```

---

## 2. API Source (`type: "api"`)

### Form-Level `source`

```json
"source": {
  "type": "api",
  "method": "GET",
  "url": "/api/services/inventory/items",
  "params": {
    "active": true
  }
}
```

| Property | Type | Description |
| :--- | :--- | :--- |
| `type` | `"api"` | Required. |
| `url` | `string` | Endpoint URL for form-level data fetching. |
| `method` | `string` | HTTP method (`"GET"`, `"POST"`, etc.). Defaults to `"GET"`. |
| `params` | `object` | Optional query parameters. |
| `body` | `object` | Optional request body. |
| `headers` | `object` | Optional custom headers. |

### Field-Level `source`

Field-level API sources use `endpoint` (resolved relative to `endPoints.baseURL`):

```json
"company_code_id": {
  "label": "Company",
  "type": "select",
  "source": {
    "type": "api",
    "method": "post",
    "endpoint": "/api/services/eofficeGlobal/get_company"
  }
}
```

---

## 3. Method Source (`type: "method"`)

Invoke a JavaScript function provided by the host application's `methods` map.

### Form-Level `source`

```json
"source": {
  "type": "method",
  "method": "loadInitialGridRows"
}
```

### Field-Level `dataMethod`

```json
"category": {
  "label": "Category",
  "type": "dataMethod",
  "method": "getCategoryOptions"
}
```
