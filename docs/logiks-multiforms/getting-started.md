---
id: getting-started
title: Getting Started
---

# Getting Started

In a Logiks modular React application, multiforms are defined as **pure JSON files** inside your module's `forms/` directory. The host framework automatically binds the JSON to `LogiksMultiForm` and injects runtime configuration (`endPoints`, `methods`, `toast`, `callback`).

## Minimal Multiform Example

```json
{
  "title": "Quick Item Entry",
  "source": {
    "type": "sql",
    "table": "inventory_items_tbl"
  },
  "fields": {
    "item_code": {
      "label": "Item Code",
      "type": "text",
      "required": true
    },
    "item_name": {
      "label": "Item Name",
      "type": "text",
      "required": true
    },
    "quantity": {
      "label": "Quantity",
      "type": "number",
      "min": 1,
      "required": true
    }
  }
}
```

---

## Steps to Create a Multiform

1. **Create a JSON file** in your module's `forms/` directory (no React imports or JSX needed).
2. **Set `title`** (optional) for the grid header.
3. **Configure `source`** using `sql`, `api`, or `method` to define where data is fetched from or bulk-saved to.
4. **Define `fields`** as a key-value map where each key matches your column/field name.
5. **Add optional `forcefill`** for session/context values (e.g., `"#SESS_GUID#"`), `gotolink` for post-save navigation, and `button_labels` to customize the **Add Row** and **Save All** buttons.

---

## How Bulk Submission Works

When the user clicks **Save All**:
1. Every row in the grid is validated against its Yup schema (`required`, `validate` rules, field types).
2. If any row has errors, invalid fields are marked touched and highlighted inline.
3. Once valid, all rows are normalized (including any `geolocation` / `altitude` fields) and sent in a single `bulkInsert` request.
4. On success, the grid resets, pending file deletions are cleaned up, `submit_msg` is shown via toast, and `gotolink` navigation is triggered if configured.
