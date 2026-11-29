---
id: summary
title: Summary (Pivot)
---

# Summary View

Defines a hierarchical pivot/summary table when `"template": "summary"` is selected.

## Example

```json
{
  "template": "summary",
  "summary": {
    "columnsX": ["region", "city"],
    "columnsY": ["year", "quarter"],
    "columnsR": ["revenue", "orders"]
  }
}
```

## Properties

- `columnsX` (`string[]`): Ordered list of row-hierarchy grouping fields.
- `columnsY` (`string[]`): Ordered list of column-hierarchy grouping fields.
- `columnsR` (`string[]`): Metric fields displayed in the summary cells (with a metric selector when multiple metrics are listed).
