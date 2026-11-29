---
id: matrix
title: Matrix
---

# Matrix View

Defines a cross-tabulated matrix grid when `"template": "matrix"` is selected.

## Example

```json
{
  "template": "matrix",
  "matrix": {
    "row": { "key": "employee", "label": "Employee", "sortable": true },
    "column": { "key": "month", "label": "Month", "type": "text" },
    "colmap": {
      "title": "score",
      "color": "grade"
    },
    "colormap": {
      "A": "bg-green-100",
      "C": "bg-red-100"
    },
    "cellAggregate": "SUM",
    "rowGrandAggregate": "SUM",
    "unilink": "employee.profile"
  }
}
```

## Properties

- `row`: Row axis configuration (`key`, `label`, `sortable`).
- `column`: Column axis configuration (`key`, `label`, `type`).
- `colmap`: Cell field mappings (`title`, `descs`, `category`, `due_date`, `avatar`, `tags`, `counter`, `color`).
- `colormap`: Maps `colmap.color` values to CSS classes.
- `cellAggregate` / `rowGrandAggregate`: Aggregation functions for cells and row totals.
- `unilink`: Route opened on item click.
