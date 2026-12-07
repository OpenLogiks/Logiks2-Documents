---
id: filters
title: Filters & Interactivity
---

# Filters & Interactivity

Logiks Dashboard provides a built-in collapsible filter bar that passes active filter values to subscribed cards.

---

## Enabling the Filter Bar

1. Set `"show_filter_button": true` inside top-level `config`.
2. Define filter fields inside top-level `filters`.
3. Subscribe individual cards by adding `"filters": { "<filter_key>": {} }` on each card.

```json
{
  "title": "Filtered Dashboard",
  "config": {
    "show_filter_button": true
  },
  "filters": {
    "from_date": { "label": "From Date", "type": "date", "width": 3 },
    "to_date": { "label": "To Date", "type": "date", "max": "today", "width": 3 }
  },
  "cards": {
    "card1": {
      "title": "Total Tickets",
      "width": 4,
      "config": { "type": "number", "valueKey": "count" },
      "source": { "type": "api", "method": "POST", "endpoint": "/api/tickets/total" },
      "filters": {
        "from_date": {},
        "to_date": {}
      }
    }
  }
}
```

---

## Supported Filter Field Types

| `type` | Description |
| :--- | :--- |
| `"text"`, `"number"`, `"textarea"`, `"json"` | Standard input fields. |
| `"date"` | Native date picker. Supports `min` and `max` (including `"max": "today"`). |
| `"select"` | Dropdown. Supports `search: true`, `multiple: true`, static `options`, or dynamic `source`. |
| `"dataSelector"` | Queries `do_lists` by `groupid`. |
| `"dataSelectorFromTable"`, `"dataSelectorFromUniques"`, `"dataMethod"` | Searchable/multi-select data selectors backed by SQL, API, or `methods`. |
| `"autocomplete"`, `"autosuggest"`, `"suggest"` | Typeahead search field. |
| `"radio"`, `"radioList"`, `"checkbox"`, `"tags"` | Choice and tag inputs. |

---

## Cascading / Dependent Filters

A filter field can re-fetch its options whenever an upstream filter changes by declaring `filters` on the field itself:

```json
"filters": {
  "company_code_id": {
    "label": "Company",
    "type": "select",
    "width": 3,
    "source": { "type": "api", "method": "POST", "endpoint": "/api/companies" }
  },
  "project_id": {
    "label": "Project",
    "type": "select",
    "width": 3,
    "source": { "type": "api", "method": "POST", "endpoint": "/api/projects" },
    "filters": {
      "company_id": "company_code_id"
    }
  }
}
```
Here, `project_id` sends the selected `company_code_id` value under the parameter name `company_id`.
