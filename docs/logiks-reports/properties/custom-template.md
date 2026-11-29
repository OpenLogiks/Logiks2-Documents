---
id: custom-template
title: Custom Template
---

# Custom Template View

Renders each record using a custom HTML template when `"template": "customTemplate"` is selected.

## Example

```json
{
  "template": "customTemplate",
  "templateContainerClass": "grid grid-cols-3 gap-4",
  "customTemplate": "<div class='p-4 border rounded'><h3>{{name}}</h3><p>{{email}}</p></div>"
}
```

## Properties

- `customTemplate`: HTML string (or `{ "html": "..." }`) with `{{field}}` placeholders.
- `templateContainerClass`: Optional CSS/Tailwind class applied to the outer container.
