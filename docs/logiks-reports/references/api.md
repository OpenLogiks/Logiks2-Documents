---
id: api
title: API References
---

# API References

Logiks Reports can load data directly from a REST API by setting `"type": "api"` (lowercase) in `source`.

---

## Configuration

```json
"source": {
  "type": "api",
  "method": "post",
  "url": "/api/services/workforcePlanning/get_deviations",
  "response": "results",
  "defaultFilters": {
    "status": "active"
  },
  "headers": {
    "Authorization": "Bearer TOKEN",
    "Content-Type": "application/json"
  }
}
```

### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | string | — | Must be lowercase `"api"`. |
| `method` | string | `"post"` | HTTP method (`"get"` or `"post"`). |
| `url` | string | — | API endpoint URL (appended to `endPoints.baseURL` if configured). |
| `response` | string | `"data"` | Dot-separated path to extract the data payload from the API response (e.g., `"results"` or `"payload.items"`). |
| `defaultFilters` | object | `{}` | Default filter key/value pairs merged into `filter` on every request. |
| `headers` | object | `endPoints.headers` | Custom HTTP headers for the request. |

---

## Request Payload

When fetching data, `Reports` sends the following payload (merged with active search, filters, sorting, and pagination):

```json
{
  "stxt": "search text",
  "cols": ["name", "email"],
  "filter": {
    "status": "active"
  },
  "group_by": "department",
  "limit": 20,
  "page": 0,
  "orderby": "id desc"
}
```

- `stxt` & `cols`: Sent when searching across columns marked `"searchable": true`.
- `filter`: Combines `defaultFilters`, `sidebar` selections, inline `datagrid` column filters, and `daterange` filters.
- `limit` & `page`: `0`-indexed pagination (`limit` is `50` when `rowsPerPage: "lazy"`, `1000` for `kanban`, `999999` for `calendar`).
- `orderby`: Sent when a sortable column header is clicked.

---

## Expected Response Structure

### Default (when `source.response` is omitted)

```json
{
  "data": [
    { "id": 1, "name": "Alice", "email": "alice@example.com", "status": "active" },
    { "id": 2, "name": "Bob", "email": "bob@example.com", "status": "inactive" }
  ],
  "page": 0,
  "max": 42
}
```

### Nested Response (when `source.response` is set, e.g. `"response": "results"`)

When `source.response` is specified, the runtime extracts that path and reads `data`, `page`, and `max` from it:

```json
{
  "results": {
    "data": [
      { "id": 1, "name": "Alice", "email": "alice@example.com", "status": "active" }
    ],
    "page": 0,
    "max": 42
  }
}
```

---

## Complete API Report Example

```json
{
  "schema": "1.0",
  "title": "User Management",
  "template": "table",
  "rowsPerPage": 20,
  "uiswitcher": true,
  "source": {
    "type": "api",
    "method": "post",
    "url": "/api/users/list",
    "response": "results",
    "defaultFilters": {
      "blocked": "false"
    }
  },
  "datagrid": {
    "id": { "label": "ID", "sortable": true, "style": "width:60px;" },
    "name": {
      "label": "Name",
      "searchable": true,
      "sortable": true,
      "filter": { "type": "text", "qtype": "LIKE" }
    },
    "email": { "label": "Email", "searchable": true, "formatter": "email" },
    "status": {
      "label": "Status",
      "formatter": "pretty",
      "filter": {
        "type": "select",
        "options": { "active": "Active", "inactive": "Inactive" }
      }
    },
    "created_at": { "label": "Created On", "formatter": "date" }
  },
  "toolbar": {
    "search": true,
    "print": true,
    "export": ["pdf", "csv", "all"]
  },
  "buttons": {
    "infoview@users.view/{id}": { "label": "View", "icon": "fa fa-eye" },
    "forms@users.edit/{id}": { "label": "Edit", "icon": "fa fa-pencil" }
  }
}
```
