---
id: tree-view
title: Tree View
---

# Tree View

Displays hierarchical parent/child records as an expandable tree inside `table` view using the top-level `tree_type` property.

## Example

```json
{
  "template": "table",
  "tree_type": "parent_id",
  "rowsPerPage": 50,
  "source": {
    "type": "sql",
    "table": "boq_tbl",
    "cols": "id, parent_id, item_code, title, total_amount"
  },
  "datagrid": {
    "item_code": { "label": "Code", "searchable": true },
    "title": { "label": "Item", "searchable": true },
    "parent_id": { "label": "Parent", "hidden": true },
    "total_amount": { "label": "Amount", "formatter": "currency" }
  }
}
```

## Object Form

`tree_type` also accepts an object to customize expand/collapse icons:

```json
"tree_type": {
  "parent_column_name": "parent_id",
  "open_icon": "fas fa-folder-open",
  "close_icon": "fas fa-folder"
}
```
