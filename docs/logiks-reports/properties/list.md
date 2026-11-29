---
id: list
title: List
---

# List View

Defines how data is displayed when `"template": "list"` is selected.

> **Note:** The `datagrid` object is required alongside `list`.

## Example

```json
{
  "template": "list",
  "list": {
    "colmap": {
      "title": "name",
      "descs": "description",
      "avatar": "avatar_url",
      "color": "status"
    },
    "colormap": {
      "active": "bg-green-50",
      "inactive": "bg-red-50"
    }
  }
}
```

## Properties

- `colmap`: Maps dataset columns (`title`, `descs`, `avatar`, `color`) to list item elements.
- `colormap`: Maps values of the `colmap.color` field to CSS classes.
