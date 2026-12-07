---
id: field-types
title: Field Types
---

# Field Types

Every key inside `fields` accepts a `type` property (defaults to `"text"` when omitted).

---

## Basic & Text Inputs

| Type | Description | Key Properties |
| :--- | :--- | :--- |
| `text` | Standard single-line text input (default). | `placeholder`, `minlength`, `maxlength`, `icon` |
| `number` | Numeric input with Yup number validation. | `min`, `max`, `step`, `placeholder`, `icon` |
| `email` | Email input with built-in email validation. | `placeholder`, `icon` |
| `password` | Masked password input. | `placeholder`, `minlength`, `maxlength` |
| `url`, `tel`, `time` | Native HTML5 input variants. | `placeholder`, `step` |
| `textarea` | Multi-line plain text input. | `placeholder`, `disabled` |
| `date` | Date picker (`yyyy-mm-dd`). | `min`, `max` (supports `"today"`), `placeholder` |

---

## Rich & Structured Editors

| Type | Description | Key Properties |
| :--- | :--- | :--- |
| `richtextarea` | WYSIWYG rich-text editor (TipTap). | `disabled` |
| `markdown` | Markdown editor (`@uiw/react-md-editor`). | `disabled` |
| `codeeditor` | Monaco code editor. | `language`, `theme`, `height` |
| `json` | JSON editor with automatic JSON syntax validation. | `placeholder` |

---

## Selection, Lookup & Tag Fields

| Type | Description | Key Properties |
| :--- | :--- | :--- |
| `select` | Dropdown selector (single or multi-select). | `options`, `options_top`, `options_bottom`, `multiple`, `search`, `no-option`, `source`, `ajaxchain`, `parameter` |
| `dataSelector` | Dropdown backed by `do_lists` table via `groupid`. | `groupid`, `multiple`, `search`, `no-option` |
| `dataSelectorFromTable` | SQL table-backed selector. | `table`, `columns`, `where`, `valueKey`, `labelKey` |
| `dataSelectorFromUniques` | Distinct-value SQL table selector. | `table`, `columns`, `where` |
| `dataMethod` | Dropdown populated by `methods[field.method]()`. | `method`, `valueKey`, `labelKey` |
| `autocomplete` / `autosuggest` / `suggest` | Searchable async lookup field. | `queryid`, `table`, `columns`, `where`, `source`, `autocomplete` |
| `radio` / `radioList` | Radio button group. | `options` |
| `checkbox` | Boolean toggle (`"true"`/`"false"`) or multi-select checkboxes. | `multiple`, `options` |
| `tags` | Free-form tag chips (press `Enter` or `,` to add). | `placeholder` |

---

## File & Media Fields

| Type | Description | Key Properties |
| :--- | :--- | :--- |
| `file` / `attachment` | File upload with preview & delete support. | `multiple`, `max`, `accept`, `file_size` (bytes) |
| `photo` / `avatar` / `camera` | Image capture and upload. | `multiple`, `max`, `file_size` |
| `camera2` | Enforces rear environment camera (`capture="environment"`). | `multiple`, `max`, `file_size` |

---

## Location Fields

| Type | Description | Key Properties |
| :--- | :--- | :--- |
| `geolocation` | Automatically captures `latitude,longitude` (browser or Capacitor native). Usually paired with `"hidden": true`. | `hidden` |
| `altitude` | Automatically captures device altitude. | `hidden` |
