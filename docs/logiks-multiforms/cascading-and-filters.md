---
id: cascading-and-filters
title: Cascading & Filters
---

# Cascading & Filters

Logiks Multiforms supports complex dependent fields, dynamic parameter passing, and filtered SQL/API lookups directly inside the JSON configuration.

---

## 1. Cascading Dropdowns (`ajaxchain`)

Use `ajaxchain` on a parent field to dynamically fetch options for one or more `target` fields whenever the parent value changes. Changing a parent field automatically resets all downstream chained fields.

`ajaxchain` accepts either a single `{ "target", "src" }` object or an array of them.

### API-Backed `ajaxchain`

```json
"company_code_id": {
  "label": "Company",
  "type": "select",
  "parameter": "company_id",
  "required": true,
  "no-option": "Select Company",
  "source": {
    "type": "api",
    "method": "post",
    "endpoint": "/api/services/eofficeGlobal/get_company"
  },
  "ajaxchain": [
    {
      "target": "sector_id",
      "src": {
        "type": "api",
        "method": "post",
        "endpoint": "/api/services/eofficeGlobal/get_sector"
      }
    }
  ],
  "options": []
}
```

### SQL-Backed `ajaxchain` (with `#refid#` filter)

```json
"type": {
  "label": "Type",
  "type": "select",
  "required": true,
  "options": {
    "function": "Function",
    "project": "Project"
  },
  "ajaxchain": {
    "target": "sector_id",
    "src": {
      "table": "data_sector_tbl",
      "columns": "id as value, title",
      "where": {
        "data_sector_tbl.type": "#refid#",
        "data_sector_tbl.blocked": "false"
      }
    }
  }
}
```

### Pre-Registered `queryid` in `ajaxchain`

```json
"ajaxchain": {
  "target": "section",
  "src": {
    "type": "sql",
    "queryid": "forms%40quality.quality_training%40fields.project_function_id.ajaxchain.0"
  }
}
```

---

## 2. Passing Row Values via `parameter`

Use `parameter` on a field to send current row values in API payloads:

- **Single parameter name (string):**
  ```json
  "parameter": "company_id"
  ```
- **Multi-field parameter map (object):**
  ```json
  "parameter": {
    "sector_id": "sector_id",
    "company_id": "company_code_id"
  }
  ```
  Keys are the API payload keys; values are the field names in the current row.

---

## 3. SQL `where` Filters & Placeholders

SQL-backed fields and form `source` objects support `where` key-value filters with `#placeholder#` substitution:

```json
"where": {
  "data_sector_tbl.type": "#refid#",
  "data_sector_tbl.blocked": "false"
}
```
