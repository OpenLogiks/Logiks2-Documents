---
id: additional-fields-properties
title: Additional Fields Properties
---

# Additional Fields Properties

## UI Enhancements

### `icon`

Specify an icon for the field. Supports Font Awesome icons.

```json
 "icon": "fa fa-plus"
```

### `width`

Set the width of the field. Accepts values like `1`, `2`, `3`, `4`, `6`, `7`, `8`, `9`, `10`, `11`, `12`.

```json
 "width": 6
```

### `group`

Use this property to group fields together in the form. Fields with the same `group` value will be rendered in the same section.
This is used when `template` is set to `accordion`, `cards`, or `tab`.
The special group `"common"` renders fields at the top of the form above tabs/cards/accordions.

```json
 "group": "info"
```

---

## Field Events & Inline Buttons

### `onChange`, `onBlur`, `onFocus`, `onClick`

Attach registered JavaScript handler names to field events (use camelCase, e.g. `onChange`).

### `buttons`

Renders inline action buttons next to a field. A `"more"` key renders a three-dot dropdown menu.

```json
"buttons": {
  "generate": {
    "label": "Generate",
    "icon": "fa fa-magic"
  },
  "more": {
    "history": {
      "label": "View History"
    }
  }
}
```

---
