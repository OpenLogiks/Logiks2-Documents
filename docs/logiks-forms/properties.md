---
id: properties
title: Forms Properties
---

# Forms Properties

## Root Properties

### template

Defines UI layout:

- `simple`
  The default layout. All the fields are rendered in a single screen, the column are defined by width property.
  The maximum number of columns is 12.

- `accordion`
  The fields are rendered in an accordion, and `group` property is used to group the fields in an accordion panel.

- `cards`
  The fields are rendered in cards, and `group` property is used to group the fields in a card panel.

- `tab`
  The fields are rendered in tabs, and `group` property is used to group the fields in a tab panel.
  If `template` is omitted, the runtime automatically uses `tab` when any field defines `group`, and `simple` otherwise.

- `widget`
  Optional boolean (`true` / `false`). When `true` with `template: "tab"`, enables stepper/wizard mode where validation runs per active tab.

---

### forcefill

Injects hidden/system values into submission.

```json id="forcefill-example"
"forcefill": {
  "guid": "#SESS_GUID#",
  "edited_by": "#SESS_USER_ID#",
  "country": "{country}"
}
```

Supports:

- Session replacement → `#SESSION_KEY#`
- Field reference → `{field_name}`
- Runtime merge

---

### source

Used to fetch existing data (edit mode).
Defines the source of data where to save on add form submit and on edit form the `#refid#` will be replaced with the id of the record being edited.

```json id="source-example"
"source": {
      "type": "sql",
      "table": "temp_contacts_tbl",
      "cols": "*",
      "dbkey": "logdb",
      "where": {
          "id": "#refid#"
      }
}
```

where:

- `type`: `sql`, `api`, or `method`
- `table`: The name of the database table to interact with (for `sql`).
- `cols` / `columns`: A comma-separated list of column names to fetch or interact with in the database table.
- `where`: An object specifying `WHERE` clause conditions for SQL queries. Keys are column names, values are conditions. Supports `#refid#` (or `{refid}`) placeholders replaced by the reference ID (`refid`) of the record being edited.
- `dbopsid`: Optional pre-registered DB operation ID for `sql` sources.
- `dbkey`: Optional, helps to identify the database connection. If not provided, the default connection will be used.
- `endpoint` / `method`: For `api` sources, specifies the REST endpoint and HTTP method (e.g., `POST`, `GET`). For `method` sources, `method` specifies the registered client-side method name.

---

### gotolink

Redirect after submission.

```json id="gotolink-example"
"gotolink": "/details/{hashid}"
```

---

### fields

It is object of objects, where each key is the `name` of a form field.

Example:

```json
  "fields": {
    "first_name": {
      "label": "First Name",
      "type": "text",
      "required": true,
      "width": 6
    },
    "last_name": {
      "label": "Last Name",
      "type": "text",
      "required": true,
      "width": 6
    }
  }
```

The main properties of the field is `type` which supports multiple field types, see [field types](/logiks-forms/field-types)

---

### module_refid & module_type

- `module_refid`: Module identifier (e.g. `"crm.contacts"`), used for query/DB operation tracking and as the `localStorage` namespace for `persistent` fields.
- `module_type`: Typically `"forms"`.

---

### submit_msg

Customizes the success toast message shown after submission. Set to `false` to suppress the success toast.

```json
"submit_msg": "Record saved successfully"
```

---

### location_required

Optional boolean indicating whether geolocation is required for the form.

---

### button_labels

Customizes the form's `submit`, `reset`, and `cancel` buttons. Supports either a simple key-value object or an array of button config objects:

```json
"button_labels": [
  { "type": "submit", "label": "Save", "hidden": false },
  { "type": "reset", "label": "Reset", "hidden": true },
  { "type": "cancel", "label": "Back", "hidden": false }
]
```

---

### buttons & actions

Custom form-level buttons and action definitions keyed by method/action name.

---

### toolbar

Configures header toolbar actions above the form:

- `camera`: `{ "type": "api" | "method", "endpoint"?: "...", "method"?: "...", "tooltip": "...", "icon": "fa fa-camera" }` — Uploads an image and populates form fields from the response.
- `qrcode`: `{ "type": "method" | "api", ... }` — Opens a QR scanner and populates form fields from JSON, URL-encoded JSON, Base64 JSON, query-string, key-value, CSV, or XML payloads.
- `doc`: `{ "type": "api" | "method", ... }` — Uploads a document and populates form fields from the response.
- `bulkInsert` / `bulkUpload`: `{ "type": "bulkInsert", "tooltip": "Bulk Upload", "icon": "fa fa-file-csv" }` — Opens a CSV bulk-upload modal with template download, validation, and bulk insert.

---
