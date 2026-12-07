---
name: logiks-multiforms
description: Generate pure JSON configurations for Logiks Multiforms (editable multi-row grid forms) in a modular React application's forms/ directory. Use when asked to create or update a multiform, grid form, bulk-entry form, or multi-record form JSON.
---

# Logiks Multiforms JSON Generator

You are generating **pure JSON** for `logiks-multiform` (`LogiksMultiForm`), a JSON-driven editable grid-form engine for React that lets users create, validate, and bulk-submit multiple records in a single tabular grid (with responsive collapsible cards on mobile).

## Critical Output Contract

1. **Pure JSON Only**: Output **only** valid JSON (no TypeScript/JavaScript exports, no React `import` statements, no JSX, no `<LogiksMultiForm ...>` or `<Dashboard ...>` tags).
2. **Modular React App Convention**: In the host modular React application, multiform JSON files live in the `forms/` directory. The host framework automatically handles plugin imports, `endPoints` injection, `methods` binding, `toast` notifications, `callback` handling, and routing.
3. **Do Not Include `endPoints` Unless Explicitly Asked**: The host application injects `endPoints` (`baseURL`, `accessToken`, `dbopsGetHash`, `dbopsGetRefId`, `dbopBulk`, `registerQuery`, `runQuery`, `uploadURL`, `removeFileURL`, etc.) at runtime. Only include `endPoints` if the user explicitly asks for a standalone/mock config.
4. **No Comments or Trailing Commas**: Ensure the output is strict, parseable JSON.

---

## Top-Level `FormJson` Schema

| Property | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `title` | `string` | Optional | Header title displayed above the grid. |
| `source` | `object` | Recommended | Data fetching & bulk-insert target (`sql`, `api`, or `method`). |
| `fields` | `object` | **Required** | Map of field keys (`column_name`) to field configuration objects. |
| `module_refid` | `string` | Optional | Module identifier (e.g., `"quality.quality_training"`), used as `srcid` in DB ops and key prefix for `persistent` fields. |
| `forcefill` | `Record<string, string>` | Optional | Server/session values injected on bulk save (e.g., `"#SESS_GUID#"`, `"#SESS_GROUP_NAME#"`, `"#SESS_COMP_ID#"`). |
| `button_labels` | `object \| array` | Optional | Customize `"add"` and `"submit"` buttons (object `{ "add": "...", "submit": "..." }` or array of `{ "type", "label", "class", "icon" }`). |
| `submit_msg` | `string \| boolean` | Optional | Custom success toast message on bulk save, or `false` to suppress toast. |
| `gotolink` | `string` | Optional | Navigation route after successful save. Supports `{hashid}` placeholder (replaced with `refid` or `insertId`). |
| `location_required` | `boolean` | Optional | Indicates geolocation is required for the form. |
| `template` | `"simple" \| "accordion" \| "cards"` | Optional | Layout template hint. |
| `widget` | `boolean` | Optional | Renders in widget mode when `true`. |
| `hooks` | `object` | Optional | Lifecycle hooks (e.g., `{ "postsubmit": { "api": "...", "method": "..." } }`). |

---

## Data Sources (3 Supported Modes)

Multiforms supports **3 mutually exclusive data-fetching modes** (`sql`, `api`, `method`) at both the form `source` level and the field `source` / `ajaxchain[].src` level.

### 1. SQL Source (`type: "sql"`)

Used for database-backed grid forms and bulk inserts:

- **By `dbopsid` (recommended for pre-registered DB ops):**
  ```json
  "source": {
    "type": "sql",
    "dbopsid": "forms%40quality.quality_training%40"
  }
  ```
- **By `table` (dynamic DB ops resolution):**
  ```json
  "source": {
    "type": "sql",
    "table": "data_project_function_tbl",
    "cols": "*",
    "where": {
      "refid": "#refid#"
    }
  }
  ```
- **Field-level SQL options / autocomplete:**
  - Inline table query: set `"table"`, `"columns"` (e.g., `"id as value, title"`), and optional `"where"` on the field.
  - Pre-registered query: set `"queryid"` on the field.
  - Lookup list (`do_lists`): set `"type": "dataSelector"` and `"groupid": "<list_group>"`.

### 2. API Source (`type: "api"`)

- **Form-level `source`:**
  ```json
  "source": {
    "type": "api",
    "method": "GET",
    "url": "/api/services/myModule/get_rows",
    "params": {},
    "body": {},
    "headers": {}
  }
  ```
- **Field-level `source` (for `select`, `autocomplete`, etc.):**
  ```json
  "source": {
    "type": "api",
    "method": "post",
    "endpoint": "/api/services/eofficeGlobal/get_company"
  }
  ```
  *(Note: Form-level `api` source uses `url`; field-level `api` source uses `endpoint` relative to `endPoints.baseURL`.)*

### 3. Method Source (`type: "method"`)

Invokes a named JavaScript function from the host application's `methods` prop:

- **Form-level `source`:**
  ```json
  "source": {
    "type": "method",
    "method": "loadGridRows"
  }
  ```
- **Field-level `dataMethod`:**
  ```json
  "my_field": {
    "label": "Items",
    "type": "dataMethod",
    "method": "getItemOptions"
  }
  ```

---

## Supported Field Types

### Basic & Text Inputs
- `text` (default if `type` omitted)
- `number` (supports `min`, `max`, `step`, `placeholder`, `icon`)
- `email`, `password`, `url`, `tel`, `time`
- `textarea`
- `date` (supports `min`, `max` including `"today"`, `placeholder`)

### Rich & Structured Editors
- `richtextarea` (TipTap rich-text editor)
- `markdown` (Markdown editor)
- `codeeditor` (Monaco editor; supports `language`, `theme`, `height`)
- `json` (JSON input with built-in JSON syntax validation)

### Selection, Lookup & Tag Fields
- `select` — Single or multi-select (`"multiple": true`). Supports `"search": true`, `"no-option"`, static `"options"`, `"options_top"`, `"options_bottom"`, `"valueKey"`, `"labelKey"`, `"groupKey"`, `"source"`, `"table"`/`"columns"`/`"where"`/`"queryid"`, `"parameter"`, and `"ajaxchain"`.
- `dataSelector` — Fetches options from `do_lists` using `"groupid"`.
- `dataSelectorFromTable` / `dataSelectorFromUniques` — SQL table-backed option selectors.
- `dataMethod` — Populates options via `methods[field.method]()`.
- `autocomplete` / `autosuggest` / `suggest` — Searchable async lookup using `"queryid"`, `"table"`/`"columns"`/`"where"`, or `"source"`.
- `radio` / `radioList` — Radio button group.
- `checkbox` — Single boolean (`"true"`/`"false"`) or multi-select (`"multiple": true`).
- `tags` — Free-form tag chips (Enter or comma to add).

### File & Media Fields
- `file` / `attachment` — File upload (`"multiple": true`, `"max"`, `"accept"`, `"file_size"` in bytes).
- `photo` / `avatar` / `camera` / `camera2` — Image/camera capture (`camera2` enforces rear environment camera).

### Location Fields
- `geolocation` — Auto-captures `latitude,longitude` (typically paired with `"hidden": true`).
- `altitude` — Auto-captures altitude.

---

## Field Properties & Complex Behaviors

### Common Field Properties
- `label`: Column header & mobile card label.
- `type`: Field type (defaults to `"text"`).
- `required`: `boolean` — Marks column with `*` and enforces Yup required validation.
- `disabled`: `boolean` — Disables user input (useful for computed fields).
- `hidden`: `boolean` — Hides field input while keeping its value in row payload (e.g., `geolocation`).
- `vmode`: `"edit"` — Excludes the field from create/grid mode.
- `default`: Default value for new rows (supports placeholders like `"#refid#"`).
- `placeholder`: Input placeholder text.
- `no-option`: Placeholder label for `select` (e.g., `"Select Project"`), or `"false"` to auto-select the first option.
- `width`: Column/field width hint (number or string).
- `icon`: FontAwesome class (e.g., `"fa-solid fa-user"`).
- `persistent`: `boolean | string` — Persists field value in `localStorage` across rows in create mode when `module_refid` is set.
- `nodb` / `nosave`: `boolean` — Excludes field from database persistence.

### Validation (`validate` & Regex)
```json
"validate": {
  "email": true,
  "mobile": true,
  "regex": "^[A-Z0-9-]+$",
  "number": true,
  "decimal": 2,
  "alphanumeric": true,
  "alpha": true,
  "upper": true,
  "lower": true,
  "length-min": 3,
  "length-max": 50,
  "date": true,
  "time": true,
  "timesec": true
},
"error_message": "Custom validation message"
```

### Cascading / Dependent Dropdowns (`ajaxchain` & `parameter`)
Use `ajaxchain` on a parent field to dynamically load options for one or more `target` fields when the parent changes (and automatically reset downstream targets):

```json
"company_code_id": {
  "label": "Company",
  "type": "select",
  "parameter": "company_id",
  "required": true,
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
  "no-option": "Select Company",
  "options": []
},
"sector_id": {
  "label": "Sector",
  "type": "select",
  "parameter": {
    "sector_id": "sector_id",
    "company_id": "company_code_id"
  },
  "ajaxchain": {
    "target": "project_id",
    "src": {
      "type": "sql",
      "table": "data_project_tbl",
      "columns": "id as value, title",
      "where": {
        "sector_id": "#refid#",
        "blocked": "false"
      }
    }
  },
  "no-option": "Select Sector",
  "options": []
}
```
- `parameter` can be a string (`"company_id"`) or a key-value map (`{ "api_param": "field_name" }`) to pass current row values to the API.
- `ajaxchain` can be a single `{ "target", "src" }` object or an array of them.
- `where` in SQL `src` supports `#refid#` (replaced with the parent field's selected value).

### Event Handlers
Fields support string method names for `onChange`, `onBlur`, `onFocus`, and `onClick`, which call matching functions in `methods` or global script helpers:
```json
"quantity": {
  "label": "Quantity",
  "type": "number",
  "min": 1,
  "onChange": "calculateRowTotal",
  "required": true
}
```

### Custom Buttons (`button_labels`)
```json
"button_labels": [
  {
    "type": "add",
    "label": "Add Item",
    "class": "bg-slate-700 text-white",
    "icon": "fa fa-plus"
  },
  {
    "type": "submit",
    "label": "Save All",
    "class": "bg-purple-600 text-white",
    "icon": "fa fa-check"
  }
]
```

---

## Complete Example (Pure JSON for `forms/`)

```json
{
  "title": "Training Batch Entry",
  "module_refid": "quality.quality_training",
  "source": {
    "type": "sql",
    "dbopsid": "forms%40quality.quality_training%40"
  },
  "forcefill": {
    "guid": "#SESS_GUID#",
    "company_id": "#SESS_COMP_ID#"
  },
  "gotolink": "infoview/quality.quality_training/{hashid}",
  "submit_msg": "Training records saved successfully",
  "button_labels": [
    {
      "type": "add",
      "label": "Add Row",
      "class": "bg-slate-700 text-white",
      "icon": "fa fa-plus"
    },
    {
      "type": "submit",
      "label": "Save All",
      "class": "bg-purple-600 text-white",
      "icon": "fa fa-save"
    }
  ],
  "fields": {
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
    },
    "sector_id": {
      "label": "Sector",
      "type": "select",
      "required": true,
      "no-option": "Select Sector",
      "options": []
    },
    "training_date": {
      "label": "Training Date",
      "type": "date",
      "max": "today",
      "required": true
    },
    "trainer": {
      "label": "Trainer Type",
      "type": "select",
      "required": true,
      "options": {
        "internal": "Internal",
        "external": "External"
      }
    },
    "training_conducted_by": {
      "label": "Conducted By",
      "type": "autocomplete",
      "required": true,
      "queryid": "forms%40quality.quality_training%40users"
    },
    "training_duration_min": {
      "label": "Duration (Min)",
      "type": "number",
      "min": 1,
      "onChange": "calculateManHours",
      "required": true
    },
    "participant_count": {
      "label": "Participants",
      "type": "number",
      "min": 1,
      "onChange": "calculateManHours",
      "required": true
    },
    "training_man_hours": {
      "label": "Man Hours",
      "type": "number",
      "disabled": true
    },
    "training_photograph": {
      "label": "Photos",
      "type": "file",
      "multiple": true,
      "accept": "image/*"
    },
    "geolocation": {
      "label": "Geolocation",
      "type": "geolocation",
      "hidden": true
    }
  }
}
```
