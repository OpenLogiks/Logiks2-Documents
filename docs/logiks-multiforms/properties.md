---
id: properties
title: Properties Reference
---

# Properties Reference

## Top-Level `FormJson` Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `title` | `string` | Header title shown above the grid table. |
| `source` | `object` | Data fetching & bulk-insert configuration (`sql`, `api`, or `method`). |
| `fields` | `Record<string, FormField>` | **Required.** Map of field keys to field definitions. |
| `module_refid` | `string` | Module identifier used as `srcid` in DB ops and prefix for `persistent` values. |
| `forcefill` | `Record<string, string>` | Server/session values merged on bulk save (e.g., `"#SESS_GUID#"`). |
| `button_labels` | `object \| array` | Customizes `add` and `submit` buttons (`label`, `class`, `icon`). |
| `submit_msg` | `string \| boolean` | Custom toast message on save, or `false` to disable toast. |
| `gotolink` | `string` | Navigation path after save; `{hashid}` is replaced with `refid` or `insertId`. |
| `location_required` | `boolean` | Marks geolocation as required. |
| `template` | `string` | Optional layout hint (`"simple"`, `"accordion"`, `"cards"`). |
| `widget` | `boolean` | Optional widget mode flag. |
| `hooks` | `object` | Optional lifecycle hooks (e.g., `postsubmit`). |
| `endPoints` | `SqlEndpoints` | Injected automatically by the host application. |

---

## Field-Level Properties (`FormField`)

| Property | Type | Description |
| :--- | :--- | :--- |
| `label` | `string` | Column header and mobile card label. |
| `type` | `string` | Field renderer type (defaults to `"text"`). |
| `required` | `boolean` | Marks column with `*` and enforces required validation. |
| `disabled` | `boolean` | Disables user input. |
| `hidden` | `boolean` | Hides the input while preserving its value in row submission. |
| `vmode` | `"edit"` | Excludes the field from create/grid mode. |
| `default` | `string \| number \| boolean \| array \| null` | Default value for new rows. |
| `placeholder` | `string` | Placeholder text. |
| `no-option` | `string` | Default empty option text for `select` (or `"false"` to auto-select first option). |
| `options` | `object \| array` | Static options (`{ value: label }` or `[{ value, label, group }]`). |
| `options_top` / `options_bottom` | `object \| array` | Static options prepended/appended to dynamic options. |
| `valueKey` / `labelKey` / `groupKey` | `string` | Keys used to map API/SQL response objects to options. |
| `multiple` | `boolean` | Enables multi-select or multi-file upload. |
| `search` | `boolean` | Enables search input inside `select` dropdowns. |
| `source` | `object` | Field-level API/SQL option source. |
| `table` / `columns` / `where` / `queryid` | `string \| object` | SQL option/autocomplete configuration. |
| `groupid` | `string` | Group ID for `dataSelector` (`do_lists`). |
| `method` | `string` | Method name for `dataMethod`. |
| `parameter` | `string \| object` | Row values sent as parameters to field API calls. |
| `ajaxchain` | `object \| array` | Cascading field update configuration. |
| `validate` | `object` | Validation rules (`email`, `mobile`, `regex`, `number`, `decimal`, `length-min`, `length-max`, etc.). |
| `error_message` | `string` | Custom error message for `required` or `regex`. |
| `min` / `max` / `step` | `number \| string` | Bounds and step for `number` and `date` (`max: "today"`). |
| `minlength` / `maxlength` | `number` | Length attributes for text inputs. |
| `accept` / `file_size` / `capture` | `string \| number` | File upload filters (`file_size` in bytes). |
| `persistent` | `boolean \| string` | Persists value in `localStorage` across rows. |
| `nodb` / `nosave` | `boolean` | Excludes field from database save. |
| `onChange` / `onBlur` / `onFocus` / `onClick` | `string` | Method names invoked on field events. |
