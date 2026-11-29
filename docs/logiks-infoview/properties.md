---
id: properties
title: InfoView Properties
---

# InfoView Properties

## Root Properties

### source

Defines where the parent record is fetched from.

Supported source types:

- `sql`
- `api`
- `method`

Example (`sql`):

```json
{
  "source": {
    "type": "sql",
    "table": "employee_master",
    "cols": "*",
    "where": {
      "id": "#refid#"
    }
  }
}
```

- Optional `dbopsid` can be provided to use a pre-registered DBOps query ID.
- `where` supports `"RAW"` values for raw SQL clauses (e.g., `"(type='customer' OR type='other')": "RAW"`).

Example (`api`):

```json
{
  "source": {
    "type": "api",
    "endpoint": "/api/employees/details",
    "method": "GET",
    "refid": "#refid#"
  }
}
```

Example (`method`):

```json
{
  "source": {
    "type": "method",
    "method": "fetchEmployeeDetails"
  }
}
```

---

### forcefill

Auto-populates values (commonly session placeholders such as `#SESS_GUID#`, `#SESS_GROUP_NAME#`, `#SESS_COMP_ID#`, `#SESS_USER_ID#`).

```json
{
  "forcefill": {
    "guid": "#SESS_GUID#",
    "groupuid": "#SESS_GROUP_NAME#"
  }
}
```

---

### module_refid

Module identifier passed to backend query/dbops endpoints and used for persistent field storage.

```json
{
  "module_refid": "employee.infoview"
}
```

---

### buttons

Top-level action buttons rendered at the InfoView or group level.

```json
{
  "buttons": {
    "approveRecord": {
      "label": "Approve",
      "class": "btn btn-success",
      "groups": ["Employment Details"],
      "lgksConfirm": "Are you sure you want to approve?"
    }
  }
}
```

- `groups`: Optional array of group keys; if omitted, the button renders globally.
- `lgksConfirm`: Optional confirmation prompt shown before executing the action.

---

### fields

Defines which values from the parent record are displayed.

```json
{
  "fields": {
    "employee_name": {
      "label": "Employee Name"
    },
    "designation": {
      "label": "Designation"
    }
  }
}
```

The object key is used to map data from the fetched record.

---

### group

Assigns a field to a specific InfoView group.

```json
{
  "employee_name": {
    "label": "Employee Name",
    "group": "Personal Information"
  }
}
```

Fields with the same group are rendered together.

If a field does not specify a group, it is automatically assigned to the `Info` group.

```json
{
  "employee_name": {
    "label": "Employee Name"
  }
}
```

The above field will be rendered inside the automatically generated `Info` group.

---

### common Group

The special group name:

```text
common
```

is rendered above all tabs, cards, and accordion sections.

Example:

```json
{
  "employee_name": {
    "label": "Employee Name",
    "group": "common"
  }
}
```

Typical usage:

- Profile information
- Photos (`type: "avatar"` or `"photo"` renders in a dedicated left-side media column)
- Status
- Summary details

---

### Field Properties

Each entry inside `fields` supports:

- `label`: Display label
- `group`: Target group name (defaults to `"Info"`; use `"common"` for the top header)
- `type`: `"text"`, `"textarea"`, `"email"`, `"phone"`, `"number"`, `"date"`, `"month"`, `"datetime-local"`, `"time"`, `"checkbox"`, `"radio"`, `"radioList"`, `"tags"`, `"json"`, `"richtextarea"`, `"markdown"`, `"codeeditor"` (supports `language`, `height`), `"file"`, `"attachment"`, `"camera"`, `"camera2"`, `"photo"`, `"avatar"`, `"geolocation"`, `"altitude"`, `"select"`, `"dataSelector"` (uses `groupid`), `"dataSelectorFromTable"` / `"dataSelectorFromUniques"` (`table`, `columns`, `where`, `orderby`, `valueKey`, `labelKey`, `groupKey`), `"dataMethod"` (`method`), `"suggest"` / `"autocomplete"`
- `width`: Grid column span `1`–`12` (default `6`)
- `hidden`, `disabled`, `readOnly`, `default`
- `vmode`: `"view"` or `"edit"` (`"edit"` fields are skipped during `create`)
- `nodb` / `nosave`: Excludes the field from save payloads
- `autocomplete` / `ajaxchain`: Populates target fields or cascades dependent dropdown options

---

### infoview

Provides additional InfoView configuration.

```json
{
  "infoview": {
    "template": "cards"
  }
}
```

---

## InfoView Properties

### template

Controls how groups are rendered.

Supported values:

- `tab`
- `tableft`
- `tabright`
- `cards`
- `accordion`

Default:

```text
tab
```

---

### groups

Adds additional sections to an InfoView.

```json
{
  "infoview": {
    "groups": {}
  }
}
```

A group can:

- Display related child records
- Render a custom component
- Display information from an independent data source

Each group is rendered as a separate Tab, Card, or Accordion section depending on the selected template.

---

### actions

Defines action buttons under `infoview.actions`. Works identically to root `buttons` and supports `label`, `class`, `icon`, `groups` scoping, and `lgksConfirm`.

---

## Group Properties

### label

Display name of the group.

```json
{
  "training_topics": {
    "label": "Training Topics"
  }
}
```

---

### type

Defines how the group is rendered.

Supported values:

- `fields` *(default for auto-grouped fields)*
- `module`
- `component`

> Note: This property defines the **group type**. It is different from the `config.type` property used to define a data source (`sql`, `api`, or `method`).

---

### width

Controls the column span (`1`–`12`, default `12`) allocated to the group in `cards` layout (and field column span in `single` mode).

```json
{
  "training_topics": {
    "width": 12
  }
}
```

---

### row_span

Controls the vertical row span (`1`–`6`, default `1`) of a card in `cards` layout.

```json
{
  "training_topics": {
    "row_span": 2
  }
}
```

---

### hidden

When `true` in `tab`, `tableft`, or `tabright` layouts, moves the group into an **Others** dropdown menu.

---

### component

Used when rendering a custom component.

```json
{
  "analytics": {
    "type": "component",
    "component": "TrainingStatistics",
    "params": {
      "record_id": "#refid#"
    }
  }
}
```

The value of `component` must match a component registered in the host application. Optional `params` (with `#refid#` replaced) are passed as `comp_params` alongside `infoData`.

---

### config

Defines the configuration for module groups.

```json
{
  "training_topics": {
    "type": "module",
    "config": {}
  }
}
```

---

## Module Configuration

### uimode

Controls how a module group is rendered.

Supported values:

- `grid`
- `single`

---

### grid

Displays records in a tabular format.

Typically used for:

- Child records
- Attachments
- Comments
- Related datasets

Example:

```json
{
  "training_topics": {
    "label": "Training Topics",
    "type": "module",
    "config": {
      "uimode": "grid",
      "table": "quality_training_details",
      "cols": "id,training_topics",
      "where": {
        "quality_training_id": "#refid#"
      }
    }
  }
}
```

---

### single

Displays a read-only information view using data fetched from a SQL, API, or Method source.

Example:

```json
{
  "training_summary": {
    "label": "Training Summary",
    "type": "module",
    "config": {
      "uimode": "single",
      "table": "quality_training",
      "cols": "trainer_name,training_date,total_attendees",
      "where": {
        "id": "#refid#"
      }
    }
  }
}
```

---

### table

Database table used to fetch records.

```json
{
  "table": "quality_training_details"
}
```

---

### cols

Comma-separated list of columns to fetch.

```json
{
  "cols": "id,training_topics,other_topic_text"
}
```

---

### where

Optional filter conditions used while fetching data.

```json
{
  "where": {
    "quality_training_id": "#refid#",
    "blocked": "false"
  }
}
```

---

### queryid

Optional pre-registered query ID used instead of `table` + `cols`.

---

### orderby

Optional SQL `ORDER BY` clause (e.g., `"id desc"`).

---

### toolbar

Controls grid toolbar actions (`search`, `print`, `export`, `email`):

```json
{
  "toolbar": {
    "search": true,
    "print": false,
    "export": false,
    "email": false
  }
}
```

---

### groupby

Optional grouping configuration.

```json
{
  "groupby": "training_topics"
}
```

### type

Defines the data source used by the module.

For `single` view:

- `sql`
- `api`
- `method`

are supported.

For `grid` view, only `sql` is currently supported.
