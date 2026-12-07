---
id: dynamic-behaviors
title: Dynamic Behaviors & Validation
---

# Dynamic Behaviors & Validation

## Cascading & Dependent Dropdowns (`ajaxchain`)

Use `ajaxchain` to dynamically update downstream fields whenever a parent field changes. Changing the parent automatically resets all chained target fields.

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

### `ajaxchain[].src` Variants
- **API**: `{ "type": "api", "method": "post", "endpoint": "/api/..." }`
- **SQL Table**: `{ "table": "data_sector_tbl", "columns": "id as value, title", "where": { "type": "#refid#", "blocked": "false" } }`
- **SQL Query ID**: `{ "type": "sql", "queryid": "forms%40quality.quality_training%40fields.project.ajaxchain.0" }`

### Passing Multiple Parameters (`parameter`)

Use `parameter` as a string (`"company_id"`) or an object mapping API parameter names to form field keys:

```json
"parameter": {
  "sector_id": "sector_id",
  "company_id": "company_code_id"
}
```

---

## Validation Rules (`validate`)

Multiforms builds a Yup validation schema per row. In addition to `required: true` and `error_message`, fields support the `validate` object:

| Rule | Value | Behavior |
| :--- | :--- | :--- |
| `email` | `true` | Validates email format. |
| `mobile` | `true` | Validates digits matching `/^[1-9][0-9]*$/`. |
| `regex` | `string` | Validates against custom regex pattern. |
| `number` / `numeric` | `true` | Requires a numeric value. |
| `float` / `decimal` | `true \| number` | Validates decimal number (and formats to `N` decimal places if a number is given). |
| `alphanumeric` | `true` | Letters and digits only. |
| `alpha` | `true` | Letters only. |
| `upper` / `lower` | `true` | Transforms string to uppercase / lowercase. |
| `length-min` / `length-max` | `number` | Enforces minimum / maximum string length. |
| `date` | `true` | Validates `dd/MM/yyyy` or `dd-MM-yyyy`. |
| `time` / `timesec` | `true` | Validates `HH:MM` / `HH:MM:SS`. |

---

## Persistence (`persistent`)

When `module_refid` is set and a field has `"persistent": true` (or a custom key string), its value is saved to `localStorage` on change and pre-filled into new rows during create mode.

---

## Event Handlers

Fields support `onChange`, `onBlur`, `onFocus`, and `onClick` as string method names. When triggered, Multiforms invokes the matching function from `methods` (or global script helpers), passing the field context.
