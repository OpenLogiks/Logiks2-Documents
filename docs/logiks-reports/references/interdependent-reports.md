---
id: interdependent-reports
title: Interdependent Reports
---

# Interdependent (Master-Detail) Reports

Logiks Reports supports master-detail workflows where clicking a row or button in **Report 1** populates or filters **Report 2**.

## How It Works

1. **Report 1 (Master):** Define a row button in `buttons` (or set `"rowlink": true`) to pass the selected row's identifier (e.g., `{id}`).
2. **Report 2 (Detail):** Configure `source.defaultFilters` (or `where` placeholders) to filter by that identifier. Updating `source.defaultFilters` or `module_refid` automatically triggers Report 2 to re-fetch.

### Report 1 Snippet

```json
{
  "title": "Orders",
  "template": "table",
  "rowlink": true,
  "buttons": {
    "report@sales.order_items/{id}": {
      "label": "View Items",
      "icon": "fa fa-list"
    }
  }
}
```

### Report 2 (`order_items.json`)

```json
{
  "title": "Order Items",
  "template": "table",
  "module_refid": "order_items_detail",
  "source": {
    "type": "sql",
    "table": "order_items_tbl",
    "cols": "id, item_name, qty, price",
    "defaultFilters": {
      "order_id": "{id}"
    }
  },
  "datagrid": {
    "item_name": { "label": "Item", "searchable": true },
    "qty": { "label": "Qty", "formatter": "number" },
    "price": { "label": "Price", "formatter": "currency" }
  }
}
```
