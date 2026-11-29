---
id: smartfilter
title: SmartFilter
---

# SmartFilter

Displays SQL-backed summary counter cards/chips above the report that can be clicked to filter the report.

## Example

```json
{
  "smartfilter": {
    "total": false,
    "type": "list",
    "ui": {
      "open_count": { "title": "Open Tickets" }
    },
    "source": {
      "open_count": {
        "type": "sql",
        "table": "tickets_tbl",
        "cols": "'Open' as title, COUNT(id) as counter",
        "where": { "status": "open" }
      }
    }
  }
}
```

## Properties

- `type`: Display style (e.g., `"list"`).
- `total`: Whether to show an overall total card.
- `ui`: Maps each counter key to display metadata (`title`).
- `source`: Maps each counter key to a SQL query returning `title` and `counter`.
