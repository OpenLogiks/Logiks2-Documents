---
id: reports-common-props
title: Common Properties
---

# Common Properties

This section covers the common properties available for all Logiks Reports, regardless of the template used.

## Properties

```json
{
  "schema": "1.0",
  "title": "Drafts",
  "category": "Profile",
  "privilege": "*",
  "blocked": false,
  "onselect": "true",
  "rowlink": false,
  "rowsPerPage": 20,
  "showExtraColumn": "checkbox",
  "uiswitcher": true,
  "custombar": false,
  "topbar": {
    "uitype": "type1"
  },
  "DEBUG": false
}
```

### Title

![Report Title](/img/reports/Report-title.png)

```json
"title": "Inbox - Received"
```

### UI Mapping

- Located at **top-left of content area**
- Marked as **“Title of report”**
- Displays:
  - `Inbox - Received (23)`

### category

The category of the report.

### privilege

The privilege required to access the report.

### blocked

Whether the report is blocked or not.

### onselect

Controls whether bulk/selection actions are gated on row selection (`true` / `false`).

### rowlink

Whether to enable row-click link/selection behavior (`true` / `false`).

### rowsPerPage

The number of rows to show per page (defaults to `5`). Set to `"lazy"` to enable infinite-scroll lazy loading (`50` rows per batch).

### showExtraColumn

Whether to show the extra column (`false` or `"checkbox"`). Setting `"checkbox"` renders a checkbox column for row selection.

### uiswitcher

Whether to show the UI view-switcher tabs (`true` / `false`).

### template

Selects the active view template. Supported values: `"table"` (default), `"cards"`, `"list"`, `"gallery"`, `"kanban"`, `"calendar"`, `"gantt"`, `"gmap"`, `"summary"`, `"matrix"`, `"customTemplate"`.

### policy

Host-level access policy string (e.g., `"module.access"`).

### tree_type

Enables parent/child tree rendering in `table` view. Accepts either a string column name (e.g., `"parent_id"`) or an object:

```json
"tree_type": {
  "parent_column_name": "parent_id",
  "open_icon": "fas fa-folder-open",
  "close_icon": "fas fa-folder"
}
```

### aggregatePosition

Controls where column `aggregate` totals render in `table` view: `"top"`, `"bottom"`, or `"both"`.

### settings

Set to `false` to disable reading/writing browser `localStorage` overrides (`RPT-...`).

### Table Display & Export Options

- `compactMode` (`boolean`, default `true`) — `30px` row height when `true`, `42px` when `false`.
- `density`, `wrapLines`, `stripedRows`, `rowClickSelection` — table styling and row selection behavior.
- `fixFirstColumn`, `fixFirstTwoColumns`, `fixLastColumn` — sticky column pinning.
- `exportLimit` (`number`, default `2000`) — row threshold for `"server"` export.
- `export_server_immidiate` (`boolean`) — triggers immediate server export queue processing.
- `exportgoto` (`string`) — link URL shown after submitting a server export request.
- `rows` (`array`) — inline static row data (bypasses `source` fetch when `rowsPerPage !== "lazy"`).
- `customTemplate` / `templateContainerClass` — HTML template and container class for `template: "customTemplate"`.

### custombar

Whether to show the custom bar or not.

### topbar

The top bar of the report.

### DEBUG

Whether to enable debug mode or not. When `true` and `source.type` is `"sql"`, displays the SQL/query debug view.

---
