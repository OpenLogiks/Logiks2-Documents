---
id: intro
title: Multiforms
---

# Logiks Multiforms

## What is Logiks Multiforms?

Logiks Multiforms (`logiks-multiform`) is a **JSON-driven editable grid-form engine** for Logiks modular React applications. It enables users to create, validate, and bulk-submit multiple records at the same time inside a responsive tabular grid (with collapsible record cards on mobile).

In a modular React application, developers only author the **raw JSON** file inside the `forms` directory. The host application automatically handles plugin imports, endpoint injection (`endPoints`), custom `methods`, toast notifications, and navigation callbacks—no JSX or `<LogiksMultiForm />` wrapper tags are required in the form definition.

---

## Key Capabilities

- **100% JSON-Driven**: Define columns, validations, cascading lookups, and bulk-save targets purely in JSON.
- **3 Data Fetching Modes**: Fetch grid data and field options via `sql` (`dbopsid`, `queryid`, or inline `table`/`columns`), `api` (`GET`/`POST` endpoints), or `method` (host-provided JavaScript functions).
- **Multi-Row Bulk Submission**: Add/remove rows dynamically, validate every row with Formik + Yup, and submit all records in a single bulk request (`dbopBulk`).
- **Rich Field Types**: Supports text, numbers, dates, selects, multi-selects, `autocomplete`, `dataSelector`, `tags`, `richtextarea`, `markdown`, `codeeditor`, `json`, `file`/`camera` uploads, and `geolocation`/`altitude`.
- **Cascading & Dependent Fields**: Built-in `ajaxchain` and `parameter` mapping for dependent dropdowns and filtered queries.
- **Responsive UI**: Renders as a sticky-action data table on desktop and collapsible record cards on mobile.

---

## Documentation Structure

- [Getting Started](./getting-started.md) — Minimal multiform JSON and modular app setup
- [Data Sources](./data-sources.md) — Configuring `sql`, `api`, and `method` sources
- [Field Types](./field-types.md) — All supported input, selection, editor, file, and location types
- [Dynamic Behaviors & Validation](./dynamic-behaviors.md) — `ajaxchain`, `parameter`, validation rules, persistence, and event hooks
- [Properties Reference](./properties.md) — Complete reference of top-level and field-level properties
- [Examples](./examples.md) — End-to-end multiform JSON examples
